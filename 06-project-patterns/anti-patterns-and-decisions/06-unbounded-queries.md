# Anti-Pattern: Unbounded Queries

> **Intent:** Prevent memory exhaustion (OOM), event-loop stalls, and database CPU spikes by enforcing keyset (cursor) pagination, explicit column projection, and a hard server-side `LIMIT` cap (e.g., max `100`) on every list query.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Keyset Pagination](../data-access/04-read/03-keyset-pagination.md), [Safe Defaults for Limits](../api-patterns/03-cross-cutting/06-safe-defaults-for-limits.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), MongoDB, DynamoDB, Redis |
| **Estimated Time** | 20–25 min |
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

An endpoint `GET /orders` executes `SELECT * FROM orders WHERE tenant_id = $1 ORDER BY created_at DESC` without a `LIMIT` clause. During the first month, each tenant has 50 orders and the endpoint feels instant. Six months later, an enterprise tenant has 250,000 orders. A single `GET /orders` request now pulls 250,000 rows over the database wire, allocates hundreds of megabytes of Node.js objects, blocks the event loop while running `JSON.stringify`, and crashes the API pod with `OOMKilled`—while the client only wanted to render the first 25 rows.

Even worse, if a query accepts `?limit=9999999` directly from the client without a server-side ceiling, any user can trigger the exact same outage on demand.

## 2. The Naive Approach (and Why It Fails)

```sql
-- Naive 1: No LIMIT at all
SELECT * FROM orders WHERE tenant_id = $1 ORDER BY created_at DESC;

-- Naive 2: Deep OFFSET pagination (still scans & discards N rows)
SELECT * FROM orders WHERE tenant_id = $1 ORDER BY created_at DESC LIMIT 50 OFFSET 100000;
```

Why both fail at scale:

1. **Unbounded memory & payload size:** Fetching all rows for a large tenant blows up DB I/O, network bandwidth, API heap memory, and browser rendering.
2. **Unbounded client-supplied `limit`:** Passing `req.query.limit` directly into `LIMIT $2` lets a caller request `limit=1000000` (DoS).
3. **Deep `OFFSET` degradation:** `OFFSET 100000` forces the database to scan, sort, and discard 100,000 index entries before returning 50 rows, causing latency to grow linearly with page depth—and causing duplicate or skipped rows when new orders arrive between page loads.

## 3. Forces and Constraints

- **Hard upper bound:** The server must clamp `limit` to a safe ceiling (e.g., default `25`, max `100`) regardless of what the client sends.
- **Stable pagination under writes:** Using `(created_at, id)` as a composite keyset cursor guarantees no rows are skipped or duplicated when new orders are inserted concurrently.
- **Has-more detection without `COUNT(*)`:** Fetching `limit + 1` rows tells the client whether a `nextCursor` exists without running an expensive `SELECT COUNT(*)`.
- **Statement timeout:** A per-query timeout acts as a final safety net against runaway scans.

## 4. The Pattern

Enforce **keyset (cursor) pagination** with a clamped `limit` (`1..100`) and a `limit + 1` fetch to compute `nextCursor` in a single indexed query.

```mermaid
flowchart LR
    Req["GET /orders?limit=500&cursor=..."] --> Clamp["Clamp limit = min(max(1, limit), 100)"]
    Clamp --> Decode["Decode opaque cursor (createdAt, id)"]
    Decode --> Query["SELECT cols ... WHERE tenant_id = $1 AND (created_at, id) < ($2, $3) ORDER BY created_at DESC, id DESC LIMIT limit + 1"]
    Query --> Slice["If rows.length > limit: hasMore=true, nextCursor=encode(rows[limit-1])"]
    Slice --> Res["200 OK { items, nextCursor }"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE OrderPageStore
    FUNCTION fetchOrderPage(tenantId, cursorCreatedAt, cursorId, limitPlusOne) -> List<Order>
END INTERFACE

CONST DEFAULT_LIMIT = 25
CONST MAX_LIMIT = 100

FUNCTION listOrdersPage(store, tenantId, rawLimit, rawCursor)
    limit = CLAMP(rawLimit OR DEFAULT_LIMIT, 1, MAX_LIMIT)
    cursor = decodeCursor(rawCursor) // returns { createdAt, id } or NULL

    rows = store.fetchOrderPage(
        tenantId,
        cursor?.createdAt,
        cursor?.id,
        limit + 1
    )

    hasMore = rows.length > limit
    items = hasMore ? rows.slice(0, limit) : rows
    nextCursor = hasMore ? encodeCursor(items[items.length - 1]) : NULL

    RETURN { items: items, nextCursor: nextCursor }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

const DEFAULT_LIMIT = 25;
const MAX_LIMIT = 100;

export class InvalidCursorError extends Error {
  constructor(message = 'Invalid pagination cursor.') {
    super(message);
    this.name = 'InvalidCursorError';
    this.statusCode = 400;
  }
}

export function clampLimit(rawLimit) {
  if (rawLimit === undefined || rawLimit === null || rawLimit === '') {
    return DEFAULT_LIMIT;
  }
  const parsed = Number(rawLimit);
  if (!Number.isInteger(parsed) || parsed < 1) {
    return DEFAULT_LIMIT;
  }
  return Math.min(parsed, MAX_LIMIT);
}

export function encodeCursor({ createdAt, id }) {
  const payload = JSON.stringify({ c: createdAt, i: id });
  return Buffer.from(payload, 'utf8').toString('base64url');
}

export function decodeCursor(rawCursor) {
  if (!rawCursor) return null;
  try {
    const json = Buffer.from(String(rawCursor), 'base64url').toString('utf8');
    const parsed = JSON.parse(json);
    if (typeof parsed?.c !== 'string' || typeof parsed?.i !== 'string') {
      throw new Error('Malformed cursor fields');
    }
    return { createdAt: parsed.c, id: parsed.i };
  } catch {
    throw new InvalidCursorError();
  }
}

/**
 * Lists tenant orders with bounded keyset pagination (max 100 rows).
 * @param {{ fetchOrderPage: (tenantId: string, cursor: { createdAt: string, id: string } | null, fetchLimit: number) => Promise<Array<object>> }} store
 * @param {string} tenantId
 * @param {{ limit?: number | string, cursor?: string }} query
 */
export async function listOrdersPage(store, tenantId, query = {}) {
  const limit = clampLimit(query.limit);
  const cursor = decodeCursor(query.cursor);

  const rows = await store.fetchOrderPage(tenantId, cursor, limit + 1);
  const hasMore = rows.length > limit;
  const items = hasMore ? rows.slice(0, limit) : rows;
  const nextCursor = hasMore
    ? encodeCursor({
        createdAt: items[items.length - 1].createdAt,
        id: items[items.length - 1].id,
      })
    : null;

  return { items, nextCursor };
}

/**
 * PostgreSQL adapter using row-value tuple comparison for keyset pagination.
 */
export function createPgOrderPageStore(db) {
  return {
    async fetchOrderPage(tenantId, cursor, fetchLimit) {
      if (!cursor) {
        const res = await db.query(
          `SELECT id, total_cents AS "totalCents", status, created_at AS "createdAt"
           FROM orders
           WHERE tenant_id = $1
           ORDER BY created_at DESC, id DESC
           LIMIT $2`,
          [tenantId, fetchLimit],
        );
        return res.rows;
      }

      const res = await db.query(
        `SELECT id, total_cents AS "totalCents", status, created_at AS "createdAt"
         FROM orders
         WHERE tenant_id = $1
           AND (created_at, id) < ($2::timestamptz, $3::text)
         ORDER BY created_at DESC, id DESC
         LIMIT $4`,
        [tenantId, cursor.createdAt, cursor.id, fetchLimit],
      );
      return res.rows;
    },
  };
}
```

### Step-by-Step Explanation

1. **Server-enforced ceiling:** `clampLimit` ensures `limit` is always an integer in `[1, 100]`, even if a client passes `?limit=50000`.
2. **Tie-breaker keyset (`created_at DESC, id DESC`):** Two orders can share the exact same `created_at` timestamp. Including `id` as a deterministic tie-breaker guarantees total ordering with zero skipped rows.
3. **Tuple comparison:** `(created_at, id) < ($2, $3)` lets PostgreSQL seek directly into the composite B-tree index in `O(log N)` regardless of whether the user is on page 1 or page 10,000.
4. **Opaque `base64url` cursor:** Hides internal column names and timestamp formatting from API consumers, and `decodeCursor` rejects tampered cursors with `400 Bad Request`.
5. **`limit + 1` trick:** Requesting 1 extra row determines `hasMore` and `nextCursor` without a separate `COUNT(*)` query.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Orders API
    participant DB as PostgreSQL (Composite Index)

    C->>API: GET /orders?limit=500&cursor=eyJjIjoi...
    Note over API: Clamp limit 500 -> 100; decode cursor (createdAt, id)
    API->>DB: SELECT id, total_cents, status, created_at WHERE tenant_id=$1 AND (created_at, id) < ($2, $3) ORDER BY created_at DESC, id DESC LIMIT 101
    DB-->>API: 101 rows (index seek)
    Note over API: Slice to 100 items; encode row[99] as nextCursor
    API-->>C: 200 OK { items: [100], nextCursor: "..." }
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE orders (
    id          TEXT PRIMARY KEY,
    tenant_id   TEXT NOT NULL,
    total_cents BIGINT NOT NULL,
    status      TEXT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Composite index matching exact WHERE + ORDER BY direction
CREATE INDEX orders_tenant_created_id_desc_idx
    ON orders (tenant_id, created_at DESC, id DESC);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`SELECT * ...` without `LIMIT` on a 250,000-row tenant):**

| Step | Action | Rows Scanned / Transferred | Memory / Latency |
| :--- | :--- | :--- | :--- |
| 1 | `SELECT * FROM orders WHERE tenant_id = 't1'` | 250,000 rows | ~180 MB wire + > 500 MB JS heap -> **OOM crash** |

**Fixed (Keyset `LIMIT 100 + 1` with composite index):**

| Step | Action | Rows Scanned / Transferred | Memory / Latency |
| :--- | :--- | :--- | :--- |
| 1 | `clampLimit(500)` -> `100` | — | < 1 ms |
| 2 | Index seek `(created_at, id) < cursor LIMIT 101` | 101 index entries | ~30 KB wire, **~2 ms** |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 1 query (`SELECT ... LIMIT limit + 1`).
- **Locking / Isolation:** Read-only `SELECT` acquires no row locks.
- **Complexity:** `O(log N + limit)` per page, constant regardless of page depth.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client requests `limit=999999`** | Without clamping, DB returns all rows. | Clamp to `MAX_LIMIT` (`100`) server-side. |
| **Non-unique sort column (`created_at` ties)** | Cursor `WHERE created_at < $2` skips rows sharing the exact same timestamp. | Always append a unique tie-breaker (`id`) to both `ORDER BY` and the cursor tuple. |
| **Malformed or tampered cursor** | `JSON.parse` or SQL `timestamptz` cast throws `500`. | Validate decoded cursor shape and types in `decodeCursor`, returning `400 Bad Request`. |
| **Bulk export legitimately needs > 100 rows** | Sync `GET /orders` cannot return 100k rows in one HTTP response. | Provide an async export job (`POST /orders/exports` -> S3 CSV/JSONL) or stream via DB cursor. |

## 11. Security & Privacy Notes

- **DoS via `limit` or `OFFSET`:** Both `?limit=1000000` and `?offset=5000000` can exhaust DB CPU/memory. Clamping `limit` and using keyset cursors neutralizes both vectors.
- **Cursor tampering:** Always keep `WHERE tenant_id = $1` from the verified session—never trust `tenant_id` inside a cursor, and optionally HMAC-sign cursors if they contain sensitive sort keys.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT $3` | Tuple comparison works natively with composite B-tree indexes. |
| **MySQL** | `WHERE (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT ?` | MySQL 8.0+ supports descending index columns (`DESC`) and row-value comparisons. |
| **SQLite** | `WHERE (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT ?` | Supported since SQLite 3.15.0 (row values). |
| **MongoDB** | `find({ tenantId, $or: [{ createdAt: { $lt: c } }, { createdAt: c, _id: { $lt: id } }] }).sort({ createdAt: -1, _id: -1 }).limit(limit + 1)` | Requires compound index `{ tenantId: 1, createdAt: -1, _id: -1 }`. |
| **DynamoDB** | `Query` with `Limit: clampedLimit` and `ExclusiveStartKey: decodedCursor` | DynamoDB also enforces a hard 1 MB response cap per `Query` call. |
| **Redis** | `ZREVRANGEBYSCORE` / `ZRANGE ... BYSCORE LIMIT 0 100` or `SCAN ... COUNT 100` | Never run `KEYS *` or `SMEMBERS` on unbounded sets in production. |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Excessive limit | Request `?limit=9999` on 150 rows | Returns `100` items and a non-null `nextCursor`. |
| Exact page boundary | Request `?limit=25` on 25 rows | Returns `25` items and `nextCursor: null` (because `limit + 1` returned 25 rows). |
| Timestamp tie-breaker | 5 orders with identical `created_at` | Paginating with `limit=2` yields all 5 orders across 3 pages with zero duplicates/skips. |
| Invalid cursor | Request `?cursor=not-base64` | Returns `400 Bad Request` (`InvalidCursorError`). |

## 14. When NOT to Use It

- **Truly bounded tiny lookup tables** (e.g., 12 months of the year or 5 subscription plans): still add a defensive `LIMIT 100`, even if you don't expose pagination UI.
- **Arbitrary "jump to page 47" admin tables:** Keyset pagination only supports Next/Previous; if an admin UI strictly requires numbered page jumps on moderate datasets (< 50k rows), bounded `OFFSET` with a hard `maxPage` cap may be acceptable.

## 15. Related Patterns

- [Keyset Pagination](../data-access/04-read/03-keyset-pagination.md)
- [Safe Defaults for Limits](../api-patterns/03-cross-cutting/06-safe-defaults-for-limits.md)
- [Pagination Contract](../api-patterns/01-resources/01-pagination-contract.md)
- [Count Without Counting](../data-access/04-read/04-count-without-counting.md)
- [Selecting Only Needed Columns](../data-access/04-read/06-selecting-only-needed-columns.md)

## 16. Interview Questions

1. **Why is `LIMIT 50 OFFSET 100000` still considered an unbounded-cost query?**
   <details><summary>Answer</summary>The database still has to locate and step over the first 100,000 matching rows in the index (or sort them) before returning rows 100,001–100,050. Latency grows linearly with `OFFSET`, allowing deep-page scrapers to burn DB CPU.</details>

2. **Why must a keyset cursor include a unique tie-breaker column like `id`?**
   <details><summary>Answer</summary>If two rows have the exact same `created_at` value and the cursor only filters `WHERE created_at < :lastCreatedAt`, any tie rows after the page boundary are permanently skipped. Pairing `(created_at, id)` guarantees a strict total order.</details>

3. **How do you show a "Next Page" button without running `SELECT COUNT(*)`?**
   <details><summary>Answer</summary>Query `LIMIT pageSize + 1`. If `rows.length === pageSize + 1`, slice to `pageSize` and return `nextCursor` (`hasMore = true`). If `rows.length <= pageSize`, you are on the last page (`nextCursor = null`).</details>

## 17. Exercises

1. **Multi-column sort cursor:** Extend `encodeCursor`/`decodeCursor` and the SQL query to paginate a leaderboard sorted by `(score DESC, id ASC)`.
2. **Async export endpoint:** Sketch how `POST /orders/exports` avoids unbounded memory by streaming rows in batches of 500 using keyset pagination into a file.

## 18. Summary

- Never run a list `SELECT` without a `LIMIT` clause, and never trust an unclamped client `limit`.
- Use keyset pagination `(created_at, id) < ($cursorCreatedAt, $cursorId)` backed by a composite index for constant-time paging.
- Fetch `limit + 1` rows to detect `hasMore` in 1 query without `COUNT(*)`.

## 19. Further Reading

- Markus Winand, *Use The Index, Luke*: [We Need Tooling for Keyset Pagination](https://use-the-index-luke.com/no-offset)
- PostgreSQL Documentation: [Row-wise Comparison](https://www.postgresql.org/docs/current/functions-comparisons.html#ROW-WISE-COMPARISON)

---

**Navigation:** [Previous: Anti-Pattern: Trusting Client State](./05-trusting-client-state.md) | [Section Index](./README.md) | [Next: Anti-Pattern: Retries Without Idempotency](./07-retries-without-idempotency.md)
