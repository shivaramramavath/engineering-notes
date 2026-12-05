# When to Do Work Later

> **Intent:** Keep HTTP request handlers fast and reliable by deferring slow, unreliable, fan-out, or non-urgent work to asynchronous pipelines while keeping core invariant checks and primary writes synchronous.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Foundations |
| **Prerequisites** | HTTP request lifecycle, ACID transactions, basic job queues |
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

A typical web request performs a mix of critical state mutations and secondary side effects. For example, when a user publishes a post or completes a checkout:
- **Critical path:** Validate permissions, check inventory or uniqueness, and commit the primary record to the database.
- **Secondary work:** Send a confirmation email, call a third-party webhook, generate a PDF receipt, resize uploaded media, fan out notifications to 5,000 followers, reindex search documents, or increment view/analytics counters.

If all of this runs inside the synchronous HTTP handler, a single slow external API or a large fan-out stalls the request thread, exhausts the database/HTTP connection pool, and causes client timeouts—even when the core business action succeeded.

---

## 2. The Naive Approach (and Why It Fails)

The naive implementation executes every step sequentially inside the HTTP route handler before returning `201 Created` or `200 OK`:

```js
// Naive synchronous handler: mixes core invariants with slow external I/O and fan-out
async function createOrderHandler(req, res, db, mailer, searchClient, webhookClient) {
  const { userId, items } = req.body;

  // 1. Core invariant + primary DB write (5-15ms)
  const order = await db.transaction(async (tx) => {
    await tx.query('UPDATE inventory SET stock = stock - 1 WHERE sku = $1 AND stock > 0', [items[0].sku]);
    return tx.query('INSERT INTO orders (user_id, total_cents) VALUES ($1, $2) RETURNING *', [userId, 4900]);
  });

  // 2. Slow/unreliable external APIs (300ms - 30s)
  await mailer.sendReceipt(userId, order.id);
  await webhookClient.post('https://partner.example/order-hook', order);

  // 3. Fan-out / search reindex (200ms - 5s)
  await searchClient.indexOrder(order);

  return res.status(201).json(order);
}
```

### Why It Fails
1. **Tail latency amplification:** Adding 3 external network calls turns a 15ms database write into a 1–10 second HTTP request.
2. **Partial failure ambiguity:** If `mailer.sendReceipt` times out after `db.transaction` committed, returning `500` tells the client the order failed when the user was actually charged.
3. **Thread/connection pool exhaustion:** Slow downstream APIs hold Node/worker event-loop resources, sockets, or DB connections open, causing cascading 503s across unrelated endpoints.
4. **No built-in retry:** If the webhook endpoint is down for 2 minutes, the event is lost unless the client retries the entire order creation.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **User expectation** | Users expect immediate feedback on whether their action was accepted (`201`/`202`), not a spinner waiting on email delivery. |
| **Correctness & invariants** | Inventory checks, balance deductions, and unique constraints cannot be deferred—they must fail synchronously before committing. |
| **Durability vs latency** | Firing an in-memory `setImmediate` loses jobs on process crash; writing an outbox row in the same SQL transaction adds ~1–2ms but guarantees durability. |
| **Freshness** | Deferring search indexing or follower feeds introduces eventual consistency (seconds of lag). |

---

## 4. The Pattern

Split every request into a **Synchronous Core** and an **Asynchronous Tail**:

1. **Keep synchronous:** Input validation, authorization, core invariant checks (balance, stock, uniqueness), primary DB writes, and recording durable intent (e.g., an `outbox` row in the same transaction).
2. **Defer asynchronously:**
   - **Slow or unreliable external APIs:** Email, SMS, push notifications, webhooks, PDF/video transcoding.
   - **High fan-out:** Notifying followers, updating feeds, reindexing search clusters.
   - **Non-urgent metadata:** View counts, `last_seen_at`, analytics events (can even use write-behind).

```mermaid
flowchart TD
    Req["HTTP Request"] --> Validate["Validate Input & Auth"]
    Validate --> Tx["Single ACID Transaction:<br/>1. Check Invariants<br/>2. Write Primary Tables<br/>3. Insert Outbox Event"]
    Tx -->|Commit Fails| Err["Return 4xx / 5xx"]
    Tx -->|Commit Succeeds| Resp["Return 201 / 202 Immediately"]
    Tx -.->|"Async Relay / Worker"| Work["Deferred Work:<br/>Email, Webhooks, Fan-out, Search"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION handle_request(request):
    validate_schema_and_auth(request)

    BEGIN TRANSACTION
        assert_core_invariants(request)
        primary_record = insert_primary_entity(request)

        // Record durable async intent inside the same ACID boundary
        insert_outbox_event(
            event_type = "OrderCreated",
            aggregate_id = primary_record.id,
            payload = serialize(primary_record)
        )
    COMMIT TRANSACTION

    // Non-urgent telemetry can be fire-and-forget to Redis
    try_increment_ephemeral_metric("orders_created_today")

    RETURN 201 Created WITH primary_record
```

### Clean JavaScript Implementation

