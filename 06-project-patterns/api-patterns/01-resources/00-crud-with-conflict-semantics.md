# CRUD with Conflict Semantics (`409`, `412`, `428`)

> **Intent:** Prevent silent lost updates and illegal state transitions on mutable resources by enforcing explicit preconditions (`428`/`412`) and domain state guards (`409`) in a single atomic database write.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Error Contract and Problem Details](../00-foundations/03-error-contract-and-problem-details.md), [Status Code Decision Table](../00-foundations/04-status-code-decision-table.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis, MongoDB, DynamoDB, Client State |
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

Two support agents open the same order (`ord_901`, `status = 'PENDING'`, `version = 3`, `shipping_address = '10 Oak St'`). Agent A edits the shipping address to `'22 Pine Ave'` and hits Save. Three seconds later, Agent B—whose browser tab still holds the stale `version = 3` representation—clicks "Cancel Order" or updates the note field.

Without conflict semantics, Agent B's `PUT` or `PATCH` blindly overwrites Agent A's address change (the **lost update** problem), or cancels an order that a background worker already transitioned to `'SHIPPED'`. Worse, when APIs return generic `400 Bad Request` or `500 Internal Server Error` for all write failures, clients cannot distinguish between "you forgot the `If-Match` header" (`428`), "someone else edited this resource since you read it" (`412`), and "the resource's current domain state forbids this transition" (`409`).

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Blind UPDATE or application-level check-then-act
async function updateOrderNaive(db, orderId, patch) {
  const existing = await db.query('SELECT * FROM orders WHERE id = $1', [orderId]);
  if (!existing) return { status: 404 };

  if (existing.status !== 'PENDING') {
    return { status: 400, error: 'Cannot edit non-pending order' };
  }

  // Race window: another request can modify or ship the order right here!
  await db.query(
    'UPDATE orders SET shipping_address = $1, updated_at = NOW() WHERE id = $2',
    [patch.shippingAddress, orderId]
  );
  return { status: 200 };
}
```

Why this fails:
1. **Lost Update Race:** Between the `SELECT` and the `UPDATE`, a concurrent `PATCH` or `POST /orders/:id/ship` can commit. The second `UPDATE` overwrites the first without knowing anything changed.
2. **Missing Precondition Enforcement:** Clients that omit `If-Match` (or `version`) succeed silently, making stale-tab overwrites the default behavior.
3. **Ambiguous Status Codes:** Returning `400` for a stale write or illegal state transition misleads clients into thinking their payload syntax is invalid rather than prompting a refresh-and-merge flow.

## 3. Forces and Constraints

- **Optimistic over pessimistic:** HTTP `GET` -> human think time -> `PATCH` spans seconds or minutes; holding database row locks across user think time is impossible.
- **Standard HTTP semantics:** RFC 6585 defines `428 Precondition Required`; RFC 9110 defines `412 Precondition Failed` for `If-Match` mismatches; `409 Conflict` covers domain state conflicts, unique-constraint collisions, and body-level `version` mismatches.
- **Single-round-trip atomicity:** Distinguishing `404` (not found), `412` (version mismatch), and `409` (domain state conflict) must not introduce a vulnerable check-then-act race.
- **Zero-trust client input:** Never trust a client-supplied `version` without verifying it inside the `UPDATE ... WHERE` predicate.

## 4. The Pattern

Require an explicit concurrency token on mutating `PUT`/`PATCH`/`DELETE` requests and enforce both version and state predicates atomically in the database:

1. **`428 Precondition Required` (RFC 6585):** If the endpoint requires `If-Match` and the client omits it (or sends an unparseable ETag), reject immediately at the HTTP boundary before touching the database.
2. **`412 Precondition Failed` (RFC 9110):** When `If-Match: "v3"` is provided, execute an atomic conditional update (`WHERE id = $1 AND version = $2`). If 0 rows are updated, inspect the current row (or use a single-statement CTE) to return `404` if missing, `412` if `version` changed, or `409` if a domain state guard failed.
3. **`409 Conflict`:** Used when:
   - A body-level `expectedVersion` (rather than HTTP `If-Match`) mismatches, or
   - A domain state transition fails (e.g., `status = 'PENDING'` guard fails because the order is `'SHIPPED'`), or
   - A unique constraint (`23505` in PostgreSQL) collides with another resource.

```mermaid
flowchart TD
    Req["PATCH /orders/:id"] --> HasHeader{"If-Match header present?"}
    HasHeader -- No --> R428["428 Precondition Required"]
    HasHeader -- Yes --> Parse["Parse ETag version v"]
    Parse -- Invalid --> R400["400 Bad Request"]
    Parse -- Valid --> Atomic["Atomic UPDATE ... WHERE id=$1 AND version=$2 AND status='PENDING'"]
    Atomic -- "1 row updated" --> R200["200 OK + new ETag"]
    Atomic -- "0 rows updated" --> Inspect["Fetch current id, version, status"]
    Inspect -- "Not found" --> R404["404 Not Found"]
    Inspect -- "version != v" --> R412["412 Precondition Failed"]
    Inspect -- "status != PENDING" --> R409["409 Conflict (Invalid State)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE OrderStore
    FUNCTION updateIfVersionAndStateMatch(orderId, expectedVersion, requiredStatus, patch) -> UpdateResult
    FUNCTION findConflictDiagnostics(orderId) -> { exists, version, status }
END INTERFACE

FUNCTION handlePatchOrder(store, request)
    IF request.headers["if-match"] IS MISSING THEN
        RETURN { status: 428, problem: "Missing If-Match precondition header" }
    END IF

    expectedVersion = parseStrongEtagVersion(request.headers["if-match"])
    IF expectedVersion IS INVALID THEN
        RETURN { status: 400, problem: "Malformed If-Match ETag" }
    END IF

    result = store.updateIfVersionAndStateMatch(
        request.params.id,
        expectedVersion,
        "PENDING",
        request.body
    )

    IF result.updatedRow IS PRESENT THEN
        RETURN {
            status: 200,
            headers: { "ETag": formatStrongEtag(result.updatedRow.version) },
            body: result.updatedRow
        }
    END IF

    diag = store.findConflictDiagnostics(request.params.id)
    IF NOT diag.exists THEN
        RETURN { status: 404, problem: "Order not found" }
    END IF
    IF diag.version != expectedVersion THEN
        RETURN { status: 412, problem: "Resource modified; refresh and retry" }
    END IF
    RETURN { status: 409, problem: "Order state '" + diag.status + "' cannot be edited" }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export function parseStrongEtagVersion(headerValue) {
  if (typeof headerValue !== 'string') return null;
  const trimmed = headerValue.trim();
  const match = /^"v(\d+)"$/.exec(trimmed);
  if (!match) return null;
  const version = Number(match[1]);
  return Number.isSafeInteger(version) && version > 0 ? version : null;
}

export function formatStrongEtag(version) {
  return `"v${version}"`;
}

export async function handlePatchOrder(store, req) {
  const ifMatch = req.headers?.['if-match'];
  if (!ifMatch) {
    return {
      status: 428,
      body: {
        type: 'https://example.com/probs/precondition-required',
        title: 'Precondition Required',
        status: 428,
        detail: 'An If-Match header with the current ETag is required for updates.'
      }
    };
  }

  const expectedVersion = parseStrongEtagVersion(ifMatch);
  if (expectedVersion === null) {
    return {
      status: 400,
      body: {
        type: 'https://example.com/probs/invalid-etag',
        title: 'Bad Request',
        status: 400,
        detail: 'If-Match must be a strong ETag of the form "v<number>".'
      }
    };
  }

  try {
    const outcome = await store.conditionalUpdate({
      id: req.params.id,
      expectedVersion,
      requiredStatus: 'PENDING',
      shippingAddress: req.body.shippingAddress
    });

    if (outcome.updated) {
      return {
        status: 200,
        headers: { ETag: formatStrongEtag(outcome.row.version) },
        body: outcome.row
      };
    }

    if (!outcome.exists) {
      return {
        status: 404,
        body: { title: 'Not Found', status: 404, detail: `Order ${req.params.id} not found.` }
      };
    }

    if (outcome.currentVersion !== expectedVersion) {
      return {
        status: 412,
        headers: { ETag: formatStrongEtag(outcome.currentVersion) },
        body: {
          type: 'https://example.com/probs/precondition-failed',
          title: 'Precondition Failed',
          status: 412,
          detail: `Expected version v${expectedVersion}, but current version is v${outcome.currentVersion}.`
        }
      };
    }

    return {
      status: 409,
      body: {
        type: 'https://example.com/probs/conflict',
        title: 'Conflict',
        status: 409,
        detail: `Order cannot be modified while in status '${outcome.currentStatus}'.`
      }
    };
  } catch (err) {
    if (err.code === '23505') {
      return {
        status: 409,
        body: {
          type: 'https://example.com/probs/unique-conflict',
          title: 'Conflict',
          status: 409,
          detail: 'A resource with the same unique key already exists.'
        }
      };
    }
    throw err;
  }
}
```

### Step-by-Step Explanation

1. **`parseStrongEtagVersion` & `428` Guard:** Rejects missing `If-Match` headers with `428 Precondition Required` before any database connection is acquired. Rejects weak (`W/"v3"`) or malformed ETags with `400`.
2. **Atomic `conditionalUpdate` Port:** The adapter executes a single SQL CTE (shown in Section 7) that attempts `UPDATE orders SET ..., version = version + 1 WHERE id = $1 AND version = $2 AND status = $3 RETURNING *` and, if 0 rows match, returns diagnostic metadata (`exists`, `currentVersion`, `currentStatus`) in the same round trip.
3. **Exact Error Mapping:**
   - Missing row -> `404 Not Found`.
   - `currentVersion !== expectedVersion` -> `412 Precondition Failed` (returning the fresh `ETag` header so the client can inspect/refresh).
   - Version matched, but `status !== 'PENDING'` -> `409 Conflict`.
   - Unique index violation (`23505`) -> `409 Conflict`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant API as Order API
    participant DB as PostgreSQL

    A->>API: GET /orders/ord_901
    API->>DB: SELECT * FROM orders WHERE id = 'ord_901'
    DB-->>API: row (version=3, status='PENDING')
    API-->>A: 200 OK, ETag: "v3"

    B->>API: GET /orders/ord_901
    API-->>B: 200 OK, ETag: "v3"

    A->>API: PATCH /orders/ord_901 (If-Match: "v3")
    API->>DB: CTE: UPDATE WHERE id='ord_901' AND version=3 AND status='PENDING'
    DB-->>API: updated=true, version=4
    API-->>A: 200 OK, ETag: "v4"

    B->>API: PATCH /orders/ord_901 (If-Match: "v3")
    API->>DB: CTE: UPDATE WHERE id='ord_901' AND version=3 AND status='PENDING'
    DB-->>API: updated=false, exists=true, currentVersion=4
    API-->>B: 412 Precondition Failed, ETag: "v4"
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE orders (
    id               TEXT PRIMARY KEY,
    customer_id      TEXT NOT NULL,
    status           TEXT NOT NULL CHECK (status IN ('PENDING', 'SHIPPED', 'CANCELLED')),
    shipping_address TEXT NOT NULL,
    version          INTEGER NOT NULL DEFAULT 1 CHECK (version >= 1),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Single-round-trip CTE to update atomically or diagnose why 0 rows matched
WITH target AS (
    SELECT id, version, status
    FROM orders
    WHERE id = $1
),
attempted AS (
    UPDATE orders
    SET shipping_address = $2,
        version = version + 1,
        updated_at = NOW()
    WHERE id = $1
      AND version = $3
      AND status = 'PENDING'
    RETURNING *
)
SELECT
    (SELECT COUNT(*) > 0 FROM attempted) AS updated,
    (SELECT COUNT(*) > 0 FROM target) AS exists,
    (SELECT version FROM target) AS current_version,
    (SELECT status FROM target) AS current_status,
    (SELECT row_to_json(attempted.*) FROM attempted) AS row;
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Select-then-Update):**

| Step | Client A (`v3`) | Client B (`v3`) | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` sees `v3, PENDING` | — | `addr='10 Oak', v3` | Both pass check |
| 2 | — | `SELECT` sees `v3, PENDING` | `addr='10 Oak', v3` | Both pass check |
| 3 | `UPDATE addr='22 Pine'` | — | `addr='22 Pine', v3` | A gets `200 OK` |
| 4 | — | `UPDATE addr='99 Elm'` | `addr='99 Elm', v3` | B overwrites A! Lost update |

**Fixed (Atomic Conditional CTE + `428`/`412`/`409`):**

| Step | Client A (`If-Match: "v3"`) | Client B (`If-Match: "v3"`) | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Sends `PATCH` without `If-Match` | — | `addr='10 Oak', v3` | A rejected with `428` |
| 2 | Retries with `If-Match: "v3"` | — | `addr='22 Pine', v4` | A gets `200`, `ETag: "v4"` |
| 3 | — | Sends `PATCH` with `If-Match: "v3"` | `addr='22 Pine', v4` | `WHERE version=3` matches 0 rows |
| 4 | — | CTE reads `current_version=4` | `addr='22 Pine', v4` | B gets `412 Precondition Failed` |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 (`SELECT` + `UPDATE`) with a race window between them.
- **Fixed round trips:** 1 (single CTE executing `target` + `attempted` `UPDATE`), or 0 when `If-Match` is missing (`428`).
- **Locking / Isolation:** PostgreSQL `READ COMMITTED` takes a row-level `EXCLUSIVE` lock during `UPDATE`. If two concurrent `PATCH`es with `If-Match: "v3"` arrive simultaneously, the first acquires the row lock and increments `version` to `4`; the second blocks until commit, re-evaluates `WHERE version = 3`, finds it false, and updates 0 rows.
- **Note on CTE snapshot:** In PostgreSQL `READ COMMITTED`, `target` inside the same CTE sees the snapshot at statement start, while `UPDATE` re-fetches the latest committed row if locked. If exact post-lock diagnostics are needed on high-contention rows, run the diagnostic `SELECT` only in the `0 rows updated` branch.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client omits `If-Match`** | Risk of blind overwrite | Reject at API boundary with `428 Precondition Required` |
| **Weak ETag (`W/"v3"`) sent on write** | Weak ETags do not guarantee byte-for-byte equivalence | Reject with `400` or `412`; require strong ETags for mutations |
| **Wildcard `If-Match: *`** | Means "update only if resource exists" | Allow only on idempotent upsert/create-if-absent, not optimistic edits |
| **Network timeout after commit** | Client retries `PATCH` with `If-Match: "v3"`, gets `412` | Combine with `Idempotency-Key` if retries must replay the original `200` |
| **Read-replica lag** | Client reads stale `v3` from replica, writes fail with `412` | Route read-after-write or precondition-fetching `GET`s to primary |

## 11. Security & Privacy Notes

- **Tenant isolation in predicate:** Always include `AND tenant_id = $tenantId` in the `UPDATE ... WHERE` clause so a caller cannot probe whether an arbitrary `id` exists via `412` vs `404` (IDOR prevention).
- **Opaque version tokens:** Sequential integers (`"v3"`) are fine for non-sensitive resources, but if version counts leak business activity (e.g., number of edits on a contract), hash or HMAC the `(id, version)` pair into an opaque strong ETag.
- **No PII in Problem Details:** Never echo raw `shipping_address` or sensitive fields inside `409`/`412` error `detail` strings.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE ... WHERE id=$1 AND version=$2 RETURNING *` | Catch `23505` for `409` unique constraint conflicts |
| **MySQL** | `UPDATE ... WHERE id=? AND version=?`; check `affectedRows === 1` | No `RETURNING *`; issue follow-up `SELECT` only on `affectedRows === 0` |
| **SQLite** | `UPDATE ... WHERE id=? AND version=? RETURNING *` (3.35+) | Single-writer lock (`SQLITE_BUSY`) serializes concurrent writes |
| **MongoDB** | `findOneAndUpdate({ _id, version, status: 'PENDING' }, { $set: ..., $inc: { version: 1 } })` | Returns `null` when predicate fails; run `findOne` for `404`/`412`/`409` |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "version = :v AND #s = :pending"` | Throws `ConditionalCheckFailedException`; use `ReturnValuesOnConditionCheckFailure` to distinguish `404`/`412`/`409` |
| **Redis** | Lua script comparing `HGET key version` and `HGET key status` before `HSET` + `HINCRBY` | Atomic single-threaded execution; no row locks needed |
| **Client State** | Store `etag` alongside normalized entity; send `If-Match` on `PATCH`; on `412`, trigger conflict resolution modal | Never auto-retry `412` without re-reading server state |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Missing `If-Match` | `PATCH /orders/ord_1` with no `If-Match` header | `428 Precondition Required`, DB untouched |
| Happy path | `PATCH` with `If-Match: "v1"` on `PENDING` order | `200 OK`, `ETag: "v2"`, `version` incremented to `2` |
| Stale ETag | `PATCH` with `If-Match: "v1"` when DB is at `v2` | `412 Precondition Failed` with current `ETag: "v2"` |
| Invalid state transition | `PATCH` with `If-Match: "v2"` when `status = 'SHIPPED'` | `409 Conflict` |
| Missing resource | `PATCH` with `If-Match: "v1"` for nonexistent ID | `404 Not Found` |
| Concurrent `PATCH` race | Two simultaneous `PATCH`es both sending `If-Match: "v1"` | Exactly one `200 OK` (`"v2"`), one `412 Precondition Failed` |

## 14. When NOT to Use It

- **Append-only / immutable resources:** Events, ledger entries, and audit logs never mutate in place—use idempotency keys instead.
- **Last-write-wins (LWW) telemetry:** High-frequency IoT heartbeats or user presence timestamps where overwriting older values is intentional.
- **Purely additive counters:** Use atomic increments (`SET views = views + 1`) rather than read-modify-write with `If-Match`.

## 15. Related Patterns

- [ETags and Conditional Requests](./08-etags-and-conditional-requests.md)
- [Soft Delete and Restore](./04-soft-delete-and-restore.md)
- [Select-Then-Update Anti-Pattern](../../anti-patterns-and-decisions/01-select-then-update.md)
- [Optimistic vs Pessimistic Locking](../../anti-patterns-and-decisions/13-optimistic-vs-pessimistic.md)
- [Error Contract and Problem Details](../00-foundations/03-error-contract-and-problem-details.md)

## 16. Interview Questions

<details>
<summary>1. When should an API return 412 Precondition Failed vs 409 Conflict vs 428 Precondition Required?</summary>

- **`428 Precondition Required`**: The request omitted a required conditional header (`If-Match`).
- **`412 Precondition Failed`**: The client sent `If-Match` (or `If-Unmodified-Since`), and that HTTP precondition evaluated to false against the current resource state.
- **`409 Conflict`**: No HTTP precondition header failed, but the request conflicts with the current resource state—such as an illegal domain state transition (`status = 'SHIPPED'`), a unique index collision, or a body-level `version` field mismatch.

</details>

<details>
<summary>2. Why is a single conditional UPDATE better than SELECT ... FOR UPDATE for HTTP CRUD APIs?</summary>

`SELECT ... FOR UPDATE` only protects the brief window inside a single database transaction; it cannot protect against the multi-second gap between a user's `GET` and their subsequent `PATCH`. Optimistic concurrency via `If-Match` + `WHERE version = $expected` spans the entire HTTP think-time without holding any database locks while the user edits the form.

</details>

<details>
<summary>3. If two clients send PATCH with If-Match: "v3" at the exact same millisecond, how does PostgreSQL prevent both from succeeding?</summary>

PostgreSQL acquires an exclusive row lock on the target tuple when executing the `UPDATE`. The first transaction updates `version` to `4` and commits. The second transaction blocks on the row lock, wakes up upon commit, re-evaluates `WHERE version = 3` against the newly committed tuple (`version = 4`), finds it false, and updates `0` rows—allowing the API to return `412 Precondition Failed`.

</details>

## 17. Exercises

<details>
<summary>Exercise 1: Extend handlePatchOrder to support DELETE with If-Match</summary>

```pseudo
FUNCTION handleDeleteOrder(store, request)
    IF request.headers["if-match"] IS MISSING THEN
        RETURN { status: 428, problem: "Missing If-Match header" }
    END IF
    expectedVersion = parseStrongEtagVersion(request.headers["if-match"])
    IF expectedVersion IS INVALID THEN
        RETURN { status: 400, problem: "Invalid ETag" }
    END IF

    deleted = store.deleteIfVersionMatches(request.params.id, expectedVersion)
    IF deleted THEN
        RETURN { status: 204 }
    END IF
    IF store.exists(request.params.id) THEN
        RETURN { status: 412, problem: "Version mismatch" }
    END IF
    RETURN { status: 404, problem: "Order not found" }
END FUNCTION
```

</details>

## 18. Summary

- Require `If-Match` on mutable `PUT`/`PATCH`/`DELETE` endpoints and reject missing headers with **`428 Precondition Required`**.
- Enforce `WHERE id = $id AND version = $expected` atomically in the database; return **`412 Precondition Failed`** when the version changed.
- Return **`409 Conflict`** for domain state-machine violations (`status != 'PENDING'`), body-level version mismatches, or unique-key collisions.
- Always scope predicates by `tenant_id` to prevent cross-tenant existence probing.

## 19. Further Reading

- [RFC 6585 — Additional HTTP Status Codes (428 Precondition Required)](https://www.rfc-editor.org/rfc/rfc6585#section-3)
- [RFC 9110 — HTTP Semantics: Conditional Requests & 412](https://www.rfc-editor.org/rfc/rfc9110#name-412-precondition-failed)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)

---

**Navigation:** — | [Section Index](./README.md) | [Next: Pagination Contract](./01-pagination-contract.md)
