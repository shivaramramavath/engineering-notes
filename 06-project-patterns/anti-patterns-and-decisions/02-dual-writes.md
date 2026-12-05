# Anti-Pattern: Dual Writes

> **Intent:** Eliminate split-brain state between your primary database and external systems (Kafka, search, email, webhooks) by writing an `outbox` row inside the same ACID database transaction.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Transactions and Isolation in Plain Words](../data-access/00-foundations/03-transactions-and-isolation-in-plain-words.md), [Outbox in the Same Transaction](../data-access/05-transactions/02-outbox-in-the-same-transaction.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite) + Message Broker / Search / Email |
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

When a customer places an order, the backend must save the order in PostgreSQL **and** notify downstream systems: publish an `order.created` event to Kafka, index the order in Elasticsearch, or send a confirmation email. If those two writes happen as separate network calls, any crash, timeout, or partial failure between them leaves the system permanently inconsistent:

- **Lost events:** The order is saved in the database, but the process crashes or Kafka times out before publishing. Fulfillment never hears about the order.
- **Ghost notifications:** The email or Kafka event is sent first, then the database transaction rolls back (e.g., due to a constraint violation or deadlock). The customer receives a confirmation email for an order that does not exist.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive Approach A: DB commit first, then external publish
await db.query('INSERT INTO orders (id, total_cents) VALUES ($1, $2)', [orderId, total]);
await kafka.publish('order.created', { orderId, total }); // Crashes or times out -> LOST EVENT!

// Naive Approach B: External publish inside an open DB transaction
await db.transaction(async (tx) => {
  await tx.query('INSERT INTO orders (id, total_cents) VALUES ($1, $2)', [orderId, total]);
  await emailService.sendReceipt(userEmail, orderId); // Slow HTTP call holds DB locks!
  // If tx.commit() fails after sendReceipt(), user gets a GHOST EMAIL!
});
```

Why both naive approaches fail:

1. **No distributed atomicity:** Two independent systems (PostgreSQL and Kafka/SMTP/Elasticsearch) cannot share a single atomic commit without heavy, brittle Two-Phase Commit (2PC)—which most SaaS APIs and brokers don't even support.
2. **Crash window:** Between `COMMIT` and `kafka.publish()`, a pod eviction, OOM kill, or network blip drops the event forever with no record that it still needs to be sent.
3. **Ghost side effects:** Calling an external API *before* `COMMIT` means a subsequent rollback (constraint failure, serialization error, app crash) leaves the external world believing an event happened that never committed.
4. **Lock contention:** Holding a database transaction open while waiting on an external HTTP/SMTP call exhausts the connection pool (see [Anti-Pattern: Locks Held Across Network Calls](./08-locks-held-across-network-calls.md)).

## 3. Forces and Constraints

- **Atomicity:** Either both the domain state change and the intent to notify are recorded, or neither is.
- **Low request latency:** The HTTP request should not wait on slow third-party webhooks or SMTP servers before returning `201 Created`.
- **At-least-once delivery:** Every committed domain change must eventually be published, even if the broker is temporarily down.
- **No distributed 2PC:** Must work with standard single-database ACID transactions.

## 4. The Pattern

Use the **Transactional Outbox** pattern: inside the **same ACID database transaction** that writes the business row (`orders`), insert an event row into an `outbox` table. Commit once. A separate background relay worker polls (or tails the WAL/CDC of) the `outbox` table and publishes pending events to Kafka/Email/Search, marking them dispatched only after acknowledgment.

```mermaid
flowchart LR
    API["API Handler"] -->|"Single ACID Tx"| DB[("Primary DB: orders + outbox")]
    DB -->|"Poll / CDC"| Relay["Outbox Relay Worker"]
    Relay -->|"Publish (at-least-once)"| Broker["Kafka / Email / Search"]
    Relay -->|"Mark published_at"| DB
