# End-to-End Flow 12: Likes and Counters

> **Intent:** Handle high-concurrency likes with optimistic UI, idempotent `PUT` persistence, and Redis write-behind delta buffering so hot posts never suffer SQL row-lock contention.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Frontend + Backend + SQL + Redis Write-Behind) |
| **Prerequisites** | [Non-Urgent Database Updates via Redis](../async-and-caching/02-write-behind/00-non-urgent-database-updates-via-redis.md), [Optimistic Update and Rollback](../frontend/02-mutations/00-optimistic-update-and-rollback.md) |
| **Datastores** | PostgreSQL / SQLite, Redis (`HINCRBY`, `HGETALL`) |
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
A viral post receives 5,000 likes per second. If every like executes `UPDATE posts SET likes_count = likes_count + 1 WHERE id = $1` synchronously in PostgreSQL or MySQL, all 5,000 transactions queue behind the **same single row lock** on `posts`. Connection pools saturate, p99 latency spikes to seconds, and unrelated queries on `posts` stall—all for a counter that users do not need to be accurate to the millisecond.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Toggle POST + synchronous UPDATE posts.likes_count on every click
export async function toggleLikeNaive(db, req) {
  const exists = await db.query(
    'SELECT 1 FROM likes WHERE post_id = $1 AND user_id = $2',
    [req.postId, req.userId]
  );

  if (exists.rowCount > 0) {
    await db.query('DELETE FROM likes WHERE post_id = $1 AND user_id = $2', [req.postId, req.userId]);
    await db.query('UPDATE posts SET likes_count = likes_count - 1 WHERE id = $1', [req.postId]);
  } else {
    await db.query('INSERT INTO likes (post_id, user_id) VALUES ($1, $2)', [req.postId, req.userId]);
    // Hot row lock bottleneck! 5,000 concurrent requests serialize on this single row!
    await db.query('UPDATE posts SET likes_count = likes_count + 1 WHERE id = $1', [req.postId]);
  }
}
```
**Why the naive approach breaks:**
1. **Hot-row lock contention:** Synchronously updating `posts.likes_count` serializes every concurrent like on the same post onto one B-tree row lock.
2. **Non-idempotent toggle:** A `POST /like` toggle breaks on retry—if the first request timed out after succeeding, the retry *unlikes* the post!
3. **Check-then-act race:** Two rapid double-clicks can both pass `SELECT 1` before either `INSERT`s, causing a `23505` unique violation or double-decrementing `likes_count`.

## 3. Forces and Constraints
- **Idempotency:** Use `PUT /posts/:id/like` to like and `DELETE /posts/:id/like` to unlike—both are naturally idempotent under retries.
- **Exactness of relationship vs counter:** Whether user `U` likes post `P` (`likes` table) must be **strictly accurate**; the aggregate `likes_count` can tolerate **5–10 seconds** of eventual consistency.
- **Zero hot-row contention:** Never `UPDATE posts SET likes_count = ...` synchronously in the request path.

## 4. The Pattern
Separate **authoritative membership (`likes` table)** from **buffered aggregate counting (Redis write-behind)**:
1. Client optimistically flips the heart icon and increments the local count, sending `PUT /posts/:id/like` (or `DELETE /posts/:id/like`).
2. API executes **1 SQL statement**: `INSERT INTO likes (post_id, user_id) VALUES ($1, $2) ON CONFLICT DO NOTHING RETURNING post_id` (or `DELETE ... RETURNING post_id`).
3. **Only if 1 row was inserted/deleted**, API increments/decrements the delta in Redis: `HINCRBY post_likes_delta <post_id> 1` (or `-1`).
4. Every 5–10 seconds, a background flusher atomically swaps/reads deltas from Redis and applies **one batched `UPDATE posts`** per post ID.

```mermaid
flowchart LR
    UI["Client UI (Optimistic Heart)"] -->|"PUT /posts/:id/like"| API["API Server"]
    API -->|"1. INSERT ON CONFLICT DO NOTHING RETURNING post_id"| DB[("SQL (likes)")]
    API -->|"2. If 1 row affected: HINCRBY post_likes_delta"| Redis[("Redis Delta Hash")]
    Worker["Flusher Worker (every 5-10s)"] -->|"3. Atomic RENAME/HGETALL"| Redis
    Worker -->|"4. 1 Batched UPDATE posts"| DB
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION likePost(db, redis, postId, userId)
    inserted = db.execute(
        "INSERT INTO likes (post_id, user_id) VALUES (?, ?) ON CONFLICT DO NOTHING RETURNING post_id",
        postId, userId
    )
    IF inserted.rowCount == 1 THEN
        redis.hincrby("post_likes_delta", postId, 1)
    END IF
    RETURN { liked: TRUE }
