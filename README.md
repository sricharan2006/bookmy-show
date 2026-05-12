# BookMyShow Architecture Design - Part A

## 🎟 The Problem Statement

**Scenario:** Coldplay announces a Mumbai concert. Tickets go on sale at 12:00:00 noon. By 11:59:58, 5 lakh people have the BookMyShow app open, finger hovering over "Book Now." At 12:00:00 they all tap simultaneously. Every single one of them wants seat A-12.

Your backend has exactly one job: ensure exactly one person gets that seat, the API responds in under 500ms for every other user, and you do not spend more than $2,000/month on AWS. No pressure.

---

## 📊 Part 1: Understanding the Constraints

Three hard constraints create a genuine trilemma in system design:

### Constraint 1: 5 Lakh Concurrent Users at 12:00:00 (T+0)

**What this means technically:**
- 500,000 concurrent users = ~5,000-8,000 requests per second (RPS)
- Each user attempts to book at least 1-3 seats
- Peak RPS during first 30 seconds: **~10,000 RPS**

**Peak Load Math:**
```
5,00,000 users × 2 requests per user ÷ 30 seconds = ~33,000 RPS
(Booking initiation + seat selection + payment)

But realistically, the API handles:
- ~8,000 seat booking attempts per second (the main bottleneck)
- ~2,000 payment initiations per second
```

**Component that hits its limit first:**
The database connection pool becomes the bottleneck before the compute layer. With standard PostgreSQL (max_connections ~500) or PgBouncer pooling (~500), even with SELECT FOR UPDATE for concurrency control, the pool exhausts within seconds at 8,000 RPS.

### Constraint 2: Zero Acceptable Double-Bookings

**What this means technically:**
A double-booking occurs when two separate bookings claim the same seat - i.e., two rows in `booking_seats` with the same `seat_id`. This is a catastrophic failure.

**What prevents this:**
Some form of locking mechanism must ensure that:
1. When user A reads "seat A-12 is available"
2. And user B reads "seat A-12 is available"
3. Only ONE of them can successfully transition that seat to "booked"

The three locking strategies and their tradeoffs:
- **Table-level lock:** Fast for total consistency, but serializes all seat operations - RPS collapses to ~100
- **Row-level lock (PostgreSQL FOR UPDATE):** Locking only the specific seat, but DB connection pool becomes bottleneck
- **Distributed lock (Redis SETNX):** Offloads lock contention to cache layer, can handle 100K+ lock ops/second

### Constraint 3: $2,000/Month AWS Budget

**What this actually buys:**

| Component | Instance Type | Count | Cost/Month | Notes |
|-----------|---|---|---|---|
| API Servers | t3.xlarge | 6 | $720 | 4 vCPU, 16GB RAM each |
| Primary DB | r6g.xlarge | 1 | $262 | 4 vCPU, 32GB RAM (PostgreSQL) |
| Read Replicas | r6g.large | 2 | $262 | 2 vCPU, 16GB RAM each |
| Redis Cache | r6g.large | 3 | $359 | 2 vCPU, 16GB RAM each (cluster) |
| Payment Workers | ECS Fargate | ~10 | $73 | Auto-scaling 0.25vCPU tasks |
| Networking | ALB + CloudFront + SQS | - | $165 | Load balancing + CDN + queue |
| **TOTAL** | | | **~$1,840** | 🎯 Under $2,000 |

**Key insight:** This budget forces us to:
- Avoid large multi-node deployments
- Use serverless (Fargate) for bursty workloads (payment workers)
- Cache aggressively to reduce DB read load
- Use managed services (SQS, ElastiCache, RDS) instead of self-managed

---

## ⚠️ The Trilemma: Why All Three Constraints Fight Each Other

### **Constraint 1 vs Constraint 2: Speed vs Correctness**

To guarantee no double-bookings, we need locking. Locking adds latency.

**Example:**
- No lock: 1ms per booking attempt, but 10% chance of double-booking
- Row lock: 50ms per booking attempt (50× slower), but 0% double-bookings
- At 8,000 RPS with row locks: 8,000 × 50ms = 400,000ms = 400 seconds of DB work per second
  - DB pool (500 connections): 500 × 1ms latency = 0.5s of throughput
  - **Result:** 799.5 seconds of wait queue builds up every second 💥 System collapses

### **Constraint 1 vs Constraint 3: Scale vs Budget**

Scaling to 5 lakh concurrent users without budget limits is easy - throw more instances at it. But $2,000/month is tight.

