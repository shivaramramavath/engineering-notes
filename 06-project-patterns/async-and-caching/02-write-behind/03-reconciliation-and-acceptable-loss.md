# Reconciliation and Acceptable Loss

> **Intent:** Explicitly define the Recovery Point Objective (RPO) and lag SLA for every write-behind pipeline, and pair approximate buffered counters with periodic reconciliation against canonical source-of-truth tables.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Non-Urgent Database Updates via Redis](./00-non-urgent-database-updates-via-redis.md), [Delivery Guarantees](../00-foundations/01-delivery-guarantees.md) |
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
Write-behind buffering trades immediate durability for throughput. Over weeks of operation, small anomalies accumulate: a Redis restart drops 8 seconds of `likes_count` deltas, a flush worker crashes after SQL `COMMIT` but before `DEL :flushing` (causing a double-count on retry), or a post is un-liked while the buffer still holds an increment.

Without an explicit **RPO (Recovery Point Objective)**, **lag SLA**, and **reconciliation job**, counter drift compounds silently. Users notice that a post shows `3 likes` when only `2` people appear in the likes list—or worse, `0 likes` when `1` like exists in the canonical `post_likes` table.

## 2. The Naive Approach (and Why It Fails)
```sql
-- NAIVE: Unbounded full-table COUNT(*) during peak traffic
UPDATE posts p
SET    likes_count = (SELECT COUNT(*) FROM post_likes l WHERE l.post_id = p.id);
```
**Why it fails:**
- **Full-table lock & I/O storm:** Running an unchunked `UPDATE` across millions of `posts` rows with a correlated `COUNT(*)` locks every row in `posts`, saturates disk IOPS, and causes widespread query timeouts.
- **Overwriting in-flight deltas:** If you run reconciliation while the write-behind buffer is actively flushing, a naive `SET likes_count = exact_count` can be clobbered 100 ms later by a stale buffered delta (`+1`) that was already included in the `COUNT(*)`.

## 3. Forces and Constraints
- **Explicit SLA contract:** Every write-behind pipeline must document its **RPO** (e.g., `<= 15s` of buffered deltas on Redis crash) and **lag SLA** (e.g., `p99 flush lag <= 30s`).
- **Canonical truth exists:** Reconciliation only works when a canonical source-of-truth table (e.g., `post_likes`, `comments`, `follows`) exists. If no canonical rows exist (like raw page-view hits), you rely purely on Redis AOF/snapshots + documented RPO.
- **Chunked, low-priority execution:** Nightly reconciliation must run in bounded keyset batches (`id > lastId LIMIT 500`) with a brief pause between batches so it never starves live traffic.

## 4. The Pattern
1. **Document the SLA & Alert on Lag:** Track `write_behind_buffer_age_seconds` and alert if unflushed keys exceed `2x` the flush interval.
2. **Nightly Keyset Reconciliation:** Run a scheduled job during off-peak hours that pages through `posts` in chunks of `500` using keyset pagination (`WHERE id > $lastId ORDER BY id LIMIT 500`), computes `COUNT(*)` from `post_likes` for those 500 posts, and updates `posts.likes_count` **only where the stored count differs** (`WHERE p.likes_count IS DISTINCT FROM c.exact_count`).

