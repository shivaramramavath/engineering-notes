# Pagination Contract

> **Intent:** Deliver stable, bounded, $O(\log N)$ keyset-paginated collections using opaque `base64url` cursors and a uniform `{ items, pageInfo }` envelope.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner–Intermediate |
| **Area** | Both (Backend API + Frontend Consumer) |
| **Prerequisites** | [Request Validation Boundary](../00-foundations/01-request-validation-boundary.md), [Safe Defaults for Limits](../03-cross-cutting/06-safe-defaults-for-limits.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis, MongoDB, DynamoDB, Client State |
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

A `GET /invoices` endpoint returns an unpaginated array—or uses `LIMIT 20 OFFSET 50000`. As the table grows to millions of rows:
1. **Latency collapse:** `OFFSET 50000` forces the database to scan and discard 50,000 index/heap entries on every page request.
2. **Duplicate/skipped rows:** When a new invoice is inserted at the top of the list while a user is reading Page 1, Page 2 (`OFFSET 20`) shifts down by one row, causing the user to see the last item of Page 1 repeated at the top of Page 2.
3. **Unbounded `limit` abuse:** If a client requests `?limit=1000000`, the API serializes gigabytes of JSON and crashes with Out-Of-Memory (OOM).

## 2. The Naive Approach (and Why It Fails)

```sql
-- NAIVE: OFFSET pagination without server-side limit clamping or tie-breaker
SELECT id, created_at, total_cents
FROM invoices
WHERE tenant_id = $1
ORDER BY created_at DESC
LIMIT $2 OFFSET $3;
```

Why this fails:
- **Linear $O(\text{offset})$ scan:** Deep pages (`OFFSET 100000`) degrade linearly because PostgreSQL/MySQL must walk and count all skipped tuples.
- **Drift under concurrent inserts:** Inserting a newer row shifts all offsets, producing duplicate items across adjacent pages.
- **Non-deterministic tie-breaking:** `ORDER BY created_at DESC` without `, id DESC` leaves equal-timestamp rows in arbitrary heap order.
- **Expensive `COUNT(*)`:** Naive pagination often runs a second `SELECT COUNT(*)` query to compute `totalPages`, doubling DB load on large filtered tables.

## 3. Forces and Constraints

- **Bounded memory & payload:** Server must clamp `limit` (`MIN(requestedLimit, 100)`, default `20`).
- **Deterministic total ordering:** Every sort key must include a unique tie-breaker column (e.g. `(created_at DESC, id DESC)`).
- **`limit + 1` lookahead:** Fetch `limit + 1` rows instead of running `COUNT(*)` to determine `hasMore` in a single query.
- **Opaque cursor:** Encode `(sortValue, id)` in `base64url` (optionally HMAC-signed) so clients treat `nextCursor` as an opaque token rather than parsing internal SQL column names.

## 4. The Pattern

Standardize every collection endpoint on a single contract:
- **Request:** `?limit=20&cursor=<opaque_base64url>`
- **Response:**
  ```text
  {
    "items": [ ... ],
    "pageInfo": {
      "nextCursor": "eyJjIjoiMjAyNi0wNS0wMVQxMjowMDowMFoiLCJpZCI6Imludl80MiJ9" | null,
      "hasMore": true | false
    }
  }
  ```
- **Server execution:** Clamp `limit` to `[1, 100]`, decode `cursor` into `(lastSortValue, lastId)`, query `LIMIT (limit + 1)` using a keyset tuple comparison `(created_at, id) < ($1, $2)`, slice `rows.slice(0, limit)`, and set `hasMore = rows.length > limit`.

```mermaid
flowchart LR
    Req["GET /invoices?limit=500&cursor=..."] --> Clamp["Clamp limit = min(500, 100) -> 100"]
    Clamp --> Decode{"Cursor present?"}
    Decode -- No --> Q1["Query ORDER BY created_at DESC, id DESC LIMIT 101"]
    Decode -- Yes --> Parse["Decode base64url (created_at, id)"]
    Parse -- Invalid --> R400["400 Bad Request"]
    Parse -- Valid --> Q2["Query WHERE (created_at, id) < (c, id) LIMIT 101"]
    Q1 --> Slice["Slice first 100; hasMore = len > 100"]
    Q2 --> Slice
    Slice --> Resp["200 OK { items, pageInfo: { nextCursor, hasMore } }"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE InvoiceRepository
    FUNCTION listKeyset(tenantId, cursorOrNull, fetchLimit) -> List<Invoice>
END INTERFACE

FUNCTION handleListInvoices(repo, request)
    rawLimit = parseIntOrDefault(request.query.limit, 20)
    limit = clamp(rawLimit, 1, 100)

    cursor = NULL
    IF request.query.cursor IS PRESENT THEN
        cursor = decodeBase64UrlJson(request.query.cursor)
        IF cursor IS INVALID OR NOT hasValidFields(cursor) THEN
            RETURN { status: 400, problem: "Invalid pagination cursor" }
        END IF
    END IF

    rows = repo.listKeyset(request.tenantId, cursor, limit + 1)
    hasMore = rows.length > limit
    items = rows.slice(0, limit)

    nextCursor = NULL
    IF hasMore AND items.length > 0 THEN
        last = items[items.length - 1]
        nextCursor = encodeBase64UrlJson({ c: last.createdAt, id: last.id })
    END IF

    RETURN {
        status: 200,
        body: {
            items: items,
            pageInfo: { nextCursor: nextCursor, hasMore: hasMore }
        }
    }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

const DEFAULT_LIMIT = 20;
const MAX_LIMIT = 100;

export function clampLimit(rawLimit) {
  if (rawLimit === undefined || rawLimit === null || rawLimit === '') {
    return DEFAULT_LIMIT;
  }
  const parsed = Number(rawLimit);
  if (!Number.isInteger(parsed) || parsed < 1) {
    return null;
  }
  return Math.min(parsed, MAX_LIMIT);
}

export function encodeCursor(sortValue, id) {
  const payload = JSON.stringify({ c: sortValue, id });
  return Buffer.from(payload, 'utf8').toString('base64url');
}

export function decodeCursor(token) {
  if (typeof token !== 'string' || token.length === 0 || token.length > 512) {
    return null;
  }
  try {
    const json = Buffer.from(token, 'base64url').toString('utf8');
    const parsed = JSON.parse(json);
    if (
      typeof parsed !== 'object' ||
      parsed === null ||
      typeof parsed.c !== 'string' ||
      typeof parsed.id !== 'string' ||
      Number.isNaN(Date.parse(parsed.c))
    ) {
      return null;
    }
    return { createdAt: parsed.c, id: parsed.id };
  } catch {
    return null;
  }
}

export async function handleListInvoices(repo, req) {
  const limit = clampLimit(req.query?.limit);
  if (limit === null) {
    return {
      status: 400,
      body: {
        type: 'https://example.com/probs/invalid-limit',
        title: 'Bad Request',
        status: 400,
        detail: 'Query parameter "limit" must be a positive integer.'
      }
    };
  }

  let cursor = null;
  if (req.query?.cursor !== undefined && req.query.cursor !== '') {
    cursor = decodeCursor(req.query.cursor);
    if (!cursor) {
      return {
        status: 400,
        body: {
          type: 'https://example.com/probs/invalid-cursor',
          title: 'Bad Request',
          status: 400,
          detail: 'Query parameter "cursor" is malformed.'
        }
      };
    }
  }

  const rows = await repo.listKeyset({
    tenantId: req.tenantId,
    cursor,
    fetchLimit: limit + 1
  });

  const hasMore = rows.length > limit;
  const items = hasMore ? rows.slice(0, limit) : rows;
  const lastItem = items.at(-1);
  const nextCursor = hasMore && lastItem ? encodeCursor(lastItem.createdAt, lastItem.id) : null;

  return {
    status: 200,
    body: {
      items,
      pageInfo: {
        nextCursor,
        hasMore
      }
    }
  };
}
```

### Step-by-Step Explanation

1. **Server-Side Clamping (`clampLimit`):** Rejects non-integer or `< 1` values with `400`, and silently clamps values above `100` to `100` (`MIN(requestedLimit, 100)`).
2. **Cursor Validation (`decodeCursor`):** Enforces a max token length (`512` bytes), decodes `base64url`, and validates that `c` is a valid ISO timestamp and `id` is a string before hitting the database.
3. **`limit + 1` Lookahead:** Requests `limit + 1` rows from `repo.listKeyset`. If `limit + 1` rows come back, `hasMore` is `true` and the extra row is discarded before returning `items`.
4. **Canonical Envelope:** Returns `{ items, pageInfo: { nextCursor, hasMore } }`. When `hasMore` is `false`, `nextCursor` is strictly `null`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Invoices API
    participant DB as PostgreSQL

    C->>API: GET /invoices?limit=250
    API->>API: Clamp limit = min(250, 100) = 100
    API->>DB: SELECT ... ORDER BY created_at DESC, id DESC LIMIT 101
    DB-->>API: 101 rows
    API->>API: hasMore=true, slice(0, 100), encodeCursor(row[99])
    API-->>C: 200 OK { items: [100], pageInfo: { nextCursor: "ey...", hasMore: true } }

    C->>API: GET /invoices?limit=100&cursor=ey...
    API->>API: Decode cursor -> (2026-05-01T12:00:00Z, "inv_42")
    API->>DB: SELECT ... WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 101
    DB-->>API: 37 rows
    API->>API: hasMore=false (< 101)
    API-->>C: 200 OK { items: [37], pageInfo: { nextCursor: null, hasMore: false } }
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE invoices (
    id          TEXT PRIMARY KEY,
    tenant_id   TEXT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    total_cents BIGINT NOT NULL
);

-- Composite covering/keyset index matching exact WHERE + ORDER BY direction
CREATE INDEX idx_invoices_tenant_created_id
    ON invoices (tenant_id, created_at DESC, id DESC);

-- Keyset query (Page 2+)
SELECT id, tenant_id, created_at, total_cents
FROM invoices
WHERE tenant_id = $1
  AND (created_at, id) < ($2, $3)
ORDER BY created_at DESC, id DESC
LIMIT $4; -- $4 = limit + 1
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`OFFSET 2 LIMIT 2` with concurrent insert of `inv_5`):**

| Step | Action | Table State (Newest First) | Returned Page | Problem |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Client fetches Page 1 (`OFFSET 0, LIMIT 2`) | `[inv_4, inv_3, inv_2, inv_1]` | `[inv_4, inv_3]` | OK |
| 2 | Worker inserts `inv_5` | `[inv_5, inv_4, inv_3, inv_2, inv_1]` | — | List shifted by +1 |
| 3 | Client fetches Page 2 (`OFFSET 2, LIMIT 2`) | `[inv_5, inv_4, inv_3, inv_2, inv_1]` | `[inv_3, inv_2]` | **`inv_3` duplicated!** |

**Fixed (Keyset Cursor `(created_at, id)` with concurrent insert of `inv_5`):**

| Step | Action | Table State (Newest First) | Returned Page | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Client fetches Page 1 (`limit=2`) | `[inv_4, inv_3, inv_2, inv_1]` | `[inv_4, inv_3]`, `nextCursor=inv_3` | OK |
| 2 | Worker inserts `inv_5` | `[inv_5, inv_4, inv_3, inv_2, inv_1]` | — | `inv_5 > inv_3` |
| 3 | Client fetches Page 2 (`cursor=inv_3, limit=2`) | `[inv_5, inv_4, inv_3, inv_2, inv_1]` | `[inv_2, inv_1]`, `hasMore=false` | **Zero duplicates, zero skips** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 (`SELECT ... OFFSET` + `SELECT COUNT(*)`).
- **Fixed round trips:** 1 (`SELECT ... LIMIT (limit + 1)`).
- **Locking / Isolation:** Read-only `SELECT` acquires no row locks under `READ COMMITTED`; uses an index-only or index-range scan (`Index Cond: (tenant_id = $1 AND ROW(created_at, id) < ROW($2, $3))`) in $O(\log N + \text{limit})$ time regardless of page depth.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Exactly `limit` rows remain** | `limit + 1` query returns `limit` rows | `rows.length > limit` is `false` -> `hasMore: false`, `nextCursor: null` (avoids an empty trailing page) |
| **Tampered or stale cursor** | Client sends malformed base64 or wrong types | `decodeCursor` returns `null` -> `400 Bad Request` |
| **Tie on `created_at`** | Two invoices created in the same microsecond | Composite `(created_at, id)` guarantees strict total order |
| **NULL sort column** | Row-value comparison `(col, id) < ($1, $2)` evaluates to `UNKNOWN` for `NULL` | Disallow `NULL` on cursor sort columns or `COALESCE` consistently in index & query |
| **Deleted cursor anchor row** | Row `inv_3` is deleted between Page 1 and Page 2 | Keyset `(created_at, id) < (t3, 'inv_3')` still works cleanly without needing `inv_3` to exist |

