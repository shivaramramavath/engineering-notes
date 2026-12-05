# Outbox and Inbox

> **Intent:** Guarantee reliable event publishing (Producer Outbox) and duplicate-free event consumption (Consumer Inbox) by writing domain state and messaging tables inside the same local ACID transaction.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [At-Least-Once and Duplicates](../00-foundations/02-at-least-once-and-duplicates.md), [Idempotent Consumers](../01-idempotency/05-idempotent-consumers.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, MongoDB, DynamoDB |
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

A service needs to update its own PostgreSQL database (e.g., create an `Order`) and notify downstream services via Kafka/RabbitMQ/SQS (`OrderCreated`). Writing to two independent systems—a database and a message broker—creates the classic **dual-write problem**:
- If you commit the DB first and then publish to Kafka, a crash or broker outage leaves an `Order` in the DB with no `OrderCreated` event ever published.
- If you publish to Kafka first and then commit the DB, a DB rollback leaves downstream services processing a phantom `OrderCreated` event for an order that does not exist.

On the receiving side, because brokers deliver messages **at-least-once**, consumers will inevitably receive the same `message_id` more than once during rebalances or retries.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive Producer: dual-write without Outbox
async function createOrderNaive(db, broker, order) {
  await db.query('INSERT INTO orders (id, total) VALUES ($1, $2)', [order.id, order.total]);
  // Crash or network timeout here = order exists, event LOST forever!
  await broker.publish('order.created', { messageId: order.id, total: order.total });
}

// Naive Consumer: processes every broker delivery without Inbox deduplication
async function handleOrderCreatedNaive(db, msg) {
  await db.query('UPDATE loyalty_points SET points = points + 10 WHERE user_id = $1', [msg.userId]);
  // If worker crashes before acking broker, redelivery awards +10 points TWICE!
}
```

**Why it fails:**
- **Producer dual-write:** Two separate network systems cannot commit atomically without 2PC.
- **Consumer duplicate delivery:** At-least-once delivery means any crash before `ACK` causes a redelivery that re-applies the side effect.

## 3. Forces and Constraints

- **Single-database atomicity:** Both `INSERT INTO orders` and `INSERT INTO outbox` must live in the **same** database and commit in **1 ACID transaction**.
- **At-least-once relay:** The outbox relay may crash after publishing to the broker and before marking `published_at`, so consumers **must** tolerate duplicate deliveries.
- **Effectively-once consumer state:** Inserting `message_id` into `inbox` (`ON CONFLICT DO NOTHING`) inside the **same** transaction as the business mutation guarantees each `message_id` mutates business state at most once.

## 4. The Pattern

- **Producer (Outbox):** `INSERT` business entity + `INSERT INTO outbox` in **1 ACID transaction**; relay asynchronously to broker.
- **Consumer (Inbox):** `INSERT INTO inbox (message_id) ON CONFLICT DO NOTHING RETURNING` + apply effect in **1 ACID transaction**.
- Together they deliver **at-least-once transport + effectively-once business state**.

```mermaid
flowchart LR
    subgraph Producer["Producer Service (1 ACID TX)"]
        O1["INSERT INTO orders"] --> O2["INSERT INTO outbox"]
    end
    O2 -->|"Async Relay (Poll / CDC)"| Broker["Message Broker (At-Least-Once)"]
    Broker -->|"Deliver message_id"| C1
    subgraph Consumer["Consumer Service (1 ACID TX)"]
        C1["INSERT INTO inbox (message_id) ON CONFLICT DO NOTHING"] -->|"Inserted"| C2["Apply business update"]
    end
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
// PRODUCER
FUNCTION createOrderWithOutbox(txRunner, order)
    RETURN txRunner.withTransaction(tx =>
        tx.execute("INSERT INTO orders (id, user_id, total) VALUES ($1, $2, $3)", order.id, order.userId, order.total)
        tx.execute("INSERT INTO outbox (id, topic, payload) VALUES ($1, 'order.created', $2)", newUUID(), JSON(order))
    )
END FUNCTION

// CONSUMER
FUNCTION consumeOrderCreated(txRunner, message)
    RETURN txRunner.withTransaction(tx =>
        claimed = tx.queryOne("
            INSERT INTO inbox (message_id, topic) VALUES ($1, $2)
            ON CONFLICT (message_id) DO NOTHING
            RETURNING message_id
        ", message.id, message.topic)

        IF claimed IS NULL THEN
            RETURN { duplicate: true } // Already processed!
        END IF

        tx.execute("UPDATE loyalty_points SET points = points + 10 WHERE user_id = $1", message.payload.userId)
        RETURN { duplicate: false }
    )
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)
import { randomUUID } from 'node:crypto';

/**
 * Producer: persists order + outbox event in a single ACID transaction.
 */
export async function createOrderWithOutbox(txRunner, { orderId, userId, totalCents }) {
  const eventId = randomUUID();
  const payload = JSON.stringify({ orderId, userId, totalCents });

  return txRunner.withTransaction(async (tx) => {
    const order = await tx.queryOne(
      `INSERT INTO orders (id, user_id, total_cents, status)
       VALUES ($1, $2, $3, 'CREATED')
       RETURNING *`,
      [orderId, userId, totalCents]
    );

    await tx.execute(
      `INSERT INTO outbox (id, aggregate_id, topic, payload)
       VALUES ($1, $2, $3, $4)`,
      [eventId, orderId, 'order.created', payload]
    );

    return { order, eventId };
  });
}

/**
 * Relay worker: polls unpublished outbox rows with SKIP LOCKED and publishes to broker.
 */
export async function relayOutboxBatch(txRunner, broker, batchSize = 50) {
  return txRunner.withTransaction(async (tx) => {
    const rows = await tx.queryAll(
      `SELECT id, topic, payload
       FROM outbox
       WHERE published_at IS NULL
       ORDER BY created_at ASC
       FOR UPDATE SKIP LOCKED
       LIMIT $1`,
      [batchSize]
    );

    for (const row of rows) {
      await broker.publish(row.topic, { messageId: row.id, payload: row.payload });
      await tx.execute(`UPDATE outbox SET published_at = NOW() WHERE id = $1`, [row.id]);
    }

    return rows.length;
  });
}

/**
 * Consumer: deduplicates via inbox PK + applies business effect in 1 ACID transaction.
 */
export async function handleOrderCreatedWithInbox(txRunner, message) {
  return txRunner.withTransaction(async (tx) => {
    const inserted = await tx.queryOne(
      `INSERT INTO inbox (message_id, topic)
       VALUES ($1, $2)
       ON CONFLICT (message_id) DO NOTHING
       RETURNING message_id`,
      [message.messageId, message.topic]
    );

    if (!inserted) {
      return { processed: false, reason: 'DUPLICATE_MESSAGE' };
    }

    const { userId } =
      typeof message.payload === 'string' ? JSON.parse(message.payload) : message.payload;

    await tx.execute(
      `UPDATE loyalty_accounts SET points = points + 10 WHERE user_id = $1`,
      [userId]
    );

    return { processed: true };
  });
}
```

### Step-by-Step Explanation
1. **`createOrderWithOutbox`** writes both `orders` and `outbox` in one local transaction: either both commit or neither exists.
2. **`relayOutboxBatch`** claims unpublished outbox rows using `FOR UPDATE SKIP LOCKED`, publishes each to the broker, and sets `published_at = NOW()`. If the relay crashes after `broker.publish` but before `COMMIT`, the row is re-published on the next sweep (at-least-once).
3. **`handleOrderCreatedWithInbox`** inserts `message.messageId` into `inbox` with `ON CONFLICT (message_id) DO NOTHING RETURNING message_id`. If `null` is returned, the message was already processed in an earlier delivery, so the consumer skips the `loyalty_accounts` update and ACKs cleanly.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant API as Producer API
    participant PDB as Producer DB (orders + outbox)
    participant Relay as Outbox Relay
    participant MQ as Message Broker
    participant Cons as Consumer Worker
    participant CDB as Consumer DB (inbox + loyalty)

    API->>PDB: BEGIN; INSERT orders; INSERT outbox(id=e1); COMMIT
    Relay->>PDB: SELECT ... FROM outbox WHERE published_at IS NULL FOR UPDATE SKIP LOCKED
    PDB-->>Relay: [e1]
    Relay->>MQ: Publish(messageId=e1)
    Relay->>PDB: UPDATE outbox SET published_at = NOW() WHERE id=e1

    MQ->>Cons: Deliver(e1)
    Cons->>CDB: BEGIN; INSERT INTO inbox(e1) ON CONFLICT DO NOTHING
    CDB-->>Cons: Inserted!
    Cons->>CDB: UPDATE loyalty +10; COMMIT

    Note over MQ,Cons: Network glitch -> Broker redelivers e1!
    MQ->>Cons: Redeliver(e1)
    Cons->>CDB: BEGIN; INSERT INTO inbox(e1) ON CONFLICT DO NOTHING
    CDB-->>Cons: 0 rows (duplicate!) -> COMMIT & ACK without re-applying
```

## 7. Data Model & Constraints Required

```sql
-- Producer Outbox Table
CREATE TABLE outbox (
    id            UUID PRIMARY KEY,
    aggregate_id  TEXT NOT NULL,
    topic         TEXT NOT NULL,
    payload       JSONB NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at  TIMESTAMPTZ
);

CREATE INDEX idx_outbox_unpublished
    ON outbox (created_at ASC)
    WHERE published_at IS NULL;

-- Consumer Inbox Table
CREATE TABLE inbox (
    message_id    UUID PRIMARY KEY,
    topic         TEXT NOT NULL,
    processed_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Dual-Write + No Inbox):**
| Step | Producer | Broker | Consumer | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT orders` (committed) | — | — | Order saved |
| 2 | Process crashes before `publish()` | *(never receives)* | *(never runs)* | **Lost event:** downstream never notified |
| 3 | *(On another request)* `publish()` succeeds | Delivers `m1` twice | Applies `+10` points twice | **Duplicate side effect:** `+20` points |

**Fixed (Outbox + Inbox):**
| Step | Producer DB | Relay / Broker | Consumer DB (`inbox`, `loyalty`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `orders` + `outbox(e1)` commit | — | — | Atomic; event cannot be lost |
| 2 | `e1` published | Delivers `e1` (#1) | `inbox` inserts `e1`, `+10` points | Applied once |
| 3 | — | Redelivers `e1` (#2) | `inbox` `ON CONFLICT DO NOTHING` → 0 rows | **Duplicate ignored;** points stay `+10` |

## 9. Round Trips, Locks & Consistency Level

- **Producer round trips:** 1 transaction (`INSERT orders` + `INSERT outbox`).
- **Consumer round trips:** 1 transaction (`INSERT inbox ON CONFLICT` + business `UPDATE`).
- **Locking / Isolation:** `inbox` uses the primary key unique index lock; `relayOutboxBatch` uses `FOR UPDATE SKIP LOCKED` so multiple relay instances don't block each other. Safe at `READ COMMITTED`.
- **Observed verification:** Because `inbox` and the business mutation share the same `COMMIT`, a consumer crash rolls back *both* the `inbox` record and the business mutation together.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Relay crashes after `broker.publish` before `UPDATE published_at`** | Message is published twice | Handled automatically by Consumer Inbox deduplication |
| **Outbox/Inbox tables grow unboundedly** | Table bloat slows vacuum and indexes | Partition by week/month or run a periodic retention purge (`DELETE WHERE published_at < NOW() - INTERVAL '7 days'`) |
| **Out-of-order events for same aggregate** | `OrderCancelled` processed before `OrderCreated` | Include monotonic `aggregate_version` in payload and guard consumer `UPDATE` with `WHERE version < $incoming` |
| **Relay holds DB TX open while calling slow broker** | Connection pool pressure if batch is large | Keep `batchSize` small (e.g., 50) or use CDC (Debezium) tailing the Postgres WAL |

## 11. Security & Privacy Notes

- **PII in `outbox.payload`:** Because outbox rows often live for days before retention cleanup, avoid storing raw PII or credentials in `outbox.payload`; prefer entity IDs and fetch/decrypt only when authorized, or purge promptly after `published_at`.
- **Message ID spoofing:** Validate broker authentication/HMAC signatures before trusting `message_id` in `inbox`.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `outbox` + `FOR UPDATE SKIP LOCKED` (or Debezium WAL CDC); `inbox` with `ON CONFLICT DO NOTHING` | Partial index `WHERE published_at IS NULL` keeps polling fast |
| **MySQL (8.0+)** | Same pattern with `FOR UPDATE SKIP LOCKED` and `INSERT IGNORE INTO inbox` | `INSERT IGNORE` also ignores other errors (like `NOT NULL`); prefer `ON DUPLICATE KEY UPDATE message_id = message_id` + `affectedRows` |
| **SQLite** | Same `outbox` + `inbox` tables in single TX | Only 1 writer at a time; relay should batch small reads |
| **MongoDB** | Multi-document ACID transaction writing entity + `outbox` doc; Change Streams for relay | Requires replica set for transactions and Change Streams |
| **DynamoDB** | `TransactWriteItems` (entity + `outbox` item) + DynamoDB Streams | `inbox` check via `PutItem` with `ConditionExpression: "attribute_not_exists(message_id)"` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Producer atomicity | Force `INSERT INTO outbox` to fail inside TX | `orders` row is also rolled back (no orphan order) |
| Relay crash recovery | Publish succeeds, simulate crash before `UPDATE published_at` | Next relay run re-publishes; consumer Inbox deduplicates |
| Consumer redelivery | Deliver exact same `messageId` 3 times concurrently | `loyalty_accounts.points` increases by `+10` exactly once |
| Consumer failure rollback | Force `loyalty_accounts` update to throw | `inbox` insert rolls back so next redelivery retries cleanly |

## 14. When NOT to Use It

- **In-process synchronous work:** If no external broker or cross-service boundary exists, a single local ACID transaction is simpler.
- **Ephemeral/lossy metrics or logs:** If dropping an occasional analytics event on crash is acceptable, the outbox table adds unnecessary write amplification.

## 15. Related Patterns

- [Saga in Project Terms](./00-saga-in-project-terms.md)
- [At-Least-Once and Duplicates](../00-foundations/02-at-least-once-and-duplicates.md)
- [Idempotent Consumers](../01-idempotency/05-idempotent-consumers.md)
- [Row and Advisory Locks](../02-locking/01-row-and-advisory-locks.md)

## 16. Interview Questions

1. **Why must `INSERT INTO orders` and `INSERT INTO outbox` happen in the exact same database transaction?**
<details>
<summary>Answer</summary>
If they were separate transactions, a crash between them would leave an order saved with no outbox event (or an outbox event for a non-existent order). Sharing one ACID transaction guarantees all-or-nothing atomicity without 2PC.
</details>

2. **Does the Transactional Outbox pattern give you exactly-once delivery?**
<details>
<summary>Answer</summary>
No—the transport/relay is **at-least-once**, because the relay can crash after publishing to the broker and before marking `published_at`. You achieve **effectively-once business state** by pairing the Producer Outbox with a **Consumer Inbox** (`ON CONFLICT DO NOTHING` in the consumer's ACID transaction).
</details>

3. **How do you scale an Outbox Relay across multiple worker instances without publishing duplicates on every poll?**
<details>
<summary>Answer</summary>
Use `SELECT ... FROM outbox WHERE published_at IS NULL ORDER BY created_at FOR UPDATE SKIP LOCKED LIMIT 50` (so parallel relay workers claim disjoint batches), or replace polling entirely with Change Data Capture (e.g., Debezium reading the PostgreSQL WAL).
</details>

## 17. Exercises

1. **Per-aggregate ordering:** Add an `aggregate_version` column to `outbox` and `inbox` (or the consumer's target table) so out-of-order deliveries for the same `order_id` never overwrite newer state with older state.
2. **Retention cleanup:** Write a batched `DELETE` query (`LIMIT 1000`) to purge `outbox` rows older than 7 days without causing long table locks.

## 18. Summary

- **Outbox:** Write domain entity + `outbox` row in 1 ACID transaction; relay asynchronously.
- **Inbox:** Write `message_id` (`ON CONFLICT DO NOTHING`) + business mutation in 1 ACID transaction.
- **Result:** At-least-once transport + effectively-once business state, with zero distributed 2PC locks.

## 19. Further Reading

- [Microservices.io: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Debezium: Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)

---

**Navigation:** [Previous: Saga in Project Terms](./00-saga-in-project-terms.md) | [Section Index](./README.md) | [Next: Compensation and Undo](./02-compensation-and-undo.md)
