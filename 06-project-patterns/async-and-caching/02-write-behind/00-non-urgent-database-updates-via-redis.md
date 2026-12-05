# Non-Urgent Database Updates via Redis (Write-Behind)

> **Intent:** Offload high-frequency, non-urgent writes (`last_seen_at`, post view counts, analytics, activity feeds) to Redis buffers and flush them to the primary SQL database asynchronously in batches.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [When to Do Work Later](../00-foundations/00-when-to-do-work-later.md), [Queue vs Cache vs Database](../00-foundations/02-queue-vs-cache-vs-database-decision.md) |
| **Datastores** | Redis, Primary SQL DB (PostgreSQL / MySQL / SQLite) |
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
Every page view on a viral post or every API request from an active user updates a counter or timestamp (`posts.views`, `users.last_seen_at`). On a system serving 5,000 requests per second, executing a synchronous SQL `UPDATE` per request saturates database connection pools, generates massive WAL (Write-Ahead Log) churn, and creates hot-row lock contention on popular records.

If a viral post receives 500 concurrent views per second, 500 transactions queue behind the same row-level exclusive lock on `posts WHERE id = 42`. Even though a 5-second delay in `views` or `last_seen_at` has zero business impact, the synchronous write path turns a read-heavy endpoint into a write-bottlenecked outage.

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: Synchronous primary DB write on every read/request
export async function recordPostViewNaive(db, postId, userId) {
  await db.query("UPDATE posts SET views = views + 1 WHERE id = $1", [postId]);
  await db.query("UPDATE users SET last_seen_at = NOW() WHERE id = $1", [userId]);
}
```
**Why it fails at scale:**
- **Row lock serialization:** Every concurrent view on `postId = 42` acquires an exclusive row lock in PostgreSQL/MySQL, serializing requests that only needed to increment an approximate counter.
- **WAL & vacuum amplification:** Updating a single row 10,000 times per minute creates 10,000 dead tuples in MVCC databases (like PostgreSQL), forcing aggressive autovacuum cycles.
- **Tail latency coupling:** A brief DB checkpoint or replica lag spike stalls user-facing `GET /posts/:id` responses because the request awaits the `UPDATE`.

## 3. Forces and Constraints
- **Sub-millisecond request path:** Recording a view or `last_seen_at` must add `< 2 ms` to the HTTP request and must never hold a SQL row lock.
- **Atomic buffer swap:** The background flusher must drain buffered deltas without losing increments that arrive concurrently during the flush.
- **Bounded lag & acceptable loss:** The primary DB may lag behind Redis by the flush interval (5–30 seconds). Losing the last few seconds of buffered deltas on an unpersisted Redis crash is acceptable for telemetry, never for money or inventory.
- **Graceful degradation:** If Redis is temporarily unreachable, view tracking should fail open (log/drop) rather than failing the primary user request.

## 4. The Pattern
Split the write into two decoupled paths:
1. **Request Path (Hot):** Increment or overwrite an in-memory Redis Hash (`HINCRBY view_deltas <post_id> 1` or `HSET last_seen_buf <user_id> <ts>`). This takes one sub-millisecond Redis round trip with zero SQL locks.
2. **Worker Flush Loop (Every 5–30s):** Atomically rename the active buffer key (`RENAME view_deltas view_deltas:flushing:<uuid>`), read all entries from the renamed key, execute a single batched SQL `UPDATE` using `VALUES (...)`, and `DEL` the `:flushing` key only after the SQL transaction commits.

```mermaid
flowchart LR
    Req["HTTP Request"] -->|"HINCRBY view_deltas postId 1"| RedisBuf["Redis Active Hash (view_deltas)"]
    Worker["Flush Worker (5-30s)"] -->|"1. RENAME"| RedisFlush["Redis Flushing Hash (view_deltas:flushing)"]
    RedisFlush -->|"2. HGETALL"| Worker
    Worker -->|"3. Batched UPDATE ... FROM VALUES"| PrimaryDB["Primary SQL DB"]
    PrimaryDB -->|"4. COMMIT"| Worker
    Worker -->|"5. DEL :flushing"| RedisFlush
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE BufferStore
    FUNCTION incrementHash(key, field, delta)
    FUNCTION renameIfExists(srcKey, dstKey) -> BOOLEAN
    FUNCTION readAllHash(key) -> MAP<STRING, STRING>
    FUNCTION deleteKey(key)
