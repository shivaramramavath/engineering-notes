# Job Idempotency

> **Intent:** Attach a deterministic `jobId` / `messageId` to every job and guard side effects with `inbox_messages` or conditional `UPDATE`s so retries and visibility-timeout redeliveries never duplicate emails, charges, or state mutations.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Queues & Workers |
| **Prerequisites** | Delivery Guarantees, Enqueue via Outbox |
| **Datastores** | PostgreSQL, External APIs (Stripe/SMTP) |
| **Estimated Time** | 25 minutes |
| **Status** | Complete |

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
- [11. Security & Privacy Notes](#11-security-and-privacy-notes)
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

In an at-least-once queue, a job *will* occasionally be executed more than once:
- A worker finishes sending an email or charging a card, then crashes before calling `ACK`.
- A slow job exceeds its visibility timeout (`leaseDuration`), so a second worker starts the same job concurrently.
- An outbox relay republishes a message after a network timeout.

If the job handler is not idempotent, every redelivery sends duplicate emails, double-bills customers, or corrupts counters.

---

## 2. The Naive Approach (and Why It Fails)

```js
// Naive job handler: non-idempotent side effects + random UUID on retry
async function handleChargeJobNaive(db, stripe, job) {
  // No inbox check, no conditional UPDATE, no Stripe idempotencyKey!
  await stripe.charges.create({
    amount: job.payload.amountCents,
    currency: 'usd',
    customer: job.payload.customerId,
  });

  await db.query(
    'UPDATE invoices SET paid_cents = paid_cents + $1 WHERE id = $2',
    [job.payload.amountCents, job.payload.invoiceId]
  );
}
```

### Why It Fails
1. **Double-billing:** If `stripe.charges.create` succeeds and `db.query` times out, the retry creates a *second* Stripe charge.
2. **Corrupted DB state:** `paid_cents = paid_cents + $1` is non-idempotent; running it twice doubles the paid amount.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **Deterministic `jobId`** | Using `crypto.randomUUID()` on re-enqueue defeats deduplication; the ID must derive from the business event (e.g., `invoice:${id}:charge`). |
| **Local DB vs External API** | Local SQL writes can be guarded atomically via `inbox_messages` or `WHERE status = 'pending'`; external APIs require forwarding `idempotencyKey`. |
| **Concurrency** | Two workers running the same job simultaneously must serialize on the DB lock/unique constraint rather than both passing a `SELECT` check. |

---

## 4. The Pattern

Make every job idempotent using three complementary techniques:
1. **Deterministic `jobId` / `messageId`:** Derived from the domain action (`invoice:42:receipt`).
2. **DB-level deduplication:** Either insert into `inbox_messages (message_id)` inside the same SQL transaction, or use a **conditional `UPDATE`** (`WHERE status = 'unpaid'`).
3. **External API idempotency key:** Pass `jobId` as the `Idempotency-Key` header to payment/email providers, and record completion in SQL.

```mermaid
flowchart TD
    Job["Worker Receives Job<br/>(jobId = 'invoice:42:charge')"] --> Ext["Call External API with<br/>Idempotency-Key: jobId"]
    Ext --> Tx["BEGIN SQL Transaction"]
    Tx --> Guard["INSERT INTO inbox_messages (jobId)<br/>ON CONFLICT DO NOTHING<br/>(or Conditional UPDATE WHERE status='unpaid')"]
    Guard --> Applied{"First Time?"}
    Applied -->|Yes| Mutate["Apply State Transition + COMMIT"]
    Applied -->|No| Skip["Skip Mutation + COMMIT"]
    Mutate --> Ack["ACK Job"]
    Skip --> Ack
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION process_invoice_charge(db, stripe, job):
    // 1. Fast-path check if already completed
    IF EXISTS(SELECT 1 FROM inbox_messages WHERE message_id = job.id):
        RETURN "already_processed"

    // 2. External call with deterministic idempotency key
    charge = stripe.createCharge(
        amount = job.payload.amountCents,
        customer = job.payload.customerId,
        idempotencyKey = job.id
    )

    // 3. Atomic DB update + inbox record
    BEGIN TRANSACTION
        inserted = INSERT INTO inbox_messages (message_id) VALUES (job.id) ON CONFLICT DO NOTHING
        IF inserted == 1:
            UPDATE invoices
            SET status = 'paid', charge_id = charge.id
            WHERE id = job.payload.invoiceId AND status = 'unpaid'
    COMMIT TRANSACTION
```

### Clean JavaScript Implementation

```js
/**
 * Idempotently charges an invoice and marks it paid.
 * Safe against visibility-timeout redeliveries and concurrent workers.
 */
async function processInvoiceCharge({ db, stripe, job }) {
  const { id: jobId, payload } = job;
  const { invoiceId, customerId, amountCents } = payload;

  // 1. Optional fast-path check to avoid unnecessary external API calls
  const existing = await db.query(
    'SELECT 1 FROM inbox_messages WHERE message_id = $1',
    [jobId]
  );
  if (existing.rowCount > 0) {
    return { status: 'already_processed' };
  }

  // 2. External side effect guarded by provider Idempotency-Key
  const charge = await stripe.charges.create(
    { amount: amountCents, currency: 'usd', customer: customerId },
    { idempotencyKey: jobId }
  );

  // 3. Atomic DB transition guarded by inbox_messages + conditional UPDATE
  const client = await db.connect();
  try {
    await client.query('BEGIN');

    const inboxRes = await client.query(
      `INSERT INTO inbox_messages (message_id, event_type)
       VALUES ($1, 'invoice.charge')
       ON CONFLICT (message_id) DO NOTHING
       RETURNING message_id`,
      [jobId]
    );

    if (inboxRes.rowCount === 0) {
      await client.query('COMMIT');
      return { status: 'duplicate_skipped' };
    }

    await client.query(
      `UPDATE invoices
       SET status = 'paid',
           paid_cents = $1,
           external_charge_id = $2,
           paid_at = now()
       WHERE id = $3 AND status = 'unpaid'`,
      [amountCents, charge.id, invoiceId]
    );

    await client.query('COMMIT');
    return { status: 'processed', chargeId: charge.id };
  } catch (err) {
    await client.query('ROLLBACK').catch(() => {});
    throw err;
  } finally {
    client.release();
  }
}
```

### Step-by-Step Explanation
1. **Deterministic `jobId`:** When enqueuing, set `jobId = 'invoice:' + invoiceId + ':charge'`. Every retry uses the exact same `jobId`.
2. **Stripe `idempotencyKey`:** Even if two workers race past step 1 simultaneously, Stripe returns the cached `charge` object for the second call instead of charging the card twice.
3. **`inbox_messages` + conditional `UPDATE`:** Setting `paid_cents = $1` (absolute value) with `WHERE status = 'unpaid'` guarantees the invoice cannot be double-credited even if `inbox_messages` were bypassed.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant W1 as Worker 1
    participant W2 as Worker 2 (Visibility Timeout)
    participant Stripe as Payment API
    participant DB as SQL DB (inbox + invoices)

    W1->>Stripe: charges.create(idempotencyKey="invoice:42:charge")
    Stripe-->>W1: ch_abc (Charged $50)
    Note over W1: W1 stalls before DB commit; lease expires

    W2->>Stripe: charges.create(idempotencyKey="invoice:42:charge")
    Stripe-->>W2: ch_abc (Cached result, NO 2nd charge!)
    W2->>DB: BEGIN + INSERT inbox("invoice:42:charge") + UPDATE invoices='paid' + COMMIT
    W2-->>W2: ACK job

    W1->>DB: BEGIN + INSERT inbox("invoice:42:charge") -> 0 rows (conflict)
    W1->>DB: COMMIT (no-op)
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE inbox_messages (
    message_id   TEXT PRIMARY KEY,
    event_type   TEXT NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE invoices (
    id                 BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    status             TEXT NOT NULL DEFAULT 'unpaid',
    paid_cents         INT NOT NULL DEFAULT 0,
    external_charge_id TEXT UNIQUE
);
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: Worker 1 charges $50 and stalls before DB update; visibility timeout expires and Worker 2 runs the same job.

| Step | Naive Handler | Idempotent Handler |
| :--- | :--- | :--- |
| Worker 1 Stripe call | Charges $50 (`ch_1`) | Charges $50 (`ch_1`, key=`invoice:42:charge`) |
| Worker 2 Stripe call | Charges **$50 again** (`ch_2` — **double billed!**) | Returns cached `ch_1` (no second charge) |
| Worker 2 DB update | `paid_cents` += 50 (`$50`) | `INSERT inbox` (1 row) + `SET paid_cents = 50` |
| Worker 1 DB update | `paid_cents` += 50 (`$100` — **corrupted!**) | `INSERT inbox` (0 rows) -> skipped (`$50` — **correct!**) |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** 1 optional `SELECT` check + 1 external call + 1 SQL transaction.
- **Locks:** Row lock on `inbox_messages(message_id)` serializes concurrent workers.
- **Consistency Level:** **Effectively-once** state mutation across both Stripe (via `idempotencyKey`) and PostgreSQL (via `inbox_messages`).

---

## 10. Failure Modes & Edge Cases

1. **External API without idempotency support (e.g., raw SMTP):** Claim `inbox_messages` or transition `email_status = 'sending'` *before* calling SMTP so a second worker sees it is already sent/in-progress (trading a tiny crash window for zero duplicate emails).
2. **Intentional re-runs:** If an admin wants to send a *new* notification for the same order, append a sequence/timestamp to the `jobId` (e.g., `order:42:receipt:v2`) so it isn't blocked by the old `inbox_messages` row.

---

## 11. Security & Privacy Notes

- Never derive `jobId` from untrusted user input without scoping it to the tenant/entity; otherwise an attacker could collide with another tenant's `inbox_messages` key and suppress their job.

---

## 12. Datastore Variants

| Datastore | Idempotency Mechanism |
| :--- | :--- |
| **PostgreSQL / MySQL / SQLite** | `inbox_messages` primary key + `ON CONFLICT DO NOTHING` / `INSERT IGNORE` + conditional `UPDATE ... WHERE status = 'pending'`. |
| **Redis** | `SET job_done:<jobId> 1 NX EX 86400` for fast, best-effort deduplication of non-financial jobs. |
| **MongoDB / DynamoDB** | `ConditionExpression: attribute_not_exists(messageId)` in `TransactWriteItems`. |

---

## 13. Test Checklist

- [ ] Running `processInvoiceCharge` twice with the same `jobId` calls `stripe.charges.create` with the same `idempotencyKey` and leaves `paid_cents = amountCents` (not `2 * amountCents`).
- [ ] Running two workers concurrently with the same `jobId` results in only one applying the DB update.
- [ ] Changing `UPDATE` from relative (`+ $1`) to absolute (`= $1`) with `WHERE status = 'unpaid'` passes even if `inbox_messages` is purged.

---

## 14. When NOT to Use It

- **Purely idempotent overwrites:** `SET user_profile_cache = $1` or `DELETE FROM temp_tokens WHERE id = $1` are naturally idempotent and don't need an `inbox_messages` table.

---

## 15. Related Patterns

- [Delivery Guarantees](../00-foundations/01-delivery-guarantees.md)
- [Enqueue via Outbox](./00-enqueue-via-outbox.md)
- [Graceful Shutdown and Visibility Timeouts](./08-graceful-shutdown-and-visibility-timeouts.md)

---

## 16. Interview Questions

1. **Why is `UPDATE accounts SET balance = balance + 50` dangerous in a job handler, and how do you fix it?**
   <details><summary>Answer</summary>Relative increments are not idempotent—if the job runs twice, $100 is added instead of $50. Fix it by deduplicating inside the same transaction via an `inbox_messages` table keyed on deterministic `jobId` (or recording a unique `ledger_entry` row).</details>

2. **How do you make a job idempotent when it calls a third-party API like Stripe AND updates PostgreSQL?**
   <details><summary>Answer</summary>Pass the deterministic `jobId` as Stripe's `Idempotency-Key` so Stripe won't double-charge on retries, and wrap the PostgreSQL update with an `inbox_messages` insert (or conditional `UPDATE`) in one transaction.</details>

3. **What goes wrong if you generate `jobId = uuid()` inside the retry loop?**
   <details><summary>Answer</summary>Each retry gets a brand-new `jobId`, completely bypassing both `inbox_messages` and the external provider's `Idempotency-Key` cache.</details>

---

## 17. Exercises

1. Refactor an email-sending job handler to use a deterministic `jobId` (`user:${userId}:welcome`) and an `inbox_messages` check.
2. Add a `UNIQUE (external_charge_id)` constraint to `invoices` and write a concurrency test firing two `processInvoiceCharge` calls in `Promise.all`.

---

## 18. Summary

Every job must carry a deterministic `jobId`. Guard local database mutations with `inbox_messages` or conditional `UPDATE`s, and forward `jobId` as `Idempotency-Key` to external APIs so retries never cause duplicate side effects.

---

## 19. Further Reading

- Stripe Engineering — *Designing Robust and Predictable APIs with Idempotency*
- *Designing Data-Intensive Applications* — Chapter 11: Idempotence

---

**Navigation:** [Previous: Poison Messages](./03-poison-messages.md) | [Section Index](./README.md) | [Next: Priority and Fairness](./05-priority-and-fairness.md)
