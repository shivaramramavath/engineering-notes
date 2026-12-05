# Delivery Guarantees

> **Intent:** Choose and implement the right message delivery guarantee—At-Most-Once, At-Least-Once, or Effectively-Once—by pairing broker acknowledgements with idempotent consumers.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Foundations |
| **Prerequisites** | Message queues, SQL transactions, unique constraints |
| **Datastores** | PostgreSQL, Redis / Message Broker |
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

In distributed systems, networks drop packets, workers crash mid-job, and acknowledgements (`ACK`s) get lost in transit. Because a producer or broker cannot distinguish between "the worker crashed before processing" and "the worker finished processing but crashed before sending `ACK`", you must explicitly design for one of three delivery semantics:
1. **At-Most-Once:** Fire-and-forget; messages may be lost on crash, never duplicated.
2. **At-Least-Once:** Broker/Outbox retries until `ACK`ed; messages are never lost, but duplicates are possible.
3. **Effectively-Once (Exactly-Once Processing):** At-least-once delivery combined with an **Idempotent Consumer** (`inbox` table) inside an ACID transaction so side effects happen once.

---

## 2. The Naive Approach (and Why It Fails)

The naive worker pulls a message, immediately `ACK`s it (or uses auto-ack) to keep the queue clean, and then runs business logic—or conversely, runs non-idempotent logic on an at-least-once queue:

```js
// Naive consumer: auto-ACKs before work, OR processes duplicates blindly
async function consumePaymentEvent(broker, db) {
  const msg = await broker.popAndAck('payments'); // Auto-ACK: At-Most-Once!
  await db.query(
    'UPDATE accounts SET balance = balance + $1 WHERE id = $2',
    [msg.amount, msg.accountId]
  );
}
```

### Why It Fails
- **If it auto-ACKs before processing:** A worker crash after `popAndAck` permanently loses the payment credit.
- **If it ACKs after processing without deduplication:** If the worker commits `balance + $1` and crashes *before* sending `ACK`, the broker redelivers the message and credits the account twice.

---

## 3. Forces and Constraints

| Guarantee | Lost Messages? | Duplicate Side Effects? | Complexity | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **At-Most-Once** | Possible | Never | Lowest | Non-critical telemetry, metrics, typing indicators |
| **At-Least-Once** | Never | Possible | Medium | Notifications, cache invalidation (naturally idempotent) |
| **Effectively-Once** | Never | Never (for DB state) | Highest | Billing, ledger entries, inventory, state transitions |