```js
/**
 * Classifies work and executes only the synchronous core inside the HTTP request,
 * persisting deferred work atomically in an outbox table.
 */
async function createOrderSyncCore({ db, metrics }, { userId, sku, quantity, totalCents }) {
  if (!userId || !sku || quantity <= 0) {
    const err = new Error('Invalid order payload');
    err.statusCode = 400;
    throw err;
  }

  const client = await db.connect();
  try {
    await client.query('BEGIN');

    // 1. Core invariant check + atomic mutation
    const stockRes = await client.query(
      `UPDATE inventory
       SET stock = stock - $1
       WHERE sku = $2 AND stock >= $1
       RETURNING sku, stock`,
      [quantity, sku]
    );
    if (stockRes.rowCount === 0) {
      const err = new Error('Insufficient inventory');
      err.statusCode = 409;
      throw err;
    }

    // 2. Primary entity write
    const orderRes = await client.query(
      `INSERT INTO orders (user_id, sku, quantity, total_cents, status)
       VALUES ($1, $2, $3, $4, 'confirmed')
       RETURNING id, user_id, sku, quantity, total_cents, created_at`,
      [userId, sku, quantity, totalCents]
    );
    const order = orderRes.rows[0];

    // 3. Durable deferred work intent (email, webhook, search reindex)
    await client.query(
      `INSERT INTO outbox_events (aggregate_type, aggregate_id, event_type, payload)
       VALUES ('order', $1, 'order.confirmed', $2::jsonb)`,
      [order.id, JSON.stringify({ orderId: order.id, userId, sku, totalCents })]
    );

    await client.query('COMMIT');

    // 4. Non-urgent metadata: best-effort, never fails the HTTP response
    metrics.increment('orders.confirmed').catch(() => {});

    return order;
  } catch (err) {
    await client.query('ROLLBACK').catch(() => {});
    throw err;
  } finally {
    client.release();
  }
}
```

