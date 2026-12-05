# Queue & Cache Decision Table

> **Intent:** Choose the right persistence and delivery mechanism—ACID SQL, Transactional Outbox, Redis Write-Behind, Redis TTL, or Cache-Aside—based on the exact acceptable data-loss budget of each workload.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Module Index](./README.md), [Queue vs Cache vs Database Decision](../async-and-caching/00-foundations/02-queue-vs-cache-vs-database-decision.md) |
| **Datastores** | Primary SQL DB, Redis, Message Queue / Outbox |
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
Teams routinely put the wrong workload in the wrong datastore: they send emails synchronously inside HTTP handlers (slowing responses and failing on SMTP blips), write view-count increments directly to PostgreSQL on every page load (causing row-lock contention), or store financial orders in Redis without ACID guarantees (losing orders on eviction or failover).

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Synchronous email + direct SQL counter update + unjittered cache
export async function viewAndPurchaseNaive(db, redis, mailer, order) {
  await db.insertOrder(order);
  await mailer.sendReceipt(order.email);           // Blocks HTTP response; crash loses email!
  await db.execute('UPDATE posts SET views = views + 1 WHERE id = $1', [order.postId]); // Hot row lock!
  await redis.set(`post:${order.postId}`, JSON.stringify(order), 'EX', 300); // Stampede when 300s expires!
}
```
**Why the naive approach breaks:**
- **Dual-write / slow response:** Calling `mailer.sendReceipt` inline adds `500ms+` to checkout and drops the receipt if the process crashes between `db.insertOrder` and `mailer.sendReceipt`.
- **Primary DB write amplification:** Updating `views = views + 1` or `last_seen` in SQL on every request saturates WAL and row locks.
- **Cache stampede:** Fixed TTL (`EX 300`) without jitter or single-flight causes thousands of concurrent requests to miss at `t = 300s` and hammer the DB simultaneously.

## 3. Forces and Constraints
- **Zero-loss durability:** Orders, payments, and auth state must commit synchronously to ACID SQL (with Outbox events in the same transaction).
- **At-least-once side effects:** Emails, webhooks, and media processing belong in an Outbox -> Queue Worker + Dead-Letter Queue (DLQ).
- **High-throughput non-urgent writes:** View counts, `last_seen`, and analytics tolerate seconds of delta loss and belong in Redis Write-Behind (`HINCRBY` / `HSET`) + periodic batch flush.
- **Ephemeral vs Bounded staleness:** Presence/typing/rate limits are ephemeral Redis TTL/scripts; hot read projections use Cache-Aside (`DEL` on write + TTL jitter + single-flight).

## 4. The Pattern
Route every workload using the **Queue & Cache Decision Table**:

| Workload | Mechanism | Acceptable Loss? |
| :--- | :--- | :--- |
| **Order / Payment / Auth** | Synchronous ACID SQL + Outbox | **None** |
| **Emails / Webhooks / Media** | Outbox -> Queue Worker + DLQ | **None** (at-least-once) |
| **View counts / `last_seen` / Analytics** | Redis Write-Behind (`HINCRBY` / `HSET`) + batch flush | **Seconds of delta** |
| **Presence / Typing / Rate Limits** | Redis TTL / Atomic Script | **Ephemeral** |
| **Hot Read Projections** | Cache-Aside (`DEL` on write + TTL jitter + single-flight) | **Bounded TTL staleness** |

```mermaid
flowchart LR
    Req["Incoming Request"] -->|"Zero Loss (Order/Pay/Auth)"| SQL["ACID SQL + Outbox"]
    SQL -.->|"Async Side Effects (Email/Webhook)"| Worker["Queue Worker + DLQ"]
    Req -->|"Seconds of Delta (Views/Analytics)"| WB["Redis Write-Behind (HINCRBY) -> Batch Flush"]
    Req -->|"Ephemeral (Presence/Rate Limit)"| TTL["Redis TTL / Lua Script"]
    Req -->|"Hot Read Projection"| CA["Cache-Aside (DEL + Jitter + Single-Flight)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// 1. Zero-loss Order + Outbox
FUNCTION placeOrder(txRunner, order)
    TRANSACTION txRunner
        saved = CALL tx.insertOrder(order)
        CALL tx.insertOutbox("order.created", saved) // Handled by Queue Worker + DLQ
    COMMIT
    RETURN saved
END FUNCTION

// 2. Write-Behind View Counter (Seconds of delta acceptable)
FUNCTION recordPostView(redis, postId)
    CALL redis.hincrby("wb:post_views", postId, 1)
END FUNCTION

// 3. Cache-Aside with TTL Jitter + Single-Flight
FUNCTION getHotProjection(redis, db, key, baseTtlSec)
    cached = CALL redis.get(key)
    IF cached IS NOT NULL THEN RETURN PARSE(cached)
    RETURN SINGLE_FLIGHT(key, () =>
        fresh = CALL db.loadProjection(key)
        jitter = RANDOM_INT(0, baseTtlSec * 0.2)
        CALL redis.setEx(key, baseTtlSec + jitter, SERIALIZE(fresh))
        RETURN fresh
    )
END FUNCTION
```

### Clean JavaScript Implementation
```js
// 1. Synchronous ACID SQL + Outbox (Zero loss for Orders / Payments / Auth)
export async function createOrderWithOutbox(txRunner, order) {
  return txRunner.inTransaction(async (tx) => {
    const saved = await tx.queryOne(
      'INSERT INTO orders (id, user_id, total_cents) VALUES ($1, $2, $3) RETURNING *',
      [order.id, order.userId, order.totalCents],
    );
    await tx.execute(
      'INSERT INTO outbox (id, topic, payload) VALUES ($1, $2, $3)',
      [crypto.randomUUID(), 'order.created', JSON.stringify({ orderId: saved.id, email: order.email })],
    );
    return saved;
  });
}

// 2. Redis Write-Behind for non-urgent counters (View counts / last_seen / analytics)
export async function bufferViewCount(redis, postId) {
  await redis.hincrby('wb:post_views', String(postId), 1);
}

export async function flushViewCountsBatch(redis, db) {
  // Atomically rename so concurrent HINCRBY writes go to a fresh hash
  const batchKey = `wb:post_views:flushing:${Date.now()}`;
  const renamed = await redis.renamenx('wb:post_views', batchKey).catch(() => 0);
  if (!renamed) return 0;

  const entries = await redis.hgetall(batchKey);
  const ids = Object.keys(entries);
  if (ids.length > 0) {
    const deltas = ids.map((id) => Number(entries[id]));
    await db.execute(
      `UPDATE posts AS p SET views = p.views + v.delta
       FROM UNNEST($1::uuid[], $2::bigint[]) AS v(id, delta)
       WHERE p.id = v.id`,
      [ids, deltas],
    );
  }
  await redis.del(batchKey);
  return ids.length;
}

// 3. Cache-Aside with single-flight & TTL jitter (Hot read projections)
export function createCacheAsideLoader({ redis, loadFromDb, baseTtlSec = 300 }) {
  const inflight = new Map();

  return async function get(key) {
    const hit = await redis.get(key);
    if (hit !== null) return JSON.parse(hit);

    if (inflight.has(key)) return inflight.get(key);

    const promise = (async () => {
      const data = await loadFromDb(key);
      if (data !== null) {
        const jitter = Math.floor(Math.random() * Math.max(1, Math.floor(baseTtlSec * 0.2)));
        await redis.set(key, JSON.stringify(data), 'EX', baseTtlSec + jitter);
      }
      return data;
    })().finally(() => inflight.delete(key));

    inflight.set(key, promise);
    return promise;
  };
}
```

### Step-by-Step Explanation
1. **`createOrderWithOutbox`**: Commits the order and its `"order.created"` outbox event in one ACID transaction. A background worker relays outbox rows to the queue (and moves poison messages to a DLQ after max retries).
2. **`bufferViewCount` + `flushViewCountsBatch`**: Absorbs thousands of `HINCRBY` increments per second in Redis, then atomically `RENAMENX`es the hash and performs a single bulk `UNNEST` `UPDATE` to PostgreSQL every few seconds.
3. **`createCacheAsideLoader`**: Coalesces concurrent cache misses for the same `key` onto one `inflight` promise (single-flight) and adds `0–20%` TTL jitter so keys do not expire in lockstep. On writes, the mutating service calls `redis.del(key)` after committing SQL.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant API as App Server
    participant SQL as Primary SQL
    participant R as Redis
    participant W as Outbox Worker

    C->>API: POST /orders (View post + Checkout)
    API->>SQL: TX: INSERT order + INSERT outbox ('order.created')
    SQL-->>API: Committed
    API-)R: HINCRBY wb:post_views post_1 1 (Write-Behind)
    API->>R: DEL cache:user_orders:u1 (Cache-Aside Invalidation)
    API-->>C: 201 Created
    W->>SQL: Poll outbox -> Publish -> Send Email / Webhook (DLQ on fail)
    W->>R: RENAMENX wb:post_views -> Bulk UPDATE posts in SQL
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE outbox (
    id UUID PRIMARY KEY,
    topic TEXT NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    published_at TIMESTAMPTZ
);
CREATE INDEX idx_outbox_unpublished ON outbox (created_at) WHERE published_at IS NULL;
```
```redis
# Write-behind hash for view counts (flushed every 5-10s)
HINCRBY wb:post_views 42 1

# Ephemeral presence key (auto-expires in 30s)
SET presence:user:42 "online" EX 30

# Cache-aside hot projection (DEL on write, jittered EX on read)
SET cache:post:42 "{\"title\":\"...\"}" EX 337
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Inline email + direct SQL view counter):**
| Step | Action | SQL Writes | Latency | On Crash / Spike |
| :--- | :--- | :---: | :---: | :--- |
| 1 | Checkout + Email + `views+1` | 2 (plus hot lock) | `650ms` | Email lost on crash; DB locked on viral post |

**Fixed (Decision Table Routing):**
| Step | Action | SQL Writes | Latency | On Crash / Spike |
| :--- | :--- | :---: | :---: | :--- |
| 1 | Checkout (`SQL + Outbox`) | 1 TX | `12ms` | Outbox guarantees email delivery |
| 2 | View count (`HINCRBY`) | 0 (batched) | `<1ms` | Viral spike absorbed in Redis |

## 9. Round Trips, Locks & Consistency Level
- **Order / Auth:** 1 ACID transaction (`READ COMMITTED`), zero loss.
- **Email / Webhook:** At-least-once via Outbox + idempotent consumer (`inbox_messages`).
- **Write-Behind:** 1 Redis `HINCRBY` per event; 1 bulk SQL `UPDATE` per flush interval (`5–10s` delta loss window on Redis crash).
- **Cache-Aside:** `DEL` on write + `TTL` jitter + single-flight; bounded staleness.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Redis crashes before flush** | Unflushed `wb:post_views` deltas (last 5–10s) are lost | Acceptable only for analytics/view counts/`last_seen`; never use write-behind for money or inventory. |
| **Cache-Aside `DEL` before TX commit** | Concurrent reader repopulates cache with pre-commit stale data | Always call `redis.del(key)` *after* the SQL transaction commits, plus keep a bounded TTL. |
| **Poison outbox message** | Worker crashes repeatedly on malformed payload | Cap retries with exponential backoff and move to a Dead-Letter Queue (DLQ) for inspection. |
| **`RENAMENX` fails if prior flush crashed** | `wb:post_views:flushing:...` lingers | Use a fixed `wb:post_views:flushing` key and drain it first if it already exists before renaming. |

## 11. Security & Privacy Notes
- **Never cache authz decisions indefinitely:** If a user is banned or a token is revoked, either keep cache TTL very short or publish an explicit `DEL` invalidation.
- **PII in Outbox / Redis:** Encrypt or minimize PII in `outbox.payload` and Redis keys; never put emails or tokens inside Redis key names (they appear in `MONITOR` and slowlogs).

## 12. Datastore Variants
| Workload | Primary Implementation | Alternative |
| :--- | :--- | :--- |
| **Order / Payment / Auth** | PostgreSQL / MySQL ACID TX + `outbox` | DynamoDB `TransactWriteItems` + DynamoDB Streams |
| **Emails / Webhooks / Media** | Outbox poller -> SQS / RabbitMQ / Kafka + DLQ | PostgreSQL `SKIP LOCKED` job table for modest scale |
| **View counts / `last_seen`** | Redis `HINCRBY` / `HSET` + batch SQL `UNNEST` flush | ClickHouse / Kafka for high-volume analytics |
| **Presence / Rate Limits** | Redis `SET EX` / Lua sliding-window script | In-memory token bucket (single-node only) |
| **Hot Read Projections** | Redis Cache-Aside (`DEL` + jitter + single-flight) | CDN / HTTP `Cache-Control` for public projections |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Crash after order commit | Kill process after TX commits, before worker runs | Outbox row persists; worker delivers email on restart |
| Viral view spike | Send 1,000 concurrent `bufferViewCount` calls | 0 SQL writes during burst; 1 bulk `UPDATE` adds `+1000` on flush |
| Cache stampede | Expire hot key and fire 50 parallel `get(key)` calls | `loadFromDb` executes **once** (single-flight) |
| Poison job | Enqueue invalid payload | Retries N times with backoff, then moves to DLQ without blocking healthy jobs |

## 14. When NOT to Use It
- **Low-traffic apps (< 10 req/s):** If a single PostgreSQL instance handles all reads and counters with `< 5%` CPU, skip Redis Cache-Aside and Write-Behind until metrics prove contention.

## 15. Related Patterns
- [Queue vs Cache vs Database Decision](../async-and-caching/00-foundations/02-queue-vs-cache-vs-database-decision.md)
- [Enqueue via Outbox](../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)
- [Non-Urgent Database Updates via Redis](../async-and-caching/02-write-behind/00-non-urgent-database-updates-via-redis.md)
- [Cache-Aside, Write-Through, and Invalidation](../async-and-caching/03-caching/00-cache-aside-write-through-and-invalidation.md)
- [Stampede Protection with Single-Flight and Jitter](../async-and-caching/03-caching/01-stampede-protection-with-single-flight-and-jitter.md)

## 16. Interview Questions
<details>
<summary>1. Why should you never use Redis Write-Behind for payment balances or inventory, even with Redis persistence enabled?</summary>
Even with AOF `everysec`, Redis can lose up to 1 second of acknowledged writes on a crash or failover, and it cannot participate in an ACID transaction with your SQL orders table. Write-Behind is only appropriate when losing a few seconds of deltas (like view counts or `last_seen`) is acceptable.
</details>

<details>
<summary>2. Why do we `DEL` a cache key on write instead of `SET`ting the new value directly?</summary>
Two concurrent writers (`W1` then `W2`) can commit to SQL in order `W1 -> W2` but write to Redis out of order (`W2 -> W1`), leaving stale `W1` data cached until TTL expiry. Deleting the key after SQL commit forces the next reader to load the latest state.
</details>

<details>
<summary>3. How do TTL jitter and single-flight work together to prevent cache stampedes?</summary>
TTL jitter spreads out key expirations over time so thousands of keys don't expire at once. Single-flight ensures that when a single hot key *does* expire, only one concurrent request queries the database while peer requests await that same promise.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Classify 4 new product features</summary>
Classify each feature using the Queue & Cache Decision Table:
1. Sending a Slack notification when a deployment finishes.
2. Tracking a user's `last_active_at` timestamp on every API call.
3. Recording a subscription invoice payment.
4. Serving a public user profile bio read 5,000 times/sec.

- **1. Slack notification:** Outbox -> Queue Worker + DLQ (at-least-once, zero loss).
- **2. `last_active_at`:** Redis Write-Behind (`HSET`) + batch flush (seconds of delta acceptable).
- **3. Invoice payment:** Synchronous ACID SQL + Outbox (zero loss).
- **4. Public profile bio:** Cache-Aside (`DEL` on write + TTL jitter + single-flight).
</details>

## 18. Summary
- **Orders / Payments / Auth:** Synchronous ACID SQL + Outbox (zero loss).
- **Emails / Webhooks / Media:** Outbox -> Queue Worker + DLQ (at-least-once).
- **View counts / `last_seen` / Analytics:** Redis Write-Behind (`HINCRBY`/`HSET`) + batch flush (seconds of delta).
- **Presence / Rate Limits:** Redis TTL / Atomic Script (ephemeral).
- **Hot Read Projections:** Cache-Aside (`DEL` on write + TTL jitter + single-flight, bounded TTL staleness).

## 19. Further Reading
- [Microservices.io: Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
- [Redis Documentation: Caching & Write-Behind Patterns](https://redis.io/docs/latest/develop/use-cases/)

---

**Navigation:** [Previous: HTTP Status Codes for Conflicts](./05-http-status-for-conflicts.md) | [Section Index](./README.md) | [Next: —](./README.md)
