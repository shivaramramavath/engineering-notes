# Enqueue via Outbox

> **Intent:** Guarantee atomic, zero-loss job enqueueing by inserting the job or event into a database `outbox` table inside the exact same ACID transaction as the business mutation.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Queues & Workers |
| **Prerequisites** | ACID transactions, delivery guarantees, basic message brokers |
| **Datastores** | PostgreSQL, Redis / SQS / RabbitMQ |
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

When an API request updates the database (e.g., creates an `invoice` or marks a `user` verified) and also needs to enqueue a background job (e.g., send an invoice email or publish a domain event to SQS/Redis/RabbitMQ), you are writing to **two separate systems** that do not share a distributed transaction:
- If you enqueue to Redis/SQS **before** `COMMIT` and the DB transaction rolls back, workers process a **ghost job** for a record that does not exist.
- If you enqueue **after** `COMMIT` and the app crashes or the broker times out, the DB change is committed but the job is **permanently lost**.

---

## 2. The Naive Approach (and Why It Fails)

The naive approach performs a dual write—committing to PostgreSQL and then calling `queue.publish()` (or vice versa):

```js
// Naive dual-write: ghost jobs if published before COMMIT, lost jobs if after COMMIT
async function approvePayoutNaive(db, sqs, payoutId) {
  await db.query('BEGIN');
  await db.query("UPDATE payouts SET status = 'approved' WHERE id = $1", [payoutId]);
  await db.query('COMMIT');

  // Crash or network timeout right here = payout approved in DB, but NEVER paid out!
  await sqs.sendMessage({ QueueUrl: 'payouts', MessageBody: JSON.stringify({ payoutId }) });
}
```

### Why It Fails
1. **Lost jobs (publish after `COMMIT`):** A process crash, OOM kill, or transient network blip to SQS/Redis drops the job forever while the DB remains `approved`.
2. **Ghost jobs (publish before `COMMIT`):** A worker may pick up the message before `COMMIT` finishes (seeing stale data) or after `ROLLBACK` (executing a payout that was rejected).
3. **Out-of-order visibility:** Even without a crash, concurrent requests can publish to the broker in a different order than their DB commits.

---

## 3. Forces and Constraints

| Force | Tension |
| :--- | :--- |
| **Atomicity** | Two-Phase Commit (2PC/XA) across Postgres and Redis/SQS is slow, brittle, or unsupported. |
| **Latency** | Adding an `INSERT INTO outbox` in the same SQL transaction adds <1ms, whereas waiting on a remote broker adds network latency. |
| **Relay overhead** | Polling the `outbox` table or tailing the WAL (CDC) adds a separate relay process and slight dispatch lag (10–500ms). |
| **At-least-once relay** | If the relay publishes to the broker and crashes before marking `published_at`, it will publish a duplicate—so consumers must be idempotent. |

---

## 4. The Pattern

Write the business mutation and an `outbox` row inside the **same local ACID transaction**. A separate **Outbox Relay** (either polling with `FOR UPDATE SKIP LOCKED` or reading WAL via Debezium/CDC) reads unpublished rows, publishes them to the broker, and marks them published.

```mermaid
flowchart LR
    API["API Request"] --> Tx["Single SQL Transaction:<br/>1. UPDATE business_table<br/>2. INSERT INTO outbox"]
    Tx -->|COMMIT| DB[("Primary SQL DB")]
    DB -->|"Poll (SKIP LOCKED) or CDC"| Relay["Outbox Relay"]
    Relay -->|"Publish"| Broker["Message Broker (SQS / Redis / RabbitMQ)"]
    Relay -->|"Mark published_at"| DB
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
// Producer (inside HTTP request)
FUNCTION approve_payout(db, payout_id):
    BEGIN TRANSACTION
        UPDATE payouts SET status = 'approved' WHERE id = payout_id AND status = 'pending'
        INSERT INTO outbox (topic, dedup_key, payload)
        VALUES ('payouts.approved', 'payout:' + payout_id, { payout_id })
    COMMIT TRANSACTION

// Relay (background loop)
FUNCTION run_outbox_relay(db, broker):
    WHILE running:
        BEGIN TRANSACTION
            rows = SELECT id, topic, dedup_key, payload FROM outbox
                   WHERE published_at IS NULL
                   ORDER BY id ASC LIMIT 50
                   FOR UPDATE SKIP LOCKED
            FOR row IN rows:
                broker.publish(row.topic, row.dedup_key, row.payload)
                UPDATE outbox SET published_at = NOW() WHERE id = row.id
        COMMIT TRANSACTION
        IF rows.length == 0: SLEEP(200ms)
```

### Clean JavaScript Implementation

