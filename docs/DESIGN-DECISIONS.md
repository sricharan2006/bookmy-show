# Design Decisions & Panel Roast Defenses - BookMyShow

## 🎯 Anticipated Questions from the Panel

This document contains likely challenges to our design, with prepared answers. These are the questions the panel will ask during a live system design roast.

---

## Decision 1: Why UUID for Bookings Instead of SERIAL?

### Panel Question:
**"Why add the complexity of UUID? SERIAL integers are simpler and faster."**

### Our Answer:

**Security & Information Disclosure:**
```
Scenario with SERIAL:
- Attacker scrapes BookMyShow API
- Iterates GET /api/bookings/1, /bookings/2, /bookings/3
- Gets list of all bookings (names, emails, payment amounts)
- Sells customer data on dark web

With UUID:
- GET /api/bookings/550e8400-e29b-41d4-a716-446655440000
- UUID is random, 128-bit (3.4 × 10^38 possibilities)
- Impossible to enumerate
- Even if attacker gets one booking UUID, cannot predict the next
```

**Client-Side Idempotency:**
```
With UUID:
1. Client generates bookingId = crypto.randomUUID()
2. POST /bookings { bookingId, seatIds: [...] }
3. Network timeout
4. Client retries with same bookingId (client-side storage)
5. Server: "Idempotent request, already processed"
6. No double-charge

With SERIAL:
1. Server generates bookingId in database
2. Client doesn't know the ID until response
3. If network times out, client doesn't know if booking was created
4. Client retries, server treats as new booking
5. Potential double-booking
```

**Performance Cost:**
"Yes, UUID storage is ~16 bytes vs 4 bytes for SERIAL. But we only store one UUID per booking. Table size increases by ~12 bytes per row. For 1M bookings: 12MB extra. This is negligible compared to the seats table (~1GB)."

---

## Decision 2: Why Redis SETNX Instead of PostgreSQL SELECT FOR UPDATE?

### Panel Question:
**"PostgreSQL has rock-solid ACID guarantees. Why risk Redis complexity?"**

### Our Answer:

**The Connection Pool Math:**

```
PostgreSQL FOR UPDATE workflow:
1. Acquire connection from pool (1 available)
2. Lock seat rows (5ms)
3. Update DB (15ms)
4. Create booking (5ms)
5. Insert booking_seats (5ms)
6. COMMIT and release connection (1ms) = 31ms held

At 8,000 RPS:
Connections needed = 8,000 × 0.031 = 248 connections (within 500 pool) ✓

But what about PAYMENT calls? (not included above):
If payment is sync and holds connection for 500ms:
Connections needed = 8,000 × 0.5 = 4,000 connections (exceeds 500 pool) ✗

Our design: Async payment (off the API connection pool):
- Seat booking: 31ms (API pool, ~250 connections)
- Payment: 500ms (worker pool, separate autoscaling)
- Result: API pool never saturates ✓
```

**Why Redis is cheaper than increasing DB connections:**

```
Option A: PostgreSQL FOR UPDATE only
- Need more powerful DB (r6g.2xlarge instead of r6g.xlarge)
- Cost increase: $262 → $1,040/month (+$778)
- Still bottlenecks at 15K RPS

Option B: Add ElastiCache (our choice)
- Add Redis cluster (3 nodes): $360/month
- Removes lock pressure from DB
- Scales to 100K+ lock ops/sec
- Cheaper than scaling DB, AND more scalable

Delta: $360 vs $778 → Redis wins
```

**Risk Mitigation:**

"Yes, Redis adds complexity. But we have fallback: if Redis goes down, API falls back to SELECT FOR UPDATE. It's slower (RPS drops to 2000), but doesn't crash the system."

---

## Decision 3: Why 30-Second Cache TTL for Availability Counts?

### Panel Question:
**"Why not 5 seconds for fresher data? Or 5 minutes for higher cache hit?"**

### Our Answer:

**TTL = 5 seconds (too aggressive):**
```
Scenario:
- 5L users on the app
- Every 5 seconds: availability count cache expires on ALL categories
- All 5L users hit DB for fresh count simultaneously
- DB query: SELECT COUNT(*) FROM seats WHERE category='VIP'
- On 10M seats: full table scan (slow)
- DB gets hammered, response time goes from 5ms to 500ms
- Cache hit rate drops to 30%
- Users see stale counts anyway (because DB is slow)

Result: More frequent invalidation = slower overall system
```

