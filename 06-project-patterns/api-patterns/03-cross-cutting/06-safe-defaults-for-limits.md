# Safe Defaults for Limits

> **Intent:** Enforce bounded defaults across every API surface: max request body size (`1 MB`), max upload size, max pagination `limit` (`100`), default HTTP/DB timeouts (`5s`), and rate limits.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner–Intermediate |
| **Area** | Backend / Resilience & Availability |
| **Prerequisites** | [Module Overview](./README.md), [Pagination Contract](../01-resources/01-pagination-contract.md), [Config and Secrets Boundaries](./05-config-and-secrets-boundaries.md) |
| **Datastores** | Primary SQL DB, Redis (Rate Limiting) |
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
An API without explicit upper bounds is one accidental client bug—or one malicious request—away from an outage. If `GET /orders?limit=1000000` is accepted without clamping, a single query allocates hundreds of megabytes of JSON and crashes the Node.js heap. If an HTTP body parser accepts unlimited payloads, a 500 MB JSON POST exhausts memory before validation even runs. If database queries and outbound HTTP calls have no default timeout (`5s`), a slow downstream or locked table holds connections open indefinitely until the entire connection pool starves.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Unbounded query limit, no body cap, no DB/HTTP timeouts, no rate limit
app.get('/orders', async (req, res) => {
  const limit = req.query.limit; // Could be undefined or 99999999!
  const { rows } = await db.query('SELECT * FROM orders LIMIT $1', [limit]);
  res.json(rows);
});