END INTERFACE

INTERFACE PostRepository
    FUNCTION batchIncrementViews(entries: LIST<{postId, delta}>)
END INTERFACE

FUNCTION recordView(buffer, postId)
    CALL buffer.incrementHash("view_deltas", STRING(postId), 1)
END FUNCTION

FUNCTION flushViewDeltas(buffer, repo, runId)
    flushingKey = "view_deltas:flushing:" + runId
    renamed = CALL buffer.renameIfExists("view_deltas", flushingKey)
    IF NOT renamed THEN
        RETURN 0
    END IF

    rawMap = CALL buffer.readAllHash(flushingKey)
    entries = CONVERT rawMap TO LIST OF { postId, delta: INT(val) } WHERE delta > 0
    IF LENGTH(entries) > 0 THEN
        CALL repo.batchIncrementViews(entries)
    END IF

    CALL buffer.deleteKey(flushingKey)
    RETURN LENGTH(entries)
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Write-Behind buffer and flusher (ES2024+)
export class ViewWriteBehindService {
  #redis;
  #postRepo;
  #activeKey;

  constructor({ redis, postRepo, activeKey = "view_deltas" }) {
    this.#redis = redis;
    this.#postRepo = postRepo;
    this.#activeKey = activeKey;
  }

  async recordView(postId) {
    // Single sub-ms Redis command; zero SQL row locks on the request path
    await this.#redis.hIncrBy(this.#activeKey, String(postId), 1);
  }

  async flushOnce(runId = crypto.randomUUID()) {
    const flushingKey = `${this.#activeKey}:flushing:${runId}`;

    // Atomic swap: new increments immediately create a fresh activeKey
    const renamed = await this.#redis.renameIfExists(this.#activeKey, flushingKey);
    if (!renamed) {
      return { flushedPosts: 0, totalViews: 0 };
    }

    const raw = await this.#redis.hGetAll(flushingKey);
    const entries = Object.entries(raw)
      .map(([postId, count]) => ({ postId, delta: Number.parseInt(count, 10) }))
      .filter((item) => Number.isFinite(item.delta) && item.delta > 0);

    if (entries.length > 0) {
      await this.#postRepo.batchIncrementViews(entries);
    }

    // Delete only after SQL commit succeeds
    await this.#redis.del(flushingKey);

    const totalViews = entries.reduce((sum, e) => sum + e.delta, 0);
    return { flushedPosts: entries.length, totalViews };
  }
}
```

### Step-by-Step Explanation
1. **`recordView(postId)`** issues `HINCRBY view_deltas <postId> 1`. Even if 1,000 requests hit the same `postId` simultaneously, Redis executes single-threaded atomic increments in memory without blocking SQL connections.
2. **`renameIfExists(activeKey, flushingKey)`** atomically detaches the current snapshot for flushing (e.g., via a Lua script checking `EXISTS` before `RENAME`, or catching `ERR no such key`). Any new `HINCRBY` arriving 1 microsecond later creates a brand-new `view_deltas` hash, preventing lost updates.
3. **`hGetAll(flushingKey)`** reads all accumulated `(postId, delta)` pairs from the isolated `:flushing` key.
4. **`batchIncrementViews(entries)`** executes a single parameterized SQL `UPDATE` joining against a `VALUES` list (chunked if huge), updating hundreds of posts in one transaction.
5. **`del(flushingKey)`** runs only after the SQL `COMMIT` succeeds. If the worker crashes before `del`, the `:flushing:<runId>` key remains in Redis for recovery.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Server
    participant R as Redis
    participant W as Flush Worker
    participant D as Primary SQL DB

    C->>A: GET /posts/42
    A->>R: HINCRBY view_deltas 42 1
    R-->>A: 15 (sub-ms)
    A-->>C: 200 OK (Post body)

    Note over W,D: Every 10 seconds
    W->>R: RENAME view_deltas view_deltas:flushing:abc
    R-->>W: OK
    W->>R: HGETALL view_deltas:flushing:abc
    R-->>W: { "42": "15", "99": "4" }
    W->>D: BEGIN; UPDATE posts SET views = views + v.delta FROM (VALUES ...) AS v; COMMIT;
    D-->>W: Updated 2 rows
    W->>R: DEL view_deltas:flushing:abc
    R-->>W: 1
```

