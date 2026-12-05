# Error Contract and Problem Details (RFC 9457)

> **Intent:** Standardize all HTTP error responses using `application/problem+json` (RFC 9457, superseding RFC 7807) with machine-readable `type` URIs, `traceId` correlation, and zero leaked SQL errors or stack traces.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Both |
| **Prerequisites** | [Layers and Interfaces](./00-layers-and-interfaces.md), [Request Validation Boundary](./01-request-validation-boundary.md) |
| **Datastores** | Stateless (HTTP error boundary; logs correlated via `traceId`) |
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
In many APIs, every endpoint invents its own error JSON shape:
- `/login` returns `{ "error": "Invalid credentials" }`
- `/orders` returns `{ "message": "Out of stock", "code": 409 }`
- Unhandled DB exceptions return Express's default HTML stack trace or `{ "err": "pq: duplicate key value violates unique constraint \"orders_pkey\"" }`.

Frontend and SDK clients cannot reliably parse errors, retry logic breaks because `code` means different things on different endpoints, and attackers harvest table/column names and internal file paths from raw stack traces.

## 2. The Naive Approach (and Why It Fails)
```js
// Naive: Inconsistent error shapes + raw DB/stack trace leakage
export async function createOrderHandler(req, res, db) {
  try {
    const order = await db.query("INSERT INTO orders ...");
    return res.status(201).json(order);
  } catch (err) {
    // BUG 1: Leaks raw SQL constraint names, table schema, or stack traces!
    // BUG 2: Returns 500 for everything or inconsistent { error } vs { message }
    return res.status(500).json({
      error: err.message,
      stack: err.stack,
    });
  }
}
```
**Why it fails:**
1. **Information disclosure:** `err.message` exposes `duplicate key value violates unique constraint "uq_users_email"` or `connect ECONNREFUSED 10.0.4.12:5432`, aiding attackers.
2. **Unparseable by clients:** Clients cannot distinguish `insufficient-stock` from `payment-declined` without fragile substring matching on human-readable English strings.
3. **No support correlation:** Without a `traceId` in the response, support engineers cannot grep logs when a user reports `"Something went wrong"`.

## 3. Forces and Constraints
- **Standardized Wire Format:** Use RFC 9457 (`Content-Type: application/problem+json`) so HTTP clients, API gateways, and OpenAPI tools understand errors uniformly.
- **Machine-Readable `type` URI:** Clients switch on `type` (e.g., `https://api.example.com/errors/insufficient-stock`), never on `title` or `detail`, allowing copyedits without breaking integrations.
- **Sanitization Boundary:** Internal infrastructure errors (`ECONNREFUSED`, SQL `23505`, unhandled `TypeError`) must be logged server-side with full stack traces and `traceId`, while the HTTP response returns a safe, generic `detail` + the same `traceId`.
- **Single Global Error Mapper:** Controllers and validation middleware produce structured domain/validation errors; one central serializer formats all `4xx`/`5xx` responses consistently.

## 4. The Pattern
Return `Content-Type: application/problem+json` (RFC 9457, superseding RFC 7807) for every error response, containing:
- `type`: Stable URI identifying the error category (e.g., `https://api.example.com/errors/insufficient-stock`).
- `title`: Short, human-readable summary of the problem type (constant per `type`).
- `status`: HTTP status code matching the response status (`409`).
- `detail`: Safe, occurrence-specific explanation (`"SKU-123 has 2 units available, 5 requested."`).
- `instance`: Request path or correlation resource URI (`"/orders/req-99a"`).
- `traceId`: Distributed trace/correlation ID for log lookup (`"4bf92f3577b34da6a3ce929d0e0e4736"`).
- Optional extension members (e.g., `errors: [{ field, message }]` for `422` validation failures).