```js
/**
 * Atomically approves a payout and enqueues the downstream transfer job
 * via the outbox table inside a single PostgreSQL transaction.
 */
async function approvePayoutWithOutbox(db, payoutId) {
  const client = await db.connect();
  try {
    await client.query('BEGIN');

    const updateRes = await client.query(
      `UPDATE payouts
       SET status = 'approved', approved_at = now()
       WHERE id = $1 AND status = 'pending'
       RETURNING id, amount_cents, destination_account`,
      [payoutId]
    );

    if (updateRes.rowCount === 0) {
      await client.query('ROLLBACK');
      return { approved: false };
    }

    const payout = updateRes.rows[0];

    await client.query(
      `INSERT INTO outbox (topic, dedup_key, payload)
       VALUES ($1, $2, $3::jsonb)`,
      [
        'payouts.approved',
        `payout:${payout.id}`,
        JSON.stringify({
          payoutId: payout.id,
          amountCents: payout.amount_cents,
          destinationAccount: payout.destination_account,
        }),
      ]
    );

    await client.query('COMMIT');
    return { approved: true, payout };
  } catch (err) {
    await client.query('ROLLBACK').catch(() => {});
    throw err;
  } finally {
    client.release();
  }
}

/**
 * Outbox relay batch: claims unpublished rows with SKIP LOCKED,
 * publishes to the broker, and marks them published.
 */
async function relayOutboxBatch(db, broker, batchSize = 50) {
  const client = await db.connect();
  try {
    await client.query('BEGIN');

    const { rows } = await client.query(
      `SELECT id, topic, dedup_key, payload
       FROM outbox
       WHERE published_at IS NULL
       ORDER BY id ASC
       LIMIT $1
       FOR UPDATE SKIP LOCKED`,
      [batchSize]
    );

    if (rows.length === 0) {
      await client.query('COMMIT');
      return 0;
    }

    const publishedIds = [];
    for (const row of rows) {
      await broker.publish(row.topic, {
        messageId: row.dedup_key,
        payload: row.payload,
      });
      publishedIds.push(row.id);
    }

    await client.query(
      `UPDATE outbox
       SET published_at = now()
       WHERE id = ANY($1::bigint[])`,
      [publishedIds]
    );

    await client.query('COMMIT');
    return publishedIds.length;
  } catch (err) {
    await client.query('ROLLBACK').catch(() => {});
    throw err;
  } finally {
    client.release();
  }
}
```