```

Because `orders` and `outbox` live in the same database, they commit or roll back **atomically**. There is zero window for lost events or ghost notifications.

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE OrderWithOutboxStore
    FUNCTION createOrderAndOutbox(order, outboxEvent) -> Order
    FUNCTION claimPendingOutboxBatch(limit) -> List<OutboxEvent>
    FUNCTION markOutboxPublished(eventId) -> Void
END INTERFACE

FUNCTION placeOrder(store, idGen, input)
    order = { id: idGen.nextId(), userId: input.userId, totalCents: input.totalCents }
    event = {
        id: idGen.nextId(),
        aggregateType: "order",
        aggregateId: order.id,
        eventType: "order.created",
        payload: { orderId: order.id, userId: order.userId, totalCents: order.totalCents }
    }
    RETURN store.createOrderAndOutbox(order, event)
END FUNCTION

FUNCTION runOutboxRelayTick(store, publisher, batchSize)
    events = store.claimPendingOutboxBatch(batchSize)
    FOR EACH event IN events
        publisher.publish(event.eventType, event.id, event.payload)
        store.markOutboxPublished(event.id)
    END FOR
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

/**
 * Application service: creates order + outbox event in one atomic unit of work.
 * @param {{ createOrderAndOutbox: (order: object, event: object) => Promise<object> }} store
 * @param {{ nextId: () => string }} idGen
 * @param {{ userId: string, totalCents: number }} input
 */
export async function placeOrder(store, idGen, input) {
  if (!Number.isInteger(input.totalCents) || input.totalCents <= 0) {
    throw new RangeError('totalCents must be a positive integer.');
  }

  const order = {
    id: idGen.nextId(),
    userId: input.userId,
    totalCents: input.totalCents,
  };

  const outboxEvent = {
    id: idGen.nextId(),
    aggregateType: 'order',
    aggregateId: order.id,
    eventType: 'order.created',
    payload: {
      orderId: order.id,
      userId: order.userId,
      totalCents: order.totalCents,
    },
  };

  return store.createOrderAndOutbox(order, outboxEvent);
}

/**
 * Outbox relay worker tick: publishes pending events and marks them sent.
 * @param {{ claimPendingOutboxBatch: (limit: number) => Promise<Array<object>>, markOutboxPublished: (id: string) => Promise<void> }} store
 * @param {{ publish: (topic: string, key: string, payload: object, eventId: string) => Promise<void> }} publisher
 */
export async function relayOutboxBatch(store, publisher, batchSize = 50) {
  const events = await store.claimPendingOutboxBatch(batchSize);
  let publishedCount = 0;

  for (const event of events) {
    await publisher.publish(
      event.eventType,
      event.aggregateId,
      event.payload,
      event.id, // Pass event.id so consumers can deduplicate!
    );
    await store.markOutboxPublished(event.id);
    publishedCount += 1;
  }

  return publishedCount;
}

/**
 * PostgreSQL adapter implementing atomic order + outbox insert.
 */
export function createPgOrderOutboxStore(pool) {
  return {
    async createOrderAndOutbox(order, event) {
      const client = await pool.connect();
      try {
        await client.query('BEGIN');
        const orderRes = await client.query(
          `INSERT INTO orders (id, user_id, total_cents)
           VALUES ($1, $2, $3)
           RETURNING id, user_id, total_cents, created_at`,
          [order.id, order.userId, order.totalCents],
        );
        await client.query(
          `INSERT INTO outbox (id, aggregate_type, aggregate_id, event_type, payload)
           VALUES ($1, $2, $3, $4, $5)`,
          [event.id, event.aggregateType, event.aggregateId, event.eventType, JSON.stringify(event.payload)],
        );
        await client.query('COMMIT');
        return orderRes.rows[0];
      } catch (err) {
        await client.query('ROLLBACK');
        throw err;
      } finally {
        client.release();
      }
    },

    async claimPendingOutboxBatch(limit) {
      const res = await pool.query(
        `UPDATE outbox
         SET locked_at = NOW()
         WHERE id IN (
           SELECT id FROM outbox
           WHERE published_at IS NULL
             AND (locked_at IS NULL OR locked_at < NOW() - INTERVAL '1 minute')
           ORDER BY created_at ASC
           LIMIT $1
           FOR UPDATE SKIP LOCKED
         )
         RETURNING id, aggregate_id AS "aggregateId", event_type AS "eventType", payload`,
        [limit],
      );
      return res.rows;
    },

    async markOutboxPublished(id) {
      await pool.query('UPDATE outbox SET published_at = NOW() WHERE id = $1', [id]);
    },
  };
}
```

### Step-by-Step Explanation

