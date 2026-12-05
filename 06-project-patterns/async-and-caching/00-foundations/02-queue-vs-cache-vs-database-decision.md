# Queue vs Cache vs Database Decision

> **Intent:** Route every piece of data or work to the right storage primitive—Primary SQL DB for source-of-truth invariants, Redis Cache/Write-Behind for hot ephemeral reads and counters, and Outbox + Queue for reliable background work.

| Field | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Async & Caching — Foundations |
| **Prerequisites** | Relational databases, Redis basics, message queues |
| **Datastores** | PostgreSQL, Redis, Message Broker |
| **Estimated Time** | 20 minutes |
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

Teams frequently misuse infrastructure primitives because each store *can* technically mimic the others:
- Using **PostgreSQL** as both a high-churn view-counter store and a high-throughput job queue (causing table bloat, autovacuum pressure, and lock contention).
- Using **Redis** as the primary source of truth for user balances or orders (risking data loss on eviction or restart).
- Using a **Queue** for synchronous user-facing reads or cache invalidation without a source-of-truth fallback.

Choosing the wrong store creates either **correctness bugs** (lost financial/invariant data) or **scalability bottlenecks** (row-lock storms on hot counters).

---

## 2. The Naive Approach (and Why It Fails)

The naive approach puts everything in one store—for example, incrementing a post's `view_count` directly in PostgreSQL on every page load while also polling `SELECT * FROM jobs` every 50ms:

```js
// Naive: using the Primary SQL DB for hot ephemeral counters on every read
async function viewPostHandler(req, res, db) {
  const { postId } = req.params;

  // Row-lock contention on viral posts!
  await db.query('UPDATE posts SET view_count = view_count + 1 WHERE id = $1', [postId]);
  const { rows } = await db.query('SELECT * FROM posts WHERE id = $1', [postId]);

  return res.json(rows[0]);
}
```

### Why It Fails
1. **Row-lock serialization:** On a viral post getting 5,000 requests/sec, every `UPDATE posts` acquires a row-level exclusive lock, serializing reads and exhausting the DB connection pool.
2. **Write amplification & MVCC bloat:** PostgreSQL creates a new tuple version on every `UPDATE`, generating massive dead-tuple churn for a non-critical counter.
3. **Wasted IOPS:** Syncing `view_count` to disk via WAL on every page load competes with critical checkout/order transactions.

---

## 3. Forces and Constraints

| Need | Store | Why |
| :--- | :--- | :--- |
| **Source of truth / ACID invariants** | **Primary SQL DB** | Constraints (`CHECK`, `UNIQUE`, `FK`), multi-row transactions, durable WAL |
| **Fast ephemeral reads / hot counters** | **Redis Cache / Write-Behind** | Sub-ms in-memory latency, TTLs, atomic `INCR`/`HINCRBY` without row locks |
| **Reliable background work** | **Outbox + Queue / Broker** | Retries, exponential backoff, Dead Letter Queues (DLQs), backpressure |

---

## 4. The Pattern

Evaluate every feature along two axes—**Durability/Invariant Strictness** and **Access Latency/Churn**—and route it to the matching store:

```mermaid
flowchart TD
    Start["New Data or Workload"] --> Q1{"Requires ACID invariants<br/>or relational source of truth?"}
    Q1 -->|Yes| SQL["Primary SQL DB<br/>(Orders, Balances, Auth, Outbox)"]
    Q1 -->|No| Q2{"Is it a background task<br/>needing retries / DLQ?"}
    Q2 -->|Yes| Queue["Outbox + Queue / Broker<br/>(Emails, Webhooks, Transcoding)"]
    Q2 -->|No| Redis["Redis Cache / Write-Behind<br/>(Hot Reads, View Counts, Rate Limits)"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION handle_post_view(post_id, user_id):
    // 1. Hot read from Redis Cache (fallback to Primary SQL DB on miss)
    post = redis.get("post:" + post_id)
    IF post IS NULL:
        post = sql.query("SELECT id, title, body FROM posts WHERE id = ?", post_id)
        redis.set("post:" + post_id, post, TTL = 300s)

    // 2. Hot counter in Redis (write-behind, flushed periodically to SQL)
    redis.hincrby("dirty:post_views", post_id, 1)

    RETURN post

FUNCTION handle_post_like(post_id, user_id):
    // Source-of-truth invariant (1 like per user per post) -> Primary SQL DB + Outbox
    BEGIN SQL TRANSACTION
        INSERT INTO post_likes (post_id, user_id) VALUES (post_id, user_id)
        INSERT INTO outbox_events (event_type, payload) VALUES ('post.liked', {post_id, user_id})
    COMMIT SQL TRANSACTION
```

### Clean JavaScript Implementation