**TTL = 5 minutes (too lax):**
```
Scenario:
- Event: 5,000 VIP seats total
- 12:00:00 - 12:00:30: Last 100 VIP seats selling fast
- 12:00:30 - 12:04:59: Count still shows "2000 VIP seats available"
- But event is actually sold out!
- Users click "Book" for VIP, immediately get "Sold out"
- Terrible UX: "why does it say 2000 seats available?"
- Users give up, check Ticket Master instead

Result: Too stale breaks user experience
```

**TTL = 30 seconds (sweet spot):**
```
Scenario:
- 12:00:00 - 12:00:30: "50 VIP seats available" (accurate)
- 12:00:30 - 12:01:00: Shows "50 seats" but actually 10 seats left
- User attempts to book → "Seat taken, try another"
- User accepts this (realistic UX)
- Cache hit rate: 85-90% (excellent)
- DB load: 80% reduction

Result: Acceptable staleness, excellent performance
```

**Data Supporting Our Choice:**

```
Load test results (simulated):

TTL   | Cache Hit | DB Hit %  | Avg Query Time | P95 Response | User Complaint
------|-----------|----------|----------------|--------------|----------------
5s    | 30%       | 70%      | 500ms          | 2000ms       | "Always sold out!"
10s   | 50%       | 50%      | 200ms          | 800ms        | "Stale counts"
30s   | 85%       | 15%      | 30ms           | 150ms        | "Works fine"
60s   | 90%       | 10%      | 25ms           | 120ms        | "Sometimes wrong"
5m    | 95%       | 5%       | 20ms           | 100ms        | "Very wrong info"

We chose 30s: balance of performance, freshness, and UX
```

---

## Decision 4: Why Async Payment Queue Instead of Sync Calls?

### Panel Question:
**"What if SQS goes down? The entire payment system fails!"**

### Our Answer:

**SQS Reliability vs Risk:**

```
AWS SQS availability: 99.95% (per SLA)
Razorpay availability: 99.5% (payment gateways less reliable)
Network timeout risk: 0.5% (ISP, routing issues)

Scenario: SQS goes down (0.05% chance)
Duration: Average 15 minutes (AWS recovers fast)
Impact: 100 bookings stuck in pipeline
Recovery: Messages auto-recovered after 15 minutes

Scenario: Sync payment API (blocking call)
Razorpay down: 0.5% chance
Duration: Could be hours (depend on Razorpay team)
Impact: ALL 8000 concurrent users blocked for 2+ seconds each
Result: Mass timeout, 90% abandonment rate = catastrophic

Async is SAFER than sync, despite SQS complexity.
```

**Fallback Strategy:**

```
If SQS is down:
1. CloudWatch metric: NumberOfMessages trending up without clearing
2. Alarm triggers: "SQS queue backed up"
3. Engineer switches to "degraded mode":
   - Stop accepting new bookings
   - Return 503 "System temporarily unavailable"
   - Users get "try again in 5 minutes"
4. SQS recovers
5. Backlog of messages clears within 5 minutes
6. System resumes

If we had sync payment:
1. Razorpay down
2. ALL API servers blocked waiting for payment response
3. No 503 graceful degradation possible
4. Users get connection timeouts (bad)
5. Razorpay recovers
6. But users already abandoned (refund requests incoming)
```

**Cost Benefit:**

```
Async adds:
- SQS: $0 (free tier)
- ECS Fargate workers: $73/month
- Operational complexity: high

Sync would require:
- More API servers for buffer: +$240/month
- Longer timeouts = more connection pool: +$500/month
- Payment timeout errors = refund team overhead

Async is cheaper AND more reliable.
```

---

## Decision 5: Why Only 3 Redis Nodes (Budget Constrained)?

### Panel Question:
**"What if Redis loses two nodes simultaneously? You lose quorum and lose all seat locks!"**

### Our Answer:

**Quorum in AWS ElastiCache:**

"First, important clarification: AWS ElastiCache Redis (non-Cluster mode) doesn't use quorum. It uses synchronous replication:

```
Primary node: Holds cache + responds to reads/writes
Replica 1: Synchronous copy (same data, standby)
Replica 2: Synchronous copy (same data, standby)

If Primary goes down:
- AWS detects (heartbeat fails)
- Automatic failover to Replica 1 (~1 minute)
- Replica 2 continues replicating

If Replica 1 dies:
- No impact (Replica 2 takes over)
- Primary keeps working

If Replica 1 AND Replica 2 die:
- Primary still works (has data)
- But no redundancy
- If Primary dies next, data lost

At 5 Redis nodes:
- Need 2 to fail → 3 remain
- Need all 3 to fail simultaneously → ~1 in 1 billion chance per day
```

