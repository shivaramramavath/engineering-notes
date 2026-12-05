# Data Access & Race Conditions Q&A

> **Intent:** Solve the three classic SQL data-access interview traps: returning rows on `ON CONFLICT DO NOTHING`, non-blocking job claiming with `SKIP LOCKED` vs `NOWAIT`, and $O(\log N)$ keyset pagination.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Patterns Fundamentals Q&A](./00-patterns-fundamentals-qa.md), [Anti-Patterns: Unbounded Queries](../anti-patterns-and-decisions/06-unbounded-queries.md) |
| **Datastores** | SQL (PostgreSQL / MySQL 8+ / SQLite) |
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

High-throughput SQL backends repeatedly hit three data-access failure modes:
1. **Empty `RETURNING` on Idempotent Upsert:** Running `INSERT ... ON CONFLICT DO NOTHING RETURNING *` returns 0 rows when the row already exists, forcing a second round trip or failing with `undefined`.
2. **Worker Contention in SQL Job Queues:** Multiple workers polling `jobs WHERE status = 'PENDING' LIMIT 1 FOR UPDATE` serialize behind the same row lock—or crash if `NOWAIT` is misused.
3. **Pagination Drift and $O(N)$ Scans:** Using `LIMIT 20 OFFSET 100000` forces the database to scan and discard 100,000 index entries, while new inserts shift rows between pages and cause duplicates or skipped items.

## 2. The Naive Approach (and Why It Fails)

```sql
-- Naive 1: Expecting RETURNING * on conflict to return the existing row
INSERT INTO tags (name) VALUES ('postgres')
ON CONFLICT (name) DO NOTHING
RETURNING id, name; -- Returns 0 rows if 'postgres' already exists!

-- Naive 2: Blocking queue poll (all workers pile up on the 1st pending row)
SELECT id FROM jobs WHERE status = 'PENDING' ORDER BY created_at LIMIT 1 FOR UPDATE;

-- Naive 3: Offset pagination (scans & discards 100k rows + drifts on new inserts)
SELECT id, created_at, title FROM posts ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET 100000;
```

**Why it fails:**
- **`DO NOTHING` emits nothing:** Because no row was inserted or updated, `RETURNING` produces an empty result set.
- **Plain `FOR UPDATE` serializes workers:** Worker 2 blocks waiting for Worker 1 to commit/rollback on Row 1 instead of grabbing Row 2.
- **`OFFSET` degrades linearly:** Deep pages burn CPU/IO reading discarded rows, and concurrent writes shift page boundaries.

## 3. Forces and Constraints

- **Single-Round-Trip Upsert-or-Fetch:** Must return `{ row, inserted: boolean }` in one SQL round trip without dirtying the row with a dummy `DO UPDATE SET x = x` write (which bloats MVCC dead tuples and fires update triggers).
- **Non-Blocking Queue Throughput:** Workers must claim distinct pending jobs concurrently without lock-wait pileups.
- **Deterministic Feed Ordering:** Pagination must remain $O(\log N)$ at page 5,000 and never duplicate/skip rows when new items arrive.

## 4. The Pattern

Use three complementary SQL idioms:
1. **CTE `UNION ALL` for Get-or-Create:** Wrap `INSERT ... ON CONFLICT DO NOTHING RETURNING *` in a CTE `ins`, then `UNION ALL` with `SELECT ... WHERE NOT EXISTS (SELECT 1 FROM ins)` (or `ON CONFLICT DO SELECT RETURNING` in PostgreSQL 19+).
2. **`FOR UPDATE SKIP LOCKED` for Queues:** Claim the first unlocked row and update its status to `'PROCESSING'` inside one `UPDATE ... WHERE id = (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1) RETURNING *`. Reserve `NOWAIT` for interactive user locks where failing fast (`409 Conflict`) is desired.
3. **Keyset (Seek) Pagination:** Encode the last row's `(created_at, id)` as an opaque cursor and query `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT $3`.