True "exactly-once delivery" over an unreliable network is impossible (Two Generals' Problem). What systems actually achieve is **effectively-once processing**: deliver at-least-once, deduplicate at the consumer.

---

## 4. The Pattern

Choose the guarantee per workload, and for critical state mutations implement **Effectively-Once** by combining:
1. **At-Least-Once Delivery:** Producer persists via Outbox; broker/worker only `ACK`s *after* processing completes.
2. **Idempotent Consumer (`inbox` table):** Inside the same ACID transaction as the business write, insert `message_id` into `inbox_messages` with a `PRIMARY KEY` / `UNIQUE` constraint. If the insert conflicts, skip the side effect and `ACK` the duplicate.

```mermaid
flowchart TD
    Msg["Broker Delivers Message (At-Least-Once)"] --> Begin["BEGIN SQL Transaction"]
    Begin --> Inbox["INSERT INTO inbox_messages (message_id)<br/>ON CONFLICT DO NOTHING"]
    Inbox --> Check{"Row Inserted?"}
    Check -->|No - Duplicate| Rollback["COMMIT/End & ACK Broker"]
    Check -->|Yes - First Time| Mutate["Apply Business Mutation<br/>(e.g., Credit Account)"]
    Mutate --> Commit["COMMIT Transaction"]
    Commit --> Ack["Send ACK to Broker"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION process_effectively_once(message, broker, db):
    BEGIN TRANSACTION
        inserted = EXECUTE "INSERT INTO inbox_messages (message_id, processed_at)
                            VALUES (?, NOW()) ON CONFLICT (message_id) DO NOTHING"
        IF inserted == 0:
            // Already processed by an earlier delivery
            COMMIT TRANSACTION
            broker.ack(message.receipt_handle)
            RETURN

        apply_business_state_change(db, message.payload)
    COMMIT TRANSACTION

    // Only ACK after durable commit
    broker.ack(message.receipt_handle)
```

### Clean JavaScript Implementation

```js
/**
 * Processes an at-least-once message with effectively-once DB semantics
 * using an inbox deduplication table inside the same SQL transaction.
 */
async function handleMessageEffectivelyOnce(db, broker, message) {
  const { messageId, receiptHandle, payload } = message;
  const client = await db.connect();

  try {
    await client.query('BEGIN');

    // 1. Claim the message_id atomically inside the transaction
    const inboxRes = await client.query(
      `INSERT INTO inbox_messages (message_id, event_type)
       VALUES ($1, $2)
       ON CONFLICT (message_id) DO NOTHING
       RETURNING message_id`,
      [messageId, payload.eventType]
    );

    if (inboxRes.rowCount === 0) {
      // Duplicate delivery: do not re-apply mutation, still ACK to clear queue
      await client.query('COMMIT');
      await broker.ack(receiptHandle);
      return { status: 'duplicate_skipped' };
    }

    // 2. Apply the business state change atomically with the inbox record
    await client.query(
      `UPDATE accounts
       SET balance_cents = balance_cents + $1
       WHERE id = $2`,
      [payload.amountCents, payload.accountId]
    );

    await client.query('COMMIT');
  } catch (err) {
    await client.query('ROLLBACK').catch(() => {});
    // Do NOT ack: broker will redeliver after visibility timeout
    throw err;
  } finally {
    client.release();
  }

  // 3. ACK only after DB commit succeeds
  await broker.ack(receiptHandle);
  return { status: 'processed' };
}
```

### Step-by-Step Explanation
1. **`ON CONFLICT DO NOTHING`:** Uses the database's unique index on `message_id` as an atomic deduplication gate. Concurrent deliveries of the same `messageId` serialize on the index lock.
2. **Same transaction boundary:** Because `inbox_messages` and `accounts` commit together, it is impossible to record the message as processed without applying the balance update (or vice versa).
3. **Late `broker.ack()`:** `ACK` happens strictly *after* `COMMIT`. If the worker crashes right before `broker.ack()`, the broker redelivers, `inboxRes.rowCount` is `0`, and the duplicate is safely ignored.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant B as Broker (At-Least-Once)
    participant W as Worker
    participant DB as SQL DB (accounts + inbox)

    B->>W: Deliver msg_123 (Attempt 1)
    W->>DB: BEGIN
    W->>DB: INSERT inbox_messages (msg_123) -> 1 row
    W->>DB: UPDATE accounts (+100)
    W->>DB: COMMIT
    Note over W: Worker crashes before ACK!

    B->>W: Redeliver msg_123 (Attempt 2 after timeout)
    W->>DB: BEGIN
    W->>DB: INSERT inbox_messages (msg_123) ON CONFLICT DO NOTHING -> 0 rows
    W->>DB: COMMIT (no-op)
    W->>B: ACK msg_123
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE inbox_messages (
    message_id   TEXT PRIMARY KEY,
    event_type   TEXT NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Periodic cleanup index so inbox_messages does not grow unboundedly
CREATE INDEX idx_inbox_processed_at ON inbox_messages (processed_at);
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: `msg_123` ("credit $50") is delivered twice because the worker crashed before sending `ACK` on Attempt 1.

| Step | Naive At-Least-Once (No Inbox) | Effectively-Once (Inbox + Transaction) |
| :--- | :--- | :--- |
| Attempt 1: `t=10ms` | `UPDATE accounts +50` (Balance: $150) | `INSERT inbox(msg_123)` (1 row) + `UPDATE accounts +50` -> `COMMIT` (Balance: $150) |
| Attempt 1: `t=12ms` | Worker crashes before `ACK` | Worker crashes before `ACK` |
| Attempt 2: `t=30s` | Broker redelivers `msg_123` | Broker redelivers `msg_123` |
| Attempt 2: `t=30.01s` | `UPDATE accounts +50` (Balance: $200 — **CORRUPTED**) | `INSERT inbox(msg_123)` -> 0 rows -> skip update -> `ACK` (Balance: $150 — **CORRECT**) |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** 1 SQL transaction (2 statements: `INSERT inbox`, `UPDATE business_table`) + 1 broker `ACK`.
- **Locks:** Row lock on `inbox_messages(message_id)` prevents two concurrent workers from processing the same `message_id` simultaneously.
- **Consistency Level:** **Effectively-once** for local ACID database state; **at-least-once** for external HTTP/SMTP calls that cannot participate in the SQL transaction.

---

## 10. Failure Modes & Edge Cases

1. **External API calls inside the consumer:** You cannot wrap an external Stripe or SMTP call in a SQL transaction. If the DB commits `inbox_messages` before calling Stripe and then crashes, Stripe is never called; if you call Stripe first and crash before `COMMIT`, Stripe may be called twice. Fix: pass an `idempotencyKey` (`messageId`) to the external API, or use a state machine (`pending_external` -> `completed`).
2. **Unbounded `inbox_messages` growth:** Retaining every `message_id` forever bloats the index. Fix: prune rows older than the broker's maximum retention/redelivery window (e.g., 7–30 days).
3. **Different `message_id` for the same logical event:** If the producer generates a new UUID on retry, `inbox_messages` won't catch it. Fix: derive `message_id` deterministically from the business event (e.g., `outbox_event.id` or `order:${orderId}:confirmed`).

---

## 11. Security & Privacy Notes

- **Replay protection:** A deterministic `message_id` + `inbox_messages` also protects against accidental webhook replays from third-party providers (when combined with HMAC signature verification).
- **Minimal metadata:** `inbox_messages` only needs `message_id`, `event_type`, and `processed_at`—never store sensitive payloads in the deduplication table.

---

## 12. Datastore Variants

| Datastore | How Delivery Guarantee Is Implemented |
| :--- | :--- |
| **PostgreSQL** | `INSERT INTO inbox_messages ... ON CONFLICT DO NOTHING` in the same transaction as business mutations. |
| **MySQL** | `INSERT IGNORE INTO inbox_messages ...` (check `affectedRows === 1`) inside InnoDB transaction. |
| **SQLite** | `INSERT OR IGNORE INTO inbox_messages ...` inside `BEGIN IMMEDIATE` transaction. |
| **Redis** | `SET inbox:<id> 1 NX EX 86400` gives fast best-effort deduplication (at-least-once + Redis TTL), not ACID with SQL. |
| **MongoDB / DynamoDB** | DynamoDB `ConditionExpression: attribute_not_exists(messageId)` inside `TransactWriteItems`. |
| **Client State** | Client generates a `clientMutationId` (UUID) per user action so retries don't duplicate posts or orders. |

---

## 13. Test Checklist

- [ ] Delivering the exact same `messageId` twice sequentially applies the business mutation only once.
- [ ] Delivering the same `messageId` concurrently from two workers results in one applying the mutation and one skipping.
- [ ] Throwing an error after `INSERT inbox_messages` rolls back the `inbox_messages` row so the next retry succeeds.
- [ ] `broker.ack()` is never called if `COMMIT` fails.

---

## 14. When NOT to Use It

- **Non-critical telemetry:** Page views, heartbeats, or debug logs where losing 0.1% of events on crash is acceptable—use **At-Most-Once** to save DB writes.
- **Naturally idempotent operations:** `SET user_status = 'inactive'` or `DEL cache_key` can run **At-Least-Once** without an `inbox_messages` table.

---

## 15. Related Patterns

- [When to Do Work Later](./00-when-to-do-work-later.md)
- [Enqueue via Outbox](../01-queues-and-workers/00-enqueue-via-outbox.md)
- [Job Idempotency](../01-queues-and-workers/04-job-idempotency.md)
- [Retries, Backoff, Jitter, and Dead Letters](../01-queues-and-workers/02-retries-backoff-jitter-and-dead-letters.md)

---

## 16. Interview Questions

1. **Why is "exactly-once delivery" over a network considered impossible, and what does "effectively-once" mean?**
   <details><summary>Answer</summary>Per the Two Generals' Problem, a sender and receiver cannot both be 100% certain a message and its ACK arrived without infinite retries. "Effectively-once" means the broker delivers at-least-once, and the consumer deduplicates (via an `inbox` table or idempotency key) so the state change executes once.</details>

2. **What happens if you use Redis `SET NX` for deduplication before updating PostgreSQL?**
   <details><summary>Answer</summary>If Redis `SET NX` succeeds and the worker crashes before committing to PostgreSQL, the retry will see the Redis key and skip the message—turning at-least-once into silent message loss. Deduplication for SQL state must live in the same SQL transaction.</details>

3. **When is At-Most-Once actually the right choice?**
   <details><summary>Answer</summary>For high-volume, low-value telemetry (e.g., typing indicators, mouse heatmaps, ephemeral metrics) where throughput and low latency matter more than losing an occasional event.</details>

---

## 17. Exercises

1. Modify a webhook receiver for Stripe `invoice.paid` events to use an `inbox_messages` table inside a PostgreSQL transaction.
2. Write a test that simulates a worker crash right before `broker.ack()` and asserts that redelivery does not double-credit the customer.

---

## 18. Summary

Pick **At-Most-Once** for ephemeral telemetry, **At-Least-Once** for naturally idempotent work, and **Effectively-Once** (at-least-once delivery + an `inbox` deduplication table inside an ACID transaction) whenever duplicate execution would corrupt business state.

---

## 19. Further Reading

- *Designing Data-Intensive Applications* (Martin Kleppmann) — Chapter 11: Idempotence & Exactly-Once Semantics
- *Enterprise Integration Patterns* — Idempotent Receiver

---

**Navigation:** [Previous: When to Do Work Later](./00-when-to-do-work-later.md) | [Section Index](./README.md) | [Next: Queue vs Cache vs Database Decision](./02-queue-vs-cache-vs-database-decision.md)
