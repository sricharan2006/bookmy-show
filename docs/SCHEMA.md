# Database Schema Design - BookMyShow

## 🗃 Complete PostgreSQL Schema DDL

### CREATE TABLE: venues

```sql
CREATE TABLE venues (
  id            SERIAL PRIMARY KEY,
  name          VARCHAR(255) NOT NULL,
  city          VARCHAR(100) NOT NULL,
  capacity      INT NOT NULL CHECK (capacity > 0),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_venues_city ON venues(city);
CREATE INDEX idx_venues_name ON venues(name);
```

**Purpose:** Master data for concert/event venues. Used to group events and provide location info to users.

---

### CREATE TABLE: events

```sql
CREATE TABLE events (
  id            SERIAL PRIMARY KEY,
  name          VARCHAR(255) NOT NULL,
  description   TEXT,
  venue_id      INT NOT NULL REFERENCES venues(id) ON DELETE CASCADE,
  artist_name   VARCHAR(255),
  starts_at     TIMESTAMPTZ NOT NULL,
  ends_at       TIMESTAMPTZ,
  total_seats   INT NOT NULL CHECK (total_seats > 0),
  status        VARCHAR(20) NOT NULL DEFAULT 'upcoming'
                  CHECK (status IN ('upcoming','on_sale','sold_out','cancelled')),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_events_starts ON events(starts_at);
CREATE INDEX idx_events_status ON events(status);
CREATE INDEX idx_events_venue ON events(venue_id);
CREATE UNIQUE INDEX idx_events_name_date ON events(name, starts_at);
```

**Purpose:** Event records (concerts, movies, shows). Status transitions: `upcoming` → `on_sale` → `sold_out` or `cancelled`.

**Critical fields:**
- `starts_at`: Used to filter past events, show calendar views
- `status`: Determines if tickets are purchasable
- `total_seats`: Used for availability count queries

---

### CREATE TABLE: users

```sql
CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         VARCHAR(255) UNIQUE NOT NULL,
  phone         VARCHAR(20) UNIQUE,
  name          VARCHAR(100) NOT NULL,
  password_hash VARCHAR(255),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
```

**Purpose:** User registration and profile data. Email and phone are unique for login + contact.

**Why UUID?**
- Cannot enumerate users by incrementing ID
- Can be generated client-side (important for idempotency keys)
- Supports distributed systems

---

### CREATE TABLE: seats

```sql
CREATE TABLE seats (
  id            SERIAL PRIMARY KEY,
  event_id      INT NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  section       VARCHAR(50) NOT NULL,
  row_label     VARCHAR(10) NOT NULL,
  seat_number   INT NOT NULL,
  category      VARCHAR(30) NOT NULL
                  CHECK (category IN ('VIP', 'Premium', 'General')),
  price         DECIMAL(10,2) NOT NULL CHECK (price > 0),
  status        VARCHAR(20) NOT NULL DEFAULT 'available'
                  CHECK (status IN ('available','held','booked')),
  held_until    TIMESTAMPTZ,
  held_by       UUID REFERENCES users(id) ON DELETE SET NULL,
  version       INT NOT NULL DEFAULT 0,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_seats_event_pos
  ON seats(event_id, section, row_label, seat_number);
CREATE INDEX idx_seats_event_status ON seats(event_id, status);
CREATE INDEX idx_seats_event_category ON seats(event_id, category, status);
CREATE INDEX idx_seats_held_until ON seats(held_until)
  WHERE status = 'held' AND held_until < NOW();
```

**Purpose:** Individual seat inventory for each event. This is the most frequently queried table.

**Critical fields:**

- **`status`:** Drives all the logic
  - `available`: Can be booked
  - `held`: Reserved for a user (temporary, expires via `held_until`)
  - `booked`: Permanently sold (part of a confirmed booking)

- **`held_until`:** Timestamp when the hold expires. A background cron job releases seats where `held_until < NOW()`. Prevents abandoned carts from blocking seats forever.

- **`held_by`:** Foreign key to users - which user temporarily holds this seat. Allows support staff to debug "which bookings are holding which seats."

- **`version`:** Optimistic locking column. Enables concurrency control without pessimistic locks:
  ```sql
  UPDATE seats SET status='held', version=version+1 
  WHERE id=? AND version=? AND status='available'
  ```
  If the version has changed since we read it, someone else modified the seat - update fails with 0 rows affected.

