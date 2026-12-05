# Filtering, Sorting, and Search Contract

> **Intent:** Support flexible collection queries (`filter`, `sort`, `q`) safely by strictly allow-listing sortable/filterable fields, bounding `IN (...)` list lengths, and pairing predicates with composite indexes.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Pagination Contract](./01-pagination-contract.md), [Request Validation Boundary](../00-foundations/01-request-validation-boundary.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis, MongoDB, DynamoDB, Client State |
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

A product catalog endpoint (`GET /products`) needs to support filtering by category/status/price range, sorting by `created_at` or `price_cents`, and keyword search (`?q=wireless`). Without a strict query contract:
1. **SQL Injection via `ORDER BY`:** Parameterized queries (`$1`) cannot bind column names or `ASC`/`DESC` keywords, so developers interpolate `req.query.sort` directly into the SQL string.
2. **Full-table scans & DB CPU exhaustion:** Users sort by unindexed columns (`?sort=description`) or pass `?status=A,B,C,...` with 10,000 items in an `IN (...)` clause.
3. **Wildcard ReDoS / `LIKE '%term%'` scans:** Leading-wildcard `ILIKE '%term%'` bypasses standard B-tree indexes and scans every row in the table.

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: String interpolation in ORDER BY + unbounded IN list + leading-wildcard LIKE
async function listProductsNaive(db, query) {
  const sortCol = query.sort || 'created_at';
  const sortDir = query.dir || 'DESC';
  const categories = (query.category || '').split(',').filter(Boolean);

  // CRITICAL SQL INJECTION: sortCol and sortDir are user-controlled!
  let sql = `SELECT * FROM products WHERE tenant_id = $1`;
  const params = [query.tenantId];

  if (categories.length > 0) {
    sql += ` AND category = ANY($2)`;
    params.push(categories); // Unbounded array length!
  }
  if (query.q) {
    sql += ` AND name ILIKE '%${query.q}%'`; // SQLi + full table scan!
  }

  sql += ` ORDER BY ${sortCol} ${sortDir} LIMIT 50`;
  return db.query(sql, params);
}
```

Why this fails:
- **SQL Injection:** `sort=id; DROP TABLE products--` or `q=' OR 1=1--` executes arbitrary SQL.
- **Unindexed Sorts:** Sorting by an arbitrary column forces an expensive external `Sort` in PostgreSQL temp disk.
- **Unbounded `IN (...)` / `ANY(...)`:** A 50,000-element `category` list blows past query-planner thresholds and network packet limits.

## 3. Forces and Constraints

- **Zero dynamic SQL identifiers from user input:** Map API field names through an explicit `Map` / dictionary of allow-listed SQL expressions.
- **Indexed predicates only:** Every allow-listed sort key and primary filter must have a supporting index (including tie-breaker `, id`).
- **Bounded input shapes:** Cap `IN (...)` array lengths (e.g., max `25` values), cap `q` length (e.g., `<= 100` chars), and validate range bounds (`minPrice <= maxPrice`).
- **Consistent 400 errors:** Unknown `sort` keys or oversized filter lists fail fast with `400 Bad Request` Problem Details rather than silently falling back.

## 4. The Pattern

Define a declarative **Query Contract** at the API boundary:
1. **Allow-list `sort`:** Accept `?sort=-price_cents` or `?sort=created_at` and map through a static `SORT_ALLOWLIST` object (`"created_at"`, `"price_cents"`) that specifies exact SQL column + direction + tie-breaker (`id`).
2. **Bounded, typed filters:** Validate filter enums, numeric ranges (`minPriceCents >= 0`), and cap `IN (...)` list lengths (e.g., `MAX_IN_ITEMS = 25`).
3. **Indexed Search (`q`):** Bind `q` as a parameter (`$n`) and back it with a GIN trigram (`pg_trgm`) or `tsvector` full-text index—never raw string-interpolated `LIKE`.
4. **Parameterized Query Builder:** Build `WHERE` clauses using positional parameter placeholders (`$1, $2, ...`) only.

```mermaid
flowchart LR
    Req["GET /products?sort=-price_cents&category=audio,cables&q=usb"] --> Val["Validate & Normalize"]
    Val --> SortCheck{"sort in SORT_ALLOWLIST?"}
    SortCheck -- No --> R400["400 Bad Request"]
    SortCheck -- Yes --> ListCheck{"categories.length <= 25?"}
    ListCheck -- No --> R400
    ListCheck -- Yes --> Build["Build Parameterized SQL + Static ORDER BY"]
    Build --> DB["Execute Indexed Query"]
    DB --> Resp["200 OK { items, pageInfo }"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
CONSTANT SORT_ALLOWLIST = {
    "created_at": { column: "created_at", dir: "ASC" },
    "-created_at": { column: "created_at", dir: "DESC" },
    "price_cents": { column: "price_cents", dir: "ASC" },
    "-price_cents": { column: "price_cents", dir: "DESC" }
}
CONSTANT MAX_FILTER_LIST = 25

FUNCTION buildProductQuery(query)
    sortKey = query.sort OR "-created_at"
    IF sortKey NOT IN SORT_ALLOWLIST THEN
        THROW ValidationError("Unsupported sort field")
    END IF

    categories = parseCsv(query.category)
    IF categories.length > MAX_FILTER_LIST THEN
        THROW ValidationError("Too many category filters; max 25")
    END IF

    IF query.minPrice IS PRESENT AND query.maxPrice IS PRESENT AND query.minPrice > query.maxPrice THEN
        THROW ValidationError("minPrice cannot exceed maxPrice")
    END IF

    RETURN {
        sort: SORT_ALLOWLIST[sortKey],
        categories: categories,
        minPrice: query.minPrice,
        maxPrice: query.maxPrice,
        searchQuery: trimToMax(query.q, 100)
    }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

const SORT_ALLOWLIST = Object.freeze({
  'created_at': Object.freeze({ sqlOrderBy: 'created_at ASC, id ASC' }),
  '-created_at': Object.freeze({ sqlOrderBy: 'created_at DESC, id DESC' }),
  'price_cents': Object.freeze({ sqlOrderBy: 'price_cents ASC, id ASC' }),
  '-price_cents': Object.freeze({ sqlOrderBy: 'price_cents DESC, id DESC' })
});

const MAX_IN_LENGTH = 25;
const MAX_SEARCH_LENGTH = 100;

export function parseProductQuery(rawQuery) {
  const sortKey = rawQuery.sort || '-created_at';
  const sortSpec = Object.hasOwn(SORT_ALLOWLIST, sortKey) ? SORT_ALLOWLIST[sortKey] : null;
  if (!sortSpec) {
    return {
      ok: false,
      error: `Invalid sort '${sortKey}'. Allowed: ${Object.keys(SORT_ALLOWLIST).join(', ')}.`
    };
  }

  let categories = [];
  if (rawQuery.category) {
    categories = String(rawQuery.category)
      .split(',')
      .map((s) => s.trim())
      .filter(Boolean);
    if (categories.length > MAX_IN_LENGTH) {
      return {
        ok: false,
        error: `Too many category filters (${categories.length}). Maximum allowed is ${MAX_IN_LENGTH}.`
      };
    }
  }

  const minPriceCents = rawQuery.minPriceCents !== undefined ? Number(rawQuery.minPriceCents) : null;
  const maxPriceCents = rawQuery.maxPriceCents !== undefined ? Number(rawQuery.maxPriceCents) : null;

  if (minPriceCents !== null && (!Number.isInteger(minPriceCents) || minPriceCents < 0)) {
    return { ok: false, error: 'minPriceCents must be a non-negative integer.' };
  }
  if (maxPriceCents !== null && (!Number.isInteger(maxPriceCents) || maxPriceCents < 0)) {
    return { ok: false, error: 'maxPriceCents must be a non-negative integer.' };
  }
  if (minPriceCents !== null && maxPriceCents !== null && minPriceCents > maxPriceCents) {
    return { ok: false, error: 'minPriceCents cannot be greater than maxPriceCents.' };
  }

  const q = rawQuery.q ? String(rawQuery.q).trim().slice(0, MAX_SEARCH_LENGTH) : null;

  return {
    ok: true,
    spec: {
      sqlOrderBy: sortSpec.sqlOrderBy,
      categories,
      minPriceCents,
      maxPriceCents,
      q,
      limit: Math.min(Math.max(Number(rawQuery.limit) || 20, 1), 100)
    }
  };
}

export async function handleSearchProducts(repo, req) {
  const parsed = parseProductQuery(req.query ?? {});
  if (!parsed.ok) {
    return {
      status: 400,
      body: {
        type: 'https://example.com/probs/invalid-query',
        title: 'Bad Request',
        status: 400,
        detail: parsed.error
      }
    };
  }

  const items = await repo.searchProducts(req.tenantId, parsed.spec);
  return { status: 200, body: { items } };
}
```

### Step-by-Step Explanation

1. **Strict `SORT_ALLOWLIST` Lookup:** Uses `Object.hasOwn(SORT_ALLOWLIST, sortKey)` to prevent prototype pollution (`__proto__`, `toString`) and maps directly to static, pre-authored SQL `ORDER BY` clauses with an `id` tie-breaker.
2. **Bounded `IN (...)` List:** Splits comma-separated categories, strips empties, and rejects any list exceeding `MAX_IN_LENGTH` (`25`) with `400`.
3. **Range & Search Sanitization:** Validates integer price bounds (`minPriceCents <= maxPriceCents`) and caps `q` at `100` characters before passing to the repository port.
4. **Parameterized Repository Execution:** The `repo.searchProducts` adapter builds positional `$1, $2, ...` placeholders for `categories` (`ANY($2)`), `minPriceCents`, `maxPriceCents`, and `q` (`plainto_tsquery('english', $n)`).

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Search API
    participant DB as PostgreSQL

    C->>API: GET /products?sort=-price_cents&category=audio,usb&q=mic
    API->>API: Check SORT_ALLOWLIST["-price_cents"] (valid)
    API->>API: Check categories.length (2 <= 25)
    API->>DB: Parameterized SELECT ... WHERE tenant_id=$1 AND category=ANY($2) AND search_tsv @@ plainto_tsquery($3) ORDER BY price_cents DESC, id DESC LIMIT 20
    DB-->>API: Indexed rows
    API-->>C: 200 OK { items }
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE products (
    id          TEXT PRIMARY KEY,
    tenant_id   TEXT NOT NULL,
    category    TEXT NOT NULL,
    name        TEXT NOT NULL,
    price_cents INTEGER NOT NULL CHECK (price_cents >= 0),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    search_tsv  TSVECTOR GENERATED ALWAYS AS (to_tsvector('english', coalesce(name, ''))) STORED
);

-- Supporting indexes for every allow-listed sort column + tenant_id
CREATE INDEX idx_products_tenant_created
    ON products (tenant_id, created_at DESC, id DESC);

CREATE INDEX idx_products_tenant_price
    ON products (tenant_id, price_cents DESC, id DESC);

-- GIN index for full-text search (replaces slow ILIKE '%q%')
CREATE INDEX idx_products_search_tsv
    ON products USING GIN (search_tsv);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Unvalidated Query Params):**