### Step-by-Step Explanation
1. **Input validation first:** Reject malformed payloads before acquiring a database connection.
2. **Single `BEGIN ... COMMIT` block:** Combines the inventory decrement (`stock >= $1`), the `orders` insert, and the `outbox_events` insert. Either all three succeed or none do.
3. **No external I/O inside the transaction:** Email, webhooks, and search indexing are represented solely by the `outbox_events` row, keeping lock duration under a few milliseconds.
4. **Best-effort non-urgent metrics:** `metrics.increment` runs after `COMMIT` with `.catch(() => {})` so a telemetry hiccup never turns a committed order into a `500`.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant API as API Handler
    participant DB as Primary SQL DB
    participant W as Background Worker
    participant Ext as Mailer / Webhook / Search

    C->>API: POST /orders
    API->>DB: BEGIN
    API->>DB: UPDATE inventory (check stock >= qty)
    API->>DB: INSERT INTO orders
    API->>DB: INSERT INTO outbox_events ('order.confirmed')
    API->>DB: COMMIT
    DB-->>API: OK
    API-->>C: 201 Created (order)

    Note over W,Ext: Asynchronous Tail (decoupled from HTTP latency)
    W->>DB: Poll / Claim outbox_events
    DB-->>W: order.confirmed
    W->>Ext: Send receipt + post webhook + index search
    Ext-->>W: 200 OK
    W->>DB: Mark outbox_event processed
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE orders (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id      BIGINT NOT NULL,
    sku          TEXT NOT NULL,
    quantity     INT NOT NULL CHECK (quantity > 0),
    total_cents  INT NOT NULL CHECK (total_cents >= 0),
    status       TEXT NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE outbox_events (
    id             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    aggregate_type TEXT NOT NULL,
    aggregate_id   BIGINT NOT NULL,
    event_type     TEXT NOT NULL,
    payload        JSONB NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at   TIMESTAMPTZ
);

CREATE INDEX idx_outbox_unprocessed
    ON outbox_events (created_at)
    WHERE processed_at IS NULL;
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: User submits `POST /orders` while the email provider is experiencing a 12-second outage and the search cluster returns `503`.

| Step | Naive Synchronous Handler | Synchronous Core + Deferred Tail |
| :--- | :--- | :--- |
| `t=0ms` | Begin DB transaction, deduct stock, insert order | Begin DB transaction, deduct stock, insert order, insert outbox row |
| `t=8ms` | Commit DB transaction | Commit DB transaction |
| `t=9ms` | Call `mailer.sendReceipt()` (hangs) | Return `201 Created` to client (request finished in 9ms) |
| `t=12,009ms` | Mailer times out; handler throws `500` to client | Background worker retries mailer with exponential backoff |
| `t=12,010ms` | Client retries `POST /orders` -> duplicate order! | Search cluster recovers; worker completes indexing cleanly |

---

## 9. Round Trips, Locks & Consistency Level

- **HTTP Round Trips:** 1 client-to-API round trip; 1 SQL transaction (3–4 statements, or pipelined/CTE into 1 round trip).
- **Locks:** Row-level lock on `inventory` and insert into `orders`/`outbox_events` held only for ~5ms instead of seconds.
- **Consistency Level:** **Strong consistency** for core invariants (`inventory`, `orders`); **eventual consistency** for side effects (email, search index, follower feeds).

---

## 10. Failure Modes & Edge Cases

1. **Client expects immediate side effect:** If the UI redirects to `/receipt.pdf` immediately after `201`, the PDF may not exist yet. Fix: return `202 Accepted` with a job status URL or render an HTML/pending state that polls/subscribes.
2. **Process crashes before enqueuing:** Using in-memory `setTimeout` or publishing to Redis/RabbitMQ *after* `COMMIT` risks losing the job on crash. Fix: write to `outbox_events` inside the DB transaction.
3. **Unbounded queue growth:** If workers cannot keep up with fan-out jobs, queue depth grows until memory/disk fills. Fix: apply backpressure and concurrency limits.

---

## 11. Security & Privacy Notes

- **PII in payloads:** Avoid storing raw credit card numbers, passwords, or excessive PII in `outbox_events.payload` or queue messages; pass entity IDs (`orderId`, `userId`) and let the worker fetch only what it needs.
- **Authorization at enqueue time:** Always verify permissions synchronously before writing the outbox row so unauthorized users cannot trigger background jobs.

---

## 12. Datastore Variants

| Datastore | How Deferred Work Is Recorded |
| :--- | :--- |
| **PostgreSQL** | `outbox_events` table in same transaction + partial index `WHERE processed_at IS NULL` or logical replication (CDC). |
| **MySQL** | `outbox_events` InnoDB table in same transaction; polled via `SELECT ... FOR UPDATE SKIP LOCKED` (MySQL 8+). |
| **SQLite** | Same-DB `outbox` table; single-writer lock means keeping transactions short is even more critical. |
| **Redis** | Used for non-urgent metadata (`HINCRBY` for view counts) or as the downstream broker (`Streams` / `Lists`), not as the atomic partner to SQL. |
| **MongoDB / DynamoDB** | Multi-document transaction or DynamoDB TransactWriteItems writing entity + outbox item, or DynamoDB Streams for CDC. |
| **Client State** | Optimistic UI updates with a `pending` badge while polling or listening via SSE/WebSocket for completion. |

---

## 13. Test Checklist

- [ ] Core invariant failure (e.g., `stock = 0`) rolls back both `orders` and `outbox_events` (zero orphaned events).
- [ ] Downstream outage (mailer/webhook down) does not fail or slow down `POST /orders`.
- [ ] Non-urgent telemetry failure (`metrics.increment` throws) does not fail a committed request.
- [ ] Worker processes the deferred `outbox_events` row and marks `processed_at`.

---

## 14. When NOT to Use It

- **Strict synchronous read-your-own-writes for the side effect:** e.g., a payment authorization check with Stripe that *must* approve or decline before creating the order.
- **Simple, fast, local operations:** Writing a single audit row in the same database takes <1ms and belongs inside the same transaction, not a background queue.

---

## 15. Related Patterns

- [Delivery Guarantees](./01-delivery-guarantees.md)
- [Queue vs Cache vs Database Decision](./02-queue-vs-cache-vs-database-decision.md)
- [Enqueue via Outbox](../01-queues-and-workers/00-enqueue-via-outbox.md)
- [When Not to Defer](../02-write-behind/04-when-not-to-defer.md)

---

## 16. Interview Questions

1. **Why shouldn't you call `redis.lpush()` right after `db.commit()` instead of using an outbox table?**
   <details><summary>Answer</summary>If the process crashes, loses network connectivity, or Redis is briefly unavailable between `db.commit()` and `redis.lpush()`, the database state is committed but the background job is permanently lost (dual-write problem).</details>

2. **Which parts of a "Publish Video" endpoint belong in the synchronous path vs the asynchronous path?**
   <details><summary>Answer</summary>Synchronous: auth check, quota check, inserting the video metadata row (`status = 'processing'`), and creating the outbox event. Asynchronous: video transcoding, thumbnail generation, CDN invalidation, subscriber notifications, and search indexing.</details>

3. **How do you handle a UI that wants to show a generated PDF right after the user clicks "Generate"?**
   <details><summary>Answer</summary>Return `202 Accepted` with a `jobId` or `statusUrl`, render a "Generating..." state in the UI, and either poll `GET /jobs/:id` or push completion over SSE/WebSocket.</details>

---

## 17. Exercises

1. Audit an existing `POST /users/signup` handler that validates email uniqueness, hashes the password, inserts the user, sends a welcome email, creates a Stripe customer, and seeds 50 sample records. Classify each step as **Synchronous Core** or **Deferred Tail**.
2. Refactor the handler to return `201 Created` in under 30ms using an `outbox_events` row.

---

## 18. Summary

Deferring slow external APIs, high fan-out work, and non-urgent metadata off the HTTP request path protects tail latency and prevents cascading failures. Keep **only** core invariant checks, primary DB writes, and durable outbox intent inside the synchronous transaction.

---

## 19. Further Reading

- *Designing Data-Intensive Applications* (Martin Kleppmann) — Chapter 11: Stream Processing & Dual Writes
- *Enterprise Integration Patterns* (Gregor Hohpe & Bobby Woolf) — Asynchronous Messaging

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Delivery Guarantees](./01-delivery-guarantees.md)
