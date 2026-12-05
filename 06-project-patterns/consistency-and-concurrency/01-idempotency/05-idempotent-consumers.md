# Idempotent Consumers

> **Intent:** Make at-least-once queue workers safe against redeliveries and concurrent visibility timeouts using either an `inbox` table or natural conditional writes (`WHERE status = 'PAID'`).

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [At-Least-Once Delivery and Duplicates](../00-foundations/02-at-least-once-and-duplicates.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Redis, MongoDB, DynamoDB |
| **Estimated Time** | 25–30 min |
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

Message brokers (SQS, RabbitMQ, Kafka, BullMQ) guarantee **at-least-once** delivery. A queue worker will inevitably receive the same message more than once when:
- A worker processes a message, commits to PostgreSQL, and crashes before calling `ack()` / `deleteMessage()`.
- A long-running job exceeds the queue's visibility timeout, causing the broker to hand the message to a second worker while the first is still running.
- A Kafka consumer group rebalances before committing offsets.

If your worker runs `UPDATE inventory SET stock = stock - 1` or `UPDATE orders SET status = 'SHIPPED'` blindly, every redelivery corrupts inventory or triggers duplicate shipments.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive queue worker: blind state update + relative decrement without inbox or conditional guard
export async function naiveOrderShippedWorker(db, shipper, msg) {
  const { orderId, sku } = msg.body;

  // Bug 1: No check that status was 'PAID'; blind update runs on every retry
  await db.query('UPDATE orders SET status = $2 WHERE id = $1', [orderId, 'SHIPPED']);

  // Bug 2: Decrements stock a second time on redelivery!
  await db.query('UPDATE inventory SET stock = stock - 1 WHERE sku = $1', [sku]);

  await shipper.createLabel(orderId); // Bug 3: Creates duplicate shipping labels!
  await msg.ack();
}
```

**Why it fails:**
1. **Repeated relative mutations:** `stock = stock - 1` executes on *every* redelivery.
2. **Unchecked state transitions:** Even if `orders.status` is already `'SHIPPED'` (or `'CANCELLED'`), the worker overwrites it and calls `shipper.createLabel(orderId)` again.
3. **Partial failure:** If `shipper.createLabel` fails after `UPDATE inventory`, the broker retries and decrements `stock` again.

## 3. Forces and Constraints

- **Two distinct mutation shapes:**
  1. **State transitions** (`PAID → SHIPPED`) can often be deduplicated with **zero extra tables** using a **Natural Conditional Write** (`WHERE id = :id AND status = 'PAID'`).
  2. **Relative/additive mutations** (`balance = balance + 100`, `stock = stock - 1`) are *not* naturally idempotent and require an **`inbox` table** (`INSERT INTO inbox (message_id) ON CONFLICT DO NOTHING`) in the same transaction.
- **External API side effects:** Calling `shipper.createLabel(orderId)` must either be guarded by an `idempotencyKey: msg.id` passed to the shipper API or triggered only when the local conditional/inbox write won.
- **Poison pills:** A malformed message that fails validation must not retry infinitely; send it to a Dead-Letter Queue (DLQ) after `maxReceiveCount`.

## 4. The Pattern

Choose between the two complementary idempotent consumer strategies (or combine them):

1. **Strategy A — Natural Conditional Write (Zero extra tables):**
   Use when the message represents a one-way state transition:
   `UPDATE orders SET status = 'SHIPPED', shipped_at = NOW() WHERE id = $1 AND status = 'PAID' RETURNING id`.
   Only the first execution matches `status = 'PAID'`; any retry matches `0` rows.

2. **Strategy B — Inbox Table (Universal for additive/non-idempotent effects):**
   Inside `BEGIN ... COMMIT`, run `INSERT INTO inbox (message_id) VALUES ($1) ON CONFLICT (message_id) DO NOTHING RETURNING message_id`. If `0` rows return, commit and `ack()`; if `1` row returns, apply the DB updates and commit before `ack()`.

```mermaid
flowchart TD
    Msg["Queue Message<br/>(msg_id, orderId)"] --> Choice{"One-way state transition<br/>or additive mutation?"}
    Choice -->|"One-way transition<br/>(e.g. PAID -> SHIPPED)"| Cond["UPDATE orders SET status='SHIPPED'<br/>WHERE id=$1 AND status='PAID' RETURNING id"]
    Choice -->|"Additive / multi-table<br/>(e.g. stock - 1, credits + 10)"| Inbox["BEGIN TX<br/>INSERT INTO inbox(msg_id) ON CONFLICT DO NOTHING"]
    Cond -->|"1 row"| Side["Proceed & ACK"]
    Cond -->|"0 rows"| Skip["Already processed -> ACK"]
    Inbox -->|"1 row"| Mutate["Apply DB updates + COMMIT + ACK"]
    Inbox -->|"0 rows"| Skip
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
// Strategy 1: Natural Conditional Write
FUNCTION shipOrderConditional(db, msg)
    updated = CALL db.query("
        UPDATE orders
        SET status = 'SHIPPED', shipped_at = NOW()
        WHERE id = :id AND status = 'PAID'
        RETURNING id
    ", { id: msg.orderId })

    IF updated IS EMPTY THEN
        // Already SHIPPED (or not in PAID state) -> safe to ACK
        RETURN "SKIPPED_OR_DUPLICATE"
    END IF
    RETURN "SHIPPED"
END FUNCTION

// Strategy 2: Inbox Table inside same TX
FUNCTION reserveAndShipWithInbox(db, msg)
    BEGIN TRANSACTION
        claimed = CALL db.query("
            INSERT INTO inbox (message_id, consumer_name)
            VALUES (:mid, 'order-shipper')
            ON CONFLICT (message_id) DO NOTHING
            RETURNING message_id
        ", { mid: msg.messageId })

        IF claimed IS EMPTY THEN
            COMMIT
            RETURN "DUPLICATE"
        END IF

        CALL db.query("UPDATE inventory SET stock = stock - 1 WHERE sku = :sku AND stock >= 1", { sku: msg.sku })
        CALL db.query("UPDATE orders SET status = 'SHIPPED' WHERE id = :id AND status = 'PAID'", { id: msg.orderId })
    COMMIT
    RETURN "PROCESSED"
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)
export class PostgresOrderConsumer {
  constructor(pool) {
    this.pool = pool;
  }

  // Strategy 1: Natural Conditional Write (no inbox table required)
  async markOrderShipped(orderId) {
    const sql = `
      UPDATE orders
      SET status = 'SHIPPED', shipped_at = NOW()
      WHERE id = $1 AND status = 'PAID'
      RETURNING id, status
    `;
    const { rows } = await this.pool.query(sql, [orderId]);
    if (rows.length === 0) {
      return { outcome: 'ALREADY_PROCESSED_OR_INVALID_STATE' };
    }
    return { outcome: 'SHIPPED', order: rows[0] };
  }

  // Strategy 2: Inbox Table + Conditional Write in one ACID transaction
  async processShipmentMessage({ messageId, orderId, sku }) {
    const client = await this.pool.connect();
    try {
      await client.query('BEGIN');

      const inbox = await client.query(
        `INSERT INTO inbox (message_id, consumer_name)
         VALUES ($1, 'shipment-worker')
         ON CONFLICT (message_id) DO NOTHING
         RETURNING message_id`,
        [messageId]
      );

      if (inbox.rowCount === 0) {
        await client.query('COMMIT');
        return { ack: true, outcome: 'DUPLICATE' };
      }

      const inv = await client.query(
        `UPDATE inventory
         SET stock = stock - 1
         WHERE sku = $1 AND stock >= 1
         RETURNING stock`,
        [sku]
      );
      if (inv.rowCount === 0) {
        await client.query('ROLLBACK');
        return { ack: false, outcome: 'OUT_OF_STOCK' };
      }

      await client.query(
        `UPDATE orders
         SET status = 'SHIPPED', shipped_at = NOW()
         WHERE id = $1 AND status = 'PAID'`,
        [orderId]
      );

      await client.query('COMMIT');
      return { ack: true, outcome: 'PROCESSED' };
    } catch (err) {
      await client.query('ROLLBACK');
      throw err;
    } finally {
      client.release();
    }
  }
}

export async function runWorkerMessage(consumer, queueMsg) {
  const result = await consumer.processShipmentMessage({
    messageId: queueMsg.messageId,
    orderId: queueMsg.body.orderId,
    sku: queueMsg.body.sku,
  });

  if (result.ack) {
    await queueMsg.ack();
  } else {
    // Let broker retry or route to DLQ
    await queueMsg.nack();
  }
  return result;
}
```

### Step-by-Step Explanation

1. **`markOrderShipped` (Natural Conditional Write):** Uses `WHERE id = $1 AND status = 'PAID'`. On a redelivery, `status` is already `'SHIPPED'`, so `0` rows match—no `inbox` table needed.
2. **`processShipmentMessage` (Inbox + Conditional Write):** Because `stock = stock - 1` is an additive/relative mutation, it cannot rely on `orders.status` alone if `stock` were updated separately. Inserting `message_id` into `inbox` inside the same transaction guarantees `stock - 1` runs at most once per `messageId`.
3. **Clean rollback on failure:** If `inventory` is out of stock (`inv.rowCount === 0`) or the DB throws, `ROLLBACK` removes the `inbox` row too, so a retry after restocking will still process the message.
4. **ACK only after `COMMIT`:** `queueMsg.ack()` is called *after* `COMMIT`, preserving at-least-once safety.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant Q as Queue (SQS/Kafka)
    participant W as Worker
    participant DB as PostgreSQL

    Q->>W: Deliver msg_55 (orderId=10, sku=SKU1)
    W->>DB: BEGIN
    W->>DB: INSERT INTO inbox (msg_55) ON CONFLICT DO NOTHING -> 1 row
    W->>DB: UPDATE inventory SET stock = stock - 1
    W->>DB: UPDATE orders SET status='SHIPPED' WHERE id=10 AND status='PAID'
    W->>DB: COMMIT
    Note over W: Crash before queueMsg.ack()!

    Q->>W: Redeliver msg_55
    W->>DB: BEGIN + INSERT INTO inbox (msg_55) -> 0 rows
    W->>DB: COMMIT
    W->>Q: queueMsg.ack() (Safe!)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE inbox (
    message_id    TEXT NOT NULL,
    consumer_name TEXT NOT NULL,
    processed_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (message_id, consumer_name)
);

CREATE TABLE orders (
    id         BIGINT PRIMARY KEY,
    status     TEXT NOT NULL,
    shipped_at TIMESTAMPTZ NULL
);

CREATE TABLE inventory (
    sku   TEXT PRIMARY KEY,
    stock INT NOT NULL CHECK (stock >= 0)
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (No Inbox, No `WHERE status = 'PAID'`):**
| Step | Delivery | `inventory.stock` | `orders.status` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `msg_55` (1st) | `10 → 9` | `PAID → SHIPPED` | Worker crashes before `ack()` |
| 2 | `msg_55` (retry) | `9 → 8` | `SHIPPED` | **Inventory double-decremented!** |

**Fixed (Inbox + Conditional Write in Same TX):**
| Step | Delivery | `inbox` | `inventory.stock` | `orders.status` |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `msg_55` (1st) | `{msg_55}` | `10 → 9` | `PAID → SHIPPED` |
| 2 | Worker crashes before `ack()` | `{msg_55}` | `9` | `SHIPPED` |
| 3 | `msg_55` (retry) | Conflict → 0 rows | `9` | `SHIPPED` (**ACKed cleanly!**) |

## 9. Round Trips, Locks & Consistency Level

- **Natural conditional write:** 1 SQL round trip (`UPDATE ... WHERE status = 'PAID' RETURNING`).
- **Inbox + mutation:** 4 statements in 1 transaction (`BEGIN`, `INSERT inbox`, `UPDATE`, `COMMIT`).
- **Locking / Isolation:** `READ COMMITTED` is sufficient; primary key on `(message_id, consumer_name)` serializes concurrent workers processing the same message.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Two different consumers read the same topic/event** | Consumer B skips message if `inbox` is keyed only on `message_id` | Use `PRIMARY KEY (message_id, consumer_name)` so each independent consumer processes once |
| **External API call inside consumer** | DB commits, external `shipper.createLabel()` fails | Either pass `idempotencyKey: messageId` to the shipper API or use an `outbox` |
| **Poison pill message** | Corrupt message crashes worker repeatedly | Configure broker `maxReceiveCount` (e.g., 5) → Dead-Letter Queue (DLQ) |

## 11. Security & Privacy Notes

- **Validate message schema before mutating:** Even internal queues can contain malformed or legacy payloads; validate required fields (`orderId`, `sku`) before opening a DB transaction.
- **Consumer-scoped inbox:** Scoping `PRIMARY KEY (message_id, consumer_name)` prevents one microservice/worker from accidentally suppressing another worker's delivery.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT INTO inbox ... ON CONFLICT DO NOTHING` or `UPDATE ... WHERE status = 'PAID'` | Both strategies work natively under `READ COMMITTED` |
| **MySQL (InnoDB)** | `INSERT IGNORE INTO inbox` / `UPDATE orders SET status = 'SHIPPED' WHERE id = ? AND status = 'PAID'` | Check `affectedRows === 1` |
| **SQLite** | `BEGIN IMMEDIATE` + `INSERT OR IGNORE ... RETURNING` | Avoids `SQLITE_BUSY` mid-transaction |
| **Redis** | `SET consumer:{name}:{msgId} 1 NX EX 604800` | Only atomic with Redis state, not with SQL DB writes |
| **MongoDB** | `findOneAndUpdate({ _id: orderId, status: 'PAID' }, { $set: { status: 'SHIPPED' } })` | Single-document conditional write needs no separate `inbox` |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "#s = :paid"` | Zero extra table needed for conditional state transitions |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Conditional write happy path | Order `10` in `'PAID'` | `markOrderShipped(10)` returns `SHIPPED` |
| Conditional write duplicate | Order `10` already `'SHIPPED'` | `markOrderShipped(10)` returns `ALREADY_PROCESSED_OR_INVALID_STATE` |
| Inbox redelivery | Process `msg_55` twice with `stock = 10` | First returns `PROCESSED` (`stock = 9`); second returns `DUPLICATE` (`stock = 9`) |
| Multi-consumer isolation | Same `messageId` processed by `billing-worker` and `email-worker` | Both process once due to `(message_id, consumer_name)` PK |

## 14. When NOT to Use It

- **Purely idempotent overwrites:** If a consumer simply runs `UPSERT` with the latest full snapshot and a monotonic `version` (`WHERE version < $newVersion`), neither an `inbox` table nor a status guard is needed.
- **Lossy/approximate telemetry:** High-throughput metrics aggregation where occasional duplicate counts are acceptable.

## 15. Related Patterns

- [At-Least-Once Delivery and Duplicates](../00-foundations/02-at-least-once-and-duplicates.md)
- [Idempotent Webhooks](./04-idempotent-webhooks.md)
- [Outbox and Inbox](../04-workflows/01-outbox-and-inbox.md)
- [State Machines for Orders and Payments](../04-workflows/03-state-machines-for-orders-and-payments.md)

## 16. Interview Questions

<details>
<summary>1. When can you skip an `inbox` table in a queue consumer and use a natural conditional write instead?</summary>
When the consumer performs a one-way state transition on an existing row (e.g., `UPDATE orders SET status = 'SHIPPED' WHERE id = :id AND status = 'PAID'`). Because `'SHIPPED'` can never match `status = 'PAID'` again, retries naturally become no-ops. However, if the consumer performs additive math (`stock = stock - 1`) or multi-table inserts, an `inbox` table is safer.
</details>

<details>
<summary>2. Why should the `inbox` primary key include `consumer_name` in addition to `message_id`?</summary>
In pub/sub architectures (SNS→SQS fan-out, Kafka consumer groups), multiple independent consumers (e.g., `billing-worker` and `analytics-worker`) receive the same `message_id`. Keying on `(message_id, consumer_name)` ensures each consumer deduplicates its own deliveries without blocking other consumers.
</details>

<details>
<summary>3. What happens if a worker calls `ack()` *before* `COMMIT`?</summary>
If the database `COMMIT` fails or the worker crashes between `ack()` and `COMMIT`, the broker has already deleted the message and the state update is lost permanently. Always `COMMIT` first, then `ack()`.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Choose between Conditional Write and Inbox Table for three queue consumers</summary>
1. `invoice-paid-worker`: transitions `invoices.status` from `'OPEN'` to `'PAID'`.
2. `referral-bonus-worker`: adds `+$10` to `wallets.balance_cents` when a friend signs up.
3. `user-deleted-worker`: sets `users.deleted_at = NOW()` if `deleted_at IS NULL`.

**Worked Answers:**
1. **Conditional Write:** `UPDATE invoices SET status = 'PAID' WHERE id = :id AND status = 'OPEN'`.
2. **Inbox Table:** Adding `+$10` is additive, so it requires `INSERT INTO inbox (message_id, consumer_name) ON CONFLICT DO NOTHING` in the same TX as `balance_cents = balance_cents + 1000`.
3. **Conditional Write:** `UPDATE users SET deleted_at = NOW() WHERE id = :id AND deleted_at IS NULL`.
</details>

## 18. Summary

- Queue workers always operate under **at-least-once** delivery; always `COMMIT` before calling `ack()`.
- Use **Natural Conditional Writes** (`WHERE id = :id AND status = 'PAID'`) for one-way state transitions with zero extra tables.
- Use an **Inbox Table** (`PRIMARY KEY (message_id, consumer_name)`) inside the same ACID transaction for additive/relative mutations or multi-table updates.

## 19. Further Reading

- [AWS SQS Developer Guide: Visibility Timeout & At-Least-Once Delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [Microservices.io: Idempotent Consumer Pattern](https://microservices.io/patterns/communication-style/idempotent-consumer.html)

---

**Navigation:** [Previous: Idempotent Webhooks](./04-idempotent-webhooks.md) | [Section Index](./README.md) | —