```mermaid
flowchart LR
    Outcome["Domain Error / Validation Error / Unexpected Exception"] --> Mapper["Central ProblemDetails Mapper"]
    Mapper -->|"Known 4xx"| Safe4xx["Build RFC 9457 JSON (type, title, status, detail, instance, traceId)"]
    Mapper -->|"Unknown 5xx"| Log["Log Full Stack + SQL Error + traceId (Server Only)"]
    Log --> Safe5xx["Build Generic 500 Problem Details (No Stack / No SQL)"]
    Safe4xx --> Resp["HTTP Response (Content-Type: application/problem+json)"]
    Safe5xx --> Resp
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
RECORD ProblemDetails
    type     : URI
    title    : String
    status   : Integer
    detail   : String
    instance : String
    traceId  : String
    errors   : Optional List<{ field, message }>
END RECORD

FUNCTION sendProblem(res, problem)
    res.setHeader("Content-Type", "application/problem+json")
    res.status(problem.status)
    res.sendJson(problem)
END FUNCTION

FUNCTION globalErrorHandler(err, req, res, logger)
    traceId = req.traceId
    IF err IS DomainOrValidationError THEN
        RETURN sendProblem(res, toProblemDetails(err, req.path, traceId))
    END IF

    logger.error({ traceId, path: req.path, errMessage: err.message, stack: err.stack })
    RETURN sendProblem(res, {
        type: "https://api.example.com/errors/internal-error",
        title: "Internal Server Error",
        status: 500,
        detail: "An unexpected error occurred. Reference traceId when contacting support.",
        instance: req.path,
        traceId: traceId
    })
END FUNCTION
```

### Clean JavaScript Implementation
```js
const ERROR_CATALOG = {
  INSUFFICIENT_STOCK: {
    type: "https://api.example.com/errors/insufficient-stock",
    title: "Insufficient inventory",
    status: 409,
  },
  VALIDATION_FAILED: {
    type: "https://api.example.com/errors/validation-failed",
    title: "Request validation failed",
    status: 422,
  },
  NOT_FOUND: {
    type: "https://api.example.com/errors/resource-not-found",
    title: "Resource not found",
    status: 404,
  },
};

export function buildProblemDetails({ code, detail, instance, traceId, errors }) {
  const entry = ERROR_CATALOG[code] ?? {
    type: "https://api.example.com/errors/internal-error",
    title: "Internal Server Error",
    status: 500,
  };

  const body = {
    type: entry.type,
    title: entry.title,
    status: entry.status,
    detail,
    instance,
    traceId,
  };

  if (Array.isArray(errors) && errors.length > 0) {
    body.errors = errors;
  }
  return body;
}

export function writeProblemResponse(res, problem) {
  res.setHeader("Content-Type", "application/problem+json; charset=utf-8");
  return res.status(problem.status).json(problem);
}

/**
 * Central Express/HTTP error-handling middleware.
 * Never leaks raw SQL errors or stack traces in `detail`.
 */
export function makeProblemErrorMiddleware(logger) {
  return function problemErrorMiddleware(err, req, res, _next) {
    const traceId = req.traceId ?? "unknown";
    const instance = req.originalUrl ?? req.url;

    if (err && err.isDomainError === true) {
      const problem = buildProblemDetails({
        code: err.code,
        detail: err.safeDetail,
        instance,
        traceId,
        errors: err.errors,
      });
      return writeProblemResponse(res, problem);
    }

    // Unexpected infrastructure / SQL / programmer error: log full details internally only
    logger.error("Unhandled request error", {
      traceId,
      instance,
      errorName: err?.name,
      errorMessage: err?.message,
      stack: err?.stack,
    });

    const fallback = buildProblemDetails({
      code: "INTERNAL_ERROR",
      detail: "An unexpected error occurred. Please retry or quote traceId to support.",
      instance,
      traceId,
    });
    return writeProblemResponse(res, fallback);
  };
}
```

### Step-by-Step Explanation
1. **Central `ERROR_CATALOG`:** Maps internal domain codes (`INSUFFICIENT_STOCK`) to stable RFC 9457 `type` URIs, constant `title` strings, and HTTP `status` codes (`409`).
2. **`buildProblemDetails`:** Assembles the standard 6 fields (`type`, `title`, `status`, `detail`, `instance`, `traceId`) plus optional `errors[]` extension for field-level `422` validation errors.
3. **`Content-Type: application/problem+json`:** `writeProblemResponse` explicitly sets the RFC 9457 media type rather than generic `application/json`.
4. **Sanitized `500` Fallback:** If an unexpected SQL exception (`err.isDomainError !== true`) reaches `problemErrorMiddleware`, full details (`err.message`, `err.stack`) go *only* to `logger.error` with `traceId`, while the client receives a safe generic message and the matching `traceId`.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as Controller
    participant Svc as OrderService
    participant ErrMW as ProblemErrorMiddleware
    participant Log as Structured Logger

    C->>Ctrl: POST /orders/req-99a { sku: "SKU-123", qty: 5 }
    Ctrl->>Svc: placeOrder(...)
    Svc-->>Ctrl: { ok: false, code: "INSUFFICIENT_STOCK", detail: "SKU-123 has 2 units available, 5 requested." }
    Ctrl->>ErrMW: next(DomainError)
    ErrMW->>ErrMW: buildProblemDetails(409, traceId)
    ErrMW-->>C: 409 Conflict (application/problem+json)

    Note over C,Log: --- Contrast: Unexpected SQL Crash ---
    C->>Ctrl: POST /orders/req-99b
    Ctrl->>Svc: placeOrder(...)
    Svc--xErrMW: Throws PostgresError("ECONNREFUSED 10.0.4.12:5432")
    ErrMW->>Log: error({ traceId, stack, message })
    ErrMW-->>C: 500 Internal Server Error (safe detail + traceId, zero SQL)
```

## 7. Data Model & Constraints Required
RFC 9457 is a wire contract, not a database table. Example serialized response:
```text
HTTP/1.1 409 Conflict
Content-Type: application/problem+json; charset=utf-8

{
  "type": "https://api.example.com/errors/insufficient-stock",
  "title": "Insufficient inventory",
  "status": 409,
  "detail": "SKU-123 has 2 units available, 5 requested.",
  "instance": "/orders/req-99a",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Ad-Hoc `res.status(500).json({ error: err.message, stack })`):**
| Step | Failure | Server Response | Client Impact | Security Impact |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Insufficient stock | `{ "err": "Not enough SKU-123" }` (`400`) | Client checks string `"Not enough"` (fragile) | Minor |
| 2 | Postgres unique/syntax error | `{ "error": "pq: column \"secret_col\" ...", "stack": "at /app/src/..." }` (`500`) | Unhandled crash | Leaks DB schema + server paths! |

**Fixed (RFC 9457 Problem Details):**
| Step | Failure | Server Response | Client Impact | Security Impact |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Insufficient stock | `application/problem+json`, `status: 409`, `type: ".../insufficient-stock"` | Client switches on `type` URI reliably | Safe domain detail only |
| 2 | Postgres unique/syntax error | `application/problem+json`, `status: 500`, generic `detail` + `traceId` | Client shows friendly retry + `traceId` | Zero SQL/stack leakage |

## 9. Round Trips, Locks & Consistency Level
- **Round trips:** 0 DB round trips; error serialization is pure in-memory JSON formatting.
- **Locking / Isolation:** None.
- **Consistency:** Every endpoint, gateway, and validation layer emits the exact same JSON schema.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **`JSON.parse` syntax error in body parser** | Express/Fastify throws `SyntaxError` before reaching controllers. | Register `problemErrorMiddleware` *after* body-parser so malformed JSON returns `400` `application/problem+json`, not HTML. |
| **Status mismatch** | HTTP status header says `400` while JSON `"status"` says `409`. | Set `res.status(problem.status)` directly from `problem.status`. |
| **Circular reference in `err`** | Custom logger or serializer crashes on `JSON.stringify(err)`. | Extract primitive fields (`err.name`, `err.message`, `err.stack`) rather than serializing raw `err` objects. |
| **Missing `traceId` on early auth failure** | Auth middleware rejects before trace middleware runs. | Mount correlation/trace-ID middleware as the *very first* middleware in the chain. |

## 11. Security & Privacy Notes
- **Never include raw SQL errors, constraint names, connection strings, or stack traces** in `detail` (even in staging if exposed publicly; keep them in structured server logs).
- **Avoid user enumeration in auth errors:** Login failures should return a uniform `401` Problem Details (`"Invalid email or password"`) rather than distinguishing `"User not found"` vs `"Wrong password"`.
- **PII in `instance`:** Avoid putting email addresses or tokens in URL query strings, because `instance` echoes the request path.

