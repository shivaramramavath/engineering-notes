# Anti-Pattern: N+1 Queries

> **Intent:** Eliminate `1 + N` per-row query loops by replacing them with a single `JOIN` (for 1-to-1 / bounded aggregates) or 2 batched queries (`WHERE parent_id IN (...)`) / DataLoader.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Round Trips and Latency Budget](../data-access/00-foundations/00-round-trips-and-latency-budget.md), [Avoiding N+1](../data-access/04-read/02-avoiding-n-plus-one.md) |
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

An orders dashboard fetches the 100 most recent orders and renders each order's line items and customer name. In local development with 3 sample orders, the endpoint responds in 4 ms. In production with 100 orders per page and a 1.5 ms network round-trip latency to the database, that single page load issues **101** (or **201**) sequential database queries—spending 150–300 ms just waiting on network round trips, saturating the database connection pool, and turning a lightweight list endpoint into a major bottleneck.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: 1 query for 100 parents + 100 per-parent queries inside a loop
const orders = await db.query(
  'SELECT id, customer_id, total_cents FROM orders ORDER BY created_at DESC LIMIT 100',
);

for (const order of orders.rows) {
  const items = await db.query(
    'SELECT id, sku, qty FROM order_items WHERE order_id = $1',
    [order.id],
  );
  order.items = items.rows;
}
```

Why this fails at scale:

1. **Linear round-trip explosion:** Latency scales as `O(N)` network round trips instead of `O(1)`. Even fast 1 ms queries add 100+ ms per request when serialized in a `for...of` loop.
2. **ORM lazy-loading trap:** Many ORMs hide this loop inside template rendering (`order.items.map(...)` triggering lazy SQL queries per row).
3. **Connection pool exhaustion:** If 50 concurrent users load the dashboard, `50 * 101 = 5,050` queries hit the DB in rapid succession, starving write transactions.
4. **Inconsistent snapshot:** Each of the 101 queries runs in its own `READ COMMITTED` snapshot; an order modified mid-loop can show mismatched totals and items.

## 3. Forces and Constraints

- **1-to-1 vs 1-to-Many:** A `JOIN` works cleanly for 1-to-1 or `N`-to-1 (e.g., `orders JOIN customers`), whereas a `JOIN` on 1-to-Many (`orders JOIN order_items`) duplicates the parent columns for every child row and breaks `LIMIT 100` on parents unless wrapped in a subquery.
- **Empty parent sets:** When the parent query returns `0` rows, the child batch query must be skipped (never `WHERE order_id IN ()`, which is a SQL syntax error).
- **Per-request batching (GraphQL / nested resolvers):** When resolvers are decoupled, a request-scoped `DataLoader` batches individual `load(id)` calls into one `WHERE id = ANY($1)` query per tick.

## 4. The Pattern

Fetch parents in **1 query**, extract the distinct parent IDs, and fetch all matching children in **1 batched query** (`WHERE order_id = ANY($1)` or `IN (...)`), then stitch them together in memory using a `Map<parentId, Child[]>`. For 1-to-1 / many-to-1 relationships, collapse into a single `JOIN`.

```mermaid
flowchart LR
    API["API Service"] -->|"Query 1: SELECT 100 orders"| DB[("SQL Database")]
    DB -->|"100 order IDs"| API
    API -->|"Query 2: SELECT items WHERE order_id = ANY(ids)"| DB
    DB -->|"All matching items"| API
    API -->|"Group by order_id in O(N) Map"| Out["200 OK (100 orders + items)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE OrderReadStore
    FUNCTION listRecentOrders(limit) -> List<Order>
    FUNCTION listItemsByOrderIds(orderIds) -> List<OrderItem>
END INTERFACE

FUNCTION getRecentOrdersWithItems(store, limit)
    orders = store.listRecentOrders(limit)
    IF orders IS EMPTY THEN
        RETURN []
    END IF

    orderIds = MAP(orders, o -> o.id)
    items = store.listItemsByOrderIds(orderIds)

    itemsByOrderId = NEW Map()
    FOR EACH item IN items
        itemsByOrderId.append(item.orderId, item)
    END FOR

    RETURN MAP(orders, o -> { ...o, items: itemsByOrderId.getOrDefault(o.id, []) })
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

/**
 * Fetches recent orders and their line items in at most 2 database queries.
 * @param {{ listRecentOrders: (limit: number) => Promise<Array<object>>, listItemsByOrderIds: (ids: string[]) => Promise<Array<object>> }} store
 * @param {number} limit
 */
export async function getRecentOrdersWithItems(store, limit = 50) {
  const safeLimit = Math.min(Math.max(1, Number(limit) || 50), 200);
  const orders = await store.listRecentOrders(safeLimit);

  if (orders.length === 0) {
    return [];
  }

  const orderIds = orders.map((order) => order.id);
  const items = await store.listItemsByOrderIds(orderIds);

  const itemsByOrderId = new Map();
  for (const item of items) {
    let bucket = itemsByOrderId.get(item.orderId);
    if (!bucket) {
      bucket = [];
      itemsByOrderId.set(item.orderId, bucket);
    }
    bucket.push(item);
  }

  return orders.map((order) => ({
    ...order,
    items: itemsByOrderId.get(order.id) ?? [],
  }));
}

/**
 * PostgreSQL adapter: uses JOIN for 1-to-1 customer name and ANY($1) for 1-to-Many items.
 */
export function createPgOrderReadStore(db) {
  return {
    async listRecentOrders(limit) {
      const res = await db.query(
        `SELECT o.id,
                o.total_cents AS "totalCents",
                o.created_at AS "createdAt",
                c.name AS "customerName"
         FROM orders o
         JOIN customers c ON c.id = o.customer_id
         ORDER BY o.created_at DESC
         LIMIT $1`,
        [limit],
      );
      return res.rows;
    },

    async listItemsByOrderIds(orderIds) {
      if (orderIds.length === 0) return [];
      const res = await db.query(
        `SELECT id,
                order_id AS "orderId",
                sku,
                qty,
                unit_price_cents AS "unitPriceCents"
         FROM order_items
         WHERE order_id = ANY($1::text[])
         ORDER BY id ASC`,
        [orderIds],
      );
      return res.rows;
    },
  };
}
```

### Step-by-Step Explanation

1. **Bounded page size:** `safeLimit` caps `limit` at `200` so the `ANY($1)` array never becomes huge (also preventing [Unbounded Queries](./06-unbounded-queries.md)).
2. **Short-circuit empty results:** If `orders.length === 0`, the function returns `[]` immediately—saving Query 2 and avoiding `IN ()` syntax errors.
3. **Hybrid `JOIN` + 2-query batch:** `listRecentOrders` uses a `JOIN` to fetch `customerName` (many-to-1, so row count stays 100), while `listItemsByOrderIds` fetches all `order_items` for those 100 orders in a single `WHERE order_id = ANY($1)` query.
4. **`O(N + M)` in-memory stitching:** A `Map` groups child items by `orderId` in linear time (avoiding nested `orders.map(o => items.filter(...))`, which would be `O(N * M)` CPU).

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Order Service
    participant DB as PostgreSQL

    C->>API: GET /orders?limit=100
    API->>DB: Query 1: SELECT orders JOIN customers LIMIT 100
    DB-->>API: 100 orders
    API->>DB: Query 2: SELECT order_items WHERE order_id = ANY(100 ids)
    DB-->>API: 340 order_items
    Note over API: Group items by order_id via Map in O(N + M)
    API-->>C: 200 OK (100 orders with nested items)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE customers (
    id   TEXT PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE orders (
    id          TEXT PRIMARY KEY,
    customer_id TEXT NOT NULL REFERENCES customers(id),
    total_cents BIGINT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE order_items (
    id               TEXT PRIMARY KEY,
    order_id         TEXT NOT NULL REFERENCES orders(id),
    sku              TEXT NOT NULL,
    qty              INT NOT NULL,
    unit_price_cents BIGINT NOT NULL
);

-- Critical index for the batched child lookup: WHERE order_id = ANY($1)
CREATE INDEX order_items_order_id_idx ON order_items (order_id);

-- Supports fast ORDER BY created_at DESC LIMIT 100
CREATE INDEX orders_created_at_desc_idx ON orders (created_at DESC);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (100 orders, 3 items each):**

| Step | Query Executed | Rows Returned | Cumulative DB Round Trips |
| :--- | :--- | :--- | :--- |
| 1 | `SELECT ... FROM orders LIMIT 100` | 100 | 1 |
| 2 | `SELECT ... FROM order_items WHERE order_id = 'ord_1'` | 3 | 2 |
| ... | *(repeated 98 more times)* | ... | ... |
| 101 | `SELECT ... FROM order_items WHERE order_id = 'ord_100'` | 3 | **101 round trips** |

**Fixed (Batched `ANY($1)`):**

| Step | Query Executed | Rows Returned | Cumulative DB Round Trips |
| :--- | :--- | :--- | :--- |
| 1 | `SELECT ... FROM orders JOIN customers LIMIT 100` | 100 | 1 |
| 2 | `SELECT ... FROM order_items WHERE order_id = ANY($1)` | 300 | **2 round trips** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** `1 + N` (e.g., `101` for 100 orders).
- **Fixed round trips:** `1` (with `JOIN` / `json_agg`) or `2` (parent query + batched child query).
- **Locking / Isolation:** Read-only `SELECT`s take no row locks. If strict cross-query consistency is required (so `order_items` cannot reflect a commit that happened after Query 1), wrap the two `SELECT`s in `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Empty parent list (`[]`)** | `WHERE order_id IN ()` throws a SQL syntax error. | Return `[]` early when `orders.length === 0`. |
| **SQL parameter limit** | SQLite (`SQLITE_MAX_VARIABLE_NUMBER`, often 999 or 32,766) or MySQL fails if `IN (?, ?, ...)` has thousands of placeholders. | Bound page `limit` (<= 200) or chunk `ids` into batches of 500; in PostgreSQL use `= ANY($1::text[])` (1 parameter!). |
| **Orders with 0 items** | `itemsByOrderId.get(order.id)` is `undefined`. | Default to `?? []` so every order has an `items` array. |
| **Duplicate parent IDs** | Fetching `customers` for 100 orders where 20 belong to the same customer. | Deduplicate IDs with `[...new Set(ids)]` before querying. |

## 11. Security & Privacy Notes

- **Tenant scoping on both queries:** Even though `orderIds` came from a tenant-scoped parent query, always include `tenant_id = $2` in `listItemsByOrderIds` as defense-in-depth against cross-tenant data leakage.
- **Column projection:** Select only the columns the UI needs (`id, sku, qty`), never `SELECT *` on tables that may contain internal cost or PII fields.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `WHERE order_id = ANY($1::text[])` or `LATERAL` / `json_agg` | `ANY($1)` uses a single bind parameter and caches the prepared plan regardless of array length. |
| **MySQL** | `WHERE order_id IN (?, ?, ...)` (dynamically sized placeholders) | Watch `max_prepared_stmt_count`; chunk very large `IN` lists. |
| **SQLite** | `WHERE order_id IN (?, ?, ...)` or `json_each(?)` | Default `SQLITE_MAX_VARIABLE_NUMBER` is 32766 (999 in older builds). |
| **MongoDB** | `{ orderId: { $in: orderIds } }` or `$lookup` aggregation | `$lookup` can hit the 16 MB BSON document limit if children are large. |
| **DynamoDB** | `BatchGetItem` (up to 100 keys) or single-table design `Query` on `PK = ORDER#<id>` | `BatchGetItem` may return `UnprocessedKeys` that must be retried. |
| **Redis** | `MGET key1 key2 ...` or pipelined `HGETALL` | Never loop `await redis.get(k)` sequentially; always pipeline or `MGET`. |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Query count assertion | Spy/count `db.query` calls for 50 orders with 3 items each | Total DB queries executed === `2` (never `51`). |
| Empty result set | 0 orders in DB | Total DB queries executed === `1`; returns `[]`. |
| Parent with 0 children | Order exists with no `order_items` | Returned order has `items: []`. |
| GraphQL / nested resolver | Resolve `items` across 20 orders in one request | DataLoader batches into 1 `listItemsByOrderIds` call. |

## 14. When NOT to Use It

- **When `N` is guaranteed to be 1** (e.g., a single-order detail page): a simple 1-parent + 1-child query (or `JOIN`) is already optimal; you don't need DataLoader indirection.
- **When child rows are huge and paginated independently:** Don't eagerly load 10,000 comments for each of 50 posts; load only the top 3 via a `LATERAL` join or fetch comments on demand.

## 15. Related Patterns

- [Avoiding N+1](../data-access/04-read/02-avoiding-n-plus-one.md)
- [One Query List with Aggregates](../data-access/04-read/01-one-query-list-with-aggregates.md)
- [Round Trips and Latency Budget](../data-access/00-foundations/00-round-trips-and-latency-budget.md)
- [Anti-Pattern: Chatty APIs](./04-chatty-apis.md)
- [Anti-Pattern: Unbounded Queries](./06-unbounded-queries.md)

## 16. Interview Questions

1. **Why is a `JOIN` often the *wrong* fix for a 1-to-Many N+1 query with `LIMIT 100`?**
   <details><summary>Answer</summary>If an order has 5 items, `SELECT * FROM orders JOIN order_items ... LIMIT 100` limits the *joined result* to 100 rows—meaning you only get ~20 orders, and the last order's items may be truncated! It also duplicates parent columns across every child row over the wire. Using 2 queries (`LIMIT 100` on `orders`, then `WHERE order_id = ANY($1)` on `order_items`) preserves exact parent pagination and avoids payload bloat.</details>

2. **How does DataLoader solve N+1 in GraphQL without breaking resolver modularity?**
   <details><summary>Answer</summary>DataLoader queues `load(id)` calls made during the same event-loop tick and dispatches a single `batchFn(ids)` call once the tick completes, returning a Promise per `id` mapped back in the exact input order. Crucially, a new DataLoader instance must be created **per request** so cached results don't leak across users or serve stale data.</details>

3. **Why does PostgreSQL prefer `WHERE id = ANY($1::text[])` over `WHERE id IN ($1, $2, ...)`?**
   <details><summary>Answer</summary>`IN ($1, $2, ...)` generates a different SQL string for every distinct array length (10 items vs 11 items), defeating prepared-statement plan caching and hitting parameter limits on huge lists. `ANY($1::text[])` is always a single parameter with a single reusable query plan.</details>

## 17. Exercises

1. **Query-counter test:** Write a unit test with a mock `db` wrapper that counts `db.query` calls and fails the test if `queryCount > 2` when fetching 25 orders.
2. **DataLoader implementation:** Implement a minimal 20-line per-request batching loader in plain JavaScript using `queueMicrotask` that coalesces concurrent `load(orderId)` calls into one `listItemsByOrderIds(ids)` call.

## 18. Summary

- Never execute `SELECT` queries inside a `for` loop over parent records.
- Use a `JOIN` for 1-to-1 / many-to-1 associations, and **2 batched queries** (`WHERE parent_id = ANY($1)`) + `Map` grouping for 1-to-Many associations.
- Always short-circuit empty parent arrays, bound page sizes, and verify query counts in automated tests.

## 19. Further Reading

- GraphQL DataLoader: [Batching and Caching Design](https://github.com/graphql/dataloader)
- Use The Index, Luke: [SQL Join & In-List Performance](https://use-the-index-luke.com/)

---

**Navigation:** [Previous: Anti-Pattern: Dual Writes](./02-dual-writes.md) | [Section Index](./README.md) | [Next: Anti-Pattern: Chatty APIs](./04-chatty-apis.md)