| Step | Input | Action | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | `?sort=price_cents;DROP TABLE products--` | Interpolated into `ORDER BY` | **SQL Injection vulnerability** |
| 2 | `?category=c1,c2,...,c5000` | Passed to `ANY($2)` | Oversized query plan / high latency |
| 3 | `?q=wireless` | `ILIKE '%wireless%'` | Sequential scan across 5M rows |

**Fixed (Allow-listed Sort + Bounded Filters + GIN Index):**

| Step | Input | Action | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | `?sort=price_cents;DROP TABLE products--` | `Object.hasOwn(SORT_ALLOWLIST, ...)` is `false` | Rejected in <1ms with `400 Bad Request` |
| 2 | `?category=c1,...,c5000` | `categories.length > 25` | Rejected in <1ms with `400 Bad Request` |
| 3 | `?q=wireless&sort=-price_cents` | `search_tsv @@ plainto_tsquery($3)` + `idx_products_tenant_price` | Indexed query completes in ~4ms |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 1 (potentially catastrophic full-table scan).
- **Fixed round trips:** 1 (or 0 on `400` validation rejection).
- **Locking / Isolation:** Read-only `SELECT` under `READ COMMITTED`, acquiring zero row locks. Every allow-listed sort key has a matching `(tenant_id, sort_col, id)` composite index to avoid `Sort` memory/disk spills.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Prototype pollution key (`?sort=toString`)** | `SORT_ALLOWLIST['toString']` is truthy if using plain `{}` lookup | Use `Object.hasOwn(...)` or a `new Map(...)` |
| **Empty `category=` param** | Splitting `""` yields `[""]` | `.filter(Boolean)` strips empty strings; skip `AND category = ANY(...)` if empty |
| **Special chars in `LIKE` (`%`, `_`)** | User searches `?q=100%` and `%` acts as wildcard | Escape `\`, `%`, `_` if using `LIKE`, or prefer `plainto_tsquery` |
| **Combining `sort` with keyset `cursor`** | Cursor encoded for `created_at` fails if client switches to `sort=price_cents` | Include `sortKey` inside the signed cursor and reject mismatches with `400` |
| **Zero-result search** | `plainto_tsquery` returns empty for stop-words like `"the"` | Detect empty `tsquery` or return `{ items: [] }` cleanly |

## 11. Security & Privacy Notes

- **Never interpolate column names or directions:** SQL prepared statements only parameterize *values*, never identifiers. Static allow-list mapping is mandatory.
- **No internal column leakage:** Expose API field names (`price_cents`) in the allow-list, and reject unknown fields without dumping database schema details.
- **Tenant scoping first:** Always prepend `WHERE tenant_id = $1` before any user-supplied `OR` or search predicates (wrap user filters in parentheses: `WHERE tenant_id = $1 AND (...)`).

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `ANY($n)` for bounded lists + `tsvector` GIN or `pg_trgm` GIN for `q` | Pair `tenant_id` with GIN using `btree_gin` if selective |
| **MySQL** | `IN (?, ?, ...)` with dynamically generated `?` placeholders + `FULLTEXT` index (`MATCH ... AGAINST`) | Always bind values as `?`, never interpolate array elements |
| **SQLite** | `IN (?, ...)` + `FTS5` virtual table for keyword search | `FTS5` requires sync triggers from the main `products` table |
| **MongoDB** | `{ tenantId, category: { $in: categories } }` + `.sort(SORT_ALLOWLIST[sortKey])` | Reject keys starting with `$` to prevent NoSQL operator injection |
| **DynamoDB** | KeyConditionExpression on GSI per sort order (`GSI1` by `price_cents`, `GSI2` by `created_at`) | DynamoDB cannot dynamically sort by arbitrary attributes without a dedicated GSI |
| **Redis** | RediSearch (`FT.SEARCH`) with `SORTBY price_cents DESC` and `@category:{a|b}` | Escape RediSearch special punctuation in `q` |
| **Client State** | Sync filter/sort state to URL query string (`URLSearchParams`); debounce `q` input by 300ms | Reset `cursor` to `null` whenever `sort`, `category`, or `q` changes |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| SQLi in `sort` | `?sort=id;SELECT 1--` | `400 Bad Request`, query never reaches DB |
| Prototype key in `sort` | `?sort=constructor` | `400 Bad Request` |
| Oversized `IN` list | `?category=c1,...,c26` (26 items) | `400 Bad Request` |
| Inverted price range | `?minPriceCents=5000&maxPriceCents=1000` | `400 Bad Request` |
| Valid combined query | `?sort=-price_cents&category=audio&q=mic` | `200 OK` sorted descending by `price_cents` |

## 14. When NOT to Use It

- **Complex faceted/fuzzy analytics:** If users need typo tolerance, synonym expansion, weighted relevance scoring, and 20+ dynamic facets, offload search to OpenSearch/Elasticsearch/Typesense rather than stretching SQL `WHERE` builders.
- **Single-record lookup:** `GET /products/:id` needs no filter/sort contract.

## 15. Related Patterns

- [Pagination Contract](./01-pagination-contract.md)
- [Request Validation Boundary](../00-foundations/01-request-validation-boundary.md)
- [Safe Defaults for Limits](../03-cross-cutting/06-safe-defaults-for-limits.md)
- [Unbounded Queries Anti-Pattern](../../anti-patterns-and-decisions/06-unbounded-queries.md)

## 16. Interview Questions

<details>
<summary>1. Why can't parameterized SQL queries ($1) protect ORDER BY against SQL injection?</summary>

SQL drivers bind `$1` as a literal *value* (e.g., `'price_cents'`), not as an identifier. Writing `ORDER BY $1` sorts by a constant string—doing nothing—or fails syntax checks for `ASC`/`DESC`. Therefore, `ORDER BY` must be selected from a static server-side allow-list.

</details>

<details>
<summary>2. Why should you cap IN (...) filter list lengths even when parameters are bound?</summary>

An unbounded `IN (...)` list (e.g., 50,000 IDs) can exceed database parameter limits (PostgreSQL's 65,535 parameter limit per statement), bloat query-planner parsing time, and force a sequential scan instead of an index lookup.

</details>

<details>
<summary>3. What happens if a client changes ?sort= while keeping an existing pagination ?cursor=?</summary>

A cursor encodes `(sortValue, id)` for a specific sort order. Applying a `created_at` cursor to a `price_cents` sort produces nonsensical or skipped results. Always bind the `sortKey` (and filter hash) into the cursor or instruct clients to reset `cursor` when filters/sort change.

</details>

## 17. Exercises

<details>
<summary>Exercise 1: Build a parameterized PostgreSQL WHERE + ORDER BY query from parsed spec</summary>

```pseudo
FUNCTION buildSql(tenantId, spec)
    clauses = ["tenant_id = $1"]
    params = [tenantId]

    IF spec.categories.length > 0 THEN
        params.push(spec.categories)
        clauses.push("category = ANY($" + params.length + ")")
    END IF

    IF spec.minPriceCents IS NOT NULL THEN
        params.push(spec.minPriceCents)
        clauses.push("price_cents >= $" + params.length)
    END IF

    IF spec.maxPriceCents IS NOT NULL THEN
        params.push(spec.maxPriceCents)
        clauses.push("price_cents <= $" + params.length)
    END IF

    IF spec.q IS NOT NULL AND spec.q != "" THEN
        params.push(spec.q)
        clauses.push("search_tsv @@ plainto_tsquery('english', $" + params.length + ")")
    END IF

    params.push(spec.limit)
    sql = "SELECT id, name, category, price_cents, created_at FROM products WHERE "
        + join(clauses, " AND ")
        + " ORDER BY " + spec.sqlOrderBy
        + " LIMIT $" + params.length

    RETURN { sql: sql, params: params }
END FUNCTION
```

</details>

## 18. Summary

- **Allow-list sortable columns** (`sort IN ["created_at", "-created_at", "price_cents", "-price_cents"]`) using `Object.hasOwn` / `Map`—never interpolate user strings into `ORDER BY`.
- **Cap `IN (...)` lists** (e.g., max 25 items), search string lengths, and `limit` at the validation boundary.
- **Pair every allowed sort and filter with an index** (composite B-tree for sorts, GIN `tsvector` for search) so dynamic queries stay fast at scale.

## 19. Further Reading

- [PostgreSQL Full Text Search Documentation](https://www.postgresql.org/docs/current/textsearch.html)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

---

**Navigation:** [Previous: Pagination Contract](./01-pagination-contract.md) | [Section Index](./README.md) | [Next: Partial Failure in Bulk Endpoints](./03-partial-failure-in-bulk-endpoints.md)