```mermaid
flowchart TD
    Q1["Get-or-Create"] -->|"CTE ins UNION ALL SELECT"| R1["Returns existing OR new row in 1 hit"]
    Q2["Job Queue Claim"] -->|"FOR UPDATE SKIP LOCKED"| R2["Each worker grabs next free job"]
    Q3["Feed Pagination"] -->|"Tuple seek (created_at, id) < cursor"| R3["O(log N) B-Tree seek, zero drift"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE DataAccessStore
    FUNCTION getOrCreateTag(name) -> { row, created }
    FUNCTION claimNextJob(workerId) -> Job | NULL
    FUNCTION listPostsPage(cursorTs, cursorId, limit) -> { items, nextCursor }
END INTERFACE

FUNCTION fetchFeedPage(store, cursorToken, pageSize)
    (ts, id) = decodeCursor(cursorToken) // NULL if first page
    result = store.listPostsPage(ts, id, pageSize + 1)
    hasMore = length(result.items) > pageSize
    items = slice(result.items, 0, pageSize)
    nextCursor = hasMore ? encodeCursor(last(items).created_at, last(items).id) : NULL
    RETURN { items, nextCursor }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters Data Access Helpers (ES2024+)

export function encodeCursor(createdAt, id) {
  const payload = JSON.stringify({ ts: createdAt, id });
  return Buffer.from(payload, "utf8").toString("base64url");
}

export function decodeCursor(token) {
  if (!token) return null;
  const parsed = JSON.parse(Buffer.from(token, "base64url").toString("utf8"));
  if (!parsed?.ts || !parsed?.id) throw new Error("INVALID_CURSOR");
  return parsed;
}

export function createPgDataAccess(pool) {
  return {
    // 1. Get-or-Create in 1 DB hit without MVCC dummy-update bloat
    async getOrCreateTag(name) {
      const sql = `
        WITH ins AS (
          INSERT INTO tags (name)
          VALUES ($1)
          ON CONFLICT (name) DO NOTHING
          RETURNING id, name, TRUE AS created
        )
        SELECT id, name, created FROM ins
        UNION ALL
        SELECT id, name, FALSE AS created FROM tags WHERE name = $1
        LIMIT 1;
      `;
      const { rows } = await pool.query(sql, [name]);
      return rows[0];
    },

    // 2. Non-blocking job claim with SKIP LOCKED
    async claimNextJob(workerId) {
      const sql = `
        UPDATE jobs
        SET status = 'PROCESSING', worker_id = $1, locked_at = NOW()
        WHERE id = (
          SELECT id
          FROM jobs
          WHERE status = 'PENDING' AND run_at <= NOW()
          ORDER BY run_at ASC, id ASC
          FOR UPDATE SKIP LOCKED
          LIMIT 1
        )
        RETURNING id, payload, attempts;
      `;
      const { rows } = await pool.query(sql, [workerId]);
      return rows[0] ?? null;
    },

    // 3. Keyset pagination (fetch limit + 1 to detect hasMore without COUNT(*))
    async listPostsPage(cursor, limit = 20) {
      const safeLimit = Math.min(Math.max(Number(limit) || 20, 1), 100);
      const sql = cursor
        ? `
          SELECT id, title, created_at
          FROM posts
          WHERE (created_at, id) < ($1::timestamptz, $2::uuid)
          ORDER BY created_at DESC, id DESC
          LIMIT $3;
        `
        : `
          SELECT id, title, created_at
          FROM posts
          ORDER BY created_at DESC, id DESC
          LIMIT $1;
        `;
      const params = cursor
        ? [cursor.ts, cursor.id, safeLimit + 1]
        : [safeLimit + 1];

      const { rows } = await pool.query(sql, params);
      const hasMore = rows.length > safeLimit;
      const items = hasMore ? rows.slice(0, safeLimit) : rows;
      const last = items.at(-1);
      const nextCursor = hasMore && last
        ? encodeCursor(last.created_at, last.id)
        : null;

      return { items, nextCursor };
    },
  };
}
```

