# System Architecture Overview - BookMyShow

## 🏗️ High-Level System Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          USERS (500K concurrent)                         │
└──────────────────────────────┬──────────────────────────────────────────┘
                               ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                    AWS Application Load Balancer (ALB)                   │
│                   Layer 7 routing, SSL termination                       │
│              Health checks, request rate limiting (500 req/s)           │
└──────────────────────────────┬──────────────────────────────────────────┘
                               ↓
        ┌──────────────────────┴──────────────────────┐
        ↓                                             ↓
┌──────────────────────────────┐        ┌──────────────────────────────┐
│   API Servers (6 instances)  │        │  CloudFront (CDN Layer)      │
│   t3.xlarge (4 vCPU, 16GB)   │        │  - Cache static assets       │
│   - Booking API              │        │  - Seat maps, event details  │
│   - Seat holding (Redis)     │        │  - Invalidation on update    │
│   - Payment queue publish    │        │  - 99th percentile <50ms     │
│   - Cache reads (Redis)      │        └──────────────────────────────┘
│   Throughput: 1000 RPS/node  │
│   Total: 6000 RPS capacity   │
└──────────────┬───────────────┘
               ↓
        ┌──────┴──────┐
        ↓             ↓
   ┌────────┐    ┌────────────┐
   │ Redis  │    │ PostgreSQL │
   │Cluster │    │   Primary  │
   │        │    │(r6g.xlarge)│
   │        │    │            │
   └────────┘    └──────┬─────┘
        ↑               ↓
        │         ┌──────────────┐
        │         │Read Replicas │
        │         │(2 × r6g.large)
        │         └──────────────┘
        │
        ↓ (Lock & Cache)
   ┌────────────────────────────┐
   │   ElastiCache Redis         │
   │   (3 nodes, multi-AZ)       │
   │   - Seat locks (SETNX)      │
   │   - Availability counts     │
   │   - Event details cache     │
   │   - Seat map cache          │
   │   - Session storage         │
   │   Memory: 48GB total        │
   └────────────────────────────┘
               ↓
        ┌──────┴──────┐
        ↓             ↓
   ┌──────────┐ ┌──────────────┐
   │  SQS     │ │  SQS DLQ     │
   │Payment   │ │  (failures)  │
   │Queue     │ │              │
   └────┬─────┘ └──────────────┘
        ↓
   ┌────────────────────────────┐
   │ ECS Fargate Workers        │
   │ - Auto-scaled (5-50 tasks) │
   │ - Payment processing       │
   │ - Razorpay API calls       │
   │ - Booking confirmation     │
   │ - SMS/Email notifications  │
   └────┬───────────────────────┘
        ↓
   ┌────────────────────────────┐
   │ External Services          │
   │ - Razorpay (payment)       │
   │ - Twilio (SMS)             │
   │ - SendGrid (email)         │
   └────────────────────────────┘
```

---

## 🔄 Request Flow: Happy Path (Seat Booking)

### Flow: User Books Tickets

```
1. USER REQUESTS SEAT AVAILABILITY
   GET /api/events/5/availability?category=VIP

   API Server:
   ├─ Check Redis: availability:5:VIP
   ├─ Cache hit? Return count immediately (~5ms)
   └─ Cache miss? Query DB, cache result (~50ms)

   Response: {"available": 42, "price": 5000}

