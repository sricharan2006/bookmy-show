# Async Order Processing Queue - BookMyShow

## 📬 Why Async? The Sync Anti-Pattern Disaster

### The Sync Approach (What Kills Systems at Scale)

```
User clicks "Pay" at 12:00:05
  ↓
API receives: POST /bookings/{bookingId}/confirm
  ↓
Step 1: Hold seats in DB (10ms)
  ↓
Step 2: CALL PAYMENT GATEWAY (200-2000ms) ← Connection blocked!
       - Razorpay: ~500ms average
       - Network jitter: ±200ms
       - 1% of calls timeout after 2000ms
  ↓
Step 3: Update booking status (10ms)
  ↓
Step 4: Respond to user (total: 200-2100ms)
```

**Connection pool impact:**

```
API server: 6 × t3.xlarge = 24 vCPU
With connection pool size = 500 (PgBouncer)

Payment holds a connection for 500ms (average)

Connections held per second:
= Requests/sec × Hold_time_seconds
= 8000 RPS × 0.5 seconds
= 4000 connections needed

But we only have 500 connections!

At 8000 RPS with sync payment:
- 500/4000 = 12.5% of requests get a connection
- 3500 requests queue up
- Average wait: 2000ms
- Median response time: 2200ms
- 95th percentile: 5000ms+
- Users abandon at >2000ms timeout
→ System collapses! 💥
```

### The Async Queue Approach (Decoupled)

```
User clicks "Pay" at 12:00:05
  ↓
API receives: POST /bookings/{bookingId}/confirm
  ↓
Step 1: Hold seats in DB (10ms)
  ↓
Step 2: Create booking record, status='pending' (5ms)
  ↓
Step 3: Publish to SQS: {bookingId, userId, amount, token} (5ms)
  ↓
Step 4: Respond to user: "Booking processing" HTTP 202 Accepted (20ms total)
  ↓
[DB connection released immediately, available for next user]

[Meanwhile, in a separate worker pool:]
  ↓
Worker reads SQS message
  ↓
Step 1: CALL PAYMENT GATEWAY (500ms, on worker connection, not user connection)
  ↓
Step 2: Update booking status to 'confirmed' (10ms)
  ↓
Step 3: Delete SQS message
```

**Connection pool impact:**

```
API pool (500 connections): Used for 20ms per request ✅
Worker pool (elastic, 0-100 workers): Used for 500ms per request ✅
  - Workers auto-scale based on SQS queue depth
  - At 2000 RPS of payments: 2000 RPS × 0.5s = 1000 worker-seconds
    But workers process in parallel: 100 workers × 5 seconds each = 500 worker-seconds
    Queue drains in 5 seconds ✅

Result: API never blocks, payment workers process asynchronously
```

---

## 🏗️ Complete Async Architecture

### System Diagram

```
User (500K concurrent)
    ↓
ALB (Layer 7 load balancer)
    ↓
API Servers (6 × t3.xlarge)
    │
    ├─ Seat Hold (10ms)
    ├─ Create Booking (5ms)
    ├─ Publish to SQS (5ms)
    └─ Respond HTTP 202 ✅ (20ms total)
            ↓
         SQS Queue
    (PaymentQueue + DLQ)
            ↓
Payment Workers (ECS Fargate, auto-scaled)
    │
    ├─ Poll SQS (1-5ms)
    ├─ Call Razorpay API (500ms)
    ├─ Update booking + seats (20ms)
    ├─ Send SMS/email (100ms)
    └─ Delete from SQS
```

---

## 📝 SQS Message Format

### Message Body Structure

```json
{
  "bookingId": "550e8400-e29b-41d4-a716-446655440000",
  "userId": "220e8400-e29b-41d4-a716-446655440001",
  "eventId": 5,
  "totalAmount": 5000.00,
  "currency": "INR",
  "seatIds": [12, 13, 14],
  "paymentToken": "tok_razorpay_12345",
  "userEmail": "user@example.com",
  "userPhone": "+919876543210",
  "idempotencyKey": "booking:550e8400-e29b-41d4-a716-446655440000:attempt:1",
  "createdAt": "2026-05-25T12:00:00Z"
}
```

### Field Explanations