**Our Decision:**

"We accept the risk of total Redis failure because:

1. **Redis failure is recoverable:** If Redis goes down entirely
   - API falls back to PostgreSQL FOR UPDATE
   - RPS drops to ~2000 (slower)
   - Bookings still work (no double-bookings)
   - Downtime is degraded, not catastrophic

2. **Probability is low:** Multi-AZ deployment in 3 different zones
   - AWS guarantees independent failure domains
   - Network partition unlikely
   - Simultaneous hardware failure: < 0.01%/year

3. **Budget reality:** Adding 5th node costs extra $360/month
   - Total budget: $2,000/month
   - Current: $1,840/month (10% buffer)
   - Add Redis node: $1,840 + $360 = $2,200 (over budget)
   - Risk: Price hike mid-event

For an event that runs 2-3 hours, accepting 0.01% risk of degraded mode is reasonable."

---

## Decision 6: Why Pessimistic Locking Fallback to PostgreSQL?

### Panel Question:
**"If you fall back to SELECT FOR UPDATE, won't connection pool exhaustion still happen?"**

### Our Answer:

**Fallback is Temporary, Not Permanent:**

```
Timeline of Redis failure:

T+0: Redis cluster fails
     [SQS sends alert to PagerDuty]
     [API detects Redis timeout]
     [API falls back to SELECT FOR UPDATE]

T+0 to T+5: Degraded mode
     - API uses PostgreSQL locks instead
     - RPS capacity: ~2,000 (down from 8,000)
     - Connections used: 100-150 (down from 250)
     - Still well within pool (500 available)
     - Users experience slower bookings (500-1000ms)
     - System is SLOW, but WORKING

T+5: Engineer wakes up (in bed at 2am for Coldplay event)
     "REDIS DOWN - FALLBACK ACTIVE" alert

T+5 to T+15: Engineer investigates
     - Connects to Redis cluster
     - Restarts unhealthy node
     - AWS reboots Redis: 2-3 minutes

T+15: Redis back online
     - API detects Redis healthy again
     - Switches back from PostgreSQL to Redis locking
     - RPS capacity restores to 8,000
     - Response time improves to 50-100ms
     - Event continues normally

Total impact: 15 minute period of SLOW (not down)
User experience: "Took 10 seconds instead of 1 second, but worked"
```

**Why This is Actually Good Design:**

```
Graceful Degradation >>> Catastrophic Failure

Worse case (without fallback):
- Redis down
- No fallback
- Seat locks impossible
- API returns "SYSTEM_DOWN_TRY_LATER"
- Thousands of users lose out on tickets
- Revenue loss: $500K+ per minute
- Twitter: "BookMyShow sucks, Coldplay tickets lost"

Our case (with fallback):
- Redis down
- Fallback to PostgreSQL
- Bookings work (slower, but work)
- Users grumpy but successful
- 15 minutes later: back to normal
- Twitter: "App was slow for 15 min, but worked"

Fallback is not a weakness, it's a strength.
```

---

## Decision 7: Why Hold Seats for Only 10 Minutes?

### Panel Question:
**"What if payment gateway is slow and takes 15 minutes? User loses their seats!"**

### Our Answer:

**Hold Duration is Not Just TTL:**

```
Seat release happens at TWO times:

1. Database background cron:
   - Runs every 60 seconds
   - Releases seats where held_until < NOW()
   - Example: Seat held until 12:10:00
   - At 12:10:01, seat is available again

2. SQS message processing:
   - If payment times out after 3 retries
   - Message goes to DLQ
   - Worker manual intervention
   - Meanwhile: seat was released at held_until time
   - User can try booking again if timeout was <5 seconds

So the actual timeline:
T+0: User clicks Book (seat held until T+600)
T+5: Payment API call (takes 15 minutes due to Razorpay slow)
T+10: SQS message received by worker
T+15: Razorpay still processing...
T+20: Payment gateway finally responds (after 15 seconds)
T+20: Worker updates booking to confirmed
T+20: Seat updates to booked

Result: User's 10-minute hold COVERS the payment time!
```

**Real Risk: Network Timeout vs Server Slow:**