1. **Single ACID transaction:** `createOrderAndOutbox` inserts into `orders` and `outbox` inside `BEGIN ... COMMIT`. If either insert fails, both roll back.
2. **No external I/O in the request transaction:** The API handler returns `201 Created` immediately after `COMMIT`, keeping DB locks short and latency predictable.
3. **Concurrent-safe claiming:** `claimPendingOutboxBatch` uses `FOR UPDATE SKIP LOCKED` with a lease (`locked_at`) so multiple relay workers can run in parallel without processing the same row simultaneously.
4. **Idempotent downstream delivery:** Passing `event.id` to `publisher.publish` allows downstream consumers (via an [Inbox Table](../data-access/03-consume-and-claim/04-inbox-table-for-exactly-once-effects.md)) to deduplicate if a worker crashes after publishing but before `markOutboxPublished`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Order API
    participant DB as Primary DB (orders + outbox)
    participant W as Outbox Relay
    participant K as Kafka / Email

    C->>API: POST /orders
    API->>DB: BEGIN
    API->>DB: INSERT INTO orders (...)
    API->>DB: INSERT INTO outbox (...)
    API->>DB: COMMIT
    DB-->>API: Committed
    API-->>C: 201 Created

    loop Async Relay
        W->>DB: Claim unpublished outbox rows (SKIP LOCKED)
        DB-->>W: [event_01]
        W->>K: Publish order.created (event_id = event_01)
        K-->>W: Ack
        W->>DB: UPDATE outbox SET published_at = NOW() WHERE id = 'event_01'
    end
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE orders (
    id          TEXT PRIMARY KEY,
    user_id     TEXT NOT NULL,
    total_cents BIGINT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE outbox (
    id             TEXT PRIMARY KEY,
    aggregate_type TEXT NOT NULL,
    aggregate_id   TEXT NOT NULL,
    event_type     TEXT NOT NULL,
    payload        JSONB NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    locked_at      TIMESTAMPTZ NULL,
    published_at   TIMESTAMPTZ NULL
);

-- Partial index keeps the hot polling query fast even if historical rows remain
CREATE INDEX outbox_unpublished_idx
    ON outbox (created_at ASC)
    WHERE published_at IS NULL;
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (DB `INSERT` then separate `kafka.publish`):**

| Step | API Process | Primary DB | Kafka Broker | State Consistency |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT INTO orders` + `COMMIT` | `[ord_01]` | `[]` | Order saved |
| 2 | Process OOM-killed / Kafka times out | `[ord_01]` | `[]` | **SPLIT-BRAIN: Event permanently lost** |

**Fixed (Transactional Outbox):**

| Step | API / Relay | Primary DB (`orders` / `outbox`) | Kafka Broker | State Consistency |
| :--- | :--- | :--- | :--- | :--- |
| 1 | API: `BEGIN`, insert `orders` + `outbox`, `COMMIT` | `orders: [ord_01]`, `outbox: [evt_01 (pending)]` | `[]` | Consistent (intent persisted) |
| 2 | Relay crashes before `publish` | `outbox: [evt_01 (pending)]` | `[]` | Lease expires; another relay picks up `evt_01` |
| 3 | Relay publishes `evt_01`, sets `published_at` | `outbox: [evt_01 (published)]` | `[evt_01]` | **Eventually consistent, zero loss** |

## 9. Round Trips, Locks & Consistency Level

- **Request-path round trips:** 1 transaction (`BEGIN` + 2 `INSERT`s + `COMMIT`, or 1 CTE `WITH ins AS (INSERT INTO orders ...) INSERT INTO outbox ...` in PostgreSQL).
- **Locking / Isolation:** Standard `READ COMMITTED`; no locks held across external network calls.
- **Delivery guarantee:** **At-least-once** delivery from DB to external broker. Consumers must be idempotent (using `event.id`) to achieve effectively-once processing.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Crash after `publish`, before `markOutboxPublished`** | Next relay picks up the same event after `locked_at` lease expires and publishes a duplicate. | Include `event.id` in the message and deduplicate on the consumer side via an inbox table. |
| **Poison event (always fails to publish)** | One malformed event blocks the relay queue forever. | Track `attempts` and `last_error`; move to a dead-letter state after `N` retries. |
| **Outbox table bloat** | Millions of published rows slow down table scans and vacuuming. | Delete published rows immediately, or run a scheduled retention job (`DELETE FROM outbox WHERE published_at < NOW() - INTERVAL '7 days'`). |
| **Out-of-order delivery** | Parallel relay workers publish `order.updated` before `order.created`. | Partition by `aggregate_id` or publish via Debezium/WAL CDC in commit order. |
| **DB transaction rolls back** | Neither `orders` nor `outbox` is persisted. | Zero ghost events; external systems never see rolled-back state. |

## 11. Security & Privacy Notes

- **PII in outbox payloads:** Avoid storing raw passwords, payment card numbers, or full PII in `outbox.payload` if published rows are retained for debugging; store entity IDs and let authorized consumers fetch sensitive fields as needed, or purge published rows promptly.
- **Payload tampering:** Ensure only the backend service writes to `outbox`, and sign outbound webhooks generated from outbox events.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Single `BEGIN ... COMMIT` or writable CTE (`WITH o AS (INSERT INTO orders ...) INSERT INTO outbox ...`) + `FOR UPDATE SKIP LOCKED` relay or Debezium WAL CDC | Partial index `WHERE published_at IS NULL` is essential to keep polling fast. |
| **MySQL** | Single InnoDB transaction (`orders` + `outbox`); MySQL 8.0+ supports `FOR UPDATE SKIP LOCKED` | Older MySQL (< 8.0) lacks `SKIP LOCKED`; use single-leader relay or Binlog CDC. |
| **SQLite** | Single transaction (`orders` + `outbox`); single-writer lock makes polling simple | Use `WAL` mode so the relay reader doesn't block API writers. |
| **MongoDB** | Multi-document ACID transaction (Replica Set) writing `orders` + `outbox`, or Change Streams on `orders` | Multi-document transactions require a replica set (not standalone `mongod`). |
| **DynamoDB** | `TransactWriteItems` (writing order + outbox item) or DynamoDB Streams | `TransactWriteItems` costs 2x WCUs and is capped at 100 items / 4 MB. |
| **Redis** | `MULTI/EXEC` or Lua script writing hash + `XADD` to a Redis Stream | Only atomic if both primary state and outbox live in the same Redis instance. |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Place order; run 1 relay tick | Order in `orders`, `outbox.published_at` set, 1 event received by broker. |
| DB rollback | Force constraint failure on `orders` or `outbox` | Neither row exists; broker receives 0 events. |
| Broker outage | Broker throws timeout during relay tick | Order remains saved; `published_at` stays `NULL`; next relay tick succeeds when broker recovers. |
| Relay crash mid-batch | Crash after `publish` before `markOutboxPublished` | Lease expires; event re-published with identical `event.id` for consumer deduplication. |

## 14. When NOT to Use It

- **Best-effort, non-critical telemetry:** If losing an occasional analytics click or debug metric on crash is acceptable, a fire-and-forget async call is simpler than maintaining an outbox table.
- **When both writes are in the same database:** You don't need an outbox to update two tables in the same Postgres instance—just use a regular transaction.

## 15. Related Patterns

- [Outbox in the Same Transaction](../data-access/05-transactions/02-outbox-in-the-same-transaction.md)
- [Avoiding Dual Writes](../data-access/05-transactions/03-avoiding-dual-writes.md)
- [Enqueue via Outbox](../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)
- [Inbox Table for Exactly-Once Effects](../data-access/03-consume-and-claim/04-inbox-table-for-exactly-once-effects.md)
- [Anti-Pattern: Locks Held Across Network Calls](./08-locks-held-across-network-calls.md)

## 16. Interview Questions

1. **Why not just wrap the DB write and the Kafka `publish()` call in a `try/catch` and roll back the DB if Kafka fails?**
   <details><summary>Answer</summary>First, you hold DB locks during a network call to Kafka, hurting throughput. Second, what if Kafka *succeeds* and then the DB `COMMIT` fails or the app crashes before `COMMIT`? Now Kafka has a ghost event for data that doesn't exist. Third, if you commit DB first and Kafka fails, rolling back the already-committed DB transaction manually is error-prone and non-atomic.</details>

2. **How do you prevent an `outbox` table from growing unboundedly?**
   <details><summary>Answer</summary>Either delete rows once `published_at` is set (or batch-delete rows older than a short retention window like 24–72 hours), use time-based table partitioning and `DROP PARTITION`, or use Log-Based CDC (Debezium) where you can delete the outbox row immediately or use Postgres logical replication slots.</details>

3. **Polling vs. CDC (Change Data Capture) for the outbox relay—what are the trade-offs?**
   <details><summary>Answer</summary>Polling (`SELECT ... FOR UPDATE SKIP LOCKED`) is simple to deploy with zero extra infrastructure and works for moderate throughput (hundreds to low thousands of events/sec). CDC (e.g., Debezium reading Postgres WAL) has sub-second latency and zero polling load on the DB, at the cost of operating Kafka Connect / Debezium.</details>

## 17. Exercises

1. **Writable CTE optimization:** Rewrite `createOrderAndOutbox` in PostgreSQL as a **single SQL statement** using a writable CTE (`WITH new_order AS (INSERT INTO orders ... RETURNING *) INSERT INTO outbox ...`) so it executes in 1 network round trip instead of 4 (`BEGIN`, `INSERT`, `INSERT`, `COMMIT`).
2. **Dead-letter handling:** Add `attempts` and `last_error` columns to `outbox` and update `relayOutboxBatch` to back off exponentially and stop retrying after 5 failures.

## 18. Summary

- Never write to your primary database and an external broker/email/search service in two uncoordinated calls.
- Persist an `outbox` row inside the exact same ACID database transaction as the domain mutation.
- Use a background relay worker (with `SKIP LOCKED` or CDC) to publish events at-least-once and include `event.id` for consumer idempotency.

## 19. Further Reading

- Chris Richardson, *Microservices Patterns*: [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- Debezium Documentation: [Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)

---

**Navigation:** [Previous: Anti-Pattern: Select-Then-Update](./01-select-then-update.md) | [Section Index](./README.md) | [Next: Anti-Pattern: N+1 Queries](./03-n-plus-one.md)