| Field | Type | Why It's Here | Example |
|-------|------|---|---|
| **bookingId** | UUID | Idempotency key. If worker crashes mid-payment, retry uses same ID | `550e8400...` |
| **userId** | UUID | Who made this booking. Needed for updates, notifications | `220e8400...` |
| **eventId** | INT | Which event was booked. Needed to update seat status | `5` |
| **totalAmount** | DECIMAL | How much to charge. Validated server-side, not sent to payment gateway again | `5000.00` |
| **currency** | STRING | Payment currency. Razorpay requires this | `INR` |
| **seatIds** | ARRAY | Which seats were booked. Needed to update seats→booked on payment success | `[12, 13, 14]` |
| **paymentToken** | STRING | Payment gateway token (obtained during checkout). Tells Razorpay which card to charge | `tok_razorpay_12345` |
| **userEmail** | STRING | To send confirmation email. Worker doesn't query DB | `user@example.com` |
| **userPhone** | STRING | To send confirmation SMS | `+919876543210` |
| **idempotencyKey** | STRING | Allows exactly-once processing. If retried, same key means "already processed" | `booking:550e8400...:attempt:1` |
| **createdAt** | TIMESTAMP | When booking was created. Used for SLA tracking (did we process within 60s?) | `2026-05-25T12:00:00Z` |

**Why send all this data in the message?**
The worker must NOT query the database to fetch missing information. Why?
- Network round-trip to DB: +50ms per query
- If DB is down, worker cannot process any message
- Messages sit in queue, not being processed
- Queue backs up, SQS retention fills (up to 14 days in AWS SQS)
- New messages cannot be added

**Best practice:** Put all needed data in the message. Worker is "dumb", just executes the instructions in the message.

---

## 🔄 Worker State Machine: Success and Failure Paths

### State Diagram

```
                 SQS Message Received
                        ↓
                  [Try to process]
                    ↙      ↓      ↖
                 /        |        \
              /          |          \
           /             |             \
      SUCCESS      TIMEOUT/ERROR      RETRYABLE_ERROR
         ↓               ↓                   ↓
    Payment OK    Transient Error      Logic Error
    Update to:    (network, timeout)    (invalid token)
    CONFIRMED     Requeue               Requeue
         ↓        (keep message)        (with backoff)
    Delete msg         ↓                    ↓
    from SQS      SQS auto-retry      Attempt count++
         ↓         (visibility       If count > 3:
    User sees      timeout)           → Move to DLQ
    "confirmed"    Re-enter pool
```

---

## 💻 Worker Implementation

### Complete Worker Logic (Pseudocode)

