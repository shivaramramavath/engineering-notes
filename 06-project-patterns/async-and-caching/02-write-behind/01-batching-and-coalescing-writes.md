# Batching and Coalescing Writes

> **Intent:** Collapse hundreds of repeated state overwrites or increments for the same entity within a flush window into a single latest value or net delta, and cap SQL batch sizes to avoid long-held locks.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Non-Urgent Database Updates via Redis](./00-non-urgent-database-updates-via-redis.md) |
| **Datastores** | Redis, Primary SQL DB (PostgreSQL / MySQL / SQLite) |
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
A single active user in a chat app, collaborative editor, or dashboard often triggers 500 `last_seen_at` heartbeats, cursor-position updates, or scroll-progress saves within 10 seconds. Even if you push every event into a queue (like a Redis List or SQS) and process them asynchronously, the worker still has to execute 500 SQL `UPDATE` statements—499 of which are immediately overwritten by the 500th.

Conversely, if you flush 50,000 distinct users in one giant SQL `UPDATE` transaction, that single statement holds thousands of row locks for several seconds, stalling unrelated queries and risking lock timeouts or replication lag spikes.

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: Appending every update to a Redis List (no coalescing) and flushing unbounded
export async function recordLastSeenNaive(redis, userId, timestampMs) {
  await redis.rPush("last_seen_queue", JSON.stringify({ userId, timestampMs }));
}

export async function flushAllNaive(redis, db) {
  const items = await redis.lRange("last_seen_queue", 0, -1); // Unbounded!
  for (const raw of items) {
    const { userId, timestampMs } = JSON.parse(raw);
    await db.query("UPDATE users SET last_seen_at = $1 WHERE id = $2", [timestampMs, userId]);
  }
}
```
**Why it fails:**
- **Zero coalescing:** If `userId = 7` sends 500 updates in 10 seconds, the list stores 500 JSON strings and the worker runs 500 redundant SQL `UPDATE`s.
- **Unbounded memory & lock duration:** `LRANGE 0 -1` can pull 200,000 items into Node.js heap at once, causing OOM crashes or multi-second DB transactions.

## 3. Forces and Constraints
- **Last-write-wins coalescing:** For idempotent state like `last_seen_at` or `cursor_pos`, storing in a Hash (`HSET key <entityId> <value>`) automatically overwrites older values in O(1), keeping only the latest state.
- **Bounded batch size:** Cap every SQL flush statement (e.g., `500` rows per SQL `UPDATE`) so each transaction completes in `< 20 ms` and releases locks promptly.
- **Deterministic lock ordering:** Sort entity IDs inside each batch before issuing `UPDATE` so concurrent flushers never deadlock on overlapping rows.
- **Monotonicity:** Out-of-order network arrivals must not overwrite a newer `last_seen_at` with an older timestamp.

## 4. The Pattern
Combine **in-buffer coalescing** with **chunked batch execution**:
1. **Coalesce in Redis Hash:** On every request, run `HSET last_seen_buf <userId> <isoOrEpochMs>`. 500 updates for `userId = 7` collapse into **1 hash field**.
2. **Chunked Flush:** Atomically swap `last_seen_buf` to `:flushing:<runId>`, read entries, sort by `userId`, and slice into chunks of `batchSize = 500`. Execute 1 parameterized SQL `UPDATE` per chunk (using `GREATEST(users.last_seen_at, v.ts)` to guard against out-of-order timestamps).

```mermaid
flowchart LR
    U1["500 updates for user 7"] -->|"HSET last_seen_buf 7 ts"| Hash["Redis Hash (1 entry for user 7)"]
    Hash -->|"RENAME & HGETALL"| Chunker["Sort by userId & Chunk (max 500)"]
    Chunker -->|"Chunk 1 (500 rows)"| DB["Primary SQL DB"]
    Chunker -->|"Chunk 2 (500 rows)"| DB
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
CONSTANT MAX_BATCH_SIZE = 500

FUNCTION coalesceLastSeen(redis, userId, epochMs)
    // Hash overwrites previous value for userId in O(1)
    CALL redis.hSet("last_seen_buf", STRING(userId), STRING(epochMs))
END FUNCTION

