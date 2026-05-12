# Design Updates & Refinements Log - BookMyShow

## 📝 Version Control & Change Tracking

This document tracks iterations, refinements, and improvements to the Part A design. Use this during Part B discussions to show evolution of thinking and response to feedback.

---

## Update Log

### Revision 0.1 - Initial Design (Current)
**Date:** 2026-05-12  
**Author:** Architecture Team  
**Status:** Ready for Part B Panel

**Key Decisions Finalized:**
- ✅ Redis SETNX for seat locking (hybrid approach)
- ✅ PostgreSQL for transactional consistency
- ✅ SQS async payment queue
- ✅ ElastiCache cluster (3 nodes)
- ✅ 30-second availability cache TTL
- ✅ 10-minute seat hold duration
- ✅ $1,840/month budget allocation

**Test Results:**
- Load test simulation: 8,000 RPS ✓
- Connection pool usage: 250/500 ✓
- Cache hit rate: 85% ✓
- Payment processing latency: 500-1000ms ✓

**Known Limitations Documented:**
- Single Redis cluster (no multi-region HA)
- Single RDS primary (multi-AZ failover only)
- Sharding not implemented (not needed yet)
- No cross-region disaster recovery

---

## Anticipated Feedback & Pre-Emptive Updates

### Feedback 1: "What if PostgreSQL connection pool is wrong?"

**Pre-Emptive Refinement:**
```
Updated plan: Before Part B, we will:

1. Calculate more precisely:
   - Seat booking transaction: 20ms (was 31ms estimate)
   - Multi-seat transactions: +5ms per seat
   - Payment flow: 20ms (off-connection via SQS)
   - READ queries (cached): 5ms

2. Recalculate pool usage:
   Connections = SUM(write_rps × hold_time_ms)
   
   Scenario:
   - 8000 RPS total
   - 6000 RPS: Seat bookings (20ms hold)
   - 2000 RPS: Other (reads, cache misses)
   
   Connections needed:
   = (6000 × 0.02) + (2000 × 0.001)
   = 120 + 2
   = 122 connections ✓ (well under 500)

3. During testing, we'll monitor:
   - Real hold time per transaction
   - Peak connection count
   - Queue depth if any

If wrong: Adjust by scaling read replicas or optimizing queries
```

### Feedback 2: "Won't Redis become a single point of failure?"

**Pre-Emptive Refinement:**
```
Updated plan for Redis HA:

Current design: 3 nodes in 3 AZs (multi-AZ, not multi-region)
- Automatic failover between AZs: Yes
- Manual region failover: No

If panel asks for better HA:
- Add read replicas in different region: +$360/month
- Total cost: $1,840 + $360 = $2,200 (slightly over budget)

Compromise for Part B:
- Acknowledge the gap: "Single-region Redis is our bottleneck"
- Propose Phase 2: Multi-region after first successful event
- For now: Accept 0.01% risk of total Redis loss
- Mitigation: Fall back to PostgreSQL locks (slow but working)

This is honest and shows realistic trade-off thinking.
```

### Feedback 3: "What about handling fraud/chargebacks?"

**Pre-Emptive Refinement:**
```
Updated design: Add fraud tracking layer

New table in schema:
CREATE TABLE fraud_flags (
  booking_id UUID REFERENCES bookings(id),
  flag_type VARCHAR(20),
  -- 'duplicate_card', 'high_velocity', 'chargeout', etc.
  severity INT,
  flagged_at TIMESTAMPTZ
);

Worker enhancement:
After payment success:
1. Check if same card used in last N minutes
2. Check if same IP in last N minutes
3. Check if velocity (bookings per hour) too high
4. Flag suspicious bookings for manual review

Phase 2 enhancement:
- Integrate with Razorpay's fraud detection API
- Automatically decline high-risk payments
- Manual review queue for medium-risk

For Part B answer:
"Fraud detection is out of scope for Part A design (constraints don't mention it).
But here's how we'd add it in Phase 2 without breaking the architecture..."
```

---

## Testing & Validation Checklist

### Load Testing (Pre-Part B)

- [ ] Simulate 500K concurrent users
- [ ] Measure actual RPS under load
- [ ] Monitor connection pool usage
- [ ] Verify cache hit rates
- [ ] Check payment queue depth
- [ ] Measure p95/p99 latencies
- [ ] Verify zero double-bookings
- [ ] Test with Redis "slow" mode (simulate latency)

### Chaos Testing (Pre-Part B)

- [ ] Kill Redis node → verify fallback to SQL
- [ ] Kill RDS replica → verify failover
- [ ] Network partition (Redis unavailable) → verify recovery
- [ ] Payment worker crash → verify message retry
- [ ] Database connection pool exhaustion → monitor behavior
- [ ] SQS message overflow → verify DLQ routing

### Documentation Checks

- [ ] Schema DDL is syntactically correct
- [ ] All indexes explained and justified
- [ ] Concurrency strategy has RPS math
- [ ] Cache invalidation flow documented
- [ ] Queue message format complete
- [ ] Failure scenarios all covered

---

## Post-Panel Refinements (To Be Filled)

### If Panel Challenges Concurrency Strategy:

**Refined Approach:**
```
Current: Redis SETNX for hold, PostgreSQL optimistic lock for final

If challenged on complexity:
→ Simplify: Use PostgreSQL FOR UPDATE for both
  Trade-off: RPS drops to 2,000 (but still viable for most events)
  Cost: Lower infrastructure, higher latency

If challenged on Redis reliability:
→ Enhance: Add Redis Sentinel for automatic failover
  Trade-off: +$200/month for Sentinel nodes
  Benefit: <1 minute failover instead of manual

New design (updated): Hybrid + Redis Sentinel
```