```javascript
const processPaymentMessage = async (message) => {
  const {
    bookingId, userId, eventId, totalAmount, currency,
    seatIds, paymentToken, userEmail, userPhone,
    idempotencyKey, createdAt
  } = JSON.parse(message.Body)

  const messageId = message.MessageId
  const visibilityTimeout = message.ReceiptHandle

  let booking = null

  try {
    // Step 1: Check if already processed (idempotency)
    booking = await db.query(
      'SELECT * FROM bookings WHERE id = ?',
      [bookingId]
    )

    if (booking.status === 'confirmed') {
      // Already processed successfully, just delete and done
      await sqs.deleteMessage(messageId, visibilityTimeout)
      logger.info('Idempotent: booking already confirmed', {bookingId})
      return
    }

    if (booking.status === 'failed') {
      // Already failed previously, probably don't retry
      // But could be retried if user requests... check attempt count
      const attempts = await db.query(
        'SELECT COUNT(*) FROM payment_attempts WHERE booking_id = ?',
        [bookingId]
      )
      if (attempts.rows[0].count > 3) {
        // Too many attempts, move to DLQ
        await sqs.sendMessageToQueue('DLQ', message)
        await sqs.deleteMessage(messageId, visibilityTimeout)
        logger.error('Max retries exceeded', {bookingId, attempts: attempts.rows[0].count})
        return
      }
    }

    // Step 2: Call payment gateway (with timeout)
    let paymentResult
    try {
      paymentResult = await callRazorpayAPI(
        {
          orderId: bookingId,
          amount: totalAmount,
          currency: currency,
          token: paymentToken,
          customerId: userId,
          description: `Booking for Event ${eventId}`,
          idempotencyKey: idempotencyKey  // ← Razorpay's idempotency
        },
        { timeout: 5000 }  // 5 second timeout
      )
    } catch (err) {
      // Step 3a: Handle payment gateway errors
      if (err.code === 'TIMEOUT') {
        // Unknown state - must query Razorpay
        logger.warn('Payment timeout, checking status', {bookingId})
        const status = await checkRazorpayPaymentStatus(bookingId)
        
        if (status === 'success') {
          paymentResult = {success: true}
          // Fall through to success handler
        } else if (status === 'failed') {
          paymentResult = {success: false, reason: 'Payment declined'}
          // Fall through to failure handler
        } else {
          // Status unknown - requeue and retry
          logger.warn('Payment status unknown, requeing', {bookingId})
          await sqs.changeMessageVisibility(messageId, 30)  // Retry in 30s
          return
        }
      } else if (err.code === 'INVALID_TOKEN') {
        // Permanent failure - user's card/token is invalid
        paymentResult = {success: false, reason: 'Invalid payment method'}
        // Fall through to failure handler
      } else if (err.code === 'NETWORK_ERROR' || err.code === 'SOCKET_HANGUP') {
        // Transient - retry
        logger.warn('Network error, requeuing', {bookingId, error: err.code})
        await sqs.changeMessageVisibility(messageId, 30)
        return
      } else {
        // Unknown error - assume transient, retry
        logger.warn('Unknown error, requeuing', {bookingId, error: err.message})
        await sqs.changeMessageVisibility(messageId, 30)
        return
      }
    }

    // Step 3b: Handle payment success
    if (paymentResult.success) {
      logger.info('Payment successful', {bookingId, amount: totalAmount})

      await db.transaction(async (client) => {
        // Update booking to confirmed
        await client.query(
          'UPDATE bookings SET status = ?, payment_ref = ?, confirmed_at = NOW(), updated_at = NOW() WHERE id = ?',
          ['confirmed', paymentResult.paymentId, bookingId]
        )

        // Update all seats to booked
        await client.query(
          `UPDATE seats SET status = 'booked', updated_at = NOW()
           WHERE id IN (${seatIds.map(() => '?').join(',')})`,
          seatIds
        )

        // Record payment attempt for audit
        await client.query(
          `INSERT INTO payment_attempts (booking_id, status, payment_ref, amount, attempted_at)
           VALUES (?, ?, ?, ?, NOW())`,
          [bookingId, 'success', paymentResult.paymentId, totalAmount]
        )
      })

      // Send confirmation notifications (fire and forget)
      await notificationService.sendEmail({
        to: userEmail,
        subject: 'Booking Confirmed!',
        template: 'booking_confirmation',
        data: {bookingId, eventId, seatIds, totalAmount}
      }).catch(err => {
        logger.warn('Failed to send email', {bookingId, error: err.message})
        // Don't fail the entire booking if email fails
      })

      await notificationService.sendSMS({
        to: userPhone,
        message: `Booking confirmed! Check your email for details.`
      }).catch(err => {
        logger.warn('Failed to send SMS', {bookingId, error: err.message})
      })

      // Delete from SQS (success!)
      await sqs.deleteMessage(messageId, visibilityTimeout)
      logger.info('Booking completed successfully', {bookingId})
      return

    } else {
      // Step 3c: Handle payment failure
      logger.info('Payment failed', {bookingId, reason: paymentResult.reason})

      await db.transaction(async (client) => {
        // Update booking to failed
        await client.query(
          'UPDATE bookings SET status = ?, updated_at = NOW() WHERE id = ?',
          ['failed', bookingId]
        )

        // Release all held seats
        await client.query(
          `UPDATE seats SET status = 'available', held_until = NULL, held_by = NULL, updated_at = NOW()
           WHERE id IN (${seatIds.map(() => '?').join(',')})`,
          seatIds
        )

        // Invalidate availability cache
        const categories = await client.query(
          'SELECT DISTINCT category FROM seats WHERE id IN (?)',
          [seatIds]
        )
        for (const {category} of categories.rows) {
          await redis.del(`availability:${eventId}:${category}`)
        }

        // Record failure for audit
        await client.query(
          `INSERT INTO payment_attempts (booking_id, status, error_reason, attempted_at)
           VALUES (?, ?, ?, NOW())`,
          [bookingId, 'failed', paymentResult.reason]
        )
      })

      // Notify user of failure
      await notificationService.sendEmail({
        to: userEmail,
        subject: 'Payment Failed',
        template: 'booking_failed',
        data: {bookingId, reason: paymentResult.reason}
      }).catch(err => {
        logger.warn('Failed to send failure email', {bookingId, error: err.message})
      })

      // Delete from SQS (we processed it, don't retry)
      await sqs.deleteMessage(messageId, visibilityTimeout)
      return
    }

  } catch (err) {
    // Unexpected error during processing
    logger.error('Unexpected error processing payment', {bookingId, error: err.message, stack: err.stack})

    // Requeue and retry
    await sqs.changeMessageVisibility(messageId, 60)
    return
  }
}

// Main worker loop
const startPaymentWorker = async () => {
  while (true) {
    try {
      // Poll SQS for messages (long polling, 20s timeout)
      const messages = await sqs.receiveMessage({
        QueueUrl: PAYMENT_QUEUE_URL,
        MaxNumberOfMessages: 10,
        VisibilityTimeout: 60,
        WaitTimeSeconds: 20
      })

      if (!messages || !messages.Messages) {
        // No messages, wait and loop
        continue
      }

      // Process all received messages in parallel
      const promises = messages.Messages.map(msg => processPaymentMessage(msg))
      await Promise.all(promises).catch(err => {
        logger.error('Error in message processing batch', {error: err.message})
        // Don't crash worker, continue to next batch
      })

    } catch (err) {
      logger.error('Error in worker main loop', {error: err.message})
      await new Promise(resolve => setTimeout(resolve, 5000))  // Wait before retry
    }
  }
}

// Start worker
startPaymentWorker().catch(err => {
  logger.fatal('Worker crashed', {error: err.message})
  process.exit(1)
})
```