### Step-by-Step Explanation
1. **CTE `getOrCreateTag`:** `ins` attempts the insert; if `name` already exists, `ins` is empty and the `UNION ALL` branch reads the existing row with `created = FALSE`. No dead tuples are generated.
2. **Subquery `FOR UPDATE SKIP LOCKED`:** Each worker scans the partial index on `PENDING` jobs, skips any row currently locked by another worker's uncommitted transaction, and atomically flips its chosen row to `'PROCESSING'`.
3. **Tuple Keyset Seek:** `(created_at, id) < ($1, $2)` uses a composite B-Tree index `(created_at DESC, id DESC)` to jump directly to the next slice in $O(\log N)$ time.
4. **`limit + 1` trick:** Requesting one extra row avoids an expensive `SELECT COUNT(*)` query just to know whether a "Next Page" button should be shown.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant DB as PostgreSQL (jobs)

    par Concurrent Poll
        W1->>DB: UPDATE ... WHERE id = (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1)
        W2->>DB: UPDATE ... WHERE id = (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1)
    end
    Note over DB: W1 locks Job #101.<br/>W2 skips Job #101 (locked) and locks Job #102!
    DB-->>W1: Returns Job #101 (status='PROCESSING')
    DB-->>W2: Returns Job #102 (status='PROCESSING')
```

## 7. Data Model & Constraints Required

```sql
-- 1. Unique index for 1-hit get-or-create
CREATE TABLE tags (
    id   BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL UNIQUE
);