### Step-by-Step Explanation
1. **Atomic enqueue:** `UPDATE payouts` and `INSERT INTO outbox` share one `BEGIN ... COMMIT` block. Neither ghost jobs nor lost jobs can occur.
2. **Deterministic `dedup_key`:** Passing `payout:${payout.id}` as `messageId` lets downstream idempotent consumers safely ignore duplicate publications.
3. **`FOR UPDATE SKIP LOCKED`:** Multiple relay instances can run concurrently without blocking each other or double-claiming the same batch.
4. **Partial index scan:** Filtering `WHERE published_at IS NULL` hits a tiny partial index of only pending rows, keeping relay queries fast even if historical rows remain briefly before cleanup.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant API as API Handler
    participant DB as Primary SQL DB
    participant Relay as Outbox Relay
    participant B as Broker (SQS / Redis)

    API->>DB: BEGIN
    API->>DB: UPDATE payouts SET status = 'approved'
    API->>DB: INSERT INTO outbox ('payouts.approved')
    API->>DB: COMMIT
    DB-->>API: OK

    Relay->>DB: BEGIN + SELECT ... WHERE published_at IS NULL FOR UPDATE SKIP LOCKED
    DB-->>Relay: [outbox row #901]
    Relay->>B: publish(messageId: 'payout:42', payload)
    B-->>Relay: ACK
    Relay->>DB: UPDATE outbox SET published_at = now() WHERE id = 901
    Relay->>DB: COMMIT
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE outbox (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    topic        TEXT NOT NULL,
    dedup_key    TEXT NOT NULL,
    payload      JSONB NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at TIMESTAMPTZ
);

-- Keeps polling O(pending) instead of scanning millions of historical rows
CREATE INDEX idx_outbox_unpublished
    ON outbox (id)
    WHERE published_at IS NULL;
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: `approvePayout(42)` commits to PostgreSQL, then the Node.js process crashes (`SIGKILL`) 2ms later before calling `sqs.sendMessage`.

| Step | Naive Dual-Write | Enqueue via Outbox |
| :--- | :--- | :--- |
| `t=0ms` | `UPDATE payouts` + `COMMIT` | `UPDATE payouts` + `INSERT outbox` + `COMMIT` |
| `t=2ms` | Process crashes (`SIGKILL`) before `sqs.sendMessage` | Process crashes (`SIGKILL`) |
| `t=500ms` | Payout #42 is `approved` in DB, **never sent to SQS** | Outbox Relay queries `WHERE published_at IS NULL` and finds row #901 |
| `t=510ms` | Customer never receives payout (silent data loss) | Relay publishes `payouts.approved` to SQS and sets `published_at` |

---

## 9. Round Trips, Locks & Consistency Level

- **API Request:** 1 SQL transaction (0 extra network hops to the broker).
- **Relay:** 1 transaction per batch of 50–100 rows; `SKIP LOCKED` avoids lock waits between relay replicas.
- **Consistency Level:** **Atomic** between business state and job intent; **at-least-once** delivery from relay to broker (requires idempotent consumer).

---

## 10. Failure Modes & Edge Cases

1. **Broker succeeds, `UPDATE outbox` fails:** If the relay publishes row #901 to SQS and crashes before `COMMIT`, the next relay run will publish row #901 again. Fix: consumers use `inbox_messages` keyed on `dedup_key`.
2. **One bad payload blocks the batch:** If `broker.publish` fails on row #3 of a 50-row batch, rolling back the whole batch retries rows #1 and #2 repeatedly. Fix: publish row-by-row or track `attempts` / `last_error` per outbox row and move failed rows out after `N` attempts.
3. **Table bloat:** Leaving millions of `published_at IS NOT NULL` rows bloats disk. Fix: delete rows older than 24–72 hours in batches, or partition `outbox` by day/hour and `DROP` old partitions.

---

## 11. Security & Privacy Notes

- **Minimal payload:** Store IDs and non-sensitive event metadata in `outbox.payload`; avoid storing raw secrets, tokens, or full PII if the broker has broader access controls than the database.
- **Retention:** Purge published `outbox` rows promptly so PII isn't retained unnecessarily.

---

## 12. Datastore Variants

| Datastore | Outbox Implementation |
| :--- | :--- |
| **PostgreSQL** | `outbox` table + partial index `WHERE published_at IS NULL` + `FOR UPDATE SKIP LOCKED`, or logical replication (Debezium). |
| **MySQL 8+** | InnoDB `outbox` table + `FOR UPDATE SKIP LOCKED` (use a composite index `(published_at, id)` since MySQL lacks partial indexes). |
| **SQLite** | Same-DB `outbox` table; single writer means a single in-process relay goroutine/loop claims and marks rows. |
| **Redis** | Cannot participate in a SQL transaction; Redis acts as the *destination* broker that the SQL Outbox Relay publishes into. |
| **MongoDB / DynamoDB** | Write entity + outbox doc in a multi-document transaction (`TransactWriteItems` in DynamoDB), or tail DynamoDB Streams / MongoDB Change Streams. |
| **Client State** | Offline-first clients use a local IndexedDB/SQLite outbox queue of pending mutations synced when online. |

---

## 13. Test Checklist

- [ ] Rolling back the business transaction rolls back the `outbox` insert (zero ghost jobs).
- [ ] Simulating a broker outage during the HTTP request does not fail the HTTP request; the `outbox` row is relayed once the broker recovers.
- [ ] Running two concurrent relay workers processes each `outbox` row without lock errors (`SKIP LOCKED`).
- [ ] A crash between `broker.publish` and `UPDATE outbox` results in redelivery that the idempotent consumer handles safely.

---

## 14. When NOT to Use It

- **Ephemeral, loss-tolerant events:** Metrics, typing indicators, or analytics clicks where losing 0.1% of events on crash is fine—fire-and-forget directly to Redis/Kafka.
- **No database mutation:** If the request doesn't write to a database at all (e.g., `POST /send-contact-email`), you can enqueue directly to the broker with a synchronous error if the broker is down.

---

## 15. Related Patterns

- [When to Do Work Later](../00-foundations/00-when-to-do-work-later.md)
- [Delivery Guarantees](../00-foundations/01-delivery-guarantees.md)
- [Worker Loop](./01-worker-loop.md)
- [Job Idempotency](./04-job-idempotency.md)

---

## 16. Interview Questions

1. **Why can't you just wrap `db.commit()` and `sqs.sendMessage()` in a `try/catch` and roll back if SQS fails?**
   <details><summary>Answer</summary>If `sqs.sendMessage()` runs *before* `db.commit()`, SQS succeeds and then `db.commit()` can still fail (ghost job). If `sqs.sendMessage()` runs *after* `db.commit()`, you can no longer roll back the committed SQL transaction—and if the process crashes right after `commit()`, the `catch` block never even runs (lost job).</details>

2. **Polling `outbox` vs Change Data Capture (Debezium): when do you choose each?**
   <details><summary>Answer</summary>Polling with `SKIP LOCKED` is simple to operate (no Kafka Connect/Debezium cluster) and handles hundreds to a few thousand events/sec easily. CDC via WAL tailing shines at high throughput, sub-50ms dispatch latency, or when you want zero polling queries on the primary DB.</details>

3. **Why does the Outbox pattern still require an idempotent consumer?**
   <details><summary>Answer</summary>Because the relay can publish a message to the broker and crash before marking `published_at` in the DB, causing it to republish the same outbox row on restart (at-least-once delivery).</details>

---

## 17. Exercises

1. Add an `outbox` table to a `POST /orders` endpoint and verify with a test that forcing `ROLLBACK` leaves 0 rows in `outbox`.
2. Implement a `relayOutboxBatch` loop and add a cleanup query that deletes `published_at < now() - interval '7 days'` in batches of 1,000.

---

## 18. Summary

Never dual-write to a database and a message broker. Insert the job/event into an `outbox` table inside the same ACID transaction as your business mutation, and let a background relay publish it to the broker at-least-once.

---

## 19. Further Reading

- Microservices.io — Transactional Outbox Pattern (Chris Richardson)
- Debezium Documentation — Outbox Event Router

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Worker Loop](./01-worker-loop.md)