---

## ⚙️ SQS Configuration Details

### Queue Settings

| Setting | Value | Justification |
|---------|-------|---|
| **Visibility Timeout** | 120 seconds (2 min) | Payment call: 500ms avg + retries. 2min = 4× max time. If worker crashes, message reappears after 2min |
| **Message Retention Period** | 900 seconds (15 min) | If worker is dead/backed up, messages sit for max 15 min. Long enough for restart, not forever |
| **Receive Message Wait Time** | 20 seconds | Long polling. Worker sleeps 20s between checks if queue empty. Reduces CPU usage |
| **Max Receive Count** | 3 | After 3 failed processing attempts, move to DLQ. Prevents infinite retry loop |

### Dead Letter Queue (DLQ)

```
Primary Queue: PaymentQueue (max receive count = 3)
DLQ: PaymentQueue-DLQ

When message fails 3 times:
  1. PaymentQueue receives message (attempt 1)
  2. Worker fails, message re-appears (attempt 2)
  3. Worker fails, message re-appears (attempt 3)
  4. Worker fails (attempt 4) → Move to DLQ

DLQ handling:
  - CloudWatch alarm triggers on message in DLQ
  - PagerDuty alert: "Payment queue DLQ has messages"
  - Engineer investigates:
    - Why is payment worker failing?
    - Is payment gateway down?
    - Are there malformed messages?
  - Manual resolution: Fix issue, requeue messages from DLQ
```

**Why have a DLQ?**
Without it, failed messages retry forever. After 24 hours:
- 100K messages stuck
- Queue processing blocked
- New messages cannot be added
- Entire system backlog

With DLQ:
- Failed messages quarantined
- Queue stays healthy
- Normal messages still process
- Alerts wake up engineer

---

## 🔐 Idempotency & Exactly-Once Processing

### The Problem: Duplicate Payment Charges

```
SQS doesn't guarantee message is deleted before worker sees it again.

Scenario:
  T+0: Worker A reads message from SQS
  T+5: Worker A charges user's card successfully
  T+6: Worker A crashes before deleting message
  T+10: Message visibility timeout expires
  T+11: Worker B reads the SAME message
  T+12: Worker B charges user's card (SECOND TIME!)
  
  Result: User is charged twice! 💥
```

### Solution: Idempotency Keys

Use `bookingId` as the idempotency key. Ensure that processing the same message twice has no side effects.