## 11. Security & Privacy Notes

- **Cursor tampering / injection:** Never interpolate decoded cursor fields into SQL strings; pass them strictly as bound parameters (`$2, $3`).
- **HMAC-signing cursors (optional):** If the sort value reveals sensitive info (e.g., an internal sequence or score) or you want to bind the cursor to a `tenant_id` + `sort` parameter, append an HMAC-SHA256 signature (`payload.sig`) and verify it before decoding.
- **Tenant scoping:** Always include `tenant_id = $1` in the `WHERE` clause; never allow a cursor from Tenant A to return Tenant B's rows.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT $3` | Row-value syntax `(a, b) < (x, y)` uses multi-column B-tree index natively |
| **MySQL** | `WHERE (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT ?` (8.0+) | Mixed `ASC`/`DESC` indexes supported since MySQL 8.0 |
| **SQLite** | `WHERE (created_at < ?) OR (created_at = ? AND id < ?) ORDER BY created_at DESC, id DESC LIMIT ?` | Explicit `OR` form or row-value `(a, b) < (x, y)` (SQLite 3.15+) |
| **MongoDB** | `.find({ $or: [{ createdAt: { $lt: c } }, { createdAt: c, _id: { $lt: id } }] }).sort({ createdAt: -1, _id: -1 }).limit(limit + 1)` | Requires compound index `{ tenantId: 1, createdAt: -1, _id: -1 }` |
| **DynamoDB** | `Query` with `ExclusiveStartKey` (base64url-encoded `LastEvaluatedKey`) | DynamoDB natively returns `LastEvaluatedKey` when `Limit` is reached |
| **Redis** | `ZREVRANGEBYSCORE` / `ZRANGE ... REV BYSCORE` with `(score` exclusive or `SCAN` cursor | Ties in `ZSET` scores sort lexicographically by member |
| **Client State** | Append `page.items` into normalized cache; store `pageInfo.nextCursor` for "Load More" | Deduplicate by `id` if mixing real-time WebSocket inserts with paginated fetches |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Default & max limit clamping | Request `?limit=500` on 150 rows | Returns 100 items, `hasMore: true`, non-null `nextCursor` |
| Exact boundary | 20 rows total, request `?limit=20` | Returns 20 items, `hasMore: false`, `nextCursor: null` |
| Equal timestamps | 5 rows with identical `created_at`, `?limit=2` | Pages 1, 2, 3 return all 5 distinct rows with zero duplicates |
| Concurrent insert | Insert new row between Page 1 and Page 2 | Page 2 contains no duplicate from Page 1 |
| Malformed cursor | Request `?cursor=not-valid-base64!` | `400 Bad Request` Problem Details |

## 14. When NOT to Use It

- **Jump-to-page UI (`Page 1, 2, ..., 47`):** Keyset cursors cannot jump directly to Page 47 without scanning Pages 1–46. Use `OFFSET` only for small, bounded datasets (e.g., `< 10,000` rows) or search engines (Elasticsearch `search_after` / `from`).
- **Random-order / shuffle feeds:** Keyset pagination requires a deterministic, indexable sort order.

## 15. Related Patterns

- [Filtering, Sorting, and Search Contract](./02-filtering-sorting-and-search-contract.md)
- [Unbounded Queries Anti-Pattern](../../anti-patterns-and-decisions/06-unbounded-queries.md)
- [Safe Defaults for Limits](../03-cross-cutting/06-safe-defaults-for-limits.md)
- [Multi-Tenancy Scoping](../03-cross-cutting/01-multi-tenancy-scoping.md)

## 16. Interview Questions

<details>
<summary>1. Why do we fetch limit + 1 rows instead of running SELECT COUNT(*)?</summary>

`SELECT COUNT(*)` on a large filtered table requires scanning all matching index/heap entries just to compute `hasMore` or `totalPages`. Fetching `limit + 1` rows answers `hasMore` in the exact same single index-range scan with at most 1 extra row read.

</details>

<details>
<summary>2. What happens if you paginate by created_at alone without an id tie-breaker?</summary>

