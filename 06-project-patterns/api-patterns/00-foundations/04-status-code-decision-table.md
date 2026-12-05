# Status Code Decision Table

> **Intent:** Provide a deterministic HTTP status-code decision tree so controllers map every success, async acceptance, validation failure, auth denial, concurrency conflict, precondition failure, and rate limit consistently.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Both |
| **Prerequisites** | [Layers and Interfaces](./00-layers-and-interfaces.md), [Error Contract and Problem Details](./03-error-contract-and-problem-details.md) |
| **Datastores** | Stateless (HTTP transport mapping over SQL/Redis domain outcomes) |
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
Without a shared status-code decision table, teams end up with contradictory HTTP semantics across endpoints:
- One team returns `400` for an expired JWT, another returns `403`, and a third returns `401`—breaking frontend token-refresh interceptors.
- Optimistic-locking version conflicts return `500` or `400` instead of `409` or `412`, causing SDKs to treat a retryable conflict as a fatal bug.
- Long-running CSV exports return `200 OK` before the job finishes (or hold the HTTP socket open for 90 seconds until Cloudflare drops it with `524`).

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: Ad-hoc status codes everywhere
export async function updateDocumentHandler(req, res, service) {
  if (!req.user) return res.status(403).json({ error: "Login required" }); // BUG: 403 instead of 401!
  const result = await service.update(req.params.id, req.body);

  if (!result.ok) {
    // BUG: Collapses stale version, missing If-Match, and validation into 400!
    return res.status(400).json({ error: result.reason });
  }
  return res.status(200).json(result.doc);
}
```
**Why it fails:**
1. **`403` instead of `401`:** Client auth middleware only triggers refresh-token flow on `401 Unauthorized`; returning `403` logs the user out unnecessarily.
2. **Everything-is-`400`:** Collapsing `409 Conflict`, `412 Precondition Failed`, `422 Unprocessable Content`, and `429 Too Many Requests` into `400` prevents clients from knowing whether to refresh state, fix form fields, or back off and retry.

## 3. Forces and Constraints
- **Client Retryability Semantics:** Clients, proxies, and SDKs rely on HTTP status codes to decide behavior:
  - `401` -> refresh credentials / re-authenticate.
  - `409` / `412` -> re-fetch latest version/ETag and retry.
  - `429` / `503` -> honor `Retry-After` and back off.
  - `400` / `422` -> do *not* retry without changing the request.
- **Anti-Enumeration Uniformity:** Auth/password-reset endpoints may intentionally return `202 Accepted` regardless of whether an email exists.
- **RFC Compliance:** Follow RFC 9110 (HTTP Semantics), RFC 6585 (`428 Precondition Required`, `429 Too Many Requests`), and RFC 9457 (Problem Details).

## 4. The Pattern
Use a canonical **Status Code Decision Table** inside the Controller layer to map every domain/infrastructure outcome to its exact HTTP status code and required headers (`Location`, `Retry-After`, `ETag`, `WWW-Authenticate`):

| Status | Meaning | When to Return | Required / Recommended Headers |
| :---: | :--- | :--- | :--- |
| `200 OK` | Synchronous success | Read, update, or action returning a representation | `ETag` (if versioned) |
| `201 Created` | Resource created | `POST` creating a new persisted resource | `Location: /resources/<id>`, `ETag` |
| `202 Accepted` | Queued for async work | Exports, video transcoding, uniform signup/password reset | `Location: /jobs/<jobId>`, `Retry-After` |
| `204 No Content` | Success with empty body | `DELETE` or state-change command returning no payload | `ETag` (if applicable) |
| `400 Bad Request` | Malformed syntax | Unparseable JSON, invalid UTF-8, invalid URL encoding | `Content-Type: application/problem+json` |
| `401 Unauthorized` | Unauthenticated | Missing, malformed, or expired auth token | `WWW-Authenticate: Bearer` |
| `403 Forbidden` | Insufficient permissions | Valid identity, but lacks role/scope or needs step-up MFA | `Content-Type: application/problem+json` |
| `404 Not Found` | Resource absent | Non-existent ID (or hidden cross-tenant resource) | `Content-Type: application/problem+json` |
| `409 Conflict` | State/version/in-flight conflict | Stale `version`, invalid state transition, in-flight `Idempotency-Key` | `Content-Type: application/problem+json` |
| `412 Precondition Failed` | Conditional header mismatch | `If-Match` ETag does not match current resource version | `ETag` (current) |
| `422 Unprocessable Content` | Semantic/validation error | Valid JSON, but invalid field bounds/enum or `Idempotency-Key` payload mismatch | `Content-Type: application/problem+json` |
| `428 Precondition Required` | Missing required precondition | Mutation requires `If-Match` header (RFC 6585) and client omitted it | `Content-Type: application/problem+json` |
| `429 Too Many Requests` | Rate limit / quota exceeded | Per-key, per-IP, or per-tenant limit hit | `Retry-After: <seconds>` |

```mermaid
flowchart TD
    Req["Incoming Request"] --> Auth{"Authenticated?"}
    Auth -->|"Missing / Expired"| S401["401 Unauthorized"]
    Auth -->|"Yes"| Authz{"Authorized?"}
    Authz -->|"No"| S403["403 Forbidden"]
    Authz -->|"Yes"| Rate{"Within Rate Limit?"}
    Rate -->|"No"| S429["429 + Retry-After"]
    Rate -->|"Yes"| Syntax{"Valid JSON Syntax?"}
    Syntax -->|"No"| S400["400 Bad Request"]
    Syntax -->|"Yes"| Schema{"Valid Schema & Semantics?"}
    Schema -->|"No"| S422["422 Unprocessable Content"]
    Schema -->|"Yes"| Precond{"If-Match Check"}
    Precond -->|"Missing Required"| S428["428 Precondition Required"]
    Precond -->|"ETag Mismatch"| S412["412 Precondition Failed"]
    Precond -->|"OK"| Domain{"Domain Outcome"}
    Domain -->|"Version / State / In-Flight Conflict"| S409["409 Conflict"]
    Domain -->|"Queued Async"| S202["202 Accepted + Location"]
    Domain -->|"Created"| S201["201 Created + Location"]
    Domain -->|"Updated / Read"| S200["200 OK / 204 No Content"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION mapDomainOutcomeToHttp(outcome) -> { status, headers, body }
    SWITCH outcome.type
        CASE "READ_OK":             RETURN { status: 200, headers: { ETag: outcome.etag }, body: outcome.dto }
        CASE "CREATED":             RETURN { status: 201, headers: { Location: outcome.uri, ETag: outcome.etag }, body: outcome.dto }
        CASE "QUEUED_ASYNC":        RETURN { status: 202, headers: { Location: outcome.jobUri, "Retry-After": "2" }, body: outcome.jobDto }
        CASE "DELETED":             RETURN { status: 204, headers: {}, body: NULL }
        CASE "SYNTAX_ERROR":        RETURN problem(400, outcome)
        CASE "UNAUTHENTICATED":     RETURN problem(401, outcome, { "WWW-Authenticate": "Bearer" })
        CASE "FORBIDDEN":           RETURN problem(403, outcome)
        CASE "NOT_FOUND":           RETURN problem(404, outcome)
        CASE "CONFLICT":            RETURN problem(409, outcome)
        CASE "ETAG_MISMATCH":       RETURN problem(412, outcome)
        CASE "VALIDATION_ERROR":    RETURN problem(422, outcome)
        CASE "PRECONDITION_MISSING":RETURN problem(428, outcome)
        CASE "RATE_LIMITED":        RETURN problem(429, outcome, { "Retry-After": outcome.retryAfterSec })
    END SWITCH
END FUNCTION
```

### Clean JavaScript Implementation
```js
const OUTCOME_STATUS_MAP = Object.freeze({
  OK: 200,
  CREATED: 201,
  QUEUED: 202,
  NO_CONTENT: 204,
  SYNTAX_ERROR: 400,
  UNAUTHENTICATED: 401,
  FORBIDDEN: 403,
  NOT_FOUND: 404,
  CONFLICT: 409,
  PRECONDITION_FAILED: 412,
  VALIDATION_FAILED: 422,
  PRECONDITION_REQUIRED: 428,
  RATE_LIMITED: 429,
});

/**
 * Deterministic controller response mapper.
 * Keeps HTTP status & header rules in one testable place.
 */
export function sendOutcome(res, outcome, { instance, traceId }) {
  const status = OUTCOME_STATUS_MAP[outcome.kind] ?? 500;

  if (outcome.headers) {
    for (const [name, value] of Object.entries(outcome.headers)) {
      res.setHeader(name, String(value));
    }
  }

  if (status === 204) {
    return res.status(204).end();
  }

  if (status >= 200 && status < 300) {
    return res.status(status).json(outcome.body);
  }

  res.setHeader("Content-Type", "application/problem+json; charset=utf-8");
  return res.status(status).json({
    type: outcome.type ?? "https://api.example.com/errors/request-failed",
    title: outcome.title ?? "Request failed",
    status,
    detail: outcome.detail,
    instance,
    traceId,
    ...(outcome.errors ? { errors: outcome.errors } : {}),
  });
}
```

### Step-by-Step Explanation
1. **Frozen `OUTCOME_STATUS_MAP`:** Centralizes the mapping from domain/middleware outcome kinds (`CREATED`, `QUEUED`, `CONFLICT`, `PRECONDITION_REQUIRED`, `RATE_LIMITED`) to exact HTTP status codes.
2. **Protocol Headers:** Supports passing required headers like `Location` (for `201` and `202`), `Retry-After` (for `202` and `429`), `ETag` (for `200`/`201`/`412`), and `WWW-Authenticate` (for `401`).
3. **`204 No Content` Handling:** Explicitly calls `.end()` without a JSON body because RFC 9110 forbids a message body in `204` responses.
4. **RFC 9457 Error Formatting:** Any `4xx`/`5xx` outcome automatically sets `Content-Type: application/problem+json` and includes `type`, `title`, `status`, `detail`, `instance`, and `traceId`.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as Controller
    participant Svc as DocumentService

    C->>Ctrl: PATCH /docs/d1 (no If-Match header)
    Ctrl->>Ctrl: Check If-Match required -> missing
    Ctrl-->>C: 428 Precondition Required (RFC 6585)

    C->>Ctrl: PATCH /docs/d1 (If-Match: "v1")
    Ctrl->>Svc: updateDoc("d1", expectedTag="v1", body)
    Svc-->>Ctrl: { kind: "PRECONDITION_FAILED", detail: "Current ETag is v2" }
    Ctrl-->>C: 412 Precondition Failed

    C->>Ctrl: GET /docs/d1 -> receives ETag: "v2"
    C->>Ctrl: PATCH /docs/d1 (If-Match: "v2")
    Ctrl->>Svc: updateDoc("d1", expectedTag="v2", body)
    Svc-->>Ctrl: { kind: "OK", headers: { ETag: '"v3"' }, body: docDto }
    Ctrl-->>C: 200 OK + ETag: "v3"
```

## 7. Data Model & Constraints Required
No dedicated table is required, though optimistic locking and idempotency rely on columns/keys that directly drive `409`, `412`, and `422`:
```sql
-- Version column drives 409 Conflict / 412 Precondition Failed
ALTER TABLE documents ADD COLUMN version INTEGER NOT NULL DEFAULT 1;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Ad-Hoc Status Codes):**
| Step | Scenario | Naive Status | Client Behavior |
| :--- | :--- | :--- | :--- |
| 1 | Expired JWT | `403` | Client thinks user lacks permission, shows "Access Denied" instead of refreshing token. |
| 2 | Rate limit hit | `500` or `400` | Client retries immediately in a tight loop, worsening outage. |
| 3 | Idempotency-Key reused with different body | `409` or `200` (wrong!) | Client treats payload mismatch as transient conflict instead of client bug. |

**Fixed (Canonical Decision Table):**
| Step | Scenario | Fixed Status + Header | Client Behavior |
| :--- | :--- | :--- | :--- |
| 1 | Expired JWT | `401` + `WWW-Authenticate: Bearer` | Client refreshes token and retries seamlessly. |
| 2 | Rate limit hit | `429` + `Retry-After: 30` | Client pauses 30 seconds before retrying. |
| 3 | Idempotency-Key reused with different body | `422 Unprocessable Content` | Client fixes bug (must generate new `Idempotency-Key` for different payload). |

## 9. Round Trips, Locks & Consistency Level
- **Round trips:** 0 extra round trips; status mapping is a pure CPU lookup.
- **Locking / Isolation:** None.
- **Consistency:** Uniform status semantics across all microservices and endpoints.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Sending body with `204 No Content`** | HTTP proxies or `fetch` clients throw protocol errors. | Always call `res.status(204).end()` with zero payload. |
| **Returning `403` for cross-tenant `GET /orders/:id`** | Confirms to an attacker that `:id` exists in another tenant! | Return `404 Not Found` for cross-tenant resource IDs to prevent existence leakage. |
| **Returning `200` vs `202` on password reset** | Returning `200` when email exists and `404` when absent leaks registered emails. | Always return `202 Accepted` with a uniform message (`"If an account exists, an email was sent."`). |
| **`409` vs `412` confusion** | Both represent concurrency conflicts. | Use `412` specifically when an HTTP `If-Match` / `If-Unmodified-Since` precondition header failed; use `409` for body `version` conflicts, state-machine conflicts, or in-flight `Idempotency-Key`. |

## 11. Security & Privacy Notes
- **`401` vs `403`:** Never return `403` for unauthenticated requests, and never return `401` when a valid user lacks permissions (which causes infinite login/refresh loops).
- **Hide cross-tenant existence with `404`:** When tenant A requests tenant B's resource ID, return `404` (not `403`).
- **Uniform `202 Accepted` on signup/reset:** Prevents email-enumeration attacks.

## 12. Datastore Variants
| Source Signal | Mapped Status | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** (`23505` unique / `0` rows on `WHERE version=$1`) | `409` (or `412` if `If-Match`) | Distinguish unique-key conflict (`409`) from foreign-key missing parent (`422` or `404`). |
| **MySQL** (`1062` duplicate / `affectedRows === 0`) | `409` / `412` | Check whether row exists vs version mismatched if you need `404` vs `409`. |
| **SQLite** (`SQLITE_CONSTRAINT_UNIQUE`) | `409` | `SQLITE_BUSY` after retry exhaustion maps to `503 Service Unavailable` + `Retry-After`. |
| **Redis** (Rate-limiter `allowed === 0`) | `429` + `Retry-After` | Include `X-RateLimit-Remaining: 0` and `Retry-After` in seconds. |
| **DynamoDB** (`ConditionalCheckFailedException`) | `409` or `412` | Use `If-Match` -> `412`, body `version` -> `409`. |
| **MongoDB** (`matchedCount === 0` on versioned update) | `409` / `412` / `404` | Query existence or use `findOneAndUpdate` to separate `404` from `409`. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Missing `If-Match` on protected `PATCH` | Send `PATCH` without `If-Match` | `428 Precondition Required` |
| Stale `If-Match` | Send `If-Match: "v1"` when DB is `"v2"` | `412 Precondition Failed` |
| In-flight `Idempotency-Key` | Send concurrent duplicate request while first is running | `409 Conflict` |
| `Idempotency-Key` payload mismatch | Reuse key with different JSON body | `422 Unprocessable Content` |
| Rate limit exceeded | Exceed Redis bucket | `429 Too Many Requests` + `Retry-After` header |

## 14. When NOT to Use It
- **Non-HTTP transports (gRPC, Kafka consumers, WebSockets):** Map to gRPC `Status` codes (`ALREADY_EXISTS`, `FAILED_PRECONDITION`, `RESOURCE_EXHAUSTED`) or DLQ/ack semantics instead.

## 15. Related Patterns
- [Error Contract and Problem Details](./03-error-contract-and-problem-details.md)
- [CRUD with Conflict Semantics](../01-resources/00-crud-with-conflict-semantics.md)
- [Long-Running Operations with 202 and Polling](../01-resources/05-long-running-operations-with-202-and-polling.md)
- [ETags and Conditional Requests](../01-resources/08-etags-and-conditional-requests.md)

## 16. Interview Questions
<details>
<summary>1. When should you return `409 Conflict` vs `412 Precondition Failed` vs `428 Precondition Required`?</summary>
Return `428` (RFC 6585) when the endpoint requires a conditional header like `If-Match` and the client omitted it. Return `412` when the client provided `If-Match` and its ETag did not match the server's current ETag. Return `409` for application-level conflicts not expressed via HTTP precondition headers, such as a stale `version` field in the JSON body, an invalid state transition (`shipped -> cancelled`), or an in-flight `Idempotency-Key`.
</details>

<details>
<summary>2. Why does `Idempotency-Key` reuse with a different request body return `422` instead of `409`?</summary>
Reusing an `Idempotency-Key` with a *different* payload is a semantic client bug (the client failed to generate a fresh key for a new operation), so retrying will never succeed—`422` signals a non-retryable semantic error. By contrast, `409` is used when the *exact same* request arrives concurrently while the first is still in flight.
</details>

<details>
<summary>3. Why return `202 Accepted` for password reset even when the email is not registered?</summary>
Returning `202 Accepted` uniformly prevents attackers from probing `/password-reset` to enumerate which email addresses have accounts on your platform.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add `503 Service Unavailable` with `Retry-After` for circuit-breaker open state</summary>

```js
// Add to OUTCOME_STATUS_MAP:
// SERVICE_UNAVAILABLE: 503
// Return:
const outcome = {
  kind: "SERVICE_UNAVAILABLE",
  type: "https://api.example.com/errors/upstream-unavailable",
  title: "Service temporarily unavailable",
  detail: "Downstream payment provider is temporarily unavailable. Please retry.",
  headers: { "Retry-After": "15" },
};
```
</details>

## 18. Summary
- Use **`200`/`201`/`204`** for synchronous success, **`202 Accepted`** for async/uniform work.
- Separate **`400` (syntax)** from **`422` (semantic/validation/idempotency mismatch)**.
- Separate **`401` (unauthenticated)** from **`403` (unauthorized)**.
- Use **`409` (state/version/in-flight)**, **`412` (`If-Match` mismatch)**, **`428` (missing `If-Match`)**, and **`429` (`Retry-After`)** consistently.

## 19. Further Reading
- [RFC 9110: HTTP Semantics — Status Codes](https://www.rfc-editor.org/rfc/rfc9110#section-15)
- [RFC 6585: Additional HTTP Status Codes (428, 429)](https://www.rfc-editor.org/rfc/rfc6585)

---

**Navigation:** [Previous: Error Contract and Problem Details](./03-error-contract-and-problem-details.md) | [Section Index](./README.md) | [Next: —](—)