```mermaid
flowchart LR
    Docs["SLA Contract (RPO <= 15s, Lag <= 30s)"] --> Monitor["Lag Alerting"]
    Canonical["Canonical Table (post_likes)"] -->|"Nightly Keyset Chunk (500 IDs)"| Reconcile["Reconciliation Job"]
    Reconcile -->|"UPDATE WHERE likes_count != exact_count"| Denorm["Denormalized Counter (posts.likes_count)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
CONSTANT CHUNK_SIZE = 500

FUNCTION reconcilePostLikeCounts(repo, sleepMs)
    lastId = 0
    totalCorrected = 0

    LOOP
        batchIds = CALL repo.fetchPostIdsAfter(lastId, CHUNK_SIZE)
        IF LENGTH(batchIds) == 0 THEN
            BREAK
        END IF

        corrected = CALL repo.reconcileChunkFromCanonical(batchIds)
        totalCorrected = totalCorrected + corrected
        lastId = batchIds[LENGTH(batchIds) - 1]

        // Yield IOPS between chunks
        CALL SLEEP(sleepMs)
    END LOOP

    RETURN totalCorrected
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Chunked keyset reconciliation job for denormalized counters (ES2024+)
export class CounterReconciler {
  #repo;
  #chunkSize;
  #pauseMs;

  constructor({ repo, chunkSize = 500, pauseMs = 50 }) {
    this.#repo = repo;
    this.#chunkSize = chunkSize;
    this.#pauseMs = pauseMs;
  }

  async reconcileAll({ signal } = {}) {
    let lastId = 0;
    let chunksProcessed = 0;
    let rowsCorrected = 0;

    while (!signal?.aborted) {
      const ids = await this.#repo.fetchPostIdsAfter(lastId, this.#chunkSize);
      if (ids.length === 0) {
        break;
      }

      const updated = await this.#repo.reconcileLikesChunk(ids);
      rowsCorrected += updated;
      chunksProcessed += 1;
      lastId = ids[ids.length - 1];

      if (this.#pauseMs > 0) {
        await new Promise((resolve) => setTimeout(resolve, this.#pauseMs));
      }
    }

    return { chunksProcessed, rowsCorrected };
  }
}
```

### Step-by-Step Explanation
1. **Keyset pagination (`fetchPostIdsAfter(lastId, 500)`)** avoids slow `OFFSET` scans and keeps memory usage constant regardless of whether `posts` has 10,000 or 100 million rows.
2. **`reconcileLikesChunk(ids)`** executes a single set-based SQL `UPDATE` over those 500 IDs, joining against `post_likes` grouped by `post_id`.
3. **Diff-only update (`WHERE p.likes_count <> COALESCE(c.cnt, 0)`)** ensures that the 99.9% of posts whose counters are already accurate are **not** rewritten, eliminating unnecessary row locks and dead tuples.
4. **Cooperative throttling (`pauseMs`)** plus `AbortSignal` support lets the job pause gracefully during deploys or shutdowns and yield disk I/O to live traffic.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant Cron as Nightly Scheduler
    participant Job as CounterReconciler
    participant DB as Primary SQL DB (or Read Replica)

    Cron->>Job: Start reconciliation
    loop Keyset Chunk (500 IDs)
        Job->>DB: SELECT id FROM posts WHERE id > lastId ORDER BY id LIMIT 500
        DB-->>Job: [1001..1500]
        Job->>DB: UPDATE posts SET likes_count = exact WHERE id IN (...) AND likes_count != exact
        DB-->>Job: 3 rows corrected (497 untouched)
        Note over Job: Sleep 50ms to yield IOPS
    end
    Job-->>Cron: Complete { chunksProcessed, rowsCorrected }
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE posts (
    id          BIGINT PRIMARY KEY,
    likes_count BIGINT NOT NULL DEFAULT 0 CHECK (likes_count >= 0)
);

CREATE TABLE post_likes (
    post_id    BIGINT NOT NULL,
    user_id    BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (post_id, user_id)
);

-- Chunked reconciliation query (PostgreSQL): updates ONLY drifted rows
WITH target_ids AS (
    SELECT unnest($1::bigint[]) AS id
),
exact_counts AS (
    SELECT t.id AS post_id, COUNT(l.user_id) AS cnt
    FROM   target_ids t
    LEFT JOIN post_likes l ON l.post_id = t.id
    GROUP BY t.id
)
UPDATE posts p
SET    likes_count = e.cnt
FROM   exact_counts e
WHERE  p.id = e.post_id
  AND  p.likes_count IS DISTINCT FROM e.cnt;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Full-Table Correlated Subquery):**