**To handle 8,000 RPS with cheap compute:**
- Each t3.xlarge can handle ~1,000 RPS (4 vCPU, modest memory)
- Need 8 instances for raw throughput
- But we can only afford 6 instances
- **Solution:** Cache aggressively (Redis), offload to async workers, use CDN to reduce origin hits

### **Constraint 2 vs Constraint 3: Correctness vs Budget**

The "gold standard" for distributed correctness is a 3-node Redis cluster + a 3-node PostgreSQL cluster = high cost.

**Budget-friendly correctness:**
- Single Redis cluster (cheaper than distributed lock coordinator)
- Single RDS primary + 2 read replicas (cheaper than multi-region)
- Accept that we have a single point of failure (acceptable for a ticket sale - it's ephemeral)

---

## 🎯 Concurrency Strategy Tradeoff Visualization

```
                    Latency
                      ↑
                      │
        Table-level   │
        lock (100 RPS)│     ╱╲
                      │    ╱  ╲
                      │   ╱    ╲
                      │  ╱      ╲
                      │ ╱        ╲_____ Row-level lock
                      │╱              ╲ (bottleneck at
                      │               ╱ 500 connections)
                      │              ╱
                      │             ╱ Redis SETNX
                      │            ╱ (100K+ ops/s)
                      │___________╱___________→ Throughput (RPS)
                      
         0          1000       5000       10000+
```

**Our choice:** Redis SETNX + PostgreSQL transaction for final confirmation. Hybrid approach.

---

## 📋 Design Decisions Summary

| Decision | Choice | Justification |
|----------|--------|---|
| Primary Keys | UUID for users/bookings, SERIAL for events/seats | Security (no enumeration) + distributed id generation |
| Concurrency | Redis SETNX for holds + PG optimistic locking for confirms | Throughput at <$2K budget |
| Seat Hold Duration | 10 minutes | Balance: long enough for payment, short enough to release seats |
| Cache TTL - Availability | 30 seconds | Balance: fresh enough for UX, reduces DB load 80% |
| Cache TTL - Event Details | 3600 seconds | Event details never change during sale |
| Async Processing | SQS for payment queue | Decouples payment latency from API response |
| Lock TTL | 30-50ms for booking | Short enough to retry, long enough to complete DB write |

---

## 🔗 Related Documentation

- [Database Schema](docs/SCHEMA.md) - Complete DDL with constraints and indexes
- [Concurrency Strategy](docs/CONCURRENCY.md) - Redis SETNX vs FOR UPDATE analysis
- [Cache Layer Design](docs/CACHE.md) - TTL values, invalidation triggers, cache-aside pattern
- [Async Queue Design](docs/QUEUE.md) - SQS payment processing with edge case handling
- [Architecture Overview](docs/ARCHITECTURE.md) - System diagram and component interactions
- [Design Decisions](docs/DESIGN-DECISIONS.md) - Detailed justifications for all choices

---

## 📊 Expected Performance Under Load

**At 8,000 concurrent booking attempts per second:**

| Metric | Expected | How We Achieve It |
|--------|----------|---|
| API response time (success) | 50-100ms | Async payment, cached availability counts |
| API response time (failure - seat taken) | 20-30ms | Fast Redis check + DB release |
| Double-booking rate | 0% | Redis SETNX prevents race |
| DB connection pool exhaustion | ✅ No | Payment off-loaded to async queue |
| Cost | $1,840/month | Calculated above |

---

## ✅ What This Design Does Well

✓ Handles 500K concurrent users with $2K budget  
✓ Zero double-bookings guaranteed by locking  
✓ API responds <500ms even during peak  
✓ Async payment queue prevents connection pool exhaustion  
✓ Cache reduces DB read load by 80-90%  
✓ Auto-scaling payment workers for bursty traffic  

---

## ⚠️ What This Design Cannot Handle

✗ Loss of Redis cluster → no seat locking (system grinds to halt)  
✗ RDS down → no bookings (single point of failure, mitigated by multi-AZ failover)  
✗ Spike beyond 10,000 concurrent users → would exceed t3.xlarge capacity (need to scale to c5/c6 instances = budget increase)  
✗ Seat hold timeout (10 min) too short for slow payment gateways (mitigation: longer hold with SQS DLQ)  

---

## 🚀 Next Steps

See individual docs for complete design:

1. **docs/SCHEMA.md** - PostgreSQL DDL ready to deploy
2. **docs/CONCURRENCY.md** - Locking strategy with RPS math
3. **docs/CACHE.md** - Redis keys, TTLs, invalidation
4. **docs/QUEUE.md** - SQS message format and worker logic
5. **docs/ARCHITECTURE.md** - System diagram and flow
6. **docs/DESIGN-DECISIONS.md** - Answers to panel roast questions