# Idempotent Webhooks

> **Intent:** Verify the webhook's HMAC signature in constant time, deduplicate `event_id` via `inbox_messages` inside an ACID transaction, guard against out-of-order events, and return `200 OK` immediately.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [At-Least-Once Delivery and Duplicates](../00-foundations/02-at-least-once-and-duplicates.md), [Ordering and Clock Pitfalls](../00-foundations/03-ordering-and-clock-pitfalls.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite) |
| **Estimated Time** | 25–35 min |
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

Third-party webhook providers (Stripe, GitHub, Shopify, Twilio) deliver events **at-least-once** and often **out of order**:
- **Duplicate deliveries:** If your endpoint takes longer than the provider's 5-second timeout (e.g., because you send a receipt email inline) or a `200 OK` drops, the provider retries the same `event_id` for up to 72 hours.
- **Out-of-order deliveries:** `payment.succeeded` (`seq: 2`) can arrive 200ms *before* `payment.created` (`seq: 1`). If `payment.created` blindly sets `status = 'PENDING'`, it overwrites `'PAID'` back to `'PENDING'`.
- **Unauthenticated spoofing:** An attacker who discovers your `/webhooks/stripe` URL can POST fake `payment.succeeded` payloads—or replay old captured payloads—unless HMAC signatures and timestamps are verified first.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive webhook handler: no HMAC check, no inbox dedupe, inline slow work, blind state overwrite
export async function naiveWebhookHandler(db, mailer, req) {
  const event = req.body;

  // Bug 1: Blind overwrite regresses PAID -> PENDING if events arrive out of order
  if (event.type === 'payment.created') {
    await db.query('UPDATE payments SET status = $2 WHERE id = $1', [event.paymentId, 'PENDING']);
  } else if (event.type === 'payment.succeeded') {
    await db.query('UPDATE payments SET status = $2 WHERE id = $1', [event.paymentId, 'PAID']);
    await mailer.sendReceipt(event.email); // Bug 2: Slow email causes 5s webhook timeout -> retries!
  }

  return { status: 200 };
}
```

**Why it fails:**
1. **No signature verification:** Anyone on the internet can forge a `payment.succeeded` event.
2. **Timeout retry storm:** Calling `mailer.sendReceipt()` synchronously before returning `200 OK` causes timeouts, triggering provider retries and duplicate emails.
3. **Out-of-order regression:** A delayed `payment.created` overwrites `PAID` back to `PENDING`.

## 3. Forces and Constraints

- **Fast `200 OK` budget:** Webhook providers expect `2xx` within 2–5 seconds; heavy work (emails, PDFs, downstream APIs) must be offloaded to an async worker/outbox after persisting the event.
- **Signature over raw bytes:** HMAC verification must hash the **raw request body bytes** (not re-serialized `JSON.stringify(req.body)`), using constant-time comparison (`crypto.timingSafeEqual`).
- **Verify before `inbox_messages`:** Never insert `event_id` into `inbox_messages` before verifying the HMAC signature, or attackers can poison `inbox_messages` with real event IDs.
- **State-machine / monotonic guard:** `payment.created` must never overwrite `PAID` or `REFUNDED`.

## 4. The Pattern

1. **Verify HMAC + timestamp tolerance** in constant time using the raw body buffer (`401` if invalid).
2. **Begin ACID transaction** and `INSERT INTO inbox_messages (message_id) ON CONFLICT DO NOTHING RETURNING`.
3. **If `0` rows returned:** `COMMIT` and return `200 OK` immediately (duplicate).
4. **If `1` row returned:** Apply a **state-machine / monotonic-sequence guarded** `UPSERT` (and enqueue async follow-up work in an `outbox` table if needed), `COMMIT`, and return `200 OK` immediately.

```mermaid
flowchart TD
    WH["Incoming Webhook<br/>(Raw Body + Signature Header)"] --> Sig{"Constant-Time HMAC<br/>+ Timestamp Valid?"}
    Sig -->|No| Reject["401 Unauthorized"]
    Sig -->|Yes| TX["BEGIN Transaction"]
    TX --> Inbox{"INSERT inbox_messages<br/>ON CONFLICT DO NOTHING"}
    Inbox -->|"0 rows (Duplicate)"| Dup["COMMIT & Return 200 OK"]
    Inbox -->|"1 row (New Event)"| Guard["Guarded State Update / UPSERT<br/>(WHERE rank/seq < new_rank)"]
    Guard --> Commit["COMMIT & Return 200 OK<br/>(Async worker sends emails)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION handleWebhook(rawBody, sigHeader, secret, store)
    IF NOT CALL verifyHmacConstantTime(rawBody, sigHeader, secret) THEN
        RETURN status(401, "Invalid signature")
    END IF

    event = PARSE_JSON(rawBody)

    outcome = CALL store.inTransaction(FUNCTION(tx)
        inserted = CALL tx.insertInbox(event.id, source: "stripe")
        IF NOT inserted THEN RETURN "DUPLICATE"

        // Rank/state-machine guard prevents out-of-order regression
        // PENDING(1) -> PAID(2) -> REFUNDED(3)
        CALL tx.applyPaymentEventGuarded(event.paymentId, event.type, event.seq)
        RETURN "PROCESSED"
    END FUNCTION)

    RETURN status(200, { received: true, outcome })
END FUNCTION
```

### Clean JavaScript Implementation

```js
import { createHmac, timingSafeEqual } from 'node:crypto';

const STATUS_RANK = {
  PENDING: 1,
  PAID: 2,
  FAILED: 2,
  REFUNDED: 3,
};

export function verifyWebhookSignature({ rawBody, signatureHex, timestampSec, secret, toleranceSec = 300 }) {
  const nowSec = Math.floor(Date.now() / 1000);
  if (Math.abs(nowSec - Number(timestampSec)) > toleranceSec) {
    return false;
  }

  const signedPayload = `${timestampSec}.${rawBody.toString('utf8')}`;
  const expectedHex = createHmac('sha256', secret).update(signedPayload).digest('hex');

  const expectedBuf = Buffer.from(expectedHex, 'hex');
  const actualBuf = Buffer.from(signatureHex, 'hex');
  if (expectedBuf.length !== actualBuf.length) return false;

  return timingSafeEqual(expectedBuf, actualBuf);
}

export class PostgresWebhookStore {
  constructor(pool) {
    this.pool = pool;
  }

  async ingestPaymentWebhook(event) {
    const nextStatus = event.type === 'payment.succeeded' ? 'PAID'
      : event.type === 'payment.refunded' ? 'REFUNDED'
      : 'PENDING';
    const nextRank = STATUS_RANK[nextStatus];

    const client = await this.pool.connect();
    try {
      await client.query('BEGIN');

      // 1. Deduplicate by provider event_id
      const inbox = await client.query(
        `INSERT INTO inbox_messages (message_id, source)
         VALUES ($1, $2)
         ON CONFLICT (message_id) DO NOTHING
         RETURNING message_id`,
        [event.id, 'payments-webhook']
      );

      if (inbox.rowCount === 0) {
        await client.query('COMMIT');
        return { outcome: 'DUPLICATE' };
      }

      // 2. Out-of-order safe UPSERT using monotonic status_rank
      await client.query(
        `INSERT INTO payments (id, status, status_rank, updated_at)
         VALUES ($1, $2, $3, NOW())
         ON CONFLICT (id) DO UPDATE
           SET status = EXCLUDED.status,
               status_rank = EXCLUDED.status_rank,
               updated_at = NOW()
           WHERE payments.status_rank < EXCLUDED.status_rank`,
        [event.paymentId, nextStatus, nextRank]
      );

      // 3. Enqueue async receipt email in outbox (fast, transactional)
      if (nextStatus === 'PAID') {
        await client.query(
          `INSERT INTO outbox_events (aggregate_id, event_type, payload)
           VALUES ($1, 'SEND_RECEIPT_EMAIL', $2)`,
          [event.paymentId, JSON.stringify({ paymentId: event.paymentId, email: event.email })]
        );
      }

      await client.query('COMMIT');
      return { outcome: 'PROCESSED' };
    } catch (err) {
      await client.query('ROLLBACK');
      throw err;
    } finally {
      client.release();
    }
  }
}

export async function webhookEndpointHandler(store, secret, { rawBody, signatureHex, timestampSec }) {
  const valid = verifyWebhookSignature({ rawBody, signatureHex, timestampSec, secret });
  if (!valid) {
    return { status: 401, body: { error: 'Invalid webhook signature' } };
  }

  const event = JSON.parse(rawBody.toString('utf8'));
  const result = await store.ingestPaymentWebhook(event);
  return { status: 200, body: { received: true, ...result } };
}
```

### Step-by-Step Explanation

1. **Constant-time HMAC + replay window (`verifyWebhookSignature`):** Checks `timestampSec` is within ±5 minutes (`toleranceSec = 300`) and compares HMAC-SHA256 digests with `timingSafeEqual` to prevent timing attacks.
2. **Inbox deduplication (`inbox_messages`):** Ensures a retried `event.id` never triggers a second `outbox_events` email or state change.
3. **Out-of-order `UPSERT` (`WHERE payments.status_rank < EXCLUDED.status_rank`):** If `payment.succeeded` (`rank 2`) arrives before `payment.created` (`rank 1`), it inserts the row as `PAID (2)`. When `payment.created` arrives later, `2 < 1` is false, so `PAID` is preserved!
4. **Immediate `200 OK`:** Writing to `outbox_events` takes ~1ms instead of waiting on an SMTP server, preventing webhook timeouts.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant P as Payment Provider
    participant API as Webhook Endpoint
    participant DB as PostgreSQL

    Note over P: Network reorders payment.succeeded before payment.created
    P->>API: POST /webhooks (evt_2: payment.succeeded)
    API->>API: Verify HMAC (constant-time)
    API->>DB: BEGIN + INSERT inbox(evt_2) + UPSERT payments(PAID, rank=2) + INSERT outbox + COMMIT
    API-->>P: 200 OK

    P->>API: POST /webhooks (evt_1: payment.created, late)
    API->>API: Verify HMAC
    API->>DB: BEGIN + INSERT inbox(evt_1) + UPSERT payments(PENDING, rank=1 WHERE rank < 1 -> 0 rows) + COMMIT
    API-->>P: 200 OK (State stays PAID!)

    P->>API: POST /webhooks (evt_2 retry)
    API->>DB: INSERT inbox(evt_2) -> 0 rows (DUPLICATE)
    API-->>P: 200 OK (No duplicate outbox email!)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE inbox_messages (
    message_id  TEXT PRIMARY KEY,
    source      TEXT NOT NULL,
    received_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE payments (
    id          TEXT PRIMARY KEY,
    status      TEXT NOT NULL,
    status_rank INT NOT NULL,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE outbox_events (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    aggregate_id TEXT NOT NULL,
    event_type   TEXT NOT NULL,
    payload      JSONB NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ NULL
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (No Inbox + Blind `UPDATE`):**
| Step | Webhook Event | `payments.status` | Emails Sent | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `evt_2: payment.succeeded` | `PAID` | 1 | `sendReceipt` takes 6s → provider times out |
| 2 | `evt_1: payment.created` (late) | `PAID → PENDING` | 1 | **State regressed!** |
| 3 | `evt_2` retry | `PAID` | **2** | **Duplicate email sent!** |

**Fixed (HMAC + Inbox + Rank Guard + Outbox):**
| Step | Webhook Event | `inbox_messages` | `payments.status` | Outbox Rows |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `evt_2: payment.succeeded` | `{evt_2}` | `PAID (rank 2)` | 1 |
| 2 | `evt_1: payment.created` (late) | `{evt_2, evt_1}` | `PAID (rank 2)` | 1 (`2 < 1` false) |
| 3 | `evt_2` retry | `{evt_2, evt_1}` | `PAID (rank 2)` | **1 (Duplicate ignored, 200 OK)** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 1–2 DB + external SMTP call inside HTTP request.
- **Fixed round trips:** 4 statements in 1 SQL transaction (`BEGIN`, `INSERT inbox`, `UPSERT payments`, `INSERT outbox`, `COMMIT`).
- **Locking / Isolation:** Primary key locks on `inbox_messages(message_id)` and `payments(id)` under `READ COMMITTED`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **JSON middleware mutates `req.body` before HMAC check** | Re-stringifying JSON changes whitespace/key order; HMAC fails | Mount raw-body parser (`express.raw({ type: 'application/json' })`) on webhook route |
| **Secret rotation** | Provider sends new signature while old secret is still configured | Support verifying against `[currentSecret, previousSecret]` during rotation window |
| **Provider doesn't send `event_seq`** | Only `event.type` and `created` timestamp exist | Use monotonic `STATUS_RANK` state-machine guard as shown above |

## 11. Security & Privacy Notes

- **Constant-time comparison:** Always use `crypto.timingSafeEqual` (never `===`) to prevent byte-by-byte timing side-channel attacks on the HMAC digest.
- **Replay window (`toleranceSec`):** Reject timestamps older than 5 minutes so captured webhook requests cannot be replayed days later after `inbox_messages` retention expires.
- **Verify signature *before* DB writes:** Prevents unauthenticated attackers from filling `inbox_messages` or causing DB load.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT DO NOTHING` + `UPSERT ... WHERE status_rank < EXCLUDED.status_rank` | Native transactional outbox support |
| **MySQL (InnoDB)** | `INSERT IGNORE` + `INSERT ... ON DUPLICATE KEY UPDATE status = IF(status_rank < VALUES(status_rank), VALUES(status), status)` | Use `IF(...)` in `ON DUPLICATE KEY UPDATE` |
| **SQLite** | `INSERT OR IGNORE` + `ON CONFLICT(id) DO UPDATE ... WHERE payments.status_rank < excluded.status_rank` | Same syntax as PostgreSQL |
| **MongoDB** | `session.withTransaction()` with `inbox` insert + `updateOne({ _id, statusRank: { $lt: nextRank } }, ...)` | Use `upsert: true` carefully with `$lt` (duplicate key on insert if existing rank `>= nextRank`) |
| **DynamoDB** | `TransactWriteItems` (`Put` inbox `attribute_not_exists` + `Update` payment `statusRank < :nextRank`) | Note `UpdateItem` fails if `statusRank` doesn't exist yet unless initialized or handled |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Invalid HMAC | Tamper 1 byte in raw body | `401 Unauthorized`; nothing in `inbox_messages` |
| Expired timestamp | `timestampSec` 10 minutes old | `401 Unauthorized` |
| Out-of-order delivery | Send `payment.succeeded`, then `payment.created` | Both `200 OK`; final `payments.status` is `PAID` |
| Duplicate delivery | Send `payment.succeeded` twice with same `event.id` | Both `200 OK`; only 1 `outbox_events` row created |

## 14. When NOT to Use It

- **Internal synchronous RPCs:** Internal service-to-service calls where you control the caller should use `Idempotency-Key` directly rather than webhook-style async ingestion.
- **Idempotent polling / pull APIs:** If you fetch latest state from the provider on a schedule, you only need `WHERE status_rank < $nextRank` without an `inbox_messages` table.

## 15. Related Patterns

- [At-Least-Once Delivery and Duplicates](../00-foundations/02-at-least-once-and-duplicates.md)
- [Ordering and Clock Pitfalls](../00-foundations/03-ordering-and-clock-pitfalls.md)
- [Idempotent Consumers](./05-idempotent-consumers.md)
- [Outbox and Inbox](../04-workflows/01-outbox-and-inbox.md)
- [State Machines for Orders and Payments](../04-workflows/03-state-machines-for-orders-and-payments.md)

## 16. Interview Questions

<details>
<summary>1. Why must HMAC verification happen on the raw request bytes *before* `JSON.parse` or `inbox_messages` insertion?</summary>
Parsing and re-stringifying JSON can alter whitespace, key order, or number formatting (e.g., `10.0` → `10`), invalidating the HMAC. Verifying *before* `inbox_messages` ensures unauthenticated attackers cannot pre-insert real `event_id`s to block legitimate webhooks.
</details>

<details>
<summary>2. How do you handle `payment.succeeded` arriving before `payment.created`?</summary>
Use a monotonic state rank (`PENDING = 1, PAID = 2, REFUNDED = 3`) or `event_seq` inside an `UPSERT` guarded by `WHERE payments.status_rank < EXCLUDED.status_rank`. When `payment.created` (`rank 1`) arrives late, it sees `rank 2` and leaves `PAID` intact.
</details>

<details>
<summary>3. Why return `200 OK` immediately after persisting to `inbox_messages` + `outbox_events` instead of sending emails inline?</summary>
Webhook providers enforce strict 2–5 second HTTP timeouts. Slow downstream calls (SMTP, PDF generation) cause timeouts and trigger retry storms. Persisting to `outbox_events` inside the same ACID transaction takes ~1ms and lets an async worker handle the email reliably.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add webhook secret rotation support to `verifyWebhookSignature`</summary>
During a 24-hour key rotation, a provider may sign events with either `primarySecret` or `secondarySecret`. Update the verification pseudocode to support zero-downtime rotation.

```pseudo
FUNCTION verifyWithRotation(rawBody, signatureHex, timestampSec, secretsList)
    IF ABS(NOW_SEC() - timestampSec) > 300 THEN RETURN false

    FOR EACH secret IN secretsList
        IF verifySingleHmacConstantTime(rawBody, signatureHex, timestampSec, secret) THEN
            RETURN true
        END IF
    END FOR
    RETURN false
END FUNCTION
```
</details>

## 18. Summary

- Verify the webhook's HMAC signature in **constant time** over **raw body bytes** (with a timestamp tolerance window) *before* touching the database.
- Insert `event_id` into `inbox_messages` (`ON CONFLICT DO NOTHING`) inside the **same ACID transaction** as your business `UPSERT`.
- Protect against out-of-order webhooks with a monotonic `status_rank` or `event_seq` guard, and return `200 OK` immediately after committing.

## 19. Further Reading

- [Stripe Documentation: Check Webhook Signatures](https://docs.stripe.com/webhooks/signature)
- [GitHub Docs: Validating Webhook Deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)
- [Node.js Crypto: `timingSafeEqual`](https://nodejs.org/api/crypto.html#cryptotimingsafeequala-b)

---

**Navigation:** [Previous: Storing and Replaying Responses](./03-storing-and-replaying-responses.md) | [Section Index](./README.md) | [Next: Idempotent Consumers](./05-idempotent-consumers.md)