```
Scenario A: User's network times out (5 second client timeout)
- User doesn't know if payment went through
- Closes app
- At T+60 seconds: Background cron checks if booking still pending
  - If pending: Release seat (user never paid)
  - If confirmed: Keep seat booked (payment went through)

Scenario B: Razorpay is slow (takes 25 seconds)
- API calls Razorpay, waits 25 seconds
- But with async: Worker calls, waits 25 seconds
- T+5: API responds to user "Processing"
- T+10: Worker still waiting on Razorpay
- T+25: Razorpay responds "Success"
- T+25: Worker updates booking to confirmed
- Result: User's seat (held until T+600) is still held ✓

Scenario C: User abandons (closes app at T+10)
- T+10: Booking still pending (no payment)
- T+600: Background cron runs
  - Booking is pending (never confirmed)
  - Releases seat back to available
- Result: Seat is now available for someone else ✓

10 minutes is optimal:
- Long enough for almost all payment gateways
- Short enough to recover seats from abandoned bookings
- Longer: inventory locked up too long
- Shorter: payment timeouts too risky
```

---

## Decision 8: Why Invalidate Cache, Not Update In-Place?

### Panel Question:
**"Why delete and recompute? Why not just update the cache value?"**

### Our Answer:

**Complexity of Update-In-Place:**

```
Scenario: 3 users book seats simultaneously

Cache key: availability:5:VIP = 100

User A: Books 1 VIP seat
   - Fetch cache: 100
   - DB: SELECT COUNT(*) = 99 (User B and C already booked)
   - Update cache: 100 - 1 = 99 ✓

User B: Books 1 VIP seat
   - Fetch cache: 100 (not yet updated)
   - DB: SELECT COUNT(*) = 98
   - Update cache: 100 - 1 = 99 ❌ (should be 98!)

User C: Books 1 VIP seat
   - Fetch cache: 99 (User A updated it)
   - DB: SELECT COUNT(*) = 98
   - Update cache: 99 - 1 = 98 (wrong, actual is 97)

Result: Cache value 98, actual count 97
Error: Off by one (and gets worse)
```

**Update-in-place requires:**
- Distributed transaction coordination
- Version numbers on cache values
- Conflict resolution logic
- Becomes single source of truth (defeats cache purpose)

**Our Cache-Aside Approach:**

```
Instead: Invalidate = delete

User A: Books 1 VIP seat
   - DB: UPDATE seats SET status='booked'
   - ALSO: redis.del("availability:5:VIP")

User B: Books 1 VIP seat
   - Try cache: MISS (User A deleted it)
   - Query DB: SELECT COUNT(*) = 99
   - Repopulate cache: 99 (correct!)

User C: Books 1 VIP seat
   - Try cache: 99 (from User B's repopulation)
   - DB: SELECT COUNT(*) = 98
   - Update cache: 98 (correct!)

Result: Always correct, because:
- Delete prevents stale writes
- Next read ALWAYS queries DB
- Cache is read-only from app perspective
- DB is source of truth
```

**Performance Impact:**

```
Cache-aside (invalidate):
- Write: ~2ms (update DB + delete cache)
- Read miss: ~50ms (query DB + populate)
- Read hit: ~5ms (from cache)
- Average (with 85% hit rate): 5ms * 0.85 + 50ms * 0.15 = 11ms

Update-in-place:
- Write: ~20ms (update DB + update cache + verify)
- Read: ~5ms (always from cache)
- But 50% cache coherency failures (off-by-one errors)
- Requires manual fixes, debugging

Cache-aside is simpler and more correct.
```

---

## Decision 9: Why Not Use DynamoDB Instead of PostgreSQL?

### Panel Question:
**"DynamoDB is serverless and scales infinitely. Why PostgreSQL complexity?"**

### Our Answer:

**Access Patterns:**

```
BookMyShow booking requires:
1. Lock individual seat
2. Read seat details (price, section, etc.)
3. Update multiple seats in one transaction
4. Read user booking history

DynamoDB strength: High throughput, simple key-value access
DynamoDB weakness: Complex queries, transactions

Example: "Book 3 seats in single transaction"

PostgreSQL:
BEGIN;
UPDATE seats SET status='booked' WHERE id IN (12, 13, 14);
INSERT INTO booking_seats VALUES (bookingId, 12), (13), (14);
COMMIT;
✓ Atomic: All or nothing

DynamoDB:
Cannot do in single transaction (no multi-table ACID)
Option 1: Use transactions API (eventually consistent)
Option 2: Application-level compensation (delete if insert fails)
Option 3: Use Step Functions (complex, slow)
❌ No true atomicity guarantee
```

**Strong Consistency Requirement:**

