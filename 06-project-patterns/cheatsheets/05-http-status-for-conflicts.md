# HTTP Status Codes for Conflicts & Concurrency

> **Intent:** Map optimistic-lock mismatches, missing preconditions, idempotency collisions, and rate limits to exact RFC-compliant HTTP status codes (`409`, `412`, `422`, `428`, `429`) so clients can recover deterministically.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Both |
| **Prerequisites** | [Module Index](./README.md), [Status Code Decision Table](../api-patterns/00-foundations/04-status-code-decision-table.md) |
| **Datastores** | HTTP Boundary, Primary SQL DB (`version` / `ETag`), Redis (Rate Limits) |
| **Estimated Time** | 15–20 min |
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
When concurrent writes, stale ETags, idempotency key collisions, or rate limits occur, returning generic `400 Bad Request` or `500 Internal Server Error` breaks client recovery. Automated SDKs retry `500`s endlessly, UIs cannot tell a syntax error apart from a stale version conflict, and browsers/proxies misinterpret rate limits without `Retry-After`.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Collapsing every concurrency & precondition failure into 400 or 500
export async function updateOrderNaive(db, req) {
  if (!req.headers['if-match']) {
    return { status: 400, body: { error: 'Missing header' } }; // Should be 428!
  }
  const updated = await db.updateIfVersionMatches(req.params.id, req.body);
  if (!updated) {
    return { status: 400, body: { error: 'Update failed' } }; // Client can't distinguish 404 vs 409 vs 412!
  }
  return { status: 200, body: updated };
}
```
**Why the naive approach breaks:**
- **Ambiguous recovery:** Clients treat `400` as "fix user input" rather than "reload the resource and resolve the conflict" (`409`/`412`) or "include `If-Match`" (`428`).
- **Blind retries on `500`:** Returning `500` on an in-flight idempotency collision or rate limit triggers aggressive client retry storms instead of honoring `Retry-After`.

## 3. Forces and Constraints
- **RFC 9110 & RFC 6585 alignment:** HTTP intermediaries, browsers, and client SDKs already have standardized semantics for `409`, `412`, `422`, `428`, and `429`.
- **Actionable problem details:** Pair the status code with a machine-readable `code` and, where applicable, `Retry-After` or the current server `ETag` / `version`.

## 4. The Pattern
Use the **5-Code Conflict & Concurrency Decision Table**:

| Code | Name | Use When |
| :---: | :--- | :--- |
| **`409`** | Conflict | Stale `version`, invalid state transition, or in-flight `Idempotency-Key` |
| **`412`** | Precondition Failed | `If-Match` ETag mismatch (RFC 9110) |
| **`422`** | Unprocessable Content | `Idempotency-Key` reused with different payload / semantic error |
| **`428`** | Precondition Required | Required `If-Match` header omitted (RFC 6585) |
| **`429`** | Too Many Requests | Rate limit exceeded (+ `Retry-After`) |

```mermaid
flowchart TD
    Req["Incoming Mutation Request"] --> RL{"Rate limit exceeded?"}
    RL -->|"Yes"| C429["429 Too Many Requests + Retry-After"]
    RL -->|"No"| Idemp{"Idempotency-Key conflict?"}
    Idemp -->|"Hash mismatch"| C422["422 Unprocessable Content"]
    Idemp -->|"In-flight"| C409a["409 Conflict"]
    Idemp -->|"Clear"| Pre{"If-Match required & present?"}
    Pre -->|"Missing"| C428["428 Precondition Required"]
    Pre -->|"Present"| Match{"ETag / version matches?"}
    Match -->|"ETag mismatch"| C412["412 Precondition Failed"]
    Match -->|"Body version / state conflict"| C409b["409 Conflict"]
    Match -->|"Matches"| C200["200 OK / 201 Created"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION mapConcurrencyError(err)
    SWITCH err.kind
        CASE "RATE_LIMITED":
            RETURN { status: 429, headers: { "Retry-After": err.retryAfterSec } }
        CASE "MISSING_IF_MATCH":
            RETURN { status: 428, error: "PRECONDITION_REQUIRED" }
        CASE "ETAG_MISMATCH":
            RETURN { status: 412, error: "PRECONDITION_FAILED" }
        CASE "STALE_VERSION_OR_STATE_OR_INFLIGHT":
            RETURN { status: 409, error: "CONFLICT" }
        CASE "IDEMPOTENCY_PAYLOAD_MISMATCH":
            RETURN { status: 422, error: "UNPROCESSABLE_CONTENT" }
    END SWITCH
END FUNCTION
```

### Clean JavaScript Implementation
```js
export function conflictResponse(kind, details = {}) {
  switch (kind) {
    case 'CONFLICT': // Stale body `version`, invalid state transition, or in-flight Idempotency-Key
      return {
        status: 409,
        headers: details.retryAfter ? { 'Retry-After': String(details.retryAfter) } : {},
        body: { type: 'about:blank', title: 'Conflict', status: 409, detail: details.detail },
      };

    case 'PRECONDITION_FAILED': // `If-Match` ETag mismatch (RFC 9110)
      return {
        status: 412,
        headers: details.currentEtag ? { ETag: details.currentEtag } : {},
        body: { type: 'about:blank', title: 'Precondition Failed', status: 412, detail: details.detail },
      };

    case 'UNPROCESSABLE_CONTENT': // `Idempotency-Key` reused with different payload / semantic error
      return {
        status: 422,
        body: { type: 'about:blank', title: 'Unprocessable Content', status: 422, detail: details.detail },
      };

    case 'PRECONDITION_REQUIRED': // Required `If-Match` header omitted (RFC 6585)
      return {
        status: 428,
        body: { type: 'about:blank', title: 'Precondition Required', status: 428, detail: 'If-Match header is required' },
      };

    case 'RATE_LIMITED': // Rate limit exceeded (+ Retry-After)
      return {
        status: 429,
        headers: { 'Retry-After': String(details.retryAfter ?? 60) },
        body: { type: 'about:blank', title: 'Too Many Requests', status: 429, detail: 'Rate limit exceeded' },
      };

    default:
      throw new Error(`Unknown conflict kind: ${kind}`);
  }
}

export async function updateResourceWithEtag({ db, id, ifMatchHeader, body }) {
  if (!ifMatchHeader) {
    return conflictResponse('PRECONDITION_REQUIRED');
  }
  const expectedVersion = Number(ifMatchHeader.replace(/^W\/"|"$/g, ''));
  const updated = await db.queryOne(
    'UPDATE docs SET body = $3, version = version + 1 WHERE id = $1 AND version = $2 RETURNING id, body, version',
    [id, expectedVersion, body],
  );
  if (updated) {
    return { status: 200, headers: { ETag: `"${updated.version}"` }, body: updated };
  }
  const current = await db.queryOne('SELECT version FROM docs WHERE id = $1', [id]);
  if (!current) return { status: 404, body: { title: 'Not Found', status: 404 } };

  return conflictResponse('PRECONDITION_FAILED', {
    currentEtag: `"${current.version}"`,
    detail: `Expected version ${expectedVersion}, current is ${current.version}`,
  });
}
```

### Step-by-Step Explanation
1. **`428 Precondition Required`**: Checked first at the HTTP boundary when an endpoint requires `If-Match` to prevent lost updates.
2. **`412 Precondition Failed`**: Returned when `If-Match` is present but does not match the current `ETag` (`version`), distinguishing "resource missing (`404`)" from "stale `ETag` (`412`)".
3. **`409 Conflict`**: Reserved for body-level `version` mismatches, invalid state-machine transitions (e.g., cancelling a `SHIPPED` order), or an in-flight `Idempotency-Key`.
4. **`422 Unprocessable Content`**: Returned when an `Idempotency-Key` is reused with a different `request_hash` or when syntactically valid JSON violates semantic rules.
5. **`429 Too Many Requests`**: Always includes `Retry-After` (in seconds) so compliant clients back off cleanly.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Server
    participant DB as SQL DB

    C->>A: PUT /docs/42 (no If-Match)
    A-->>C: 428 Precondition Required
    C->>A: GET /docs/42
    A->>DB: SELECT body, version FROM docs WHERE id=42
    A-->>C: 200 OK (ETag: "3")
    Note over DB: Another writer bumps version to 4
    C->>A: PUT /docs/42 (If-Match: "3")
    A->>DB: UPDATE docs SET ... WHERE id=42 AND version=3 -> 0 rows
    A->>DB: SELECT version FROM docs WHERE id=42 -> 4
    A-->>C: 412 Precondition Failed (ETag: "4")
```

## 7. Data Model & Constraints Required
```sql
-- Resource table supporting ETag / version conflict detection
CREATE TABLE docs (
    id UUID PRIMARY KEY,
    body TEXT NOT NULL,
    version BIGINT NOT NULL DEFAULT 1
);

-- State-transition guard example (409 on invalid transition)
CREATE TABLE orders (
    id UUID PRIMARY KEY,
    status TEXT NOT NULL CHECK (status IN ('PENDING', 'PAID', 'SHIPPED', 'CANCELLED'))
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Returning `400` for everything):**
| Step | Condition | Naive Status | Client Interpretation | Outcome |
| :--- | :--- | :---: | :--- | :--- |
| 1 | Missing `If-Match` | `400` | Thinks JSON body is invalid | Cannot auto-recover |
| 2 | Stale `If-Match` | `400` | Does not know resource changed | **Silent overwrite or stuck UI** |

**Fixed (RFC-aligned Conflict Statuses):**
| Step | Condition | Fixed Status | Client Interpretation | Outcome |
| :--- | :--- | :---: | :--- | :--- |
| 1 | Missing `If-Match` | `428` | Fetches latest `ETag` first | Safe conditional write |
| 2 | Stale `If-Match` | `412` | Shows Reload vs Overwrite UX | Zero lost updates |

## 9. Round Trips, Locks & Consistency Level
- **Happy path:** 1 SQL round trip (`UPDATE ... WHERE id = $1 AND version = $2 RETURNING ...`).
- **Conflict path:** 1 `UPDATE` (`0` rows) + 1 `SELECT` to distinguish `404` from `412`/`409`.
- **Consistency:** Optimistic CAS with zero long-held locks.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Weak vs Strong ETags (`W/"3"` vs `"3"`)** | Some proxies/CDNs weaken ETags on gzip compression | Strip `W/` when parsing `If-Match` for JSON APIs, or use strong ETags for version numbers. |
| **Missing `Access-Control-Expose-Headers: ETag`** | Browser `fetch()` cannot read `ETag` on cross-origin responses | Configure CORS to expose `ETag` and `Retry-After`. |
| **`409` vs `412` confusion** | Client sends `If-Match` and receives `409` | Follow RFC 9110: header precondition failure -> `412`; body/state conflict -> `409`. |

## 11. Security & Privacy Notes
- **Tenant-scoped `404` vs `409`/`412`:** Never return `409` or `412` for a resource belonging to another tenant; return `404` so existence is not leaked.
- **Rate-limit headers:** Include `Retry-After` on `429`, and avoid leaking internal Redis bucket keys in error bodies.

## 12. Datastore Variants
| Layer / Store | Conflict Signal | HTTP Mapping |
| :--- | :--- | :--- |
| **PostgreSQL / MySQL / SQLite** | `UPDATE ... WHERE version = :v` returns `0` rows (and row exists) | `412` (if `If-Match` used) or `409` (if body `version` / state transition) |
| **PostgreSQL `UNIQUE` violation (`23505`)** | Duplicate natural key or in-flight `idempotency_keys` | `409 Conflict` |
| **Redis Rate Limiter** | Token bucket / sliding window count `<= 0` | `429 Too Many Requests` + `Retry-After` |
| **DynamoDB** | `ConditionalCheckFailedException` on `version = :v` | `412` or `409` |
| **Client UI** | Receives `409` / `412` | Roll back optimistic update and prompt Reload vs Overwrite |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Omitted `If-Match` | `PUT /docs/1` without `If-Match` | `428 Precondition Required` |
| Stale `If-Match` | `PUT /docs/1` with `If-Match: "1"` when DB is at `2` | `412 Precondition Failed` with `ETag: "2"` |
| Invalid state transition | `POST /orders/1/cancel` when status is `SHIPPED` | `409 Conflict` |
| Idempotency payload mismatch | Reuse `Idempotency-Key` with altered amount | `422 Unprocessable Content` |
| Burst above quota | Exceed 60 req/min limit | `429 Too Many Requests` with `Retry-After` header |

## 14. When NOT to Use It
- **Append-only `POST` collections:** Creating a brand-new resource without a client-supplied ID does not use `If-Match` (`428`/`412`), though it still uses `Idempotency-Key` (`409`/`422`).

## 15. Related Patterns
- [Status Code Decision Table](../api-patterns/00-foundations/04-status-code-decision-table.md)
- [CRUD with Conflict Semantics](../api-patterns/01-resources/00-crud-with-conflict-semantics.md)
- [ETags and Conditional Requests](../api-patterns/01-resources/08-etags-and-conditional-requests.md)
- [Conflict Handling 409/412 UI](../frontend/02-mutations/02-conflict-handling-409-412-ui.md)
- [Idempotency Checklist](./01-idempotency-checklist.md)

## 16. Interview Questions
<details>
<summary>1. When should an API return `412 Precondition Failed` instead of `409 Conflict`?</summary>
Return `412 Precondition Failed` when the client supplied an HTTP conditional header (`If-Match` or `If-Unmodified-Since`) that evaluated to false against the current resource state (RFC 9110). Return `409 Conflict` when the conflict stems from the request body or domain state (e.g., stale `version` field in JSON, invalid state transition, or an in-flight `Idempotency-Key`).
</details>

<details>
<summary>2. Why does RFC 6585 define `428 Precondition Required` instead of reusing `400 Bad Request`?</summary>
`428` specifically tells the client that the server requires conditional writes (`If-Match`) to prevent the lost-update problem, whereas `400` indicates malformed syntax. Automated clients can respond to `428` by fetching the resource's `ETag` and retrying with `If-Match`.
</details>

<details>
<summary>3. Why should `429 Too Many Requests` always include a `Retry-After` header?</summary>
Without `Retry-After`, rate-limited clients either give up immediately or retry in tight loops that worsen the overload. `Retry-After` communicates the exact backoff window in seconds.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: State-transition guard returning 409</summary>
Write a one-hit SQL query and JS handler to cancel an order only if its current status is `'PENDING'` or `'PAID'`, returning `409` if it is already `'SHIPPED'`.

```js
const row = await db.queryOne(
  "UPDATE orders SET status = 'CANCELLED' WHERE id = $1 AND status IN ('PENDING', 'PAID') RETURNING *",
  [orderId],
);
if (!row) return conflictResponse('CONFLICT', { detail: 'Order cannot be cancelled in its current state' });
```
</details>

## 18. Summary
- `409 Conflict`: Stale `version`, invalid state transition, or in-flight `Idempotency-Key`.
- `412 Precondition Failed`: `If-Match` ETag mismatch.
- `422 Unprocessable Content`: `Idempotency-Key` payload mismatch or semantic validation error.
- `428 Precondition Required`: Required `If-Match` omitted; `429 Too Many Requests`: Rate limit exceeded (+ `Retry-After`).

## 19. Further Reading
- [RFC 9110: HTTP Semantics — 409, 412, 422](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 6585: Additional HTTP Status Codes — 428, 429](https://www.rfc-editor.org/rfc/rfc6585.html)

---

**Navigation:** [Previous: Auth Flow Checklist](./04-auth-flow-checklist.md) | [Section Index](./README.md) | [Next: Queue & Cache Decision Table](./06-queue-and-cache-decision-table.md)