app.post('/webhooks/third-party', async (req, res) => {
  // No body size limit; outbound fetch has no AbortSignal timeout!
  const upstream = await fetch('https://partner.example.com/verify', {
    method: 'POST',
    body: JSON.stringify(req.body),
  });
  res.status(upstream.status).end();
});
```
**Why the naive approach breaks:**
- **Memory exhaustion (OOM):** `LIMIT NULL` in SQL returns *every row in the table*, and `limit=99999999` serializes gigabytes of JSON.
- **Connection pool starvation:** Without a `5000ms` DB statement timeout or outbound HTTP `AbortSignal.timeout(5000)`, hung sockets tie up worker threads and pool connections forever.
- **Denial of Service (DoS):** Without rate limits and a `1 MB` JSON body cap, a single client can saturate CPU, bandwidth, and database I/O.

## 3. Forces and Constraints
- **Bounded by Default:** Every resource-consuming knob (body size, upload size, pagination `limit`, DB query timeout, outbound HTTP timeout, rate limit) must have a safe, documented default.
- **Fail Early at the Edge:** Reject oversized bodies (`413 Payload Too Large`) and rate-limited callers (`429 Too Many Requests`) before touching the database.
- **Predictable Clamping vs Rejection:** For pagination `limit`, either clamp to `MAX_PAGE_LIMIT = 100` (with default `20`) or return `400 Bad Request` when `limit > 100`—never allow unbounded queries.
- **Timeouts Everywhere:** Set both HTTP server request/header timeouts, outbound `fetch` timeouts (`5s`), and DB `statement_timeout` (`5s`).

## 4. The Pattern
Apply a centralized `LIMITS` policy at the API edge, pagination parser, database pool, and outbound HTTP client so no request can allocate unbounded memory or hang indefinitely.

```mermaid
flowchart TD
    Req["Incoming Request"] --> Rate{"Rate Limit OK?"}
    Rate -->|No| R429["429 Too Many Requests + Retry-After"]
    Rate -->|Yes| Body{"Body <= 1 MB?"}
    Body -->|No| R413["413 Payload Too Large"]
    Body -->|Yes| Page["Clamp Pagination: default 20, max 100"]
    Page --> DB["DB Query (statement_timeout = 5000ms)"]
    DB --> HTTP["Outbound HTTP (AbortSignal.timeout(5000))"]
    HTTP --> Ok["Bounded Response"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
CONSTANTS:
  MAX_BODY_BYTES = 1 * 1024 * 1024      // 1 MB
  MAX_UPLOAD_BYTES = 25 * 1024 * 1024   // 25 MB (presigned direct upload)
  DEFAULT_PAGE_LIMIT = 20
  MAX_PAGE_LIMIT = 100
  DEFAULT_TIMEOUT_MS = 5000

function parsePageLimit(rawLimit):
  if rawLimit is missing: return DEFAULT_PAGE_LIMIT
  n = parseInteger(rawLimit)
  if n < 1: throw ValidationError("limit must be >= 1")
  return min(n, MAX_PAGE_LIMIT)

function queryWithTimeout(db, sql, params):
  return db.query(sql, params, { timeoutMs: DEFAULT_TIMEOUT_MS })
```

### Clean JavaScript Implementation
```js
export const SAFE_LIMITS = Object.freeze({
  MAX_BODY_BYTES: 1024 * 1024,          // 1 MB JSON/form body
  MAX_UPLOAD_BYTES: 25 * 1024 * 1024,   // 25 MB file upload cap
  DEFAULT_PAGE_LIMIT: 20,
  MAX_PAGE_LIMIT: 100,
  DEFAULT_HTTP_TIMEOUT_MS: 5000,
  DEFAULT_DB_TIMEOUT_MS: 5000,
  RATE_LIMIT_WINDOW_SEC: 60,
  RATE_LIMIT_MAX_REQUESTS: 120,
});

export function parsePaginationLimit(rawLimit) {
  if (rawLimit === undefined || rawLimit === null || rawLimit === '') {
    return SAFE_LIMITS.DEFAULT_PAGE_LIMIT;
  }
  const parsed = Number(rawLimit);
  if (!Number.isInteger(parsed) || parsed < 1) {
    const err = new Error('limit must be a positive integer');
    err.status = 400;
    throw err;
  }
  return Math.min(parsed, SAFE_LIMITS.MAX_PAGE_LIMIT);
}

export async function fetchWithTimeout(url, options = {}, timeoutMs = SAFE_LIMITS.DEFAULT_HTTP_TIMEOUT_MS) {
  const signal = options.signal
    ? AbortSignal.any([options.signal, AbortSignal.timeout(timeoutMs)])
    : AbortSignal.timeout(timeoutMs);

  return fetch(url, { ...options, signal });
}

export function createBoundedPgPool(pgPoolConfig, PoolClass) {
  return new PoolClass({
    ...pgPoolConfig,
    statement_timeout: SAFE_LIMITS.DEFAULT_DB_TIMEOUT_MS,
    query_timeout: SAFE_LIMITS.DEFAULT_DB_TIMEOUT_MS,
    connectionTimeoutMillis: 3000,
    idleTimeoutMillis: 30000,
    max: pgPoolConfig.max ?? 20,
  });
}

/**
 * Express/HTTP body size + Redis fixed-window rate limiter example
 */
export function createRateLimitMiddleware(redis, { windowSec = SAFE_LIMITS.RATE_LIMIT_WINDOW_SEC, max = SAFE_LIMITS.RATE_LIMIT_MAX_REQUESTS } = {}) {
  return async (req, res, next) => {
    const key = `rl:${req.ctx?.tenantId ?? req.ip}:${Math.floor(Date.now() / (windowSec * 1000))}`;
    const count = await redis.incr(key);
    if (count === 1) {
      await redis.expire(key, windowSec);
    }
    res.setHeader('X-RateLimit-Limit', String(max));
    res.setHeader('X-RateLimit-Remaining', String(Math.max(0, max - count)));

    if (count > max) {
      res.setHeader('Retry-After', String(windowSec));
      return res.status(429).json({ title: 'Too Many Requests', status: 429 });
    }
    return next();
  };
}
```

### Step-by-Step Explanation
1. **`SAFE_LIMITS`:** Freezes all baseline caps (`1 MB` body, `25 MB` upload, `100` max page size, `5000ms` HTTP/DB timeouts, `120 req/min` rate limit) in one inspectable contract.
2. **`parsePaginationLimit`:** Defaults missing `limit` to `20`, rejects invalid/negative values with `400`, and clamps values above `100` to `100`.
3. **`fetchWithTimeout`:** Uses `AbortSignal.timeout(5000)` (composed with any caller `signal` via `AbortSignal.any`) so slow third-party APIs abort cleanly at 5 seconds.
4. **`createBoundedPgPool`:** Configures `statement_timeout`, `query_timeout`, and `connectionTimeoutMillis` at the pool level so runaway SQL queries are killed by PostgreSQL instead of hanging workers.
5. **`createRateLimitMiddleware`:** Enforces a bounded request rate per tenant/IP and returns `429` with `Retry-After` when exceeded.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Rate as Rate Limiter (Redis)
    participant API as Bounded Endpoint
    participant DB as PostgreSQL (5s timeout)

    Client->>Rate: GET /orders?limit=5000
    Rate->>Rate: INCR rl:tenant_1:window -> 45 <= 120
    Rate->>API: Forward request
    API->>API: parsePaginationLimit(5000) -> clamped to 100
    API->>DB: SELECT ... LIMIT 100 (statement_timeout = 5000ms)
    DB-->>API: 100 rows in 12ms
    API-->>Client: 200 OK (100 items, nextCursor)
```

## 7. Data Model & Constraints Required
```sql
-- Enforce server-side statement timeout at the role level as a safety net
ALTER ROLE app_user SET statement_timeout = '5s';
ALTER ROLE app_user SET lock_timeout = '2s';
ALTER ROLE app_user SET idle_in_transaction_session_timeout = '10s';
```

## 8. Trace Tables (Naive vs Fixed)

| Step | Naive (Unbounded) | Fixed (Safe Defaults) |
| :--- | :--- | :--- |
| 1 | Client sends `GET /orders?limit=1000000`. | `parsePaginationLimit(1000000)` clamps to `100`. |
| 2 | Client sends `POST /import` with `200 MB` JSON body. | Body parser rejects at `1 MB` with `413 Payload Too Large`. |
| 3 | Downstream partner API hangs for 10 minutes. | `fetchWithTimeout` aborts at `5000ms` and frees the worker. |
| 4 | Heavy `SELECT` hits a lock and stalls for 5 minutes. | PostgreSQL `statement_timeout = '5s'` cancels query and frees pool slot. |

## 9. Round Trips, Locks & Consistency Level
- **Round Trips:** Rate limiting adds 1 Redis round trip (or 0 if using an edge API gateway); pagination clamping and timeouts add 0 round trips.
- **Locks:** Setting `lock_timeout = '2s'` prevents a blocked migration or row lock from queuing hundreds of waiting transactions behind it.
- **Consistency Level:** Fixed-window Redis rate limiting is approximate at window boundaries; use a Redis Lua sliding-window or token-bucket script if strict burst smoothing is required.

## 10. Failure Modes & Edge Cases
- **Large File Uploads:** Do not raise the global JSON body limit to `100 MB` just to support PDF/video uploads. Keep JSON at `1 MB` and use [File Upload with Presigned and Resumable Uploads](../01-resources/06-file-upload-with-presigned-and-resumable-uploads.md) directly to object storage with a signed `content-length-range` cap.
- **Long-Running Legitimate Jobs:** Reports or CSV exports that legitimately take > 5 seconds should not raise the global HTTP/DB timeout; offload them to [Long-Running Operations with 202 and Polling](../01-resources/05-long-running-operations-with-202-and-polling.md).
- **Redis Down During Rate Limiting:** Decide per endpoint whether to fail open (allow traffic with a warning log) for normal reads or fail closed (`503`) for sensitive auth/OTP endpoints.

## 11. Security & Privacy Notes
- **Slowloris & Header Limits:** Always configure `headersTimeout` and `requestTimeout` on your HTTP server (Node.js `http.Server`) to drop slow-drip attackers.
- **Zip Bombs / Decompression Caps:** If accepting `Content-Encoding: gzip`, enforce the `1 MB` cap on the *decompressed* byte stream, not just the compressed `Content-Length`.

## 12. Datastore Variants
- **PostgreSQL:** `statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout` on the DB role or pool.
- **MySQL:** `SET SESSION max_execution_time = 5000` (ms) and `innodb_lock_wait_timeout = 2`.
- **SQLite:** `PRAGMA busy_timeout = 3000;` and application-level query row limits.
- **Redis:** Atomic `INCR` + `EXPIRE` (or Lua token bucket) for rate limits; `commandTimeout` on the Redis client.
- **MongoDB / DynamoDB:** `maxTimeMS(5000)` on MongoDB queries; `AbortSignal.timeout(5000)` + `Limit: 100` on DynamoDB SDK calls.
- **Client State:** Client pagination UI should request `limit=20` (never `limit=9999` to "load all for client-side filtering") and enforce client-side file size checks before requesting a presigned upload URL.

## 13. Test Checklist
- [ ] Verify `POST` with a `1.5 MB` JSON body returns `413 Payload Too Large`.
- [ ] Verify `GET /orders?limit=5000` returns at most `100` items (or `400` if strict mode), and `GET /orders` defaults to `20`.
- [ ] Verify `fetchWithTimeout` rejects with a `TimeoutError` after `5000ms` against a mock slow server.
- [ ] Verify a SQL query calling `SELECT pg_sleep(10)` is aborted by PostgreSQL at `5s`.
- [ ] Verify exceeding `RATE_LIMIT_MAX_REQUESTS` returns `429` with `Retry-After` header.

## 14. When NOT to Use It
- **Internal bulk streaming / ETL pipelines** running on dedicated worker pools with backpressure — those intentionally stream millions of rows via cursors rather than `100`-item HTTP pages, though they still require bounded batch sizes and timeouts.

## 15. Related Patterns
- [Pagination Contract](../01-resources/01-pagination-contract.md)
- [Unbounded Queries Anti-Pattern](../../anti-patterns-and-decisions/06-unbounded-queries.md)
- [Third-Party Clients with Timeouts, Retries, and Circuit Breakers](../02-integrations/02-third-party-clients-with-timeouts-retries-and-circuit-breakers.md)
- [API Keys and Quotas](../02-integrations/04-api-keys-and-quotas.md)

## 16. Interview Questions
1. **Why is `statement_timeout` alone not enough without `lock_timeout` and `idle_in_transaction_session_timeout`?**
   <details><summary>Answer</summary>`statement_timeout` caps how long a single query runs, but an application that opens a transaction (`BEGIN`), runs a fast query, and then hangs on an external HTTP call holds locks open indefinitely. `idle_in_transaction_session_timeout` kills abandoned transactions, and `lock_timeout` prevents DDL/blocked writes from stalling traffic.</details>
2. **How should an API handle a client requesting `limit=500` on a paginated endpoint?**
   <details><summary>Answer</summary>Either clamp `limit` to `MAX_PAGE_LIMIT` (`100`) and return a `nextCursor` for the remaining items, or return `400 Bad Request` with a clear validation error. Never pass `500` or `null` unboundedly to SQL.</details>
3. **Why should JSON body limits stay at `1 MB` even if your app supports `50 MB` video/PDF uploads?**
   <details><summary>Answer</summary>Parsing a `50 MB` JSON body buffers the entire payload in the API server's RAM. Large binary uploads should go directly to object storage via presigned URLs, keeping API JSON payloads capped at `1 MB`.</details>

## 17. Exercises
1. Replace the fixed-window Redis rate limiter in Section 5 with an atomic Redis Lua script so `INCR` and `EXPIRE` cannot split across a crash.
2. Configure `http.createServer({ requestTimeout: 10000, headersTimeout: 5000 })` in Node.js and verify slow-header requests are closed.

## 18. Summary
- Enforce bounded defaults everywhere: `1 MB` max body size, bounded file upload size, `100` max pagination `limit` (default `20`), `5s` HTTP/DB timeouts, and rate limits.
- Reject oversized payloads and rate-limited callers at the edge before touching the database.
- Set `statement_timeout`, `lock_timeout`, and `idle_in_transaction_session_timeout` on the database role as a last line of defense.

## 19. Further Reading
- [OWASP Unrestricted Resource Consumption (API4:2023)](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)
- [PostgreSQL Client Connection Defaults (`statement_timeout`)](https://www.postgresql.org/docs/current/runtime-config-client.html)

---
**Navigation:** [Previous: Config and Secrets Boundaries](./05-config-and-secrets-boundaries.md) | [Section Index](./README.md) | [Next: —](./README.md)