```js
/**
 * Demonstrates routing each concern to its appropriate datastore:
 * - Cache-aside read via Redis (with SQL fallback)
 * - Hot view counter via Redis HINCRBY (write-behind)
 * - Authoritative like + notification intent via PostgreSQL transaction
 */
class PostService {
  constructor({ db, redis }) {
    this.db = db;
    this.redis = redis;
  }

  async getPostAndTrackView(postId) {
    const cacheKey = `post:v1:${postId}`;
    let post = null;

    // 1. Fast ephemeral read from Redis
    const cached = await this.redis.get(cacheKey);
    if (cached) {
      post = JSON.parse(cached);
    } else {
      // Fallback to source-of-truth SQL DB
      const { rows } = await this.db.query(
        'SELECT id, title, body, view_count FROM posts WHERE id = $1',
        [postId]
      );
      if (rows.length === 0) return null;
      post = rows[0];
      await this.redis.set(cacheKey, JSON.stringify(post), 'EX', 300);
    }

    // 2. Hot counter in Redis (no SQL row lock); flushed in batches by a worker
    this.redis.hincrby('dirty:post_views', String(postId), 1).catch(() => {});

    return post;
  }

  async likePost(postId, userId) {
    const client = await this.db.connect();
    try {
      await client.query('BEGIN');

      // 3. Authoritative invariant in SQL (UNIQUE(post_id, user_id))
      const res = await client.query(
        `INSERT INTO post_likes (post_id, user_id)
         VALUES ($1, $2)
         ON CONFLICT (post_id, user_id) DO NOTHING
         RETURNING post_id`,
        [postId, userId]
      );

      if (res.rowCount > 0) {
        // 4. Reliable background notification via Outbox -> Queue
        await client.query(
          `INSERT INTO outbox_events (aggregate_type, aggregate_id, event_type, payload)
           VALUES ('post', $1, 'post.liked', $2::jsonb)`,
          [postId, JSON.stringify({ postId, userId })]
        );
      }

      await client.query('COMMIT');
      return { liked: res.rowCount > 0 };
    } catch (err) {
      await client.query('ROLLBACK').catch(() => {});
      throw err;
    } finally {
      client.release();
    }
  }
}
```

### Step-by-Step Explanation
1. **Cache-aside read (`redis.get` -> `db.query`):** Keeps read latency sub-millisecond for hot posts while preserving PostgreSQL as the source of truth on cache miss.
2. **Hot counter (`redis.hincrby`):** Absorbs thousands of increments per second in memory without locking the `posts` row in PostgreSQL.
3. **Authoritative invariant (`post_likes`):** Enforces "one like per user per post" via a SQL `UNIQUE` constraint inside an ACID transaction.
4. **Reliable background work (`outbox_events`):** Records the notification intent atomically with the like so a worker can retry emails/push notifications via a queue.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant API as PostService
    participant R as Redis (Cache + Counters)
    participant DB as Primary SQL DB
    participant Q as Queue / Worker

    C->>API: GET /posts/42
    API->>R: GET post:v1:42
    R-->>API: Cache Hit (JSON)
    API->>R: HINCRBY dirty:post_views 42 1
    API-->>C: 200 OK (post)

    C->>API: POST /posts/42/like
    API->>DB: BEGIN + INSERT post_likes + INSERT outbox_events + COMMIT
    DB-->>API: OK
    API-->>C: 200 OK (liked)
    DB-->>Q: Outbox relay publishes post.liked
```

---

## 7. Data Model & Constraints Required

```sql
-- Source of truth in Primary SQL DB
CREATE TABLE posts (
    id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title      TEXT NOT NULL,
    body       TEXT NOT NULL,
    view_count BIGINT NOT NULL DEFAULT 0
);

CREATE TABLE post_likes (
    post_id    BIGINT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    user_id    BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (post_id, user_id)
);
```

```redis
# Hot cache with TTL
SET post:v1:42 "{\"id\":42,\"title\":\"...\"}" EX 300

