# Partial Failure in Bulk Endpoints

> **Intent:** Prevent unbounded batch payloads and ambiguous partial-commit states by capping batch size and explicitly choosing either All-or-Nothing ACID transactions or Best-Effort Itemized (`207 Multi-Status` / `200`) reporting.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Backend API + Client Batch UI) |
| **Prerequisites** | [Error Contract and Problem Details](../00-foundations/03-error-contract-and-problem-details.md), [Safe Defaults for Limits](../03-cross-cutting/06-safe-defaults-for-limits.md) |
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

A bulk endpoint (`POST /users/bulk-invite` or `PATCH /orders/bulk-cancel`) receives an array of 50 items. Item #1 through #29 are valid, but item #30 has an invalid email, a duplicate key, or is already in a terminal state.

If the server loops through the array and inserts each item without a clear contract:
1. **Mystery `500` after partial commits:** Items 1–29 are committed in the database, item 30 throws an unhandled exception, and the server returns `500 Internal Server Error`. The client retries all 50 items, causing duplicate-key errors on items 1–29.
2. **N+1 DB round trips & long locks:** Issuing 1,000 sequential `INSERT`s inside a single transaction holds row/table locks for seconds, causing connection-pool exhaustion.
3. **Unbounded batch abuse:** A client sends 50,000 items in one `POST`, timing out the HTTP gateway.

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Unbounded loop without transaction or per-item result tracking
async function bulkCancelOrdersNaive(db, orderIds) {
  for (const id of orderIds) {
    const res = await db.query(
      `UPDATE orders SET status = 'CANCELLED' WHERE id = $1 AND status = 'PENDING'`,
      [id]
    );
    if (res.rowCount === 0) {
      throw new Error(`Order ${id} could not be cancelled`); // Crashes mid-loop!
    }
  }
  return { status: 200 };
}
```

Why this fails:
- **Half-applied state:** Orders 1..29 are cancelled in auto-commit mode, order 30 throws, and the caller receives `500` with no idea which orders succeeded.
- **No batch cap:** Sending 100,000 IDs executes 100,000 sequential round trips.
- **Unsafe retries:** Retrying the failed request fails again on order 1 because order 1 is already `'CANCELLED'`.

## 3. Forces and Constraints

- **Bounded payload:** Cap batch size strictly (e.g., `1 <= items.length <= 100`), returning `400`/`413` if exceeded.
- **Explicit semantics:** Every bulk endpoint must document and implement one of two contracts:
  1. **All-or-Nothing (Atomic):** Pre-validate all items; execute in 1 ACID transaction (preferably 1 set-based SQL statement). If any item fails, roll back everything and return `400` or `422` with per-index errors.
  2. **Best-Effort Itemized:** Process each item independently (or in a set-based `CTE`/`SAVEPOINT` batch) and return `207 Multi-Status` (or `200 OK`) with `{ results: [{ id, status: "ok" | "error", error }] }`.
- **Order-preserving & deterministic:** Sort or preserve input index `0..N-1` in `results` so clients can map outcomes back to UI rows, and sort lock acquisitions by `id` in All-or-Nothing mode to prevent deadlocks.

## 4. The Pattern

1. **Validate Envelope:** Enforce `Array.isArray(items)`, `1 <= items.length <= 100`, and schema-validate every element before touching the database.
2. **Branch by Contract:**
   - **All-or-Nothing:** Run a single set-based `UPDATE ... FROM UNNEST(...)` or single `BEGIN ... COMMIT` transaction. If `updatedCount !== items.length`, `ROLLBACK` and return `422 Unprocessable Content` with the failing item IDs.
   - **Best-Effort Itemized:** Evaluate each item against DB constraints (via set-based query or per-item `SAVEPOINT` / independent statement) and return `207 Multi-Status` containing `{ summary: { total, succeeded, failed }, results: [...] }`.

```mermaid
flowchart TD
    Req["POST /orders/bulk-cancel { ids }"] --> Cap{"1 <= ids.length <= 100?"}
    Cap -- No --> R400["400 Bad Request (Batch size invalid)"]
    Cap -- Yes --> Mode{"Endpoint Contract?"}
    Mode -- "All-or-Nothing" --> TX["1 ACID TX: Set-based UPDATE"]
    TX -- "All N matched" --> R200A["200 OK (All committed)"]
    TX -- "< N matched" --> Rollback["ROLLBACK + 422 / 409 with failing IDs"]
    Mode -- "Best-Effort Itemized" --> Each["Set-based CTE / Independent item execution"]
    Each --> R207["207 Multi-Status { results: [{ id, status, error }] }"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
CONSTANT MAX_BATCH_SIZE = 100

FUNCTION handleBulkCancelBestEffort(store, request)
    ids = request.body.orderIds
    IF NOT isArray(ids) OR ids.length == 0 OR ids.length > MAX_BATCH_SIZE THEN
        RETURN { status: 400, problem: "orderIds must contain 1 to 100 items" }
    END IF

    uniqueIds = deduplicatePreservingOrder(ids)
    outcomes = store.cancelOrdersItemized(request.tenantId, uniqueIds)

    results = []
    FOR EACH id IN uniqueIds DO
        outcome = outcomes.get(id)
        IF outcome.updated THEN
            results.push({ id: id, status: "ok", error: NULL })
        ELSE IF NOT outcome.exists THEN
            results.push({ id: id, status: "error", error: { code: "NOT_FOUND", message: "Order not found" } })
        ELSE
            results.push({ id: id, status: "error", error: { code: "INVALID_STATE", message: "Order is " + outcome.currentStatus } })
        END IF
    END FOR

    RETURN { status: 207, body: { results: results } }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

const MAX_BATCH_SIZE = 100;

export function validateBatchIds(orderIds) {
  if (!Array.isArray(orderIds) || orderIds.length === 0) {
    return { ok: false, detail: 'orderIds must be a non-empty array.' };
  }
  if (orderIds.length > MAX_BATCH_SIZE) {
    return { ok: false, detail: `Batch size ${orderIds.length} exceeds maximum of ${MAX_BATCH_SIZE}.` };
  }
  const seen = new Set();
  const deduped = [];
  for (let i = 0; i < orderIds.length; i++) {
    const id = orderIds[i];
    if (typeof id !== 'string' || id.trim() === '') {
      return { ok: false, detail: `Invalid orderId at index ${i}.` };
    }
    if (!seen.has(id)) {
      seen.add(id);
      deduped.push(id);
    }
  }
  return { ok: true, ids: deduped };
}

// Contract A: Best-Effort Itemized (207 Multi-Status)
export async function handleBulkCancelBestEffort(store, req) {
  const check = validateBatchIds(req.body?.orderIds);
  if (!check.ok) {
    return {
      status: 400,
      body: { title: 'Bad Request', status: 400, detail: check.detail }
    };
  }

  // Single set-based DB round trip returning per-id outcome
  const outcomesById = await store.cancelOrdersSetBased(req.tenantId, check.ids);

  const results = check.ids.map((id) => {
    const row = outcomesById.get(id);
    if (!row) {
      return {
        id,
        status: 'error',
        error: { code: 'NOT_FOUND', detail: 'Order does not exist.' }
      };
    }
    if (row.cancelledNow) {
      return { id, status: 'ok', error: null };
    }
    return {
      id,
      status: 'error',
      error: {
        code: 'INVALID_STATE',
        detail: `Cannot cancel order in status '${row.status}'.`
      }
    };
  });

  const failedCount = results.filter((r) => r.status === 'error').length;
  return {
    status: 207,
    body: {
      summary: {
        total: results.length,
        succeeded: results.length - failedCount,
        failed: failedCount
      },
      results
    }
  };
}

// Contract B: All-or-Nothing Atomic (200 OK or 422 Unprocessable Content)
export async function handleBulkCancelAtomic(store, req) {
  const check = validateBatchIds(req.body?.orderIds);
  if (!check.ok) {
    return {
      status: 400,
      body: { title: 'Bad Request', status: 400, detail: check.detail }
    };
  }

  // Sort IDs deterministically to avoid row-lock deadlocks across concurrent bulk calls
  const sortedIds = [...check.ids].sort();
  const txResult = await store.cancelAllOrNothing(req.tenantId, sortedIds);

  if (!txResult.committed) {
    return {
      status: 422,
      body: {
        type: 'https://example.com/probs/bulk-validation-failed',
        title: 'Bulk Operation Rolled Back',
        status: 422,
        detail: 'One or more orders could not be cancelled; no changes were applied.',
        errors: txResult.failures // [{ id, code, detail }]
      }
    };
  }

  return {
    status: 200,
    body: { cancelledCount: sortedIds.length, ids: check.ids }
  };
}
```

### Step-by-Step Explanation

1. **`validateBatchIds`:** Caps the batch at `100` items, validates every element is a non-empty string, and deduplicates IDs so duplicate IDs in the same request don't count as failures against themselves.
2. **Best-Effort (`207 Multi-Status`):** Executes a single set-based `CTE` (`cancelOrdersSetBased`) that cancels all eligible `PENDING` orders and inspects ineligible/missing ones, returning `{ summary, results: [{ id, status: "ok" | "error", error }] }`.
3. **All-or-Nothing (`200` vs `422`):** Sorts IDs lexicographically before locking to prevent AB-BA deadlocks, runs inside 1 ACID transaction, and rolls back the entire batch if any single ID is missing or not `'PENDING'`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Bulk API
    participant DB as PostgreSQL

    C->>API: POST /orders/bulk-cancel { orderIds: ["ord_1", "ord_2", "ord_3"] }
    API->>API: Validate & cap (3 <= 100), deduplicate
    API->>DB: Single CTE: UPDATE orders ... WHERE id = ANY($2) AND status = 'PENDING'
    DB-->>API: ord_1: ok, ord_2: SHIPPED (not updated), ord_3: ok
    API-->>C: 207 Multi-Status { summary: { total: 3, succeeded: 2, failed: 1 }, results: [...] }
```

## 7. Data Model & Constraints Required

```sql
-- Single-round-trip Best-Effort Bulk Cancel CTE (PostgreSQL)
WITH input_ids AS (
    SELECT unnest($2::text[]) AS id
),
updated AS (
    UPDATE orders o
    SET status = 'CANCELLED',
        version = o.version + 1,
        updated_at = NOW()
    FROM input_ids i
    WHERE o.id = i.id
      AND o.tenant_id = $1
      AND o.status = 'PENDING'
    RETURNING o.id, o.status
)
SELECT
    i.id,
    (u.id IS NOT NULL) AS cancelled_now,
    COALESCE(u.status, o.status) AS status,
    (o.id IS NOT NULL) AS exists
FROM input_ids i
LEFT JOIN updated u ON u.id = i.id
LEFT JOIN orders o ON o.id = i.id AND o.tenant_id = $1;
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Auto-commit loop throwing on item 2):**

| Step | Item | DB Action | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `ord_1` (`PENDING`) | `UPDATE` commits | `ord_1 = CANCELLED` | Committed |
| 2 | `ord_2` (`SHIPPED`) | `rowCount === 0` -> `throw` | `ord_1 = CANCELLED, ord_2 = SHIPPED, ord_3 = PENDING` | `500` returned; `ord_1` mutated! |
| 3 | Client retries all 3 | `ord_1` now fails `status='PENDING'` | Same | Permanent retry loop |

**Fixed (Best-Effort Itemized CTE):**

| Step | Input | DB Action | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `["ord_1", "ord_2", "ord_3"]` | 1 CTE updates `ord_1` & `ord_3` | `ord_1, ord_3 = CANCELLED; ord_2 = SHIPPED` | `207 Multi-Status` |
| 2 | Client reads `results` | Sees `ord_1: ok`, `ord_2: error`, `ord_3: ok` | — | Client only surfaces `ord_2` error to user |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** $N$ (up to batch size).
- **Fixed round trips:** 1 (single set-based `CTE` or single ACID `BEGIN ... COMMIT` block).
- **Locking / Isolation:** In PostgreSQL `READ COMMITTED`, `UPDATE ... FROM input_ids` acquires row-level `EXCLUSIVE` locks only on matched rows. In All-or-Nothing mode, sorting `ids` before `SELECT ... FOR UPDATE` or `UPDATE` guarantees a global lock acquisition order, eliminating AB-BA deadlocks between concurrent bulk requests.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Duplicate IDs in same request** | `["ord_1", "ord_1"]` could report `ord_1` as both `ok` and `error` | Deduplicate `ids` before DB execution |
| **AB-BA Deadlock in concurrent bulk calls** | Request A locks `[ord_1, ord_2]`, Request B locks `[ord_2, ord_1]` | Sort IDs lexicographically before acquiring locks |
| **All items fail in Best-Effort mode** | Every item in `results` has `status: "error"` | Still return `207` (or `200` per contract) with `succeeded: 0, failed: N` so client parser stays uniform |
| **Batch > 100 items** | High lock duration & timeout risk | Reject at boundary with `400` / `413`; for 10,000+ items, use `202 Accepted` async job |

## 11. Security & Privacy Notes

- **Tenant scoping on every element:** Include `AND tenant_id = $1` in the `WHERE` / `JOIN` clause so a bulk request cannot mutate or probe another tenant's IDs (report cross-tenant IDs identically to `NOT_FOUND`).
- **Payload size limit:** Enforce both item count (`<= 100`) and raw HTTP body size (e.g., `1 MB` max) at the reverse proxy / framework middleware.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UNNEST($2::text[])` + CTE for Best-Effort; `BEGIN ... COMMIT` for All-or-Nothing | Set-based CTE avoids N+1 round trips |
| **MySQL** | `JSON_TABLE` or multi-row `UPDATE ... WHERE id IN (...)` | No `RETURNING`; `SELECT` before/after inside TX |
| **SQLite** | `BEGIN IMMEDIATE` + prepared statement loop in single TX | `BEGIN IMMEDIATE` prevents `SQLITE_BUSY` upgrade deadlocks |
| **MongoDB** | `bulkWrite(ops, { ordered: false })` for Best-Effort; `withTransaction` for All-or-Nothing | `ordered: false` continues after individual item errors and reports `writeErrors` |
| **DynamoDB** | `BatchWriteItem` (max 25, Best-Effort, returns `UnprocessedItems`) vs `TransactWriteItems` (max 100, All-or-Nothing) | `BatchWriteItem` does not support `ConditionExpression` |
| **Redis** | `MULTI/EXEC` (atomic queue) or Lua script iterating `KEYS`/`ARGV` | Lua runs atomically without interleaving |
| **Client State** | Map `results` by `id`; show green/red badge per row; offer "Retry Failed Items Only" button | Never auto-retry `207` blindly; only retry transient `5xx` or network errors |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Oversized batch | Send 101 IDs | `400 Bad Request`, 0 DB writes |
| Mixed success/failure (Best-Effort) | 2 valid `PENDING` + 1 `SHIPPED` + 1 nonexistent | `207 Multi-Status`, 2 `ok`, 2 `error` |
| Mixed success/failure (All-or-Nothing) | 2 valid `PENDING` + 1 `SHIPPED` | `422 Unprocessable Content`, 0 rows updated in DB |
| Duplicate IDs in payload | `["ord_1", "ord_1"]` | Deduplicated; `ord_1` processed once |
| Concurrent overlapping bulk calls | `[ord_1, ord_2]` and `[ord_2, ord_1]` simultaneously | Zero deadlocks due to sorted IDs |

## 14. When NOT to Use It

- **Massive imports (10,000+ rows):** Synchronous bulk HTTP endpoints will hit gateway timeouts. Use [Long-Running Operations with `202` and Polling](./05-long-running-operations-with-202-and-polling.md) instead.
- **Single-item operations:** Standard `PATCH /orders/:id` is simpler and supports `ETag`/`If-Match` directly.

## 15. Related Patterns

- [CRUD with Conflict Semantics](./00-crud-with-conflict-semantics.md)
- [Long-Running Operations with `202` and Polling](./05-long-running-operations-with-202-and-polling.md)
- [Safe Defaults for Limits](../03-cross-cutting/06-safe-defaults-for-limits.md)
- [Error Contract and Problem Details](../00-foundations/03-error-contract-and-problem-details.md)

## 16. Interview Questions

<details>
<summary>1. What is the difference between 207 Multi-Status and 422 in bulk endpoints?</summary>

`207 Multi-Status` (or `200 OK` with an itemized `results` array) is used for **Best-Effort Itemized** bulk endpoints where valid items succeed and invalid items report per-item errors. `422 Unprocessable Content` (or `400`/`409`) is used for **All-or-Nothing** bulk endpoints where any single failure rolls back the entire ACID transaction.

</details>

<details>
<summary>2. How do you prevent deadlocks when two clients submit overlapping bulk updates simultaneously?</summary>

Deduplicate and **sort** the target resource IDs in a canonical order (e.g., lexicographical `id ASC`) before acquiring row locks in the database transaction. Consistent lock ordering eliminates circular wait conditions (AB-BA deadlocks).

</details>

<details>
<summary>3. Why cap bulk endpoints at ~100 items even when using set-based SQL?</summary>

Capping at ~100 items bounds HTTP payload parsing memory, keeps database lock-hold duration under a few milliseconds, prevents response timeouts, and keeps itemized `results` arrays fast for clients to render. Larger batches belong in an async `202` job.

</details>

## 17. Exercises

<details>
<summary>Exercise 1: Implement a client-side retry helper for 207 Multi-Status responses</summary>

```pseudo
FUNCTION retryFailedTransientItems(apiClient, items)
    response = apiClient.post("/orders/bulk-cancel", { orderIds: items })
    IF response.status != 207 THEN
        RETURN response
    END IF

    retryableIds = []
    FOR EACH r IN response.body.results DO
        IF r.status == "error" AND r.error.code == "TRANSIENT_LOCK_TIMEOUT" THEN
            retryableIds.push(r.id)
        END IF
    END FOR

    IF retryableIds.length > 0 THEN
        RETURN apiClient.post("/orders/bulk-cancel", { orderIds: retryableIds })
    END IF
    RETURN response
END FUNCTION
```

</details>

## 18. Summary

- **Cap batch sizes** (e.g., max 100 items) and deduplicate IDs at the validation boundary.
- Choose explicit semantics per endpoint: **All-or-Nothing** (1 ACID TX, `200` or `422`/`409` rollback) OR **Best-Effort Itemized** (`207 Multi-Status` / `200` returning `{ results: [{ id, status: "ok" | "error", error }] }`).
- Use set-based SQL (`UNNEST` + CTE) and deterministic ID sorting to achieve 1 round trip and zero deadlocks.

## 19. Further Reading

- [RFC 4918 — HTTP 207 Multi-Status](https://www.rfc-editor.org/rfc/rfc4918#section-11.1)
- [Google API Design Guide — Batch Methods](https://cloud.google.com/apis/design/design_patterns#batch_methods)

---

**Navigation:** [Previous: Filtering, Sorting, and Search Contract](./02-filtering-sorting-and-search-contract.md) | [Section Index](./README.md) | [Next: Soft Delete and Restore](./04-soft-delete-and-restore.md)