-- 2. Partial index for fast SKIP LOCKED queue polling
CREATE TABLE jobs (
    id         BIGSERIAL PRIMARY KEY,
    status     TEXT NOT NULL DEFAULT 'PENDING' CHECK (status IN ('PENDING', 'PROCESSING', 'DONE', 'DEAD')),
    payload    JSONB NOT NULL,
    worker_id  TEXT NULL,
    run_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    locked_at  TIMESTAMPTZ NULL,
    attempts   INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX idx_jobs_pending ON jobs (run_at ASC, id ASC) WHERE status = 'PENDING';

-- 3. Composite index matching keyset ORDER BY & tuple comparison
CREATE TABLE posts (
    id         UUID PRIMARY KEY,
    title      TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_posts_keyset ON posts (created_at DESC, id DESC);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`OFFSET` pagination while a new post arrives):**

| Step | Client Action | DB State (newest first) | Returned Rows | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `LIMIT 2 OFFSET 0` | `[P5, P4, P3, P2, P1]` | `[P5, P4]` | Page 1 OK |
| 2 | New post `P6` inserted | `[P6, P5, P4, P3, P2, P1]` | — | List shifts by 1 |
| 3 | `LIMIT 2 OFFSET 2` | `[P6, P5, P4, P3, P2, P1]` | `[P4, P3]` | **`P4` duplicated!** |

**Fixed (Keyset pagination `(created_at, id) < cursor`):**

| Step | Client Action | DB State (newest first) | Returned Rows | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `LIMIT 2` (no cursor) | `[P5, P4, P3, P2, P1]` | `[P5, P4]` | `nextCursor = P4` |
| 2 | New post `P6` inserted | `[P6, P5, P4, P3, P2, P1]` | — | Cursor `P4` unaffected |
| 3 | `WHERE (created_at, id) < P4 LIMIT 2` | `[P6, P5, P4, P3, P2, P1]` | `[P3, P2]` | **Zero duplicates, $O(\log N)$** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 for get-or-create (`INSERT` + `SELECT` on conflict); 1+ with `COUNT(*)` for offset pagination.
- **Fixed round trips:** 1 statement for each of get-or-create, job claim, and keyset page fetch.
- **Locking / Isolation:**
  - `SKIP LOCKED` acquires row-level `FOR UPDATE` locks and skips contended rows instead of blocking under `READ COMMITTED`.
  - `NOWAIT` raises SQLSTATE `55P03` (`lock_not_available`) immediately if the row is locked—ideal when a user tries to edit a resource already locked by another admin.
  - Keyset pagination takes no row locks and uses index-only/index-range scans.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Worker crashes after `SKIP LOCKED` claim** | Job stays `'PROCESSING'` forever | Add a reaper query resetting jobs where `status = 'PROCESSING' AND locked_at < NOW() - INTERVAL '5 minutes'` |
| **CTE visibility race on `getOrCreateTag`** | Concurrent insert commits between `ins` and `UNION ALL` | Under `READ COMMITTED`, `UNION ALL` sees a snapshot from statement start; if 0 rows return, retry once or use `DO UPDATE` / PG 19 `ON CONFLICT DO SELECT` |
| **Non-unique sort column in keyset** | Ties on `created_at` skip rows | Always include a unique tie-breaker (`id`) in both `ORDER BY` and tuple comparison |
| **Tampered cursor token** | Malformed JSON/UUID causes 500 | Validate cursor structure and return `400 Bad Request` on invalid tokens |

## 11. Security & Privacy Notes

- **Opaque cursors:** Base64url-encode `(ts, id)` (and optionally HMAC-sign it) so clients treat it as an opaque token and cannot enumerate arbitrary internal IDs.
- **Always cap `limit` server-side:** Enforce `Math.min(limit, 100)` so a client cannot pass `?limit=10000000` and trigger a denial-of-service memory spike.
- **Parameterize all cursor values:** Never interpolate cursor timestamps or IDs into SQL strings.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | CTE `UNION ALL` (or PG 19+ `ON CONFLICT DO SELECT RETURNING`); `FOR UPDATE SKIP LOCKED`; `(a, b) < ($1, $2)` | CTE `READ COMMITTED` snapshot means a concurrent uncommitted insert that commits mid-statement may need a single retry if 0 rows return |
| **MySQL 8+** | `INSERT IGNORE` + `SELECT`; `FOR UPDATE SKIP LOCKED` (8.0+); `(a, b) < (?, ?)` | `INSERT IGNORE` suppresses other errors too (e.g., `NOT NULL`); prefer `ON DUPLICATE KEY UPDATE id = LAST_INSERT_ID(id)` |
| **SQLite** | `INSERT ... ON CONFLICT DO NOTHING RETURNING *`; keyset `(a, b) < (?, ?)` | No `SKIP LOCKED` (single-writer file lock serializes writes) |
| **Redis** | `SET key val NX`; `LMOVE` / Streams `XREADGROUP` for queues; `ZRANGE ... BYSCORE` for keyset | Streams require `XACK` + `XAUTOCLAIM` for crashed-worker recovery |
| **MongoDB** | `findOneAndUpdate(..., { upsert: true })`; `{ created_at: { $lt: ts } }` | Tie-break `$lt` with `$or: [{ created_at: { $lt: ts } }, { created_at: ts, _id: { $lt: id } }]` |
| **DynamoDB** | `PutItem` with `attribute_not_exists(pk)`; `ExclusiveStartKey` | `ExclusiveStartKey` is native keyset pagination |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| `getOrCreateTag` new vs existing | Call twice concurrently with `'postgres'` | Both return same `id`; exactly 1 has `created: true` |
| `SKIP LOCKED` concurrency | 2 pending jobs, 2 concurrent `claimNextJob` calls | Worker 1 gets Job 1, Worker 2 gets Job 2, zero blocking |
| `NOWAIT` lock contention | Tx1 locks row `FOR UPDATE`, Tx2 selects `FOR UPDATE NOWAIT` | Tx2 fails immediately with `55P03` |
| Keyset under concurrent inserts | Fetch page 1, insert new row, fetch page 2 | Zero duplicated or skipped rows |

## 14. When NOT to Use It

- **Arbitrary page-number jumping (`?page=47`):** Keyset pagination only supports Next/Previous; if an admin table genuinely requires random page jumps on <10k rows, `OFFSET` is acceptable.
- **High-throughput (>10k jobs/sec) message brokering:** A SQL table with `SKIP LOCKED` works great up to ~1–5k jobs/sec, after which a dedicated broker (Redis Streams, SQS, Kafka) avoids vacuum/index bloat.

## 15. Related Patterns

- [Patterns Fundamentals Q&A](./00-patterns-fundamentals-qa.md)
- [Unbounded Queries Anti-Pattern](../anti-patterns-and-decisions/06-unbounded-queries.md)
- [N+1 Queries Anti-Pattern](../anti-patterns-and-decisions/03-n-plus-one.md)
- [Idempotency & Consistency Q&A](./02-idempotency-and-consistency-qa.md)

## 16. Interview Questions

<details>
<summary>1. Why does `INSERT ... ON CONFLICT DO NOTHING RETURNING *` return 0 rows on conflict, and how do you get the existing row?</summary>
`DO NOTHING` skips writing the conflicting row, so `RETURNING` emits nothing. Wrap the `INSERT` in a CTE (`ins`) and `UNION ALL` it with `SELECT ... FROM table WHERE key = $1 LIMIT 1` (or use PostgreSQL 19+ `ON CONFLICT DO SELECT RETURNING`).
</details>

<details>
<summary>2. How do `SKIP LOCKED` and `NOWAIT` differ in job queues?</summary>
`SKIP LOCKED` skips rows locked by other workers so every worker grabs the next free job without blocking; `NOWAIT` fails immediately with a lock error if the target row is locked.
</details>

<details>
<summary>3. Why does Keyset Pagination beat `OFFSET` at scale?</summary>
`OFFSET 100000` still scans and discards 100,000 index entries and drifts when new rows are inserted; keyset `(created_at, id) < (:ts, :id)` seeks directly in $O(\log N)$ with zero drift.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add a reaper query for crashed `SKIP LOCKED` workers</summary>

```pseudo
FUNCTION requeueStaleJobs(pool, leaseTimeoutMinutes)
    // Reset jobs stuck in PROCESSING past lease timeout, up to max_attempts
    SQL:
      UPDATE jobs
      SET status = CASE WHEN attempts + 1 >= 5 THEN 'DEAD' ELSE 'PENDING' END,
          attempts = attempts + 1,
          worker_id = NULL,
          locked_at = NULL
      WHERE status = 'PROCESSING'
        AND locked_at < NOW() - ($1 || ' minutes')::interval
      RETURNING id, status;
END FUNCTION
```
</details>

## 18. Summary

- **CTE `UNION ALL`** recovers the existing row on `ON CONFLICT DO NOTHING` without generating dead-tuple bloat.
- **`FOR UPDATE SKIP LOCKED`** turns a SQL table into a non-blocking, concurrent job queue; **`NOWAIT`** fails fast on contended interactive locks.
- **Keyset pagination** with a unique tie-breaker (`(created_at, id)`) guarantees $O(\log N)$ seeks and zero page drift.

## 19. Further Reading

- [PostgreSQL Docs: `SELECT ... FOR UPDATE / SKIP LOCKED`](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [Use The Index, Luke: Keyset Pagination (No-Offset)](https://use-the-index-luke.com/no-offset)
- [PostgreSQL Docs: `INSERT ... ON CONFLICT`](https://www.postgresql.org/docs/current/sql-insert.html)

---

**Navigation:** [Previous: Patterns Fundamentals Q&A](./00-patterns-fundamentals-qa.md) | [Section Index](./README.md) | [Next: Idempotency & Consistency Q&A](./02-idempotency-and-consistency-qa.md)