## 7. Data Model & Constraints Required
```sql
-- Primary SQL table
CREATE TABLE posts (
    id          BIGINT PRIMARY KEY,
    title       TEXT NOT NULL,
    views       BIGINT NOT NULL DEFAULT 0 CHECK (views >= 0),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Batched flush query (PostgreSQL)
UPDATE posts AS p
SET    views = p.views + v.delta
FROM   (VALUES ($1::bigint, $2::bigint), ($3::bigint, $4::bigint)) AS v(id, delta)
WHERE  p.id = v.id;
```
```redis
# Active write-behind buffer (Hash: field = post_id, value = integer delta)
HINCRBY view_deltas 42 1

# Isolated snapshot during flush (unique runId prevents collision across workers)
RENAME view_deltas view_deltas:flushing:7f3a9c12
HGETALL view_deltas:flushing:7f3a9c12
DEL view_deltas:flushing:7f3a9c12
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Synchronous SQL per view on `postId = 42`):**
| Step | Request A | Request B | DB Row Lock (`post 42`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE posts SET views = views + 1` | `UPDATE posts SET views = views + 1` | Held by A; B blocks | B stalls waiting for A |
| 2 | `COMMIT` | Still waiting | Released by A; acquired by B | 2 SQL round trips, 2 WAL writes |
| 3 | Returns 200 | `COMMIT` & returns 200 | Released | Linear bottleneck under viral load |

**Fixed (Redis Write-Behind + Atomic Rename):**
| Step | Request A & B | Flush Worker | Redis State | Primary DB `views` |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Both run `HINCRBY view_deltas 42 1` | Idle | `view_deltas = {42: 2}` | `100` (untouched) |
| 2 | Request C runs `HINCRBY view_deltas 42 1` | Runs `RENAME` to `:flushing:r1` | `:flushing:r1 = {42: 2}`, `view_deltas = {42: 1}` | `100` |
| 3 | Returns 200 immediately | Runs 1 batched `UPDATE` (+2) & `DEL` | `view_deltas = {42: 1}` | `102` (updated in 1 TX) |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 1 synchronous SQL `UPDATE` per request (plus row-level exclusive lock wait under contention).
- **Fixed round trips:** 1 sub-ms Redis `HINCRBY` per request; 3 Redis commands + 1 batched SQL `UPDATE` per flush interval (5–30s).
- **Locking / Isolation:** Zero SQL locks on the request path. The worker's batched `UPDATE` acquires row locks once per flush interval; sorting `entries` by `postId` ascending prevents deadlocks if multiple workers ever touch overlapping rows.
- **Consistency:** Eventual consistency bounded by the flush interval (5–30s). Read-your-own-write is not guaranteed for the view count unless the API merges `db.views + redis.hGet('view_deltas', id)`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Worker crashes after `RENAME`, before `DEL`** | `:flushing:<runId>` is orphaned in Redis; those deltas are not yet in SQL. | On startup or via a sweeper, scan `view_deltas:flushing:*` older than 60s and re-flush them. |
| **Worker crashes after SQL `COMMIT`, before `DEL`** | Re-running the orphaned `:flushing` key would double-count deltas. | Acceptable for approximate views, or record `runId` in a `processed_flushes` table inside the same SQL TX for idempotency. |
| **Redis `RENAME` when `view_deltas` is empty** | Redis returns `ERR no such key`. | Wrap `EXISTS` + `RENAME` in a small Lua script or catch the `no such key` error cleanly. |
| **Redis crash without AOF** | Unflushed deltas since the last flush (5–30s) are lost. | Enable Redis AOF (`appendfsync everysec`) if 1s RPO is desired; document acceptable loss. |
| **Deleted post ID in buffer** | `UPDATE posts ... WHERE p.id = v.id` simply affects 0 rows for that ID. | No error; non-existent IDs are naturally ignored by the `WHERE` join. |