END FUNCTION

FUNCTION unlikePost(db, redis, postId, userId)
    deleted = db.execute(
        "DELETE FROM likes WHERE post_id = ? AND user_id = ? RETURNING post_id",
        postId, userId
    )
    IF deleted.rowCount == 1 THEN
        redis.hincrby("post_likes_delta", postId, -1)
    END IF
    RETURN { liked: FALSE }
END FUNCTION

FUNCTION flushLikeDeltas(db, redis)
    deltas = redis.atomicDrainHash("post_likes_delta")
    IF deltas is empty THEN RETURN
    db.batchApplyLikeDeltas(deltas) // UPDATE posts SET likes_count = GREATEST(0, likes_count + delta)
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters implementation (ES2024+)
export async function likePost(likeStore, deltaBuffer, { postId, userId }) {
  // 1 SQL statement: returns true only if this call actually created the like
  const created = await likeStore.insertLikeIfAbsent(postId, userId);
  if (created) {
    await deltaBuffer.increment('post_likes_delta', postId, 1);
  }
  return { status: 200, liked: true };
}

export async function unlikePost(likeStore, deltaBuffer, { postId, userId }) {
  // 1 SQL statement: returns true only if a row was actually removed
  const removed = await likeStore.deleteLikeIfPresent(postId, userId);
  if (removed) {
    await deltaBuffer.increment('post_likes_delta', postId, -1);
  }
  return { status: 200, liked: false };
}

// Background worker run every 5-10 seconds
export async function flushLikeDeltas(postStore, deltaBuffer) {
  // Atomically rename key (or Lua HGETALL + DEL) so concurrent HINCRBYs go to a fresh hash
  const deltas = await deltaBuffer.drainHash('post_likes_delta');
  const entries = Object.entries(deltas)
    .map(([postId, delta]) => ({ postId, delta: Number(delta) }))
    .filter((e) => e.delta !== 0);

  if (entries.length === 0) return 0;

  await postStore.applyLikeDeltasBatch(entries);
  return entries.length;
}
```

### Step-by-Step Explanation
1. **Idempotent `PUT` / `DELETE`:** `likePost` always returns `{ liked: true }` whether it inserted a row or hit `ON CONFLICT DO NOTHING`. Retrying a timed-out `PUT` never toggles the like off.
2. **Guarded Redis increment:** `deltaBuffer.increment` is **only** called when `created === true` (or `removed === true`), guaranteeing that duplicate retries do not inflate `post_likes_delta`.
3. **Atomic drain (`drainHash`):** The flusher renames `post_likes_delta` to a temporary processing key (or uses a Redis Lua script to `HGETALL` + `DEL` atomically) before running the SQL batch `UPDATE`, so incoming `HINCRBY` calls during the SQL update are never lost.
4. **Single batched SQL update:** Instead of 5,000 `UPDATE posts` statements, the flusher issues **1** batched `UPDATE` per 5–10 second window.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client UI
    participant API as Likes API
    participant DB as PostgreSQL
    participant R as Redis
    participant W as Flusher Worker

    C->>C: Optimistically fill heart (+1)
    C->>API: PUT /posts/p1/like
    API->>DB: INSERT INTO likes ... ON CONFLICT DO NOTHING RETURNING post_id
    DB-->>API: 1 row (created=true)
    API->>R: HINCRBY post_likes_delta p1 1
    API-->>C: 200 OK { liked: true }
    Note over C,API: If client retries PUT, DB returns 0 rows -> no HINCRBY
    loop Every 5-10 seconds
        W->>R: Lua: HGETALL + DEL post_likes_delta
        R-->>W: { p1: 423 }
        W->>DB: UPDATE posts SET likes_count = GREATEST(0, likes_count + 423) WHERE id = p1
    end
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE posts (
    id          UUID PRIMARY KEY,
    author_id   UUID NOT NULL,
    likes_count BIGINT NOT NULL DEFAULT 0 CHECK (likes_count >= 0)
);

CREATE TABLE likes (
    post_id    UUID NOT NULL,
    user_id    UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (post_id, user_id)
);

-- Batched delta flush in PostgreSQL
UPDATE posts AS p
SET likes_count = GREATEST(0, p.likes_count + d.delta)
FROM unnest($1::uuid[], $2::bigint[]) AS d(post_id, delta)
WHERE p.id = d.post_id;
```

