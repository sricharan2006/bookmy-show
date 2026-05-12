# Cache Layer Design - BookMyShow

## ⚡ The Caching Philosophy

Caching is not "store stuff in Redis and it gets faster."

Caching is a **contract with the user** about how stale data can be. Caching is a **decision** about which queries hit the DB and which don't. Caching is a **precise plan** for when to delete old data (invalidation).

Bad caching creates subtle bugs (double-bookings, oversold inventory, race conditions). Good caching reduces DB load by 80-90% without sacrificing correctness.

---

## 🎯 What to Cache vs What Never to Cache

### ✅ Cache This: Event & Venue Details

**Why:** Event name, date, artist, venue, description - change at most once per event lifecycle.

**Cache Key:** `event:{eventId}` 
**Content:** 
```json
{
  "id": 5,
  "name": "Coldplay - Mumbai Concert",
  "artist": "Coldplay",
  "venue": { "id": 1, "name": "NSCI", "city": "Mumbai" },
  "startsAt": "2026-05-25T19:00:00Z",
  "status": "on_sale",
  "totalSeats": 5000
}
```

**TTL:** 3600 seconds (1 hour)

**Why 1 hour?**
- Event details rarely change during a sale
- If sold out during sale, we invalidate immediately (don't wait for TTL)
- If status changes (unlikely but possible), user sees old status max 1 hour
- Acceptable staleness trade-off for 80% reduction in "get event" queries

**Invalidation Trigger:**
```
ON UPDATE events:
  → redis.del('event:' + eventId)
  
On status change (upcoming → on_sale):
  → redis.del('event:' + eventId)
  → Entire event key refreshes on next read
```

---

### ✅ Cache This: Seat Availability Count Per Category

**Why:** The most frequently read item during a ticket sale. "How many VIP seats left?" query runs millions of times.

**Cache Key:** `availability:{eventId}:{category}`
**Content:** 
```
42  (simple integer, number of available seats)
```

**TTL:** 30 seconds

**Why 30 seconds?**

```
Trade-off: Staleness vs Reduction in DB Load

TTL = 5 seconds:
  - Fresh data (good UX: "38 seats" not "50 seats")
  - High cache churn, frequent DB hits
  - DB load reduction: ~60%
  
TTL = 30 seconds:
  - Accept that count shows "42 seats" when actually "38 seats"
  - If user sees "42" and tries to buy, they fail with "seat taken"
  - Most acceptable staleness during high load
  - DB load reduction: ~90%
  - User still completes booking (just different seat)
  
TTL = 5 minutes:
  - Unacceptable! Users see "20 seats left" when sold out
  - Terrible UX, fake hope, churn
  - Don't do this
  
OUR CHOICE: 30 seconds
```

**Invalidation Strategy:** **Targeted deletion on every seat status change**

```sql
-- When seat status changes (hold, book, release):
BEGIN;

-- 1. Update DB (source of truth)
UPDATE seats SET status = 'booked', version = version + 1
WHERE id = ? AND version = ? AND status = 'held';

-- 2. Invalidate ONLY affected cache keys
DELETE redis key: 'availability:{eventId}:{category}'
-- Do NOT flush all cache, just this one key

COMMIT;
```

**Next read pattern (cache-aside):**
```javascript
const getAvailabilityCount = async (eventId, category) => {
  const cacheKey = `availability:${eventId}:${category}`
  
  // 1. Try cache
  const cached = await redis.get(cacheKey)
  if (cached !== null) {
    return parseInt(cached)
  }
  
  // 2. Cache miss - query DB
  const result = await db.query(
    'SELECT COUNT(*) FROM seats WHERE event_id=? AND category=? AND status=?',
    [eventId, category, 'available']
  )
  const count = result.rows[0].count
  
  // 3. Repopulate cache with TTL
  await redis.setex(cacheKey, 30, count.toString())
  return count
}
```

---

### ✅ Cache This: Static Seat Map Layout

**Why:** The seat map (which sections exist, which rows, how many seats per row, prices) **never changes** for an event.

**Cache Key:** `seatmap:{eventId}`
**Content:**
```json
{
  "sections": [
    {
      "name": "A",
      "rows": [
        {
          "label": "A",
          "seats": [
            {"number": 1, "price": 500, "category": "General"},
            {"number": 2, "price": 500, "category": "General"},
            ...
          ]
        },
        ...
      ]
    },
    ...
  ]
}
```

**TTL:** 86400 seconds (24 hours, effectively forever for an event)

**Why so long?**
- Seat layout is immutable after event creation
- Never needs invalidation during the event
- Can cache for the entire event duration
- Reduces DB queries to near-zero for "get seat map" requests

**Invalidation Trigger:**
```
ON event CANCELLATION only:
  → redis.del('seatmap:' + eventId)
  
Normal case: Event completes → background cleanup removes expired keys
```

---

### 🚨 Never Cache This: Individual Seat Status (available/held/booked)

**Why?** Caching individual seat status creates a double-booking window.

**The Disaster Scenario:**

```
User A: GET /events/5/seats/12
        → Redis returns "available" (from cache)
        
User B: GET /events/5/seats/12
        → Redis returns "available" (from cache)

User A: POST /bookings {seatIds: [12]}
        → DB: UPDATE seats SET status='held' WHERE id=12
        → Success, seat held for User A
        → BUT Cache still says "available"!

User B: POST /bookings {seatIds: [12]}
        → Tries to hold seat
        → DB: UPDATE seats SET status='held' WHERE id=12
        → Fails (already held by User A)
        → But User B's cache still thinks it's available
        
User B retries immediately:
        → GET /events/5/seats/12
        → Cache still says "available" (TTL hasn't expired)
        → Frustration, likely abandons
        
        OR if cache refresh happens:
        → GET /events/5/seats/12
        → DB returns "held by User A"
        → User B sees it's taken, tries next seat
```

**The catch:** At 8,000 concurrent bookings/second, the window between cache get and DB update can be several seconds. Multiple users can see the same seat as available.

**The solution:** Never cache individual seat status. Always query DB (backed by Redis lock).

**What we cache instead:**
- ✅ Aggregate count: "42 General seats available"
- ✅ Static layout: "Section A has rows A-Z, each with 20 seats"
- ❌ Individual status: "seat A-12 is available"

---

## 🔄 Complete Cache Invalidation Strategy

### Pattern: Cache-Aside (Lazy Invalidation + TTL)

**Philosophy:** Delete the cache key on every change. The next read recomputes from DB and repopulates.

**NOT:** Update the cache value in-place.

**Why cache-aside?**
- Simpler (no complex multi-key updates)
- Always correct (reads from source of truth)
- Self-healing (if cache gets stale, next delete fixes it)
- Reduces complex transactions

### Invalidation Flow for Seat Status Changes

```javascript
const updateSeatStatus = async (seatId, eventId, category, newStatus) => {
  const client = await db.connect()
  try {
    await client.query('BEGIN')
    
    // 1. Update DB - source of truth
    const result = await client.query(
      `UPDATE seats SET status = $1, updated_at = NOW() 
       WHERE id = $2 AND status != $1`,
      [newStatus, seatId]
    )
    
    if (result.rowCount === 0) {
      // No change (seat already in that status), no invalidation needed
      await client.query('ROLLBACK')
      return
    }
    
    // 2. Invalidate ONLY the affected cache key
    // Do NOT flush all cache, delete only the specific key
    await redis.del(`availability:${eventId}:${category}`)
    
    // 3. Optional: Invalidate seat map if seat layout changed (shouldn't happen)
    // await redis.del(`seatmap:${eventId}`)
    
    // 4. Optional: Log for analytics
    await client.query(
      `INSERT INTO seat_changes (seat_id, from_status, to_status, changed_at) 
       VALUES ($1, $2, $3, NOW())`,
      [seatId, result.rows[0].oldStatus, newStatus]
    )
    
    await client.query('COMMIT')
  } catch (err) {
    await client.query('ROLLBACK')
    throw err
  } finally {
    client.release()
  }
}
```

### Multi-Key Invalidation: Booking Creation

When a user books 3 seats (VIP, General, General), we must invalidate availability for both categories:

```javascript
const bookSeats = async (eventId, seatList, userId) => {
  const invalidationKeys = new Set()
  
  // Identify which cache keys to invalidate
  for (const seat of seatList) {
    invalidationKeys.add(`availability:${eventId}:${seat.category}`)
  }
  
  // DB transaction
  await db.transaction(async (client) => {
    // Hold all seats
    for (const seat of seatList) {
      await client.query(
        `UPDATE seats SET status='held', held_by=$1, held_until=NOW() + INTERVAL '10 minutes'
         WHERE id=$2`,
        [userId, seat.id]
      )
    }
    
    // Create booking
    const booking = await client.query(
      `INSERT INTO bookings (user_id, event_id, total_amount, status)
       VALUES ($1, $2, $3, 'pending') RETURNING id`,
      [userId, eventId, seatList.reduce((sum, s) => sum + s.price, 0)]
    )
    
    // Link seats to booking
    for (const seat of seatList) {
      await client.query(
        `INSERT INTO booking_seats (booking_id, seat_id) VALUES ($1, $2)`,
        [booking.rows[0].id, seat.id]
      )
    }
  })
  
  // Invalidate all affected cache keys AFTER DB transaction succeeds
  for (const key of invalidationKeys) {
    await redis.del(key)
  }
  
  return booking
}
```

---

## 💾 Cache Configuration

### Redis Cluster Setup (Production)

```
Node 1: cache.r6g.large in us-east-1a
Node 2: cache.r6g.large in us-east-1b (replica, failover)
Node 3: cache.r6g.large in us-east-1c (replica, failover)

Total memory: 3 × 16GB = 48GB
Max connections: 65,000 per node
Replication: Synchronous (always consistent)
Eviction policy: allkeys-lru (remove least used keys when full)
```

**Why 3 nodes?**
- Multi-AZ (each in different availability zone)
- One node can fail, cluster stays operational
- Redundancy for high-traffic systems
- Cost: $360/month (acceptable in $2K budget)

**Eviction policy: allkeys-lru**
```
If cache fills to 100%:
- Remove least recently used key
- This prevents OOM crash
- New keys can still be added
- Older cache entries (event details, old availability counts) get purged first
```

---

## 📊 Cache Efficiency Metrics

### Expected Cache Hit Rate

During Coldplay ticket sale (peak 30 seconds):

| Cache Key | Access Pattern | Hit Rate | DB Load Reduction |
|-----------|---|---|---|
| `event:*` | 1M reads/sec for event details | ~95% | ~95% |
| `availability:*:*` | 5M reads/sec (seat browsing) | ~70% | ~70% |
| `seatmap:*` | 500K reads/sec (seat map) | ~99% | ~99% |

**Overall:** ~80-85% cache hit rate = 80-85% reduction in DB read queries.

### Cache Warming (Pre-population)

Before sale starts (11:55am), pre-load frequently accessed keys:

```javascript
const warmCache = async (eventId) => {
  // Warm event details
  const event = await db.query('SELECT * FROM events WHERE id=?', [eventId])
  await redis.setex(`event:${eventId}`, 3600, JSON.stringify(event.rows[0]))
  
  // Warm availability counts for all categories
  const categories = await db.query('SELECT DISTINCT category FROM seats WHERE event_id=?', [eventId])
  for (const {category} of categories.rows) {
    const count = await db.query(
      'SELECT COUNT(*) FROM seats WHERE event_id=? AND category=? AND status=?',
      [eventId, category, 'available']
    )
    await redis.setex(`availability:${eventId}:${category}`, 30, count.rows[0].count)
  }
  
  // Warm seat map
  const seatMap = await db.query('SELECT * FROM seats WHERE event_id=? ORDER BY section, row_label, seat_number', [eventId])
  await redis.setex(`seatmap:${eventId}`, 86400, JSON.stringify(buildSeatMapFromRows(seatMap.rows)))
}

// Call at 11:55am
await warmCache(coldplayEventId)
```

---

## 🔍 Debugging Cache Issues

### Cache Coherency Checklist

**Q: Users see old availability count**
```
A: Check if invalidation is firing:
   - Add CloudWatch metric: redis_del_calls per minute
   - Should be ~100-1000 per minute during peak
   - If near 0: Check if seat status updates are happening
   - If >10K: Possible thrashing, increase TTL
```

**Q: Users see seat as "available" but booking fails**
```
A: This is expected (mild cache staleness + Redis lock checks)
   - Users will just retry different seat
   - If >5% failure rate: Increase cache TTL to reduce conflicts
   - Check Redis lock expiry - might be too short
```

**Q: Redis memory fills up (99% utilization)**
```
A: Cache is evicting keys too aggressively
   - Increase Redis cluster size (add more nodes)
   - Reduce TTL values (especially for availability counts)
   - Add monitoring: CloudWatch alarm if memory >85%
```

---

## 🧪 Cache Testing Strategy

### Test 1: Cache Invalidation Speed

```
Setup: 100 concurrent users, 10 seats each

Scenario 1: Without cache invalidation
- User 1: Books seat A-1
- User 2: Gets availability count from cache
- User 2 sees "100 seats", actually "99 seats"
- Expected: All bookings succeed

Scenario 2: With cache invalidation (our design)
- User 1: Books seat A-1
- Availability cache invalidates immediately
- User 2: Reads cache miss, queries DB (actual count: 99)
- User 2: Sees correct count
- Expected: All bookings succeed, counts always correct
```

### Test 2: Cache Under Load

```
Setup: 5,000 concurrent users, same event

Metrics to monitor:
- Cache hit rate (should be 80%+)
- DB query rate (should be <100 queries/sec for availability)
- Redis latency (should be <5ms)
- Memory usage (should stay <70% of total)

If any metric fails, adjust TTL or add cache warming.
```

---

## ⚠️ Cache Anti-Patterns (What NOT to Do)

### ❌ Don't: Cache payment status

```javascript
// WRONG:
redis.set('payment_status:bookingId', 'confirmed')

// Problem: Payment gateway is source of truth, not Redis
// If Redis fails, payment info is lost
// If Redis returns stale payment status, might show "failed" when paid
```

**Correct:** Always query payment gateway for payment status.

### ❌ Don't: Use cache TTL for cleanup of held seats

```javascript
// WRONG:
redis.set('held_seat:12:userId', true, EX: 600)  // 10 min TTL

// Problem: Redis TTL is unreliable for guarantees
// If Redis restarts, held seats are instantly released
// Race condition with DB cleanup cron
```

**Correct:** Use database column `held_until` for seat holds. Redis is only for locking, not state.

### ❌ Don't: Cache without understanding data dependencies

```javascript
// WRONG:
redis.set('event_revenue', 500000)  // Revenue counter

// Problem: When does this invalidate?
// What if two workers update revenue simultaneously?
// Cache becomes stale, reports wrong metrics
```

**Correct:** Revenue metrics come from database queries with `SUM(bookings.total_amount)`. Cache the query result, not the business metric.

---

## 🎯 Cache Configuration for $2K Budget

### AWS ElastiCache Pricing

```
cache.r6g.large (16GB RAM):
- On-demand: $0.166/hour
- 3 nodes × $0.166 × 720 hours/month = $360/month

Alternatives:
- 2 nodes (single-point-of-failure): $240/month (risky)
- 6 nodes (overkill): $720/month (too expensive)
- Self-managed Redis on EC2: $150/month (ops overhead)

Our choice: 3 nodes = $360/month ✅ Fits in budget
```

---

## 📝 Cache Layer Deployment Checklist

- [ ] ElastiCache Redis cluster (3 nodes, multi-AZ)
- [ ] Redis eviction policy set to `allkeys-lru`
- [ ] CloudWatch alarms on memory usage, CPU, network
- [ ] Cache warming script runs 5 minutes before sale starts
- [ ] All invalidation calls wrapped in error handling (Redis down = fallback to DB)
- [ ] Cache keys documented in `.env.cache` file
- [ ] TTL values codified in constants
- [ ] Lua scripts for atomic multi-step cache operations
- [ ] Cache-aside pattern implemented for all reads
- [ ] Targeted invalidation (no flush-all) for all writes
- [ ] Testing: Chaos kill ElastiCache node, verify fallback to DB

---