```javascript
// Check if already processed
const existingPayment = await db.query(
  'SELECT * FROM payments WHERE booking_id = ?',
  [bookingId]
)

if (existingPayment) {
  // Already processed, just delete message and return
  logger.info('Idempotent: booking already in DB', {bookingId})
  await sqs.deleteMessage(messageId)
  return
}

// First time seeing this booking, process it
const result = await chargeCard(...)
await db.query(
  'INSERT INTO payments (booking_id, ...) VALUES (...)',
  [bookingId, ...]
)
```

**Why bookingId?**
- Unique per booking (guaranteed by UUID primary key)
- Sent in every message (cannot be spoofed)
- Available in both SQS message and database
- Idempotent: Processing the same booking twice = same database insert attempt = conflict = no-op

---

## 🌍 Edge Cases & Error Handling

### Edge Case 1: Server Crashes After SQS Publish But Before API Responds

```
Timeline:
T+0: API receives POST /bookings/confirm
T+5: Seats held in DB
T+10: Booking created (status='pending')
T+15: Message published to SQS
T+16: API server crashes (before responding to user)

User's perspective:
- Network request still waiting for response
- After 30-60 seconds: connection timeout
- User sees "request failed"
- Does NOT know if booking was created

What actually happened:
- Booking IS in DB (status='pending')
- Message IS in SQS
- Payment worker will eventually process it

What user should do:
- Check "My Bookings" page
- See booking in "pending" status
- Payment will auto-process (or user can manually retry)

How we handle this:
- API has unique bookingId, retry is idempotent
- User can POST /bookings/12345/confirm again
- Second attempt: checks if already confirmed, returns 200 with booking
- No double-charge because idempotency key prevents it
```

### Edge Case 2: Payment Gateway Returns Timeout

```
Timeline:
T+0: Worker calls razorpay.charge() with 5 second timeout
T+2500ms: Razorpay is slow, still processing
T+5000ms: Network timeout
T+5001ms: Worker catches timeout exception

What happened on Razorpay side?
- Charge may have succeeded (waiting to respond)
- Charge may have failed (error pending)
- Charge may still be processing (unknown)

Worker's action:
- Cannot assume success or failure
- Must query Razorpay API: "What's the status of this charge?"
- Razorpay returns: success / failed / not_found
- Act accordingly:
  - success: Mark booking as confirmed
  - failed: Mark booking as failed
  - not_found: Requeue (will retry)
```

### Edge Case 3: SQS Message Visibility Timeout During Slow DB Write

```
Timeline:
T+0: Worker reads message (VisibilityTimeout = 60s)
T+5: Worker calls Razorpay, payment succeeds
T+10: Worker starts DB transaction to confirm booking
T+45: DB transaction slow (waiting on lock)
T+50: Razorpay confirmation email sent (fire-and-forget)
T+60: VisibilityTimeout expires
T+61: Another worker reads the SAME message (still in queue!)
T+65: First worker's DB transaction finally commits
T+70: Second worker calls Razorpay
     Razorpay says: "Charge not found" (already charged once)

Result: Double-charge prevented by Razorpay idempotency, but confusion
```

**Mitigation:**
- Set VisibilityTimeout = 2× max DB write time
- Max DB write: 30s (worst case with lock contention)
- VisibilityTimeout = 120s ✅

### Edge Case 4: User Abandons Payment Midway

```
Timeline:
T+0: User selects seats, API holds them
T+5: API responds "Seat reserved, proceed to payment"
T+10: User closes app (second thoughts, doesn't want to pay)
T+20: SQS message waiting to be processed
T+60: Message visibility timeout expires (first attempt)
T+70: Worker polls and reads message
T+75: Worker calls Razorpay (still tries to charge!)
T+80: Razorpay returns "Card declined" (user didn't approve)
      OR "Invalid token" (user didn't enter payment details)

Worker handles:
- Payment failed → Mark booking as failed
- Release seats back to available ✅
- Send failure notification to user
```

---

## 📊 SQS Monitoring & Alerting

### CloudWatch Metrics to Monitor

```
Metric: PaymentQueue DepthSize
Alert: If > 1000 messages for >5 minutes
Action: Likely payment worker crashed, need to restart

Metric: PaymentQueue ApproximateAgeOfOldestMessage
Alert: If > 300 seconds (5 min), messages are old
Action: Worker is slow or dead, queue backing up

Metric: PaymentQueue NumberOfMessagesSent
Alert: Trend analysis - if drops to 0, bookings stopped coming
Action: API might be down, check API logs

Metric: PaymentQueue-DLQ NumberOfMessages
Alert: If > 0
Action: Payment worker has permanent failures, investigate immediately

Metric: Payment Worker CPU Usage
Alert: If > 80%
Action: Slow payment gateway, scale up workers

Metric: Payment Worker Memory Usage
Alert: If > 90%
Action: Memory leak, restart worker
```