2. USER SELECTS SEATS AND CLICKS "BOOK"
   POST /api/bookings
   {
     "eventId": 5,
     "seatIds": [12, 13],
     "userId": "550e8400-e29b-41d4..."
   }

   API Server (Seat Hold Phase):
   ├─ Acquire Redis lock: SETNX("seat_lock:5:12", "user:uuid", EX: 100ms)
   │  ├─ Lock acquired? Continue
   │  └─ Lock failed? Return "SEAT_UNAVAILABLE", user retries
   │
   ├─ Acquire Redis lock: SETNX("seat_lock:5:13", "user:uuid", EX: 100ms)
   │  ├─ Both locks acquired? Continue
   │  └─ Lock failed? Release lock on seat 12, return error
   │
   ├─ Check DB: SELECT status FROM seats WHERE id IN (12, 13)
   │  ├─ All available? Continue
   │  └─ Any already booked? Rollback locks, return error
   │
   ├─ Hold seats in DB:
   │  UPDATE seats SET status='held', held_by=userId, held_until=NOW()+10min
   │  WHERE id IN (12, 13)
   │
   ├─ Create booking:
   │  INSERT INTO bookings (user_id, event_id, status, total_amount)
   │  VALUES (userId, 5, 'pending', 10000)
   │  → RETURNING id AS bookingId
   │
   ├─ Link seats to booking:
   │  INSERT INTO booking_seats (booking_id, seat_id) VALUES (bookingId, 12)
   │  INSERT INTO booking_seats (booking_id, seat_id) VALUES (bookingId, 13)
   │
   ├─ Publish to SQS:
   │  {bookingId, userId, eventId, amount, paymentToken, seatIds, ...}
   │
   ├─ Invalidate cache:
   │  redis.del("availability:5:VIP")
   │
   └─ Respond to user: HTTP 202 ACCEPTED
      {
        "bookingId": "550e8400...",
        "status": "processing",
        "message": "Payment processing, check email for confirmation"
      }

   Total Time: ~50ms
   Connection Hold Time: ~50ms (immediately released)

3. USER SEES "BOOKING IN PROGRESS"
   Application polls: GET /api/bookings/550e8400.../status
   Returns: {"status": "processing", "message": "Checking payment..."}

4. PAYMENT WORKER PROCESSES (BACKGROUND)
   Worker polls SQS every 20 seconds
   ├─ Reads message from SQS
   ├─ Check if already confirmed: SELECT * FROM bookings WHERE id = bookingId
   │  ├─ Already confirmed? Delete message and return (idempotent)
   │  └─ Still pending? Continue
   │
   ├─ Call Razorpay API (with idempotency key)
   │  POST /api/charges
   │  {
   │    "orderId": bookingId,
   │    "amount": 10000,
   │    "token": paymentToken,
   │    "idempotencyKey": "booking:550e8400..."
   │  }
   │  → Razorpay processes charge (500ms average)
   │
   ├─ On success: UPDATE bookings SET status='confirmed'
   │  UPDATE seats SET status='booked' WHERE id IN (12, 13)
   │  Invalidate cache: redis.del("availability:5:VIP")
   │  Send confirmation email
   │  Send confirmation SMS
   │
   ├─ Delete message from SQS (cleanup)
   │
   └─ User sees: "Booking Confirmed! Tickets sent to your email"

5. USER CONFIRMATION RECEIVED VIA EMAIL & SMS
   ✅ Booking complete
```

---

## 🔄 Request Flow: Failure Case (Payment Fails)

```
1-3. [Same as happy path above]

4. PAYMENT WORKER PROCESSES (PAYMENT FAILS)
   Worker receives message from SQS
   │
   ├─ Call Razorpay API
   │  Response: {success: false, reason: "Card declined"}
   │
   ├─ On failure:
   │  ├─ UPDATE bookings SET status='failed'
   │  ├─ UPDATE seats SET status='available' (release hold)
   │  ├─ Invalidate cache: redis.del("availability:5:VIP")
   │  └─ Send failure notification email
   │
   ├─ Delete message from SQS (no retry for declined cards)
   │
   └─ User receives: "Payment failed. Seats released. Try again with different card."

5. BACKGROUND CRON: RELEASE EXPIRED HOLDS (runs every 60s)
   This catches cases where:
   - User never submitted payment (app closed)
   - Worker crashed mid-payment
   - Message silently dropped
   
   Query: SELECT id FROM seats WHERE held_until < NOW() AND status='held'
   For each seat:
   │  UPDATE seats SET status='available', held_until=NULL
   │  Invalidate cache: redis.del(availability_key)
   
   Result: Seats released back to available pool after ~10 minutes