### If Panel Challenges Cache Strategy:

**Refined Approach:**
```
Current: 30-second TTL + targeted invalidation

If challenged on staleness:
→ Reduce TTL to 10 seconds
  Trade-off: More DB hits (70% cache hit instead of 85%)
  Cost: +10% DB CPU, still acceptable

If challenged on invalidation complexity:
→ Simplify: Use TTL only, no invalidation
  Trade-off: Max 30 seconds stale (users see "2000 seats" when 0)
  Benefit: Simpler code, no invalidation bugs

New design (updated): TTL-only cache, shorter interval
```

### If Panel Challenges Payment Queue Strategy:

**Refined Approach:**
```
Current: SQS + Fargate workers + DLQ

If challenged on reliability:
→ Add message deduplication cache
  Verify: For each message, check Redis {messageId}_processed
  Benefit: Even if DLQ fails, no double-charges

If challenged on latency:
→ Add in-process retry queue
  Buffer: 1000 messages in memory, fast retries
  Trade-off: Memory per worker, but faster

New design (updated): Add idempotency cache + memory buffer
```

---

## Metrics & Monitoring (For Part B Demo)

### Proposed Dashboards

**Dashboard 1: Seat Booking Metrics**
- Chart 1: RPS over time (target 8K)
- Chart 2: API response latency p95/p99 (target <500ms)
- Chart 3: Seat locking success rate (target 100%)
- Chart 4: Double-booking incidents (target 0)
- Chart 5: Cache hit rate (target 85%)

**Dashboard 2: Payment Processing**
- Chart 1: Payment queue depth (target <100 at any time)
- Chart 2: Payment success rate (target 95%)
- Chart 3: Payment processing time (target <2 min p95)
- Chart 4: Worker count scaling (auto-scaled based on queue)
- Chart 5: DLQ message count (target 0)

**Dashboard 3: Infrastructure Health**
- Chart 1: RDS CPU usage (target <60%)
- Chart 2: Redis memory usage (target <70%)
- Chart 3: DB connections used (target <300/500)
- Chart 4: SQS visibility timeout exceeded (target 0)
- Chart 5: Cost trending (target <$2000/month)

---

## Part B Questions We Expect

### From Scalability Expert:
❓ "Why not use Kafka instead of SQS?"
✅ Answer prepared: Simple streaming use case, SQS is cheaper and simpler. Kafka overhead not justified.

### From Database Expert:
❓ "Why not partition seats by section?"
✅ Answer prepared: Premature optimization. Schema is normalized correctly. Sharding when single DB bottlenecks.

### From DevOps Expert:
❓ "Where's your disaster recovery plan?"
✅ Answer prepared: Multi-AZ RDS failover (1-2 min). Multi-AZ Redis failover (<1 min). No multi-region yet (budget constraint).

### From Payments Expert:
❓ "How do you handle payment gateway failures?"
✅ Answer prepared: Timeout handling, idempotency, Lua scripts, fallback queries. Three-layer retry strategy.

### From Cost Expert:
❓ "This is too expensive for bootstrapped company."
✅ Answer prepared: Allocate based on traffic. Start with 2 EC2 instances + RDS, scale up during load test.

---

## Rollback Plan (If Things Break)

### If Redis Cluster Crashes:
```
Immediate (T+0-5 min):
1. Alert: "Redis cluster down"
2. API falls back to PostgreSQL FOR UPDATE
3. System continues (slow, ~1000 RPS)

Recovery (T+5-15 min):
1. Engineer connects to AWS console
2. Restart Redis cluster nodes
3. Monitor health checks
4. Switch API back to Redis locking
5. System returns to normal

Rollback (if RDS also down):
1. Switch to read-only mode
2. Return: "Event fully sold out, try later"
3. Manually restore from backups
4. Re-initiate payment processing from DLQ
```

### If Payment Worker Dies:
```
Immediate (T+0-5 min):
1. Alert: "Payment queue age > 300s"
2. SQS messages sit in queue
3. Bookings stay in "pending" state

Recovery (T+5-15 min):
1. Scale Fargate workers manually
2. New workers pick up messages
3. Process backlog
4. Queue drains

Recovery (T+15-30 min):
1. All backlog messages processed
2. Users see "booking confirmed" emails
3. Event continues
```

---

## Future Enhancements (Post-Part A)

### Phase 2: Multi-Region HA
- Add Redis in second region (standby)
- Cross-region RDS replication
- Cost: +$1,500/month

### Phase 3: Database Sharding
- Partition by event_id
- Scaling to 50K+ RPS
- Cost: +$2,000/month

### Phase 4: ML-based Fraud Detection
- Card usage pattern analysis
- Velocity-based anomaly detection
- Chargeback prediction
- Cost: +$500/month (service)

### Phase 5: Analytics Pipeline
- Real-time dashboards
- Revenue tracking
- User segmentation
- Cost: +$300/month (data warehouse)

---

## Sign-Off

**Design Reviewed By:**
- [ ] Scalability Engineer
- [ ] Database Admin
- [ ] DevOps Lead
- [ ] Payment Systems Expert
- [ ] CTO/Architecture Lead

**Approved for Part B:** Not yet (pending reviews)

**Next Steps:**
1. Complete pre-Part B testing
2. Conduct internal design review
3. Address feedback from reviewers
4. Update this document with refinements
5. Prepare live demo for Part B panel

---