| Step | Action | Rows Locked | Disk / WAL Impact | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE posts SET likes_count = (SELECT COUNT(*) ...)` | All 5,000,000 rows in `posts` | Rewrites all 5M rows even if accurate | Checkout/API queries time out |

**Fixed (Keyset Chunked Diff-Only Reconciliation):**
| Step | Action | Rows Locked | Rows Rewritten | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Fetch IDs `1..500` | 0 | 0 | Fast index scan (`< 1 ms`) |
| 2 | Reconcile chunk `1..500` (`AND likes_count IS DISTINCT FROM e.cnt`) | Only the 2 drifted rows | 2 rows | 498 accurate rows untouched; live traffic unaffected |
| 3 | Sleep `50 ms`, repeat for `501..1000` | 0 during pause | — | Predictable, bounded IOPS |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 1 catastrophic multi-minute SQL statement.
- **Fixed round trips:** `2 * ceil(totalPosts / 500)` fast queries spread over off-peak hours.
- **Locking / Isolation:** Runs in `READ COMMITTED`. Only rows with actual drift acquire an exclusive row lock. If a user likes/unlikes a post during the exact millisecond of reconciliation, the next night's run (or a timestamp-windowed delta) corrects any transient 1-off discrepancy.
- **RPO / SLA documentation:** Every write-behind pipeline should declare:
  - **RPO:** e.g., `<= 10 seconds` (flush interval) or `<= 1 second` (with Redis AOF `everysec`).
  - **Reconciliation cadence:** e.g., `Nightly at 03:00 UTC` for canonical-backed counters.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Post has 0 likes in `post_likes`** | `INNER JOIN` on `post_likes` would skip posts with 0 likes, leaving stale `likes_count = 1` forever! | Always `LEFT JOIN` from `target_ids` to `post_likes` so `COUNT(l.user_id)` returns `0`. |
| **In-flight write-behind delta collides with reconciliation** | Reconciliation sets `likes_count = 10` (already including a recent like), then a stale `+1` flush lands and makes it `11`. | Flush the write-behind buffer *right before* reconciling a chunk, or accept ±1 transient drift until the next nightly run. |
| **Job crashes halfway through 10M posts** | Progress resets to `lastId = 0` unless checkpointed. | Persist `last_reconciled_id` in a `job_checkpoints` table every 10 chunks so restarts resume cleanly. |
| **Replica lag if counting on read replica** | Counting from a lagging replica restores an older count. | Query `post_likes` on the primary (in small 500-ID chunks) or tolerate lag within the nightly window. |

## 11. Security & Privacy Notes
- **Abuse detection via drift metrics:** A sudden spike in `rowsCorrected` or large negative/positive drift can indicate a bug in the write-behind worker or an automated like/unlike race exploit—emit metrics and alert on drift above threshold.
- **No PII exposed:** Reconciliation operates strictly on numeric `post_id` and `COUNT(*)`.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `WITH exact_counts AS (...) UPDATE posts p SET likes_count = e.cnt FROM exact_counts e WHERE p.id = e.post_id AND p.likes_count IS DISTINCT FROM e.cnt` | `IS DISTINCT FROM` handles `NULL` safely; `LEFT JOIN` ensures `0`-count rows are corrected. |
| **MySQL** | `UPDATE posts p JOIN (SELECT t.id, COUNT(l.user_id) AS cnt FROM ... LEFT JOIN post_likes l ... GROUP BY t.id) e ON p.id = e.id SET p.likes_count = e.cnt WHERE p.likes_count <> e.cnt` | Use `<>` (and `NOT NULL DEFAULT 0` on `likes_count`) to avoid unnecessary binlog writes. |
| **SQLite** | `UPDATE posts SET likes_count = (SELECT COUNT(*) FROM post_likes l WHERE l.post_id = posts.id) WHERE id IN (...) AND likes_count != (SELECT COUNT(*) ...)` | Keep chunk size `<= 200` to avoid holding SQLite's single writer lock too long. |
| **Redis** | Track `write_behind_last_flush_ts` key to monitor lag SLA; `INFO persistence` to verify AOF RPO | If Redis loses AOF, write-behind data without a canonical table is permanently lost. |
| **DynamoDB** | Reconciliation via DynamoDB Streams or periodic Scan + `UpdateItem` with `ConditionExpression: "likes_count <> :exact"` | Avoid full-table Scans during peak hours; use Parallel Scan with low segment concurrency. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Drifted positive count** | `posts.likes_count = 5`, `post_likes` has 3 rows. | Reconciliation updates `likes_count` to `3`. |
| **Drifted to zero** | `posts.likes_count = 2`, `post_likes` has 0 rows. | `LEFT JOIN` computes `0` and updates `likes_count` to `0`. |
| **Already accurate** | `posts.likes_count = 10`, `post_likes` has 10 rows. | `rowsCorrected === 0` (row is not rewritten). |
| **Graceful abort** | Abort `AbortSignal` after chunk 1. | Loop exits cleanly without throwing. |

## 14. When NOT to Use It
- **No canonical table exists:** You cannot reconcile raw `page_views` if you don't store individual page-view rows. For those, rely on Redis AOF durability and accept the documented RPO.
- **Exact real-time financial ledgers:** Financial totals must never rely on nightly reconciliation to fix drift; they require synchronous ACID transactions.

## 15. Related Patterns
- [Non-Urgent Database Updates via Redis](./00-non-urgent-database-updates-via-redis.md) — The write-behind pipeline being monitored and reconciled.
- [When NOT to Defer](./04-when-not-to-defer.md) — Domains where even 1 second of RPO is unacceptable.
- [Delivery Guarantees](../00-foundations/01-delivery-guarantees.md) — Understanding at-most-once vs at-least-once semantics.

## 16. Interview Questions
<details>
<summary>1. Why must every write-behind pipeline document its RPO and lag SLA?</summary>
Because write-behind intentionally decouples the acknowledgement from durable SQL persistence. Product and SRE teams must agree on how many seconds of data loss are acceptable on a Redis crash (RPO, e.g., 1s with AOF or 10s without) and how stale the DB is allowed to be (lag SLA) before paging on-call.
</details>

<details>
<summary>2. Why use `LEFT JOIN` instead of `INNER JOIN` when reconciling `likes_count` from `post_likes`?</summary>
If the last user un-likes a post and the write-behind decrement was lost, `post_likes` has 0 rows for that `post_id`. An `INNER JOIN` would omit that post entirely, leaving `likes_count` stuck at `1` forever. A `LEFT JOIN` from `target_ids` ensures `COUNT(l.user_id)` evaluates to `0`.
</details>

<details>
<summary>3. Why add `AND p.likes_count IS DISTINCT FROM e.cnt` to the reconciliation `UPDATE`?</summary>
In MVCC databases like PostgreSQL, an `UPDATE` that writes the exact same value still creates a new row version, generates WAL, and acquires a row lock. Filtering to only drifted rows avoids 99%+ of unnecessary writes.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add a lag SLA check before alerting</summary>
```pseudo
FUNCTION checkWriteBehindHealth(redis, maxLagSeconds)
    lastFlushMs = INT(CALL redis.get("write_behind:last_flush_ms") OR 0)
    lagSeconds = (NOW_MS() - lastFlushMs) / 1000
    IF lagSeconds > maxLagSeconds THEN
        RETURN { healthy: FALSE, lagSeconds: lagSeconds }
    END IF
    RETURN { healthy: TRUE, lagSeconds: lagSeconds }
END FUNCTION
```
</details>

## 18. Summary
- Document the **RPO** (acceptable data loss window) and **lag SLA** for every write-behind pipeline.
- Pair denormalized write-behind counters with a **chunked, keyset-paginated reconciliation job** against the canonical table.
- Always `LEFT JOIN` from target IDs and filter `WHERE stored_count IS DISTINCT FROM exact_count` so zero-count rows are fixed and accurate rows aren't locked.

## 19. Further Reading
- [PostgreSQL MVCC and `UPDATE` Overhead](https://www.postgresql.org/docs/current/mvcc-intro.html)
- [Redis Persistence (RDB vs AOF)](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)

---

**Navigation:** [Previous: Debounced Writes](./02-debounced-writes.md) | [Section Index](./README.md) | [Next: When NOT to Defer](./04-when-not-to-defer.md)