## 11. Security & Privacy Notes
- **Bot / inflation abuse:** Unauthenticated `HINCRBY` endpoints allow scripted view-count inflation. Rate-limit by IP/session or deduplicate `(postId, viewerKey)` in a short-lived HyperLogLog or `SET NX` before incrementing.
- **PII minimization:** Do not store IP addresses or emails in write-behind buffers unless required; store opaque `user_id` or `post_id` keys.
- **Redis memory exhaustion:** An attacker sending millions of random `postId`s can bloat the `view_deltas` hash. Validate that `postId` exists (or is a valid integer/UUID format) and cap flush batch sizes.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE posts p SET views = p.views + v.delta FROM (VALUES ...) AS v(id, delta) WHERE p.id = v.id` | Cast `VALUES` columns explicitly (`$1::bigint`) when using prepared statements. |
| **MySQL** | `INSERT INTO posts (id, views) VALUES ... ON DUPLICATE KEY UPDATE views = views + VALUES(views)` (only if all `NOT NULL` cols have defaults) or `UPDATE posts JOIN (SELECT ... UNION ALL ...) v ON posts.id = v.id SET views = views + v.delta` | `INSERT ... ON DUPLICATE KEY` fails if the row was deleted and required columns lack defaults; `JOIN` is safer. |
| **SQLite** | `WITH v(id, delta) AS (VALUES (?, ?), ...) UPDATE posts SET views = views + (SELECT delta FROM v WHERE v.id = posts.id) WHERE id IN (SELECT id FROM v)` | Single writer lock in SQLite; keep batch sizes small (`<= 500`) so readers/writers aren't blocked. |
| **Redis (Buffer)** | `HINCRBY` + Lua `EXISTS`/`RENAME` + `HGETALL` + `DEL` | Avoid `HGETALL` on hashes with >100k fields; flush frequently enough to keep hash size small. |
| **MongoDB** | `bulkWrite([{ updateOne: { filter: { _id }, update: { $inc: { views: delta } } } }])` with `{ ordered: false }` | `{ ordered: false }` allows parallel execution across shards without aborting on one missing doc. |
| **DynamoDB** | `UpdateItem` with `ADD views :delta` (no multi-item batch update API; execute concurrent `UpdateItem` calls with bounded concurrency) | Watch per-partition WCU limits on hot items. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Happy path flush** | Record 5 views for post 1 and 3 views for post 2; call `flushOnce()`. | DB increments post 1 by 5, post 2 by 3; `:flushing` key is deleted. |
| **Empty buffer flush** | Call `flushOnce()` when `view_deltas` does not exist. | Returns `{ flushedPosts: 0, totalViews: 0 }` without error or SQL query. |
| **Concurrent increments during flush** | Trigger `recordView(1)` while `flushOnce()` is mid-SQL-query. | New view lands in a fresh `view_deltas` key and is preserved for the next flush. |
| **SQL failure preserves buffer** | Mock `postRepo.batchIncrementViews` to throw. | `:flushing:<runId>` is NOT deleted, allowing recovery on retry. |

## 14. When NOT to Use It
- **Financial balances, inventory, or seat reservations:** Losing 5 seconds of updates on a Redis crash violates financial/inventory invariants.
- **Low-traffic endpoints:** If an endpoint receives `< 10` writes/sec, a direct SQL `UPDATE` is simpler and has zero operational moving parts.
- **Strict read-your-own-write counters:** If the user must immediately see the exact updated count across all nodes without merging Redis + DB.

## 15. Related Patterns
- [Batching and Coalescing Writes](./01-batching-and-coalescing-writes.md) — Merging duplicate writes per entity before flushing.
- [Debounced Writes](./02-debounced-writes.md) — Deferring writes until bursty user activity settles.
- [Reconciliation and Acceptable Loss](./03-reconciliation-and-acceptable-loss.md) — Defining RPO SLAs and nightly count reconciliation.
- [When NOT to Defer](./04-when-not-to-defer.md) — Strict boundaries for synchronous ACID commits.
- [Enqueue via Outbox](../01-queues-and-workers/00-enqueue-via-outbox.md) — When async work must never be lost.

## 16. Interview Questions
<details>
<summary>1. Why use RENAME + HGETALL + DEL instead of HGETALL followed by DEL on the same key?</summary>
If you run `HGETALL view_deltas` and then `DEL view_deltas`, any `HINCRBY` that arrives between those two commands is silently wiped out by the `DEL`. Atomically renaming `view_deltas` to `view_deltas:flushing:<runId>` isolates the snapshot so concurrent `HINCRBY` calls immediately start a fresh `view_deltas` hash.
</details>

<details>
<summary>2. How do you prevent a single viral post from creating a hot-row lock even during the batched flush?</summary>
Because the flush aggregates all 50,000 views from the last 10 seconds into a single delta (`+50000`) for `post_id = 42`, the primary DB only executes **one** `UPDATE` on row 42 per flush interval instead of 50,000 separate transactions.
</details>

<details>
<summary>3. What happens if the flush worker crashes halfway through processing `:flushing:<runId>`?</summary>
If it crashes before the SQL `COMMIT`, the `:flushing:<runId>` key is still in Redis. A startup recovery job or periodic sweeper can scan `view_deltas:flushing:*` keys older than the lock/flush timeout and re-process them. If it crashes after `COMMIT` but before `DEL`, re-processing would double-count unless you store `runId` in an idempotency table inside the same SQL transaction.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Write a Lua script for atomic renameIfExists in Redis</summary>
```redis
-- Lua script for atomic renameIfExists in Redis
-- KEYS[1] = activeKey (e.g. "view_deltas")
-- KEYS[2] = flushingKey (e.g. "view_deltas:flushing:run123")
if redis.call("EXISTS", KEYS[1]) == 1 then
  redis.call("RENAME", KEYS[1], KEYS[2])
  return 1