```

---

## 📊 Component Responsibilities

### API Server Cluster (6 × t3.xlarge)

**Responsibilities:**
- Accept booking requests
- Acquire Redis locks (fast, 1-2ms)
- Update seats to "held" in DB
- Create booking records
- Publish to SQS
- Respond quickly (50-100ms) with status

**What it does NOT do:**
- ❌ Wait for payment (async via SQS)
- ❌ Call payment gateway directly (async worker job)
- ❌ Send emails (async via worker)

**Scaling strategy:** Horizontal - add more API servers for higher RPS

---

### PostgreSQL Primary (1 × r6g.xlarge)

**Responsibilities:**
- Source of truth for all bookings and seats
- ACID guarantees on multi-seat transactions
- Version-based optimistic locking
- Indexes on high-frequency queries

**What it does NOT do:**
- ❌ Lock seats pessimistically (Redis does this)
- ❌ Hold payment requests (SQS queue does this)

**Scaling strategy:** Read replicas for analytics queries

---

### Redis Cache Cluster (3 nodes, r6g.large)

**Responsibilities:**
- Seat locking (SETNX, atomic)
- Availability count caching
- Event details caching
- Seat map caching
- Session storage

**What it does NOT do:**
- ❌ Store bookings (PostgreSQL does this)
- ❌ Process payments (workers do this)

**Scaling strategy:** Vertical (larger nodes) or horizontal (more nodes)

---

### SQS Payment Queue

**Responsibilities:**
- Decouple API from payment processing
- Guarantee message delivery (with DLQ)
- Provide retry mechanism
- Allow independent worker scaling

**What it does NOT do:**
- ❌ Process payments (workers do this)
- ❌ Store booking state (PostgreSQL does this)

**Scaling strategy:** Automatic (AWS managed)

---

### ECS Fargate Workers

**Responsibilities:**
- Poll SQS for messages
- Call Razorpay payment API
- Update booking status to confirmed/failed
- Release or finalize seat status
- Send confirmation notifications
- Handle retries and idempotency

**What it does NOT do:**
- ❌ Accept user requests (API does this)
- ❌ Validate seat availability (API does this)

**Scaling strategy:** Auto-scaling based on SQS queue depth

---

## 🔐 Data Consistency & Guarantees

### Consistency Level: Eventual

```
At booking time: Strong consistency
├─ Redis SETNX: Seat locked
├─ DB transaction: Seats updated
└─ Result: User knows seat is held

During payment: Eventual consistency
├─ API responds to user: "Processing"
├─ SQS message sitting in queue
├─ Payment worker might be processing
├─ Or worker might be down
├─ Or worker might be retrying
└─ Result: User doesn't know status until checking

After payment: Strong consistency
├─ Payment worker updates DB
├─ DB transaction commits
├─ Cache invalidates
└─ Result: User sees final status via email/SMS

Why eventual is acceptable:
- Event is short-lived (2-3 hours)
- User already got "processing" response
- Email/SMS provides final confirmation
- Idempotency prevents double-charges
```

### Double-Booking Prevention: 3-Layer Defense

```
Layer 1: Redis SETNX (first defense)
├─ Only one user can acquire lock per seat
├─ Lock expires after 100ms
└─ Prevents most conflicts

Layer 2: Database version column (second defense)
├─ Optimistic locking via version check
├─ UPDATE ... WHERE version = ? fails if stale
├─ Catches conflicts Redis lock missed
└─ Prevents all double-bookings even if Redis fails

Layer 3: Unique constraint on booking_seats (last defense)
├─ Database enforces: one seat per booking
├─ Duplicate insert fails with constraint violation
├─ Catches application bugs
└─ Prevents database corruption

Result: No double-bookings, guaranteed
```

---

## 📈 Scalability Limits

### Current Design Capacity

| Component | Capacity | Bottleneck | Upgrade Path |
|-----------|----------|-----------|---|
| **API Servers** | 6,000 RPS | Compute/Memory | Add instances (cost: +$120/month per t3.xlarge) |
| **PostgreSQL** | 8,000 RPS | Connection pool (500 max) | Add read replicas, connection pooling |
| **Redis** | 100K ops/sec | Memory (48GB) | Add nodes (cost: +$360/month per r6g.large) |
| **SQS** | 100K messages/sec | AWS account limit | Increase quota (free) |
| **Fargate Workers** | Auto-scaled to 50 tasks | Cost | Scale to 100+ (cost: +$500/month) |

### Scaling Example: From 8K RPS to 15K RPS

```
Current bottleneck: API servers (6000 RPS capacity)

Need: 15,000 RPS / 1000 RPS per instance = 15 instances