```redis
# Write-behind delta buffer
HINCRBY post_likes_delta "post-uuid-1" 1
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Concurrent Likes + Retry):**
| Step | Request A (User 1) | Request B (User 1 Retry) | `posts.likes_count` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` -> not found | — | `10` | Proceeds to insert |
| 2 | `INSERT` + `UPDATE +1` | — | `11` | Row lock held; client times out |
| 3 | — | `SELECT` -> found! | `11` | Toggle treats retry as unlike! |
| 4 | — | `DELETE` + `UPDATE -1` | `10` | **User's like accidentally removed** |

**Fixed (Idempotent `PUT` + Redis Delta):**
| Step | Request A (User 1) | Request B (User 1 Retry) | `likes` Table | `post_likes_delta` | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT ON CONFLICT DO NOTHING` -> 1 row | — | `(p1, u1)` | `p1: +1` | Client times out |
| 2 | — | `INSERT ON CONFLICT DO NOTHING` -> 0 rows | `(p1, u1)` | `p1: +1` (untouched) | Returns `200 { liked: true }` |
| 3 | Flusher drains `p1: +1` | — | `(p1, u1)` | `0` | `posts.likes_count` += 1 |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 3 SQL round trips per like, with a heavy exclusive row lock on `posts`.
- **Fixed round trips:** 1 SQL round trip (`likes` table only) + 1 Redis `HINCRBY`.
- **Locking / Isolation:** `likes` PK `(post_id, user_id)` only locks the `(post_id, user_id)` pair—different users never contend with each other.
- **Consistency:** Strong consistency for `likes` membership; eventual consistency (5–10 s lag) for `posts.likes_count`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Un-persisted Redis crash** | Deltas from the last 5–10 s are lost | Acceptable for social likes; run a nightly reconciliation job `COUNT(*)` from `likes` |
| **Flusher crashes after draining Redis** | Drained deltas not written to SQL | Rename to `post_likes_delta:processing:<id>` and `DEL` only after SQL commit succeeds |
| **Like then immediate unlike** | `+1` then `-1` in Redis | Net delta is `0`; flusher skips zero-delta entries |
| **Post deleted before flush** | `UPDATE posts` matches 0 rows | Safe no-op; `WHERE p.id = d.post_id` ignores missing posts |

## 11. Security & Privacy Notes
- **Authentication:** Derive `userId` strictly from the authenticated session; never accept `userId` in the request body.
- **Abuse / bot protection:** Rate-limit `PUT /posts/:id/like` per user/IP to prevent automated like-spamming.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT DO NOTHING RETURNING post_id` + `unnest` batch `UPDATE` | Add `CHECK (likes_count >= 0)` |
| **MySQL** | `INSERT IGNORE` + check `ROW_COUNT() = 1` | `INSERT IGNORE` also ignores other errors; check `affectedRows` carefully |
| **SQLite** | `INSERT OR IGNORE` + `changes()` check | Use WAL mode; batch flush in a single transaction |
| **MongoDB** | `updateOne(..., { $setOnInsert: ... }, { upsert: true })` checking `upsertedCount === 1` | `bulkWrite` for batched counter increments |
| **DynamoDB** | `PutItem` with `attribute_not_exists(pk)` | Use DynamoDB Streams + Lambda to aggregate and update post item |
| **Redis** | `HINCRBY post_likes_delta <postId> 1` | Use Lua `HGETALL` + `DEL` (or `RENAME`) to drain without losing concurrent writes |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | User likes post, flusher runs | `likes` has 1 row, `likes_count` increases by 1 after flush |
| Duplicate `PUT` retry | Send `PUT /like` twice for same user | `likes` has 1 row, Redis delta is `+1` (not `+2`) |
| Unlike after like | `PUT /like` then `DELETE /like` before flush | `likes` has 0 rows, net Redis delta is `0` |
| 1,000 concurrent users | 1,000 distinct users like same post | 0 row-lock timeouts on `posts`, `likes_count` = 1,000 after flush |