end
return 0
```
</details>

<details>
<summary>Exercise 2: Extend ViewWriteBehindService to read near-real-time views</summary>
```pseudo
FUNCTION getLiveViewCount(db, redis, postId)
    dbViews = CALL db.queryScalar("SELECT views FROM posts WHERE id = ?", postId)
    pending = CALL redis.hGet("view_deltas", STRING(postId))
    RETURN dbViews + INT(pending OR 0)
END FUNCTION
```
</details>

## 18. Summary
- Offload high-frequency, non-urgent writes (`views`, `last_seen_at`, analytics) to Redis hashes on the request path.
- Use atomic `RENAME` to swap the active buffer into a `:flushing:<runId>` snapshot so concurrent writes are never lost.
- Flush accumulated deltas in a single batched SQL `UPDATE` and delete the `:flushing` key only after `COMMIT`.
- Always document the flush lag SLA and acceptable loss window (RPO); never use write-behind for money or inventory.

## 19. Further Reading
- [Redis Pipelining & Atomic Operations](https://redis.io/docs/latest/develop/use/pipelining/)
- [PostgreSQL Explicit `VALUES` Lists](https://www.postgresql.org/docs/current/queries-values.html)

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Batching and Coalescing Writes](./01-batching-and-coalescing-writes.md)