# Write-behind counter hash
HINCRBY dirty:post_views 42 1
```

---

## 8. Trace Tables (Naive vs Fixed)

Scenario: A viral post (`id=42`) receives 2,000 views/sec and 50 likes/sec.

| Metric | All-in-SQL (Naive) | Split by Store (Fixed) |
| :--- | :--- | :--- |
| View latency (p99) | 180ms+ (row lock queue on `posts.id=42`) | <2ms (`GET` + `HINCRBY` in Redis) |
| SQL writes/sec for views | 2,000 `UPDATE`s/sec | 1 batched `UPDATE` every 10s (0.1/sec) |
| Like uniqueness | Enforced by SQL PK | Enforced by SQL PK |
| Notification reliability | Lost if inline push fails | Retried via Outbox + Queue + DLQ |

---

## 9. Round Trips, Locks & Consistency Level

- **Hot reads/counters:** 1–2 Redis round trips, zero SQL row locks, eventual consistency (TTL + write-behind flush lag).
- **Invariants & outbox:** 1 SQL transaction, short row locks, strong ACID consistency.

---

## 10. Failure Modes & Edge Cases

1. **Redis eviction or restart:** Cached `post:v1:42` is simply re-fetched from SQL. Unflushed `dirty:post_views` counters since the last flush may be lost unless Redis AOF is enabled—acceptable for view counts, unacceptable for billing.
2. **Stale cache after post edit:** Updating `posts.title` in SQL leaves old data in Redis until `EX 300` expires. Fix: explicitly `DEL post:v1:42` or use versioned keys.
3. **Treating Redis `List` as a durable queue without `AOF`/acks:** `LPOP` removes the item immediately; if the worker crashes, the job is lost. Use Outbox + `Streams` (`XREADGROUP`/`XACK`) or a dedicated broker.

---

## 11. Security & Privacy Notes

- **Do not cache per-user private data under shared keys:** Always include `userId` or permissions scope in cache keys if the payload varies by viewer.
- **Keep auth/session revocation authoritative:** If you cache permissions in Redis, use short TTLs or explicit invalidation on role change.

---

## 12. Datastore Variants

| Workload | PostgreSQL / MySQL / SQLite | Redis | Dedicated Queue (SQS / RabbitMQ / BullMQ) |
| :--- | :--- | :--- | :--- |
| **Source of truth** | Primary choice (ACID) | Avoid | Never |
| **Hot reads & counters** | Avoid for high churn | Primary choice | Never |
| **Background jobs** | Outbox table (low-medium volume) | Redis Streams / BullMQ | Primary choice for high throughput & DLQs |

---

## 13. Test Checklist

- [ ] Cache miss falls back to SQL and populates Redis with a TTL.
- [ ] Redis outage during `HINCRBY` degrades gracefully without failing `GET /posts/:id`.
- [ ] Duplicate `likePost` calls are rejected by the SQL primary key without creating duplicate outbox events.

---

## 14. When NOT to Use It

- **Early-stage low-traffic apps:** If your app gets 5 requests/sec, PostgreSQL can easily handle simple reads, counters, and even a small `SKIP LOCKED` job table without adding Redis or a separate broker.

---

## 15. Related Patterns

- [When to Do Work Later](./00-when-to-do-work-later.md)
- [Delivery Guarantees](./01-delivery-guarantees.md)
- [Non-Urgent Database Updates via Redis](../02-write-behind/00-non-urgent-database-updates-via-redis.md)
- [Cache-Aside, Write-Through, and Invalidation](../03-caching/00-cache-aside-write-through-and-invalidation.md)

---

## 16. Interview Questions

1. **Why is Redis a great fit for `view_count` but a dangerous fit for `account_balance`?**
   <details><summary>Answer</summary>Redis prioritizes speed and memory over strict ACID durability; keys can be lost on eviction (`maxmemory`) or between AOF fsyncs. Losing 5 seconds of view counts is negligible, whereas losing a single balance mutation violates financial invariants.</details>

2. **When is a PostgreSQL `SKIP LOCKED` table good enough as a queue, and when should you move to a dedicated broker?**
   <details><summary>Answer</summary>PostgreSQL `SKIP LOCKED` works well up to hundreds of jobs/sec when you want zero extra infrastructure and transactional enqueueing. Move to a dedicated broker when queue polling adds noticeable DB load, you need sub-second push delivery, or throughput reaches thousands of jobs/sec.</details>

3. **What happens if a feature needs both ACID invariants and fast reads?**
   <details><summary>Answer</summary>Write to the Primary SQL DB for ACID invariants, invalidate or update the Redis cache on write, and serve reads from Redis with a TTL and SQL fallback.</details>

---

## 17. Exercises

1. Map a social media app's features (user login, feed reads, post likes, video transcoding, "users online" count, typing indicators) to Primary SQL DB, Redis, or Queue.
2. Identify which features in your current project are causing unnecessary SQL `UPDATE` churn and design a Redis write-behind counter for them.

---

## 18. Summary

Use **Primary SQL DB** for source-of-truth invariants, **Redis** for sub-ms ephemeral reads and hot counters, and **Outbox + Queue** for reliable background work with retries and backpressure.

---

## 19. Further Reading

- *Designing Data-Intensive Applications* (Martin Kleppmann) — Chapter 1 & Chapter 7
- Redis Documentation — Persistence (RDB vs AOF) and Eviction Policies

---

**Navigation:** [Previous: Delivery Guarantees](./01-delivery-guarantees.md) | [Section Index](./README.md) | [Next: —](—)