Additional cost:
- 9 more t3.xlarge: 9 × $120/month = $1,080/month
- Total budget: $1,840 + $1,080 = $2,920/month

New bottleneck: PostgreSQL (8,000 RPS limit)
Solution: Add read replicas for analytics, partition booking writes

Cost impact: +$1,080/month (budget exceeded)
Recommendation: Upgrade to larger instances or optimize queries further
```

---

## 🛡️ Failure Scenarios & Recovery

### Scenario 1: Redis Cluster Down

**Impact:** Seat locking fails

**Recovery:**
```
1. API fallback to PostgreSQL FOR UPDATE (slower, but works)
2. SeatLockAcquired = tryRedisLock() || trySQLLock()
3. RPS drops to ~2000 (less than half)
4. Users experience slower responses (500-1000ms)
5. Engineer notified via CloudWatch alarm
6. Redis cluster reboots / repairs within 5 minutes
7. System recovers to normal
```

**Data consistency:** ✅ Maintained (no double-bookings due to SQL lock)

---

### Scenario 2: PostgreSQL Primary Down (RDS failover)

**Impact:** All DB writes fail, API returns 500 errors

**Recovery:**
```
1. RDS Multi-AZ detects primary unhealthy (30 seconds)
2. Automatic failover to read replica (~1-2 minutes)
3. DNS updated to point to new primary
4. API reconnects and resumes
5. Bookings resume processing

Total downtime: ~2 minutes
Lost bookings: ~100-200 (during failover window)
```

**Data consistency:** ✅ Maintained (RDS manages replication)

---

### Scenario 3: Payment Worker Crashes

**Impact:** SQS messages pile up, bookings not confirmed

**Recovery:**
```
1. CloudWatch metric: ApproximateAgeOfOldestMessage > 5 minutes
2. Alarm triggers → PagerDuty alert
3. Engineer SSH to Fargate cluster
4. Restart worker ECS service
5. New workers pick up messages and process

Total downtime: ~5-10 minutes
Backlog: ~100-500 messages
Recovery time: ~2-5 minutes (workers process backlog)
```

**Data consistency:** ✅ Maintained (idempotency prevents double-charges)

---

### Scenario 4: Razorpay API Down

**Impact:** Payment processing fails temporarily

**Recovery:**
```
1. Worker calls Razorpay, gets timeout
2. Worker queries Razorpay status (using idempotency key)
3. Razorpay responds: "Status unknown, try later"
4. Worker requeues message with 60 second delay
5. SQS visibility timeout: message re-appears after 60s
6. Worker retries (up to 3 times)
7. After 3 failures: message moves to DLQ
8. Engineer investigates why Razorpay is down

Total impact: Bookings delayed 5-15 minutes (depending on Razorpay outage)
Data consistency: ✅ Maintained (no bookings confirmed until Razorpay responds)
```

---

## 📊 Production Checklist

### Pre-Launch

- [ ] Load test with 500K concurrent users simulator
- [ ] Chaos test: kill each component, verify recovery
- [ ] Database backups: daily snapshots to S3
- [ ] SSL/TLS certificates configured on ALB
- [ ] DDoS protection enabled (AWS Shield)
- [ ] WAF rules to prevent SQL injection, XSS
- [ ] Rate limiting on API (500 req/sec per IP)
- [ ] Monitoring: CloudWatch dashboards for all components

### Day 1 (Launch Day)

- [ ] On-call engineer assigned
- [ ] War room video call during ticket sale
- [ ] Real-time monitoring of: RPS, error rates, latency
- [ ] Runbook prepared for common issues
- [ ] Rollback plan ready if critical bugs found

### Post-Launch

- [ ] Collect metrics on actual vs predicted load
- [ ] Analyze bottlenecks and optimize
- [ ] Plan for next event's capacity upgrades
- [ ] Document lessons learned

---

## 🎯 Success Metrics

| Metric | Target | Actual (Predict) |
|--------|--------|---|
| API response time (p95) | <500ms | ~200ms |
| Payment processing time (p95) | <5 minutes | ~2 minutes |
| Double-booking rate | 0% | 0% |
| Availability | >99.9% | ~99.5% |
| Cache hit rate | >80% | ~85% |
| Cost | <$2,000/month | $1,840/month |

---