## 14. When NOT to Use It
- **Financial balances or inventory counts:** Never use Redis write-behind for money or stock—a 5-second Redis crash would lose authoritative debits/credits.
- **Low-traffic internal tools:** If a table gets `< 5` updates/sec, a direct `UPDATE` in SQL is simpler and avoids operating a flusher worker.

## 15. Related Patterns
- [Non-Urgent Database Updates via Redis](../async-and-caching/02-write-behind/00-non-urgent-database-updates-via-redis.md)
- [Reconciliation and Acceptable Loss](../async-and-caching/02-write-behind/03-reconciliation-and-acceptable-loss.md)
- [Optimistic Update and Rollback](../frontend/02-mutations/00-optimistic-update-and-rollback.md)
- [Created vs Already Existed Signal](../data-access/01-create/02-created-vs-already-existed-signal.md)

## 16. Interview Questions
<details>
<summary>1. Why use PUT /posts/:id/like and DELETE /posts/:id/like instead of POST /posts/:id/toggle-like?</summary>
`PUT` and `DELETE` are idempotent. If a network timeout causes the client to retry `PUT /like`, the server leaves the post liked. With a toggle endpoint, retrying a timed-out request flips the state back to unliked.
</details>

<details>
<summary>2. How do you drain `post_likes_delta` in Redis without losing increments that arrive during the SQL flush?</summary>
Use `RENAME post_likes_delta post_likes_delta:flushing` (or a Lua script that reads and deletes the key atomically). New `HINCRBY` calls immediately create a fresh `post_likes_delta` hash while the worker safely flushes the renamed snapshot to SQL.
</details>

<details>
<summary>3. What happens if Redis crashes and loses the last 5 seconds of `post_likes_delta`?</summary>
The `likes` table in SQL still has every authoritative `(post_id, user_id)` row. A periodic reconciliation job (`SELECT post_id, COUNT(*) FROM likes GROUP BY post_id`) heals any drift in `posts.likes_count`.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Write the Redis Lua script to atomically drain `post_likes_delta`</summary>

```redis
-- EVAL script 1 post_likes_delta
local data = redis.call('HGETALL', KEYS[1])
if #data > 0 then
    redis.call('DEL', KEYS[1])
end
return data
```
</details>

## 18. Summary
- Model likes as idempotent `PUT` / `DELETE` operations backed by `PRIMARY KEY (post_id, user_id)`.
- Buffer counter deltas in Redis (`HINCRBY`) only when a row was actually inserted or deleted.
- Flush deltas to SQL in batches every 5–10 seconds, eliminating hot-row lock contention on viral posts.

## 19. Further Reading
- [Redis HINCRBY Command](https://redis.io/commands/hincrby/)
- [PostgreSQL Row-Level Locks](https://www.postgresql.org/docs/current/explicit-locking.html)

---

**Navigation:** [Previous: 11-notifications-fan-out](./11-notifications-fan-out.md) | [Section Index](./README.md) | [Next: 13-comments-and-threads](./13-comments-and-threads.md)
