# At-Least-Once Delivery and Duplicates

> **Intent:** Design every webhook, queue consumer, and retryable endpoint assuming duplicates **will** arrive, achieving effectively-once processing via At-Least-Once Delivery + Idempotent Consumer.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Atomicity vs Isolation vs Idempotency](./01-atomicity-vs-isolation-vs-idempotency.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Message Brokers (SQS, Kafka, RabbitMQ) |
| **Estimated Time** | 20–30 min |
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

In distributed systems, **true exactly-once network delivery is impossible** (Two Generals' Problem). Consider three everyday failure modes:

1. **Dropped `200 OK`:** Stripe sends a `payment_intent.succeeded` webhook. Your server credits the user's account and returns `200 OK`, but a load balancer timeout drops the response. Stripe retries 5 minutes later.
2. **Consumer crash before `ACK`:** A worker pulls `msg_77` from SQS/RabbitMQ, sends a confirmation email and adds loyalty points, then crashes before calling `ack()`. The broker's visibility timeout expires and redelivers `msg_77` to another worker.
3. **Broker rebalance / visibility timeout:** A slow database query exceeds the queue's 30-second visibility timeout; the broker assumes the worker died and hands the same message to a second worker while the first is still finishing.

If your handler is not duplicate-safe, every retry causes double-credits, double-emails, or corrupted state.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive consumer: relies on "at-most-once" or hopes the broker never redelivers
export async function naivePaymentWebhook(db, event) {
  if (event.type === 'payment.succeeded') {
    await db.query(
      'UPDATE accounts SET credits = credits + $2 WHERE id = $1',
      [event.data.accountId, event.data.credits]
    );
    await db.query(
      'INSERT INTO audit_log (account_id, action) VALUES ($1, $2)',
      [event.data.accountId, 'CREDITED']
    );
  }
  return { status: 200 };
}
```

**Why it fails:**
- **No deduplication record:** When the webhook provider or queue redelivers `event.id = 'evt_123'`, `credits` is incremented a second time.
- **Acking *before* processing (the "At-Most-Once" trap):** Some engineers try to avoid duplicates by calling `queue.ack(msg)` *before* running the DB update. If the worker crashes after `ack()` and before `UPDATE`, the message is **permanently lost**.

## 3. Forces and Constraints

- **No lost messages:** You must use **At-Least-Once** delivery (ack *only after* durable persistence) so crashes never drop events.
- **No duplicate side effects:** Because at-least-once guarantees duplicates during retries, the receiver must be **idempotent**.
- **Atomic dedupe + business write:** Checking/inserting `message_id` in Redis while writing business state in PostgreSQL creates a dual-write gap; both must live in the same ACID transaction.
- **External side effects:** Sending an email or calling a third-party API cannot participate in a SQL transaction; those must be triggered via an outbox or idempotent downstream API.

## 4. The Pattern

Achieve **effectively-once end-to-end processing** by pairing **At-Least-Once Delivery** with an **Idempotent Consumer** (`inbox_messages` table):

1. Open an ACID transaction (`BEGIN`).
2. `INSERT INTO inbox_messages (message_id) VALUES ($1) ON CONFLICT (message_id) DO NOTHING RETURNING message_id`.
3. If `0` rows returned → **duplicate!** `COMMIT` and immediately return `200 OK` / `ACK` the queue message.
4. If `1` row returned → apply the business state change inside the **same** transaction, `COMMIT`, and then return `200 OK` / `ACK`.

```mermaid
flowchart LR
    P["Producer / Broker<br/>(At-Least-Once)"] -->|"msg_id = M1"| C["Consumer"]
    C --> TX["BEGIN TX"]
    TX --> Inbox{"INSERT INTO inbox_messages<br/>ON CONFLICT DO NOTHING"}
    Inbox -->|"0 rows (Duplicate)"| AckDup["COMMIT & ACK<br/>(Skip Side Effects)"]
    Inbox -->|"1 row (New)"| Work["Apply Business Mutation<br/>in Same TX"]
    Work --> Commit["COMMIT & ACK"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE InboxConsumerStore
    FUNCTION processOnce(messageId, source, handler) -> "PROCESSED" | "DUPLICATE"
END INTERFACE

FUNCTION handleDelivery(store, message)
    outcome = CALL store.processOnce(message.id, message.source, FUNCTION(tx)
        CALL tx.creditAccount(message.accountId, message.amount)
    END FUNCTION)

    // Both PROCESSED and DUPLICATE acknowledge the message so the broker stops retrying
    RETURN status(200, { outcome })
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)
export class PostgresInboxStore {
  constructor(pool) {
    this.pool = pool;
  }

  async processOnce(messageId, source, applyMutation) {
    const client = await this.pool.connect();
    try {
      await client.query('BEGIN');

      const dedupe = await client.query(
        `INSERT INTO inbox_messages (message_id, source, received_at)
         VALUES ($1, $2, NOW())
         ON CONFLICT (message_id) DO NOTHING
         RETURNING message_id`,
        [messageId, source]
      );

      if (dedupe.rowCount === 0) {
        await client.query('COMMIT');
        return 'DUPLICATE';
      }

      await applyMutation(client);
      await client.query('COMMIT');
      return 'PROCESSED';
    } catch (err) {
      await client.query('ROLLBACK');
      throw err;
    } finally {
      client.release();
    }
  }
}

export async function consumePaymentMessage(inboxStore, message) {
  const outcome = await inboxStore.processOnce(
    message.id,
    'payment-webhook',
    async (tx) => {
      await tx.query(
        `UPDATE accounts
         SET credits = credits + $2
         WHERE id = $1`,
        [message.accountId, message.credits]
      );
    }
  );

  // Return 200 / ACK for both PROCESSED and DUPLICATE
  return { ack: true, outcome };
}
```

### Step-by-Step Explanation

1. **Single transaction boundary:** `BEGIN` wraps both the `inbox_messages` insert and the `accounts` update.
2. **Atomic claim (`ON CONFLICT DO NOTHING`):** If two workers pull `msg_77` simultaneously (due to visibility timeout expiry), PostgreSQL's primary key lock ensures only the first inserts `msg_77`; the second waits for `COMMIT` and then sees `rowCount === 0`.
3. **Failure recovery:** If `UPDATE accounts` throws a transient error, `ROLLBACK` removes the `inbox_messages` row too, so the broker's retry will re-attempt processing rather than falsely treating it as a duplicate.
4. **Always ACK duplicates:** Returning `ack: true` (or HTTP `200`) on `'DUPLICATE'` tells the broker/sender to stop retrying.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Broker / Webhook Sender
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant DB as PostgreSQL

    B->>W1: Deliver msg_77
    W1->>DB: BEGIN + INSERT inbox(msg_77) -> 1 row
    W1->>DB: UPDATE accounts SET credits = credits + 100
    Note over B,W2: Visibility timeout expires before W1 ACKs!
    B->>W2: Redeliver msg_77
    W2->>DB: BEGIN + INSERT inbox(msg_77) (waits on PK lock)
    W1->>DB: COMMIT
    DB-->>W1: Committed
    W1->>B: ACK msg_77
    DB-->>W2: 0 rows returned (ON CONFLICT DO NOTHING)
    W2->>DB: COMMIT (no-op)
    W2->>B: ACK msg_77 (Duplicate safely ignored)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE inbox_messages (
    message_id  TEXT PRIMARY KEY,
    source      TEXT NOT NULL,
    received_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Index for batched retention cleanup (e.g., delete rows older than 30 days)
CREATE INDEX idx_inbox_messages_received_at ON inbox_messages (received_at);

CREATE TABLE accounts (
    id      BIGINT PRIMARY KEY,
    credits BIGINT NOT NULL DEFAULT 0 CHECK (credits >= 0)
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (No Inbox Table):**
| Step | Delivery 1 (`msg_77`) | Delivery 2 (`msg_77` retry) | `accounts.credits` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE credits = credits + 100` | — | `0 → 100` | Worker 1 crashes before `ACK` |
| 2 | — | Broker redelivers `msg_77` | `100` | Worker 2 runs |
| 3 | — | `UPDATE credits = credits + 100` | `100 → 200` | **Double-credited!** |

**Fixed (Inbox Table in Same Transaction):**
| Step | Delivery 1 (`msg_77`) | Delivery 2 (`msg_77` retry) | `inbox_messages` | `accounts.credits` |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT inbox('msg_77')` + `UPDATE +100` + `COMMIT` | — | `{msg_77}` | `0 → 100` |
| 2 | `200 OK` dropped on network | — | `{msg_77}` | `100` |
| 3 | — | `INSERT inbox('msg_77')` → 0 rows | `{msg_77}` | `100` (**No-op, 200 OK!**) |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 1–2 per delivery (unsafe).
- **Fixed round trips:** 4 inside one transaction (`BEGIN`, `INSERT inbox`, `UPDATE`, `COMMIT`), or 3 on duplicate.
- **Locking / Isolation:** Works under `READ COMMITTED`. If two workers race on the same `message_id`, PostgreSQL holds a unique-index lock until the first worker commits or rolls back.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Worker crashes mid-transaction** | DB rolls back `inbox_messages` + `accounts` | Broker redelivers; next worker processes cleanly |
| **Unbounded `inbox_messages` growth** | Table bloats over months | Purge rows older than retention window (e.g., 7–30 days) in small batches |
| **Non-transactional side effect (email)** | DB commits, email fails, or email sent twice | Write to an `outbox_events` table in the same TX; send email from an outbox relay |
| **Poison pill message** | Corrupt payload throws `500` on every retry | Route to a Dead-Letter Queue (DLQ) after $N$ retries; alert on DLQ depth |

## 11. Security & Privacy Notes

- **Verify sender authenticity before `inbox_messages`:** For webhooks, always verify the HMAC signature *before* inserting `message_id` so an attacker cannot pre-poison `inbox_messages` with forged IDs and cause legitimate events to be ignored as duplicates.
- **Avoid storing full PII payloads in `inbox_messages`:** Store only `(message_id, source, received_at)` unless replay/debugging requires a redacted payload.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT INTO inbox_messages ... ON CONFLICT DO NOTHING RETURNING` | Native ACID with business tables |
| **MySQL (InnoDB)** | `INSERT IGNORE INTO inbox_messages` (`affectedRows === 1`) | Must use InnoDB (MyISAM lacks transactions) |
| **SQLite** | `BEGIN IMMEDIATE` + `INSERT OR IGNORE ... RETURNING` | Good for edge/embedded workers |
| **Redis** | `SET inbox:<id> 1 NX EX 604800` | Not atomic with SQL DB; only use if business state is also in Redis |
| **MongoDB** | Insert into `inbox` collection inside `session.withTransaction()` | Duplicate key error code `11000` means duplicate |
| **DynamoDB** | `TransactWriteItems` (`Put` inbox with `attribute_not_exists(messageId)` + `Update`) | `TransactionCanceledException` with `ConditionalCheckFailed` = duplicate |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| First delivery | New `msg_1`, credits `0` | Returns `PROCESSED`, credits `100`, `msg_1` in inbox |
| Sequential redelivery | Deliver `msg_1` again | Returns `DUPLICATE`, credits remain `100` |
| Concurrent redelivery | 5 parallel workers receive `msg_1` | 1 returns `PROCESSED`, 4 return `DUPLICATE`, credits `100` |
| Failure before commit | Throw error inside `applyMutation` | `msg_1` NOT in inbox; next retry returns `PROCESSED` |

## 14. When NOT to Use It

- **Purely idempotent state overwrites with version checks:** If messages carry the full latest state and a monotonic `version` (e.g., `SET status = $1, version = $2 WHERE version < $2`), a conditional `UPDATE` is simpler and requires no `inbox_messages` table.
- **Fire-and-forget metrics/logs where duplicates are tolerable:** Approximate analytics (e.g., page views) rarely justify the write amplification of an inbox table.

## 15. Related Patterns

- [Atomicity vs Isolation vs Idempotency](./01-atomicity-vs-isolation-vs-idempotency.md)
- [Ordering and Clock Pitfalls](./03-ordering-and-clock-pitfalls.md)
- [Idempotent Webhooks](../01-idempotency/04-idempotent-webhooks.md)
- [Idempotent Consumers](../01-idempotency/05-idempotent-consumers.md)
- [Outbox and Inbox](../04-workflows/01-outbox-and-inbox.md)

## 16. Interview Questions

<details>
<summary>1. Why is "exactly-once delivery" over a network a myth, and how do systems achieve "exactly-once processing" instead?</summary>
Because a network can always drop the acknowledgment (`200 OK` or `ACK`) after the receiver has processed the message, the sender cannot distinguish "never arrived" from "processed, ACK lost." Systems therefore use **At-Least-Once Delivery** (retry until ACKed) combined with an **Idempotent Consumer** (deduplicating via an `inbox` table or natural unique constraint) to achieve effectively-once *state effects*.
</details>

<details>
<summary>2. What happens if you ACK a queue message before writing to the database to avoid duplicates?</summary>
You switch from At-Least-Once to **At-Most-Once** delivery. If the worker crashes or the DB is momentarily unreachable after `ACK`, the broker deletes the message and the business event is silently lost forever.
</details>

<details>
<summary>3. Why should the `inbox_messages` insert and the business `UPDATE` share the same database transaction?</summary>
If they are in separate transactions (or separate datastores like Redis + Postgres), a crash between them causes either a **skipped message** (inbox saved, business write lost) or a **duplicate execution** (business write saved, inbox record lost).
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Design an idempotent consumer for a loyalty points queue</summary>
A Kafka consumer receives `{ eventId, userId, points }`. Write the SQL and pseudocode to ensure duplicate Kafka deliveries after a consumer group rebalance never award points twice.

```pseudo
FUNCTION handleLoyaltyEvent(db, event)
    BEGIN TRANSACTION
        inserted = CALL db.query("
            INSERT INTO inbox_messages (message_id, source)
            VALUES (:id, 'loyalty-kafka')
            ON CONFLICT (message_id) DO NOTHING
            RETURNING message_id
        ", { id: event.eventId })

        IF inserted IS EMPTY THEN
            COMMIT
            RETURN "DUPLICATE_ACK"
        END IF

        CALL db.query("
            UPDATE loyalty_accounts
            SET points = points + :pts
            WHERE user_id = :uid
        ", { uid: event.userId, pts: event.points })
    COMMIT
    RETURN "PROCESSED_ACK"
END FUNCTION
```
</details>

## 18. Summary

- Duplicate deliveries are normal in distributed systems (dropped `200 OK`, visibility timeouts, consumer restarts).
- **Exactly-once end-to-end** = **At-Least-Once Delivery** + **Idempotent Consumer**.
- Insert `message_id` into `inbox_messages` (`ON CONFLICT DO NOTHING`) inside the **same ACID transaction** as the business mutation, and return `200 OK` / `ACK` for both new and duplicate deliveries.

## 19. Further Reading

- [AWS Builders' Library: Making Retries Safe with Idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-apis/)
- [Enterprise Integration Patterns: Idempotent Receiver](https://www.enterpriseintegrationpatterns.com/patterns/messaging/IdempotentReceiver.html)
- [Confluent: Exactly-Once Semantics in Kafka](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/)

---

**Navigation:** [Previous: Atomicity vs Isolation vs Idempotency](./01-atomicity-vs-isolation-vs-idempotency.md) | [Section Index](./README.md) | [Next: Ordering and Clock Pitfalls](./03-ordering-and-clock-pitfalls.md)