- **`idx_seats_held_until`:** Partial index on held seats with `held_until < NOW()`. Only indexes ~0.1% of total seats (unresolved holds). This makes the background cleanup cron extremely fast - it scans a tiny index, not millions of held seats.

---

### CREATE TABLE: bookings

```sql
CREATE TABLE bookings (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  event_id      INT NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  status        VARCHAR(20) NOT NULL DEFAULT 'pending'
                  CHECK (status IN ('pending','confirmed','failed','refunded')),
  total_amount  DECIMAL(10,2) NOT NULL CHECK (total_amount >= 0),
  payment_ref   VARCHAR(100) UNIQUE,
  num_seats     INT NOT NULL CHECK (num_seats > 0),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  confirmed_at  TIMESTAMPTZ,
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_bookings_user ON bookings(user_id, created_at DESC);
CREATE INDEX idx_bookings_event ON bookings(event_id, confirmed_at DESC);
CREATE INDEX idx_bookings_payment_ref ON bookings(payment_ref);
CREATE INDEX idx_bookings_status ON bookings(status)
  WHERE status IN ('pending','failed');
```

**Purpose:** Main order record. Links a user to an event and tracks payment status.

**Status flow:** `pending` → `confirmed` (or `failed` → `pending` if retry)

**Critical fields:**

- **`id` (UUID):** Prevents booking ID enumeration. Also used as idempotency key for payment API.

- **`status`:** Drives the booking lifecycle
  - `pending`: Hold successful, awaiting payment confirmation
  - `confirmed`: Payment confirmed, booking locked in
  - `failed`: Payment failed, seats released back to available
  - `refunded`: User requested refund after booking

- **`payment_ref`:** Reference ID from payment gateway (Razorpay order ID, etc.). Unique to prevent duplicate payments.

- **`confirmed_at`:** Timestamp of confirmation. Used for reporting and for sorting user's booking history.

- **`idx_bookings_status` (partial):** Only indexes `pending` and `failed` bookings. This is the exact query the payment worker runs: `SELECT * FROM bookings WHERE status IN ('pending','failed')`. The partial index is 1,000× smaller than indexing all bookings.

---

### CREATE TABLE: booking_seats

```sql
CREATE TABLE booking_seats (
  booking_id    UUID NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
  seat_id       INT NOT NULL REFERENCES seats(id) ON DELETE RESTRICT,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (booking_id, seat_id)
);

CREATE INDEX idx_bs_booking ON booking_seats(booking_id);
CREATE INDEX idx_bs_seat ON booking_seats(seat_id);
```

**Purpose:** Junction table. One booking has many seats; one seat belongs to at most one booking.