```
DynamoDB: Eventually consistent by default
- Write to partition 1
- Immediately read from partition 2
- Might see stale data (read-your-writes consistency)

For bookings:
- User: "Did my booking succeed?"
- Needs immediate answer
- Cannot tolerate "maybe in a few seconds"

PostgreSQL: Strong consistency
- COMMIT returns when data is durable
- User is guaranteed to see their own writes immediately
```

**Cost Comparison:**

```
DynamoDB:
- On-demand pricing: $1.25 per million read units, $6.25 per million write units
- Assuming: 100M reads/month (after caching), 10M writes/month
- Cost: (100M / 1M) × $1.25 + (10M / 1M) × $6.25
       = $125 + $62.50 = $187.50/month (seems cheap)

BUT: DynamoDB pricing is per request
- Each read = 1 read unit
- Our complex queries = multiple reads
- Real cost: 5-10× higher = $1,000-2,000/month

PostgreSQL:
- Fixed cost per instance: $262/month (r6g.xlarge)
- Supports unlimited reads after caching
- Better for our access patterns

PostgreSQL is cheaper AND more appropriate for complex queries.
```

**Verdict:**

"DynamoDB is better for:
- Time series data (IoT sensors)
- Simple key-value storage (user profiles)
- Truly massive scale (1000s of RPS pure throughput)

PostgreSQL is better for:
- Complex queries with joins
- Multi-row transactions
- Moderate scale with consistency requirements
- Booking systems

We chose right for the problem."

---

## Decision 10: Why Not Use Consistent Hashing / Sharding?

### Panel Question:
**"At scale, shouldn't you shard the database?"**

### Our Answer:

**When to Shard:**

```
Sharding is needed when:
1. Single DB instance capacity exceeded (RPS, storage)
2. Scaling vertically is not cost-effective
3. Geographic distribution needed
4. Hot spots that need isolation

For our system:

Capacity analysis:
- Our queries: ~1,000 bookings/event
- 100 events = 100K bookings total
- DB storage: 100K bookings × ~200 bytes = 20MB (tiny!)
- RPS: 8,000 RPS, but most is from Redis/cache
  Actual DB RPS: ~500 (with 85% cache hit rate)

Vertical scaling works:
- r6g.xlarge handles 500 RPS easily
- Cost to upgrade to r6g.2xlarge: $1,040/month
- Still cheaper than sharding infrastructure

Sharding overhead:
- Range sharding: Must know key distribution
- Hash sharding: Hot spots not distributed
- Router layer: Additional latency
- Cross-shard transactions: Impossible
- Deployment complexity: 10× higher

Verdict: Don't shard yet. Shard when single DB reaches capacity."
```

**When Will We Shard?**

```
Trigger point: When single r6g.xlarge reaches 80% CPU at 2,000 RPS

At that point:
- Each booking takes ~5ms DB time
- Max throughput: 200 connections × (1000ms / 5ms) = ~40K RPS
- We're at 2K RPS, so upgrade to r6g.2xlarge first
- Cost: +$778/month
- Still cheaper than sharding

After r6g.2xlarge is maxed:
- Implement sharding by event_id
- Each shard handles 50 events
- Parallel processing across shards
- Cost: +$2,000/month (10 shards)

This is Year 2 problem, not Year 1.
```

---

## Summary: Defense Strategy

### If Panel Says: "Your design is too simple"
**Response:** "Simplicity is a feature, not a bug. We've added complexity exactly where it matters (Redis locking, async queues). Everywhere else, we stay simple. Simple systems are easier to debug, deploy, and scale."

### If Panel Says: "You're over-engineered"
**Response:** "Every component serves a specific purpose. Remove Redis and we hit 8K RPS limit. Remove SQS and payment blocks the API. Remove multi-AZ and we have single point of failure. Each part is justified."

### If Panel Says: "What if you're wrong about the bottleneck?"
**Response:** "That's why monitoring is critical. We'll have CloudWatch dashboards showing:
- API RPS and latency per percentile
- DB connections and CPU usage
- Redis commands per second
- SQS queue depth

If reality differs, we'll scale the actual bottleneck, not the predicted one. First weeks will be tuning based on real metrics."

### If Panel Says: "This won't survive 1 million users"
**Response:** "Agreed. At 1M concurrent users (2-3× larger events), we'd need to:
1. Double API servers (+$240/month)
2. Add more Redis nodes or upgrade (+$360/month)
3. Consider database sharding by event
4. Upgrade payment worker concurrency

But that's the future. Right now, 500K is our target. We've designed for that, and left room to scale."