## 12. Datastore Variants
| Datastore / Layer | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Map `err.code` (`23505`, `23503`, `22P02`) inside Repository Adapter to typed Domain errors | Never forward `err.detail` from `pg`—it contains conflicting key values! |
| **MySQL** | Map `err.errno` (`1062` duplicate, `1452` FK) inside Repository Adapter | Translate to domain error before leaving Repository. |
| **SQLite** | Map `SQLITE_CONSTRAINT_UNIQUE` / `SQLITE_BUSY` inside Repository Adapter | Return `503` Problem Details with `Retry-After` on `SQLITE_BUSY` exhaustion. |
| **Redis** | Catch `ECONNREFUSED` / `READONLY` in gateway/cache adapter | Degrade gracefully on cache misses; return `503` Problem Details if rate-limiter/session store is fail-closed. |
| **MongoDB / DynamoDB** | Map `E11000` / `ConditionalCheckFailedException` to `409` Problem Details | Strip raw `keyValue` or condition expressions from client-facing `detail`. |
| **Client State (Frontend)** | Parse `Content-Type` for `application/problem+json` and dispatch UI by `problem.type` | Fall back gracefully if a reverse proxy (Nginx/Cloudflare) returns HTML `502`/`504`. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Domain conflict (`409`) | Trigger `INSUFFICIENT_STOCK` | `Content-Type: application/problem+json`, `status: 409`, `type`, `title`, `detail`, `instance`, `traceId` all present. |
| Validation failure (`422`) | Send invalid payload | `status: 422`, `errors: [{ field, message }]` included. |
| Unhandled DB error (`500`) | Mock `pool.query` to throw `new Error("relation \"users\" does not exist")` | `status: 500`, `detail` does NOT contain `"relation"` or `"users"`, `logger.error` received full stack + `traceId`. |

## 14. When NOT to Use It
- **GraphQL endpoints:** GraphQL uses HTTP `200` with a top-level `errors[]` array per the GraphQL spec (though `extensions` can mirror `type` and `traceId`).
- **gRPC / binary protocols:** gRPC uses `google.rpc.Status` and rich error details instead of HTTP Problem Details.

## 15. Related Patterns
- [Status Code Decision Table](./04-status-code-decision-table.md)
- [Request Validation Boundary](./01-request-validation-boundary.md)
- [Request Context and Correlation IDs](../03-cross-cutting/04-request-context-and-correlation-ids.md)

## 16. Interview Questions
<details>
<summary>1. Why does RFC 9457 use a `type` URI instead of an integer error code like `10042`?</summary>
URIs are globally namespaced and collision-free across microservices without a central registry, and they can optionally resolve to human-readable documentation explaining how to fix the error.
</details>

<details>
<summary>2. What changed between RFC 7807 and RFC 9457?</summary>
RFC 9457 (published July 2023) obsoletes RFC 7807. It clarifies that `type` defaults to `"about:blank"` when omitted, permits multiple `type` values/registries more cleanly, and refines guidance on `status` and extension members while keeping the exact same `application/problem+json` wire format.
</details>

<details>
<summary>3. How do you debug a `500` error in production if stack traces are stripped from the HTTP response?</summary>
Include a `traceId` (from OpenTelemetry or your request-ID middleware) in both the structured server log and the Problem Details JSON body. The user or frontend reports the `traceId`, and engineers look up the exact stack trace in centralized logs in seconds.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Map PostgreSQL `23505` (unique violation) safely without leaking `err.detail`</summary>

```js
export function mapPgErrorToDomain(err) {
  if (err?.code === "23505") {
    return { isDomainError: true, code: "RESOURCE_CONFLICT", safeDetail: "A conflicting record already exists." };
  }
  return err; // Let global middleware log and return sanitized 500
}
```
</details>

## 18. Summary
- Use **`Content-Type: application/problem+json`** (RFC 9457) for all HTTP error responses.
- Always include `type`, `title`, `status`, `detail`, `instance`, and `traceId`.
- **Never expose raw SQL errors, constraint names, or stack traces** in `detail`—log them server-side keyed by `traceId`.
- Clients should branch on `type` URIs, not human-readable `title` or `detail` strings.

## 19. Further Reading
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)

---

**Navigation:** [Previous: DTO vs Domain vs Persistence Models](./02-dto-vs-domain-vs-persistence-models.md) | [Section Index](./README.md) | [Next: Status Code Decision Table](./04-status-code-decision-table.md)