FUNCTION flushCoalesced(redis, repo, runId)
    flushingKey = "last_seen_buf:flushing:" + runId
    IF NOT CALL redis.renameIfExists("last_seen_buf", flushingKey) THEN
        RETURN 0
    END IF

    entries = CALL redis.hGetAll(flushingKey)
    rows = SORT entries BY userId ASCENDING

    FOR EACH chunk OF SIZE MAX_BATCH_SIZE IN rows DO
        CALL repo.batchUpdateLastSeen(chunk)
    END FOR

    CALL redis.del(flushingKey)
    RETURN LENGTH(rows)
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Coalescing write-behind buffer with bounded SQL batching (ES2024+)
export class CoalescingLastSeenFlusher {
  #redis;
  #userRepo;
  #activeKey;
  #batchSize;

  constructor({ redis, userRepo, activeKey = "last_seen_buf", batchSize = 500 }) {
    this.#redis = redis;
    this.#userRepo = userRepo;
    this.#activeKey = activeKey;
    this.#batchSize = batchSize;
  }

  async recordLastSeen(userId, epochMs = Date.now()) {
    // Coalesces N updates for the same userId into 1 latest timestamp
    await this.#redis.hSet(this.#activeKey, String(userId), String(epochMs));
  }

  async flushOnce(runId = crypto.randomUUID()) {
    const flushingKey = `${this.#activeKey}:flushing:${runId}`;
    const renamed = await this.#redis.renameIfExists(this.#activeKey, flushingKey);
    if (!renamed) {
      return { usersUpdated: 0, batchesExecuted: 0 };
    }

    const raw = await this.#redis.hGetAll(flushingKey);
    const rows = Object.entries(raw)
      .map(([userId, ts]) => ({ userId, lastSeenMs: Number(ts) }))
      .filter((r) => Number.isFinite(r.lastSeenMs))
      // Deterministic order prevents deadlocks if multiple workers flush
      .sort((a, b) => a.userId.localeCompare(b.userId));

    let batchesExecuted = 0;
    for (let i = 0; i < rows.length; i += this.#batchSize) {
      const chunk = rows.slice(i, i + this.#batchSize);
      await this.#userRepo.batchUpdateLastSeen(chunk);
      batchesExecuted += 1;
    }

    await this.#redis.del(flushingKey);
    return { usersUpdated: rows.length, batchesExecuted };
  }
}
```

### Step-by-Step Explanation
1. **`recordLastSeen(userId, epochMs)`** writes to a Redis Hash keyed by `userId`. Regardless of whether a user triggers 1 or 500 requests in 10 seconds, Redis stores exactly one field for that `userId`.
2. **`renameIfExists`** isolates the snapshot for the worker without blocking incoming `HSET` calls.
3. **`rows.sort(...)`** orders all updates by `userId` so row locks are always acquired in a consistent order across transactions.
4. **Chunking (`slice(i, i + batchSize)`)** caps each SQL `UPDATE` at `500` rows, keeping lock hold time and WAL spikes predictable even if 50,000 users were active in the same window.
5. **`del(flushingKey)`** runs only after all chunks succeed.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client (User 7)
    participant A as API Server
    participant R as Redis Hash
    participant W as Flush Worker
    participant D as Primary SQL DB

    C->>A: Request 1 (t=1000)
    A->>R: HSET last_seen_buf 7 1000
    C->>A: Request 2..500 (t=1001..1500)
    A->>R: HSET last_seen_buf 7 1500
    Note over R: Only { "7": "1500" } stored!

    W->>R: RENAME last_seen_buf last_seen_buf:flushing:r1
    W->>R: HGETALL last_seen_buf:flushing:r1
    R-->>W: 1,200 distinct users
    W->>D: Chunk 1: UPDATE 500 rows (GREATEST)
    W->>D: Chunk 2: UPDATE 500 rows (GREATEST)
    W->>D: Chunk 3: UPDATE 200 rows (GREATEST)
    W->>R: DEL last_seen_buf:flushing:r1
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE users (
    id           TEXT PRIMARY KEY,
    last_seen_at BIGINT NOT NULL DEFAULT 0 -- Epoch ms
);

-- Monotonic batch update (PostgreSQL): never regress last_seen_at on out-of-order delivery
UPDATE users AS u
SET    last_seen_at = GREATEST(u.last_seen_at, v.ts)
FROM   (VALUES ($1::text, $2::bigint), ($3::text, $4::bigint)) AS v(id, ts)
WHERE  u.id = v.id
  AND  v.ts > u.last_seen_at; -- Skip no-op writes to avoid dead tuples!
```
```redis
# Coalesced Hash buffer
HSET last_seen_buf "user_7" "1733400001500"

# Optional monotonic HSET via Lua if out-of-order API nodes write concurrently
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Redis List, No Coalescing, Unbounded Flush):**
| Step | User 7 Events | Queue Length | SQL Statements Executed | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 500 requests in 10s | 500 items | 0 | 500 JSON blobs in Redis |
| 2 | Worker flushes | 500 items | 500 individual `UPDATE`s | 499 wasted DB round trips & WAL writes |

**Fixed (Redis Hash Coalescing + 500-Row Chunking):**
| Step | User 7 Events | Redis Hash Size | SQL Statements Executed | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 500 requests in 10s | 1 field (`7 -> t500`) | 0 | 99.8% write reduction in memory |
| 2 | Worker flushes | 0 (swapped to `:flushing`) | 1 batched `UPDATE` (with up to 499 other users) | Single fast transaction; `< 20 ms` locks |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** `N` Redis pushes + `N` SQL `UPDATE`s (where `N` = total raw events).
- **Fixed round trips:** `N` Redis `HSET`s + `ceil(U / 500)` SQL `UPDATE`s (where `U` = unique active entities, `U << N`).
- **Locking / Isolation:** Each chunk of 500 rows runs in its own short `READ COMMITTED` transaction, releasing locks before the next chunk begins. Sorting by `id` eliminates deadlock cycles.
- **Monotonic guard:** `AND v.ts > u.last_seen_at` prevents PostgreSQL from rewriting a row (and generating a dead tuple) if the timestamp hasn't advanced.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Chunk 2 of 3 fails mid-flush** | Chunk 1 is committed; `:flushing` key is not deleted. | Re-running `:flushing` is safe because `GREATEST(u.last_seen_at, v.ts)` + `v.ts > u.last_seen_at` makes Chunk 1 idempotent. |
| **Out-of-order `HSET` across API servers** | Server A (clock skew or slow request) writes `t=1000` after Server B wrote `t=1500`. | Use a 3-line Lua script in Redis that only `HSET`s if `newTs > currentTs`, or rely on `GREATEST` in SQL. |
| **Massive hash (>100k users in 10s)** | `HGETALL` can block Redis briefly while serializing megabytes. | Reduce flush interval (e.g., every 2s) or use `HSCAN` on `:flushing` in batches of 500. |
| **Client clock used for timestamp** | User device with wrong clock sets `last_seen_at` to year 2099. | Always generate `Date.now()` on the server, never trust client timestamps. |

## 11. Security & Privacy Notes
- **Server-generated timestamps:** Never accept `last_seen_at` from request bodies; a malicious client could forge future timestamps that freeze `GREATEST` comparisons forever.
- **No sensitive payloads in flush buffers:** Keep buffer values strictly to scalar IDs, counts, or timestamps—avoid caching PII or session tokens in long-lived flush hashes.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE users u SET last_seen_at = GREATEST(u.last_seen_at, v.ts) FROM (VALUES ...) v(id, ts) WHERE u.id = v.id AND v.ts > u.last_seen_at` | `AND v.ts > u.last_seen_at` skips no-op tuple writes and reduces autovacuum load. |
| **MySQL** | `UPDATE users u JOIN (SELECT ? AS id, ? AS ts UNION ALL ...) v ON u.id = v.id SET u.last_seen_at = GREATEST(u.last_seen_at, v.ts)` | Cap `UNION ALL` list at 500 rows to stay well below `max_allowed_packet`. |
| **SQLite** | `WITH v(id, ts) AS (VALUES (?, ?), ...) UPDATE users SET last_seen_at = MAX(last_seen_at, (SELECT ts FROM v WHERE v.id = users.id)) WHERE id IN (SELECT id FROM v)` | SQLite uses `MAX(a, b)` for scalar greatest; keep chunks `<= 250` rows to avoid blocking concurrent writes. |
| **Redis (Buffer)** | `HSET` for last-write-wins coalescing; `HINCRBY` for additive counters | Never mix `HSET` and `HINCRBY` semantics in the same hash. |
| **MongoDB** | `bulkWrite` with `$max: { lastSeenAt: ts }` in chunks of 500 | `$max` guarantees monotonicity even on out-of-order retries. |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "last_seen_at < :ts OR attribute_not_exists(last_seen_at)"` | Must handle `ConditionalCheckFailedException` as a benign no-op. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Coalescing** | Call `recordLastSeen("u1", 100)` then `recordLastSeen("u1", 200)`. | `batchUpdateLastSeen` receives `"u1"` once with `200`. |
| **Chunking** | Insert 1,250 unique users into buffer; `batchSize = 500`. | `batchUpdateLastSeen` is called 3 times (500, 500, 250). |
| **Partial failure idempotency** | Chunk 2 throws an error; retry flush on `:flushing` key. | Chunk 1's `GREATEST` update is a safe no-op; Chunk 2 & 3 complete. |

## 14. When NOT to Use It
- **Audit logs or event sourcing:** When every individual event must be preserved as a distinct historical row, coalescing would destroy required history.
- **Unordered multi-field mutations:** If two requests update *different* columns of the same row, a single scalar `HSET` overwrite will drop one column unless you store per-field keys or JSON merges.

## 15. Related Patterns
- [Non-Urgent Database Updates via Redis](./00-non-urgent-database-updates-via-redis.md) — Core Redis write-behind architecture.
- [Debounced Writes](./02-debounced-writes.md) — Waiting until activity stops before writing once.
- [Backpressure and Concurrency Limits](../01-queues-and-workers/07-backpressure-and-concurrency-limits.md) — Bounding worker throughput.
- [Giant Transactions](../../anti-patterns-and-decisions/11-giant-transactions.md) — Why unbounded batch updates cause lock storms.

## 16. Interview Questions
<details>
<summary>1. What is the difference between batching and coalescing?</summary>
Batching groups multiple operations (possibly for different entities or even duplicate entities) into fewer network/SQL round trips. Coalescing specifically merges multiple updates for the **same** entity into one net operation (e.g., 500 `last_seen` updates become 1 latest timestamp, or 500 `+1` increments become `+500`).
</details>

<details>
<summary>2. Why cap SQL batch sizes (e.g., 500 rows) instead of flushing all 50,000 rows in one query?</summary>
A 50,000-row `UPDATE` holds locks on 50,000 rows for the entire duration of the statement, blocking other transactions, risking deadlocks, and causing a spike in WAL generation and replica lag. Chunking into 500-row batches keeps each transaction under ~20 ms.
</details>

<details>
<summary>3. How do you make chunked flushes safe if chunk 2 fails after chunk 1 committed?</summary>
Use idempotent, monotonic SQL updates such as `SET last_seen_at = GREATEST(last_seen_at, v.ts)` and only delete the `:flushing` key after all chunks succeed. Re-running chunk 1 on retry becomes a harmless no-op.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Write a Lua script for monotonic HSET in Redis</summary>
```redis
-- Lua script for monotonic HSET in Redis
-- KEYS[1] = hashKey, ARGV[1] = userId, ARGV[2] = newTs
local cur = tonumber(redis.call("HGET", KEYS[1], ARGV[1]) or "0")
local nxt = tonumber(ARGV[2])
if nxt > cur then
  redis.call("HSET", KEYS[1], ARGV[1], ARGV[2])
  return 1
end
return 0
```
</details>

## 18. Summary
- Use Redis Hashes (`HSET` / `HINCRBY`) to coalesce repeated writes per entity in O(1) before touching SQL.
- Always bound SQL batch sizes (e.g., 500 rows/query) and sort IDs to prevent lock storms and deadlocks.
- Make batched updates monotonic (`GREATEST` + `WHERE v.ts > u.last_seen_at`) so retries are idempotent and no-op writes are skipped.

## 19. Further Reading
- [Redis Hash Data Type](https://redis.io/docs/latest/develop/data-types/hashes/)
- [PostgreSQL `GREATEST` and `LEAST`](https://www.postgresql.org/docs/current/functions-conditional.html#FUNCTIONS-GREATEST-LEAST)

---

**Navigation:** [Previous: Non-Urgent Database Updates via Redis](./00-non-urgent-database-updates-via-redis.md) | [Section Index](./README.md) | [Next: Debounced Writes](./02-debounced-writes.md)