### Sample CloudWatch Alarm (Terraform)

```hcl
resource "aws_cloudwatch_metric_alarm" "payment_queue_dlq" {
  alarm_name          = "payment-queue-dlq-messages"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  evaluation_periods  = 1
  metric_name         = "NumberOfMessagesSent"
  namespace           = "AWS/SQS"
  period              = 60
  statistic           = "Sum"
  threshold           = 1
  
  dimensions = {
    QueueName = "PaymentQueue-DLQ"
  }
  
  alarm_actions = ["arn:aws:sns:us-east-1:ACCOUNT:pagerduty"]
  alarm_description = "Payments stuck in DLQ"
}
```

---

## 🚀 Deployment Checklist

- [ ] SQS queue created with visibility timeout = 120s, max receive count = 3
- [ ] SQS DLQ created and linked to primary queue
- [ ] Payment worker Docker image built and pushed to ECR
- [ ] ECS task definition with auto-scaling (min: 5, max: 50 tasks)
- [ ] Payment worker scales on queue depth (metric: ApproximateNumberOfMessages)
- [ ] Worker has IAM role: sqs:ReceiveMessage, sqs:DeleteMessage, sqs:ChangeMessageVisibility
- [ ] Worker has IAM role: rds:connect (encrypted credentials via Secrets Manager)
- [ ] Worker has IAM role: elasticache:connect (for cache invalidation)
- [ ] CloudWatch alarms on: DLQ messages, queue age, worker CPU/memory
- [ ] PagerDuty integration for critical alarms
- [ ] Load test: 5000 concurrent bookings → verify worker processes queue in <5 minutes
- [ ] Chaos test: Kill worker mid-payment → verify retry + idempotency

---

## 📋 Testing Strategies

### Test 1: Idempotency Under Failure

```
Setup: Process same message 5 times

Expected:
- First time: charges user once, creates payment record
- 2nd-5th time: all return "already processed", no new charges
- User sees only 1 charge
- Database has 1 payment record
```

### Test 2: DLQ Handling

```
Setup: Message that always fails

Expected:
- Attempt 1: Worker gets it, fails
- Attempt 2: Worker gets it again (after visibility timeout), fails
- Attempt 3: Worker gets it again, fails
- Auto-move to DLQ
- CloudWatch alarm triggers
- Engineer gets paged
```

### Test 3: Concurrent Workers

```
Setup: 10 workers, 1000 payment messages

Expected:
- All workers process in parallel
- No double-charges
- All messages processed in <2 minutes
- Final queue depth = 0
- Each message processed exactly once
```

---

## 💰 Cost Analysis

### SQS Pricing

```
Request pricing: $0.40 per million requests

Assumptions:
- 5000 bookings per event
- 2 requests per booking (send + delete)
- 10 requests per booking with retries (assume 20% fail once)
- = 2,000 events per month

Cost = (5000 × 20 × 2000) / 1,000,000 × $0.40
     = (200M requests) / 1M × $0.40
     = $80/month

Actually included in Free Tier (1M requests free), so effectively $0 ✅
```

### ECS Fargate Pricing

```
Worker task: 0.25 vCPU, 0.5GB RAM
Fargate pricing:
- vCPU: $0.04048/hour
- Memory: $0.004445/GB-hour

Per task per month (720 hours):
- vCPU: 0.25 × $0.04048 × 720 = $7.29
- Memory: 0.5 × $0.004445 × 720 = $1.60
- Total per task: $8.89

Workers needed (peak):
- 5000 bookings/event
- Payment worker processes 2 bookings/second (500ms payment + DB)
- Need 5000 / 2 / 60 = ~42 workers (peak, short duration)
- Average (over whole month): ~5 workers

Cost:
- 42 workers × $8.89 × peak 30 seconds / (30 days × 86400 seconds)
  = (350K worker-seconds) / (2.6M seconds total)
  = 13% of full month
  = 5 workers average equivalent
  = $44/month

Included in estimate: $73/month ✅
```

---