If multiple rows share the exact same `created_at` timestamp and a page boundary falls between them, `WHERE created_at < $lastCreatedAt` skips all remaining rows with that timestamp, silently dropping records from the result set. Adding `, id DESC` guarantees a strict total order.

</details>

<details>
<summary>3. Why encode the cursor as base64url instead of exposing ?afterCreatedAt=...&afterId=...?</summary>

An opaque `base64url` cursor decouples clients from your internal column names and sort tuple structure. You can change the underlying sort fields or add a tie-breaker later without breaking client URL builders.

</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add HMAC-SHA256 integrity verification to encodeCursor / decodeCursor</summary>

```pseudo
FUNCTION encodeSignedCursor(secret, sortValue, id)
    payload = base64url(json({ c: sortValue, id: id }))
    sig = base64url(hmacSha256(secret, payload))
    RETURN payload + "." + sig
END FUNCTION

FUNCTION decodeSignedCursor(secret, token)
    parts = split(token, ".")
    IF parts.length != 2 THEN RETURN NULL END IF
    expectedSig = base64url(hmacSha256(secret, parts[0]))
    IF NOT constantTimeEquals(parts[1], expectedSig) THEN RETURN NULL END IF
    RETURN jsonDecode(base64urlDecode(parts[0]))
END FUNCTION
```

</details>

## 18. Summary

- Standardize collection responses on `{ items, pageInfo: { nextCursor, hasMore } }`.
- Always clamp `limit` server-side (`MIN(requestedLimit, 100)`) and fetch `limit + 1` rows to compute `hasMore` in 1 round trip.
- Encode `(sortValue, id)` inside an opaque `base64url` cursor and use keyset tuple comparisons `(sortCol, id) < ($1, $2)` for $O(\log N)$ deep paging.

## 19. Further Reading

- [Use the Index, Luke — Keyset Pagination (No Offset)](https://use-the-index-luke.com/no-offset)
- [Relay GraphQL Cursor Connections Specification](https://relay.dev/graphql/connections.htm)

---

**Navigation:** [Previous: CRUD with Conflict Semantics](./00-crud-with-conflict-semantics.md) | [Section Index](./README.md) | [Next: Filtering, Sorting, and Search Contract](./02-filtering-sorting-and-search-contract.md)
