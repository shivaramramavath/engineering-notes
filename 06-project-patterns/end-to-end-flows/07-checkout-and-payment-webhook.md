# End-to-End Flow 07: Checkout and Payment Webhook

> **Intent:** Initiate payments outside DB transactions, process duplicate or out-of-order provider webhooks exactly once using HMAC verification + an Inbox table + guarded state transitions, and recover stuck orders via reconciliation.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Area** | Backend (API, Payment Gateway, Primary DB, Queue) |
| **Prerequisites** | [Inbox Table for Exactly-Once Effects](../data-access/03-consume-and-claim/04-inbox-table-for-exactly-once-effects.md), [State Transitions in One Statement](../data-access/02-update/02-state-transitions-in-one-statement.md), [Receiving Webhooks](../api-patterns/02-integrations/00-receiving-webhooks.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Message Queue |
| **Estimated Time** | 30–40 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security--privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem

Payment gateways (Stripe, Adyen, Razorpay) deliver webhooks asynchronously with **at-least-once** semantics. Without careful design, checkout systems suffer from:

1. **Duplicate fulfillment:** The provider sends `payment_intent.succeeded` twice (due to a timeout or retry), triggering two fulfillment jobs or double-crediting a wallet.
2. **Out-of-order state regression:** `payment.succeeded` arrives, then a delayed `payment.processing` or `payment.failed` webhook arrives later and overwrites `status = 'PAID'` back to `'FAILED'`.
3. **Spoofed webhooks:** An attacker `POST`s a fake `{"type": "payment.succeeded", "orderId": 123}` to `/webhooks/payments` without a valid HMAC signature.
4. **DB lock exhaustion during checkout:** Calling the payment gateway API *inside* a database transaction holds DB locks for 500–3,000 ms.
5. **Silent webhook loss:** If the webhook is dropped permanently, orders stay stuck in `'PENDING'` forever.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: No signature check, no inbox deduplication, unguarded state overwrite
async function naivePaymentWebhook(req, res, db) {
  const { eventId, type, orderId } = req.body;
  if (type === 'payment.succeeded') {
    await db.query("UPDATE orders SET status = 'PAID' WHERE id = $1", [orderId]);
    await sendReceiptEmailSync(orderId); // Slow + duplicates on webhook retry!
  } else if (type === 'payment.failed') {
    await db.query("UPDATE orders SET status = 'FAILED' WHERE id = $1", [orderId]);
  }
  return res.status(200).send('ok');
}
```

**Why this fails:**
- **Zero authentication:** Anyone on the internet can mark any order `PAID`.
- **No Inbox deduplication:** Retried webhooks run `sendReceiptEmailSync` (or grant credits) multiple times.
- **Unguarded state transition:** A late `payment.failed` webhook overwrites a `'PAID'` order!

---

## 3. Forces and Constraints

- **External gateway calls outside DB TX:** Create the payment intent at the gateway (`Idempotency-Key: orderId`) **outside** any DB transaction.
- **Constant-time HMAC verification on raw bytes:** Verify the provider's HMAC-SHA256 signature over the **raw** HTTP request body before parsing JSON or touching the DB.
- **Inbox + State-Machine Guard + Outbox in 1 TX:** Deduplicate `message_id`, transition `WHERE id = $1 AND status = 'PENDING'`, and emit `'order.paid'` in 1 ACID transaction.
- **Fast `200 OK` + Reconciliation:** Return `200 OK` immediately after DB commit; sweep stuck `PENDING` orders older than 10 minutes via a background reconciliation job.

---

## 4. The Pattern

1. **Checkout Initiation:** Client creates `PENDING` order ([Flow 06](./06-create-order-with-idempotency.md)). API calls Payment Gateway (`Idempotency-Key: orderId`) outside any DB TX to get a `clientSecret` / checkout URL.
2. **Webhook Ingestion (`POST /webhooks/payments`):**
   - Verify HMAC signature (`timingSafeEqual`) + timestamp tolerance (e.g., 5 min) on the raw body.
   - Open **1 ACID transaction**:
     - `INSERT INTO inbox_messages (provider, message_id) VALUES ($1, $2) ON CONFLICT DO NOTHING RETURNING message_id`. If 0 rows → duplicate delivery → commit/return `200 OK` immediately.
     - For `payment.succeeded`: `UPDATE orders SET status = 'PAID', paid_at = NOW() WHERE id = $1 AND status = 'PENDING' RETURNING id`.
     - If updated, `INSERT INTO outbox ('order.paid', ...)` to trigger fulfillment/receipts asynchronously.
   - Return `200 OK`.
3. **Reconciliation Sweep:** Every 5 minutes, a worker queries `orders WHERE status = 'PENDING' AND created_at < NOW() - INTERVAL '10 minutes'` and polls the gateway's authoritative status.

```mermaid
flowchart LR
    P[Payment Provider] -->|POST /webhooks/payments| API
    API -->|1. Constant-time HMAC check| API
    API -->|2. TX: INSERT inbox ON CONFLICT| DB[(Primary DB)]
    DB -->|Duplicate| API -->|200 OK| P
    DB -->|New Event| API2[3. UPDATE orders WHERE status='PENDING' + Outbox]
    API2 -->|Commit + 200 OK| P
    R[Reconciler Job] -->|Sweep stuck PENDING > 10m| P
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE PaymentWebhookVerifier
    verifySignature(rawBody, signatureHeader, timestampHeader) -> Boolean
END INTERFACE

INTERFACE WebhookTxRepo
    inTransaction(fn) -> Result
END INTERFACE

FUNCTION handlePaymentWebhook(verifier, repo, rawBody, headers)
    IF NOT CALL verifier.verifySignature(rawBody, headers.signature, headers.timestamp)
        RETURN { status: 401, error: "Invalid webhook signature" }
    END IF

    event = JSON_PARSE(rawBody)

    RETURN CALL repo.inTransaction(FUNCTION(tx)
        claimed = tx.insertInboxIfAbsent("stripe", event.id)
        IF NOT claimed
            RETURN { status: 200, body: { deduplicated: TRUE } }
        END IF

        IF event.type == "payment.succeeded"
            updated = tx.transitionOrderStatus(event.orderId, "PENDING", "PAID")
            IF updated != NULL
                tx.insertOutbox("order.paid", { orderId: event.orderId, paymentId: event.paymentId })
            END IF
        ELSE IF event.type == "payment.failed"
            tx.transitionOrderStatus(event.orderId, "PENDING", "FAILED")
        END IF

        RETURN { status: 200, body: { processed: TRUE } }
    END FUNCTION)
END FUNCTION
```

### Clean JavaScript Implementation

```js
import crypto from 'node:crypto';

export function verifyHmacSignature({ rawBody, signatureHex, secret }) {
  if (!signatureHex || !rawBody) return false;
  const expected = crypto.createHmac('sha256', secret).update(rawBody).digest();
  const actual = Buffer.from(signatureHex, 'hex');
  if (expected.length !== actual.length) return false;
  return crypto.timingSafeEqual(expected, actual);
}

export async function handlePaymentWebhook(
  { webhookRepo, webhookSecret, clock },
  { rawBody, signatureHex }
) {
  if (!verifyHmacSignature({ rawBody, signatureHex, secret: webhookSecret })) {
    return { status: 401, body: { error: 'Invalid webhook signature' } };
  }

  const event = JSON.parse(rawBody.toString('utf8'));
  const now = clock.now();

  return webhookRepo.inTransaction(async (tx) => {
    // 1. Inbox deduplication: 1 statement, 0 prior SELECT
    const claimed = await tx.claimInboxMessage({
      provider: 'gateway',
      messageId: event.id,
      receivedAt: now,
    });

    if (!claimed) {
      return { status: 200, body: { status: 'already_processed' } };
    }

    // 2. Guarded state transition: only PENDING -> PAID or PENDING -> FAILED
    if (event.type === 'payment.succeeded') {
      const updated = await tx.transitionOrder({
        orderId: event.data.orderId,
        fromStatus: 'PENDING',
        toStatus: 'PAID',
        paidAt: now,
      });

      if (updated) {
        await tx.insertOutbox({
          eventType: 'order.paid',
          payload: { orderId: updated.id, paymentId: event.data.paymentId },
        });
      }
    } else if (event.type === 'payment.failed') {
      await tx.transitionOrder({
        orderId: event.data.orderId,
        fromStatus: 'PENDING',
        toStatus: 'FAILED',
      });
    }

    return { status: 200, body: { status: 'processed' } };
  });
}
```

### Step-by-Step Explanation
1. **Constant-time HMAC check:** `crypto.timingSafeEqual` compares equal-length buffers of the HMAC-SHA256 digest over `rawBody`, rejecting forged payloads before touching the DB.
2. **Inbox deduplication:** `claimInboxMessage` runs `INSERT INTO inbox_messages ... ON CONFLICT DO NOTHING RETURNING message_id`. Duplicate deliveries return `200 OK` immediately so the provider stops retrying.
3. **Guarded state transition:** `WHERE id = $1 AND status = 'PENDING'` ensures a late `payment.failed` webhook cannot regress a `PAID` order, and a duplicate `payment.succeeded` cannot emit `order.paid` twice.
4. **Same-TX Outbox:** Fulfillment and receipt emails are written to `outbox` inside the same transaction so the webhook handler returns `200 OK` in milliseconds.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant G as Payment Gateway
    participant D as Primary DB
    participant R as Reconciler

    B->>A: POST /checkout (orderId=77)
    A->>G: Create PaymentIntent (Idempotency-Key: 77) [Outside DB TX]
    G-->>A: clientSecret
    A-->>B: 200 { clientSecret }
    B->>G: Confirm card payment

    G->>A: POST /webhooks/payments (evt_1, payment.succeeded)
    A->>A: Verify HMAC-SHA256 (timingSafeEqual)
    A->>D: TX: INSERT inbox_messages(evt_1) ON CONFLICT DO NOTHING
    A->>D: TX: UPDATE orders SET status='PAID' WHERE id=77 AND status='PENDING'
    A->>D: TX: INSERT outbox('order.paid')
    D-->>A: Committed
    A-->>G: 200 OK

    Note over G,A: Duplicate webhook evt_1 arrives
    G->>A: POST /webhooks/payments (evt_1)
    A->>D: TX: INSERT inbox_messages(evt_1) -> 0 rows
    A-->>G: 200 OK (Deduplicated)

    Note over R,G: Fallback for lost webhooks
    R->>D: SELECT orders WHERE status='PENDING' AND age > 10m
    R->>G: GET /payment_intents?order=77
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE inbox_messages (
    provider    TEXT NOT NULL,
    message_id  TEXT NOT NULL,
    received_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (provider, message_id)
);
```

```sql
-- 1. Claim webhook event
INSERT INTO inbox_messages (provider, message_id)
VALUES ($1, $2)
ON CONFLICT (provider, message_id) DO NOTHING
RETURNING message_id;

-- 2. Guarded state transition
UPDATE orders
SET status = 'PAID',
    paid_at = NOW()
WHERE id = $1
  AND status = 'PENDING'
RETURNING id;
```

---

## 8. Trace Tables (Naive vs Fixed)

**Naive (Out-of-Order + Duplicate Webhooks):**

| Step | Event Arriving | `orders.status` | Side Effects | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `payment.succeeded` (`evt_1`) | `'PENDING'` -> `'PAID'` | Receipt #1 sent | OK |
| 2 | `payment.succeeded` (`evt_1` retry) | `'PAID'` -> `'PAID'` | **Receipt #2 sent!** | Duplicate effect |
| 3 | Delayed `payment.failed` (`evt_0`) | **`'PAID'` -> `'FAILED'`** | Order corrupted | **Paid order marked FAILED!** |

**Fixed (Inbox + `WHERE status = 'PENDING'`):**

| Step | Event Arriving | `inbox_messages` | `orders.status` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `payment.succeeded` (`evt_1`) | `[evt_1]` inserted | `'PENDING'` -> `'PAID'` | 1 `'order.paid'` outbox row; `200 OK` |
| 2 | `payment.succeeded` (`evt_1` retry) | Conflict (`0` rows) | `'PAID'` (untouched) | `200 OK` (no-op) |
| 3 | Delayed `payment.failed` (`evt_0`) | `[evt_1, evt_0]` inserted | `WHERE status='PENDING'` -> `0` rows | **Order stays `'PAID'`; `200 OK`** |

---

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** Multiple unguarded queries + blocking email/fulfillment HTTP calls.
- **Fixed round trips:** **1 ACID transaction** (Inbox `INSERT` + Order `UPDATE` + Outbox `INSERT`) on 1 DB connection.
- **Locking / Isolation:** Unique PK lock on `inbox_messages(provider, message_id)` + row lock on `orders(id)` under `READ COMMITTED`.

---

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Webhook lost or delayed > 10m** | Order stays `'PENDING'` | Reconciliation job polls gateway for `PENDING` orders older than 10 minutes |
| **User cancels order before webhook arrives** | `orders.status` is `'CANCELLED'`, then `payment.succeeded` arrives | `WHERE status = 'PENDING'` returns 0 rows; log alert or trigger automatic refund via Outbox |
| **JSON body middleware alters whitespace** | HMAC signature check fails | Configure HTTP router to preserve raw `Buffer` on `/webhooks/*` |
| **Slow fulfillment blocks webhook** | Provider times out (> 5s) and retries | Never run fulfillment inline; write to `outbox` and return `200 OK` immediately |

---

## 11. Security & Privacy Notes

- **Raw body HMAC + replay window:** Always verify the signature on raw bytes using `timingSafeEqual` and reject timestamps older than 5 minutes.
- **Amount & currency check:** Verify `event.data.amount === order.totalCents` and `event.data.currency === order.currency` before transitioning to `'PAID'`.

---

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT INTO inbox_messages ... ON CONFLICT DO NOTHING RETURNING` + `UPDATE orders ... WHERE status = 'PENDING'` | Single ACID TX |
| **MySQL** | `INSERT IGNORE INTO inbox_messages` (check `affectedRows === 1`) + `UPDATE orders ... WHERE id = ? AND status = 'PENDING'` | Same `InnoDB` TX |
| **SQLite** | `BEGIN IMMEDIATE` + `INSERT ... ON CONFLICT DO NOTHING RETURNING` + `UPDATE ... WHERE status = 'PENDING'` | Single-writer serialization |
| **MongoDB** | Multi-doc TX: `insertOne` on `inbox` (catch `E11000`) + `findOneAndUpdate({ _id, status: 'PENDING' }, { $set: { status: 'PAID' } })` | Requires replica set |
| **DynamoDB** | `TransactWriteItems`: `Put` inbox (`attribute_not_exists`) + `Update` order (`#status = :pending`) | Atomic across items |
| **Redis** | `SET inbox:<id> 1 NX EX 604800` | Not transactional with SQL `orders`; keep `inbox_messages` in SQL |

---

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Invalid HMAC | Tampered body or wrong signature | `401 Unauthorized`, 0 DB writes |
| Happy path | Valid `payment.succeeded` for `PENDING` order | `200 OK`, `inbox_messages` row, `status = 'PAID'`, 1 `outbox` row |
| Duplicate webhook | Same `message_id` sent twice concurrently | Both return `200 OK`, exactly 1 `outbox` row |
| Out-of-order `failed` after `PAID` | Order already `'PAID'`, `payment.failed` arrives | `200 OK`, order remains `'PAID'` |

---

## 14. When NOT to Use It

- **Synchronous internal RPCs with no webhooks:** If you control both caller and callee synchronously, use standard `Idempotency-Key` ([Flow 06](./06-create-order-with-idempotency.md)) rather than an Inbox + Reconciliation loop.

---

## 15. Related Patterns

- [Inbox Table for Exactly-Once Effects](../data-access/03-consume-and-claim/04-inbox-table-for-exactly-once-effects.md)
- [State Transitions in One Statement](../data-access/02-update/02-state-transitions-in-one-statement.md)
- [Receiving Webhooks](../api-patterns/02-integrations/00-receiving-webhooks.md)
- [Locks Held Across Network Calls](../anti-patterns-and-decisions/08-locks-held-across-network-calls.md)
- [Flow 06: Create Order with Idempotency](./06-create-order-with-idempotency.md)

---

## 16. Interview Questions

<details>
<summary>1. Why do we need both an `inbox_messages` table AND `WHERE status = 'PENDING'` on `orders`?</summary>
`inbox_messages` deduplicates exact retries of the same `message_id` (so we don't re-process `evt_1`), while `WHERE status = 'PENDING'` enforces the state machine against *different* events arriving out of order (like `payment.failed` arriving after `payment.succeeded`).
</details>

<details>
<summary>2. Why should you verify the HMAC signature against the raw request buffer instead of `JSON.stringify(req.body)`?</summary>
Re-serializing parsed JSON can change key ordering, whitespace, or number formatting, causing the HMAC digest to differ from the provider's signature.
</details>

<details>
<summary>3. How do you handle a webhook that never arrives due to a network outage?</summary>
Run a periodic reconciliation job that finds `orders` stuck in `'PENDING'` past a threshold (e.g., 10 minutes) and queries the payment gateway's API directly to sync the final state.
</details>

---

## 17. Exercises

<details>
<summary>Exercise 1: Add amount & currency verification inside the webhook transaction</summary>

```sql
UPDATE orders
SET status = 'PAID', paid_at = NOW()
WHERE id = $1
  AND status = 'PENDING'
  AND total_cents = $2
  AND currency = $3
RETURNING id;
-- If 0 rows when order exists, flag for manual fraud/mismatch review.
```
</details>

---

## 18. Summary

- Call payment gateways **outside** DB transactions using `Idempotency-Key: orderId`.
- Verify webhook HMAC-SHA256 signatures in constant time on raw bytes before touching the DB.
- Combine `inbox_messages`, `WHERE status = 'PENDING'`, and `outbox` in **1 ACID transaction**, then return `200 OK` fast.
- Run a reconciliation sweep for stuck `PENDING` orders.

---

## 19. Further Reading

- [Stripe: Best Practices for Webhooks](https://docs.stripe.com/webhooks/best-practices)
- [Node.js `crypto.timingSafeEqual`](https://nodejs.org/api/crypto.html#cryptotimingsafeequala-b)

---

**Navigation:** [Previous: Create Order with Idempotency](./06-create-order-with-idempotency.md) | [Section Index](./README.md) | [Next: Seat or Slot Booking](./08-seat-or-slot-booking.md)