**ON DELETE behaviors:**
- `booking_id → REFERENCES bookings(...) ON DELETE CASCADE`: When a booking is deleted (shouldn't happen, but just in case), the junction rows auto-delete
- `seat_id → REFERENCES seats(...) ON DELETE RESTRICT`: Prevents accidental deletion of a seat that's part of a booking. Forces explicit cleanup.

---

## 🧠 Schema Decision Justifications

### Decision 1: Why UUID for booking.id instead of SERIAL?

**Problem it solves:**
Sequential IDs leak information. An attacker can iterate `/bookings/1`, `/bookings/2`, `/bookings/3` and enumerate every booking in the system.

```sql
-- Vulnerable (enumerable):
GET /api/bookings/1
GET /api/bookings/2
GET /api/bookings/3
-- Attacker gets list of all bookings

-- Safe (with UUID):
GET /api/bookings/550e8400-e29b-41d4-a716-446655440000
-- No pattern, cannot enumerate
```

**Why not UUID for seats?**
Seat IDs are not exposed to clients (API returns `/events/123/seats` with just coordinates: row A, seat 12). Clients never directly reference `seat_id`. Sequential SERIAL is fine here and uses less disk space.

**Client-side benefits:**
UUIDs can be generated before the DB insert, enabling idempotency:
```javascript
const bookingId = crypto.randomUUID()
POST /bookings { bookingId, seatIds: [...] }
// If network fails, retry with same bookingId
// Server: "Idempotent request, already processed"
```

---

### Decision 2: Why does seats have a version column?

**Problem it solves:**
Optimistic locking for seat status changes. Prevents race conditions without pessimistic row locks.

**How it works:**

```sql
-- Reader 1 & 2 both read the same seat
SELECT id, status, version FROM seats WHERE id=12;
-- Both get: {id: 12, status: 'available', version: 0}

-- Reader 1 tries to book:
UPDATE seats SET status='held', version=version+1 
WHERE id=12 AND version=0 AND status='available'
-- Success! version 0 → 1

-- Reader 2 tries to book (same seat):
UPDATE seats SET status='held', version=version+1 
WHERE id=12 AND version=0 AND status='available'
-- Fails! No rows updated (version is now 1, not 0)
-- Reader 2 knows: "Conflict detected, retry"
```

**Why is this better than SELECT FOR UPDATE?**
- No lock held → connections not blocked waiting for lock
- Horizontal scalability → Redis lock + optimistic DB locking
- At 8,000 RPS, this avoids connection pool exhaustion

---

### Decision 3: Why held_until instead of just holding seats at the application level?

**Problem it solves:**
Users add seats to cart, leave the app for 2 hours, come back. Without `held_until`, those seats stay reserved forever (wasted inventory).

**How it works:**

```sql
-- User selects seat A-12 at 12:00:00
UPDATE seats SET status='held', held_until=NOW() + INTERVAL '10 minutes'
WHERE id=12;

-- User closes app and forgets to book
-- Background cron runs every 60s:
UPDATE seats SET status='available', held_until=NULL, held_by=NULL
WHERE held_until < NOW() AND status='held';

-- At 12:10:01, seat A-12 is available again for another user
```

**Why 10 minutes?**
- **Too short (5 min):** Users taking 7 minutes for payment will lose their seats mid-checkout. Bad UX.
- **Too long (30 min):** Seats locked up, inventory management nightmare, users see "sold out" when they shouldn't.
- **10 minutes:** Long enough for Razorpay payment (usually 2-5 min), short enough to recover seats if user abandons.

---

### Decision 4: Why partial index on bookings.status?

**Problem it solves:**
The `bookings` table grows forever. 10 million bookings for 100 events. But 95% are `confirmed` (old, not queried). Only 5% are `pending`/`failed` (actively processed).

```sql
-- Inefficient (indexes 10M rows):
CREATE INDEX idx_bookings_status ON bookings(status);
-- Indexes: 500K pending + 500K failed + 9M confirmed = 10M rows

-- Efficient (indexes 1M rows):
CREATE INDEX idx_bookings_status ON bookings(status)
  WHERE status IN ('pending','failed');
-- Indexes: 500K pending + 500K failed = 1M rows (0.1% overhead)
```

**Impact:**
The payment worker runs this query 100 times per second:
```sql
SELECT * FROM bookings WHERE status='pending' LIMIT 100;
```

With the partial index:
- Index scan: 1M rows (fast, in-memory)
- Query time: 5ms

Without the partial index:
- Index scan: 10M rows (on disk, many cache misses)
- Query time: 200ms

**Savings:** 195ms × 100/sec = 19.5 seconds of CPU saved per second! That's one full CPU core freed up.

---

### Decision 5: Why not cache individual seat status in Redis?

**The temptation:**
Every seat status change: update the DB AND update a Redis key. Then, queries check Redis first for speed.

```javascript
// Tempting but WRONG:
const seatKey = `seat:${eventId}:${seatId}`
redis.set(seatKey, 'available') // Cache it
```

**Why this creates double-booking risk:**

```
User A: GET seat:A-12 → "available" (from cache)
User B: GET seat:A-12 → "available" (from cache)

User A: UPDATE db.seats SET status='booked' WHERE id=12
       // DB is source of truth, status is now 'booked'
       // But cache still says 'available'!

User B: UPDATE db.seats SET status='booked' WHERE id=12
       // The seat is already booked!
       // Now both users see the same seat as "booked" under their booking ID
       // DOUBLE-BOOKING! 🔥
```

**Mitigation:** Cache only aggregate counts and layouts:

✅ **Cache this:** `availability:eventId:category` = "42 seats" (recompute on status change)  
✅ **Cache this:** `seatmap:eventId` = static layout (never changes)  
❌ **Never cache this:** Individual seat `A-12` = "available" (always query DB + Redis lock)

---

## 📊 Index Strategy Summary

| Index | Size | Why It Matters |
|-------|------|---|
| `idx_seats_event_status` | ~5% of seats | Hottest query: "Get all available seats in event X" |
| `idx_bookings_status (partial)` | ~10% of bookings | Payment worker: "Get all pending bookings" |
| `idx_seats_held_until (partial)` | ~0.1% of seats | Cleanup cron: Release expired holds |
| `idx_bookings_user` | ~100% of bookings | User history: "Show me my bookings" |

---

## 🔄 Data Integrity: Transactions & Consistency

### Transaction: Release Expired Holds (Background Cron)

```sql
BEGIN;

-- Find all holds that expired
SELECT id, held_by FROM seats 
WHERE status='held' 
  AND held_until < NOW()
FOR UPDATE;

-- Release them
UPDATE seats 
SET status='available', held_until=NULL, held_by=NULL
WHERE status='held' AND held_until < NOW();

-- Log for debugging
INSERT INTO seat_release_log (seat_id, released_at)
SELECT id, NOW() FROM seats 
WHERE status='available' AND held_until IS NULL;

COMMIT;
```

**Why FOR UPDATE?** Prevents concurrent crons from processing the same seats twice.

---

### Transaction: Book a Seat (Failure Case)

When payment fails and a booking gets marked as `failed`, all seats must be released:

```sql
BEGIN;

-- 1. Find the booking
SELECT id FROM bookings 
WHERE id = ? AND status = 'pending' 
FOR UPDATE;

-- 2. Mark booking as failed
UPDATE bookings SET status='failed', updated_at=NOW() 
WHERE id = ?;

-- 3. Release all its seats
UPDATE seats 
SET status='available', held_until=NULL, held_by=NULL
WHERE id IN (
  SELECT seat_id FROM booking_seats WHERE booking_id = ?
);

COMMIT;
```

**Guarantee:** Either all steps succeed or all roll back. No orphaned held seats.

---

## 📐 Schema Constraints Checklist

✅ Primary keys on all tables  
✅ Foreign key references with explicit ON DELETE behavior  
✅ CHECK constraints on status enums and numeric ranges (price > 0)  
✅ UNIQUE constraints where needed (email, phone, payment_ref)  
✅ Indexes on all frequently queried columns  
✅ Partial indexes on filtered result sets  
✅ NOT NULL on all required fields  
✅ DEFAULT values for timestamps  
✅ Optimistic locking via version column  

---

## 🚀 Deployment Steps

```sql
-- 1. Create all tables (in order of dependencies)
CREATE TABLE venues;
CREATE TABLE events;
CREATE TABLE users;
CREATE TABLE seats;
CREATE TABLE bookings;
CREATE TABLE booking_seats;

-- 2. Create all indexes
CREATE INDEX idx_* ON ...;

-- 3. Verify constraints
\d events      -- Show all constraints for table
\d+ seats      -- Show detailed info including indexes

-- 4. Seed test data
INSERT INTO venues (name, city, capacity) VALUES ('NSCI Worli', 'Mumbai', 5000);
INSERT INTO events (name, venue_id, starts_at, total_seats, status) VALUES ...;

-- 5. Verify seat layout
SELECT COUNT(*) FROM seats WHERE event_id=1 AND status='available';
```

---

## ⚠️ Known Limitations

| Limitation | Workaround | Why We Accept It |
|---|---|---|
| No built-in booking constraints | App-level validation + DB checks | Simpler schema, faster queries |
| SERIAL not globally unique | Use UUIDs for distributed systems | Simplicity for monolithic app |
| No audit log in schema | Use triggers or application logging | Can add later if needed |
| No soft deletes | DELETE works, restore from backup if needed | Simpler queries, accidental deletes rare |

---

## 📝 Notes for Implementation

1. **Connection pooling:** Use PgBouncer with 500 connections for prod
2. **Replication:** Set up read replicas for analytics queries (seat map, availability counts)
3. **Backups:** Daily snapshots to S3, 30-day retention
4. **Monitoring:** CloudWatch alarms on index bloat, lock contention
5. **Migration:** Use Flyway or Liquibase for version control of schema changes

