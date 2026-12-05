# Request Context and Correlation IDs

> **Intent:** Accept or generate `X-Request-Id` / W3C `traceparent` at the API edge, and propagate it into all structured logs, Problem Details `traceId`, Outbox events, and outbound HTTP calls.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend / Observability & Distributed Tracing |
| **Prerequisites** | [Module Overview](./README.md), [Error Contract and Problem Details](../00-foundations/03-error-contract-and-problem-details.md) |
| **Datastores** | Structured Logs, Outbox Table, Audit Logs |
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
A customer reports: *"My checkout failed with a 500 error two minutes ago."* Without a correlation ID linking the client's HTTP response, the API gateway logs, the application structured logs, the database outbox event, and any downstream third-party API call, debugging requires guessing by timestamp across thousands of concurrent requests. Worse, if every internal function signature has to manually accept `(reqId, traceId, userId, tenantId)` as 4 extra arguments, developers inevitably forget to pass them into logger calls or outbound `fetch` requests.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Uncorrelated console.log + trusting arbitrary client headers
export async function handleOrderNaive(req, res) {
  console.log('Processing order for user', req.user.id); // No requestId or traceId!
  try {
    await fetch('https://billing.internal/charge', { method: 'POST', body: '...' });
  } catch (err) {
    console.error('Billing failed:', err.message); // Impossible to match to client response!
    return res.status(500).json({ error: 'Internal error' }); // No traceId returned to user
  }
}
```
**Why the naive approach breaks:**
- **Orphaned logs:** Under 500 RPS, `console.log('Billing failed')` cannot be tied back to the specific `POST /orders` request or the downstream billing service's logs.
- **Lost async causality:** When an Outbox worker processes an event 200ms later, without the original `requestId` / `traceparent` stored in the event, the background trace is severed.
- **Header injection risk:** Blindly echoing an unvalidated `X-Request-Id` from an untrusted client (e.g., containing newlines or 10KB of garbage) can cause log injection or header bloat.

## 3. Forces and Constraints
- **Edge Normalization:** Accept a valid incoming `X-Request-Id` (alphanumeric/UUID, max 64 chars) or W3C `traceparent`, or generate a fresh UUIDv4 / 128-bit `traceId` at the API edge.
- **Implicit Async Propagation:** Use `AsyncLocalStorage` (in Node.js) or explicit `ctx` passing so loggers, error handlers, and outbound HTTP wrappers automatically attach `requestId` and `traceId` without polluting every helper signature.
- **End-to-End Continuity:** Echo `X-Request-Id` in response headers, include `traceId` in RFC 9457 Problem Details errors, store `request_id` in `audit_logs` and `outbox_events`, and forward `X-Request-Id` / `traceparent` on outbound `fetch` calls.

## 4. The Pattern
Create a `RequestContext` at the outermost HTTP middleware (or worker job entry), bind it with `AsyncLocalStorage`, and inject it automatically into your logger, error serializer, SQL outbox helper, and outbound HTTP client.

```mermaid
flowchart LR
    Client["Client"] -->|"X-Request-Id / traceparent"| Edge["Edge Middleware (Validate or Generate ID)"]
    Edge --> ALS["AsyncLocalStorage.run(ctx)"]
    ALS --> Logger["Structured Logger (auto-attaches requestId, tenantId)"]
    ALS --> Problem["Problem Details Error (traceId)"]
    ALS --> Outbox["Outbox / Audit Table (request_id)"]
    ALS --> Outbound["Outbound HTTP Client (forwards X-Request-Id, traceparent)"]
    Edge -->|"Echo X-Request-Id"| Client
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
function correlationMiddleware(req, res, next):
  incomingId = req.header("X-Request-Id")
  requestId = isValidRequestId(incomingId) ? incomingId : generateUuid()
  traceParent = parseOrCreateTraceParent(req.header("traceparent"))

  ctx = { requestId: requestId, traceId: traceParent.traceId, traceParent: traceParent.raw }
  res.setHeader("X-Request-Id", requestId)

  ContextStore.run(ctx, () => next())

function logInfo(message, fields):
  ctx = ContextStore.current() ?? {}
  writeJsonLog({ level: "info", msg: message, requestId: ctx.requestId, traceId: ctx.traceId, ...fields })
```

### Clean JavaScript Implementation
```js
import { AsyncLocalStorage } from 'node:async_hooks';
import crypto from 'node:crypto';

const requestContextStorage = new AsyncLocalStorage();
const SAFE_REQUEST_ID_RE = /^[A-Za-z0-9._-]{8,64}$/;
const W3C_TRACEPARENT_RE = /^00-([0-9a-f]{32})-([0-9a-f]{16})-([0-9a-f]{2})$/;

export function getRequestContext() {
  return requestContextStorage.getStore() ?? null;
}

function generateTraceParent() {
  const traceId = crypto.randomBytes(16).toString('hex');
  const spanId = crypto.randomBytes(8).toString('hex');
  return { traceId, raw: `00-${traceId}-${spanId}-01` };
}

export function requestContextMiddleware(req, res, next) {
  const rawReqId = req.headers['x-request-id'];
  const requestId =
    typeof rawReqId === 'string' && SAFE_REQUEST_ID_RE.test(rawReqId)
      ? rawReqId
      : crypto.randomUUID();

  const rawTraceParent = req.headers['traceparent'];
  const traceMatch =
    typeof rawTraceParent === 'string' ? W3C_TRACEPARENT_RE.exec(rawTraceParent) : null;

  const trace = traceMatch
    ? { traceId: traceMatch[1], raw: rawTraceParent }
    : generateTraceParent();

  const ctx = {
    requestId,
    traceId: trace.traceId,
    traceParent: trace.raw,
    tenantId: null,
    actorId: null,
  };

  res.setHeader('X-Request-Id', requestId);
  return requestContextStorage.run(ctx, () => next());
}

export function logStructured(level, message, fields = {}) {
  const ctx = getRequestContext();
  const entry = {
    ts: new Date().toISOString(),
    level,
    msg: message,
    requestId: ctx?.requestId ?? null,
    traceId: ctx?.traceId ?? null,
    tenantId: ctx?.tenantId ?? null,
    ...fields,
  };
  console.log(JSON.stringify(entry));
}

export function toProblemDetails(err) {
  const ctx = getRequestContext();
  return {
    type: err.type ?? 'about:blank',
    title: err.title ?? 'Internal Server Error',
    status: err.status ?? 500,
    traceId: ctx?.traceId ?? ctx?.requestId ?? null,
  };
}

export async function tracedFetch(url, options = {}) {
  const ctx = getRequestContext();
  const headers = new Headers(options.headers);
  if (ctx?.requestId) headers.set('X-Request-Id', ctx.requestId);
  if (ctx?.traceParent) headers.set('traceparent', ctx.traceParent);
  return fetch(url, { ...options, headers });
}
```

### Step-by-Step Explanation
1. **Input Sanitization (`SAFE_REQUEST_ID_RE`, `W3C_TRACEPARENT_RE`):** Validates client-supplied `X-Request-Id` and `traceparent` against strict formats; rejects malformed or oversized values and generates a fresh UUID / 128-bit `traceId` instead.
2. **Response Echo:** Sets `X-Request-Id` on the HTTP response immediately so even `400` or `500` responses give the caller an ID to paste into a support ticket.
3. **`AsyncLocalStorage.run(ctx, next)`:** Binds `ctx` to the async execution tree of the request so `logStructured`, `toProblemDetails`, and `tracedFetch` automatically read the current `requestId` and `traceId` without manual parameter threading.
4. **Outbound Propagation:** `tracedFetch` forwards both `X-Request-Id` and `traceparent` to downstream microservices.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Edge as Context Middleware
    participant Svc as OrderService
    participant Outbox as Outbox Table
    participant Downstream as Billing API

    Client->>Edge: POST /orders (no X-Request-Id)
    Edge->>Edge: Generate requestId="req_a1", traceparent="00-..."
    Edge->>Svc: Run inside AsyncLocalStorage(ctx)
    Svc->>Downstream: tracedFetch() -> forwards X-Request-Id: req_a1, traceparent
    Downstream-->>Svc: 502 Bad Gateway
    Svc->>Outbox: Log error with requestId="req_a1", traceId
    Svc-->>Client: 502 Problem Details { traceId } + Header X-Request-Id: req_a1
```

## 7. Data Model & Constraints Required
```sql
-- Outbox & Audit tables store request_id for async worker correlation
CREATE TABLE outbox_events (
  id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tenant_id    UUID NOT NULL,
  event_type   TEXT NOT NULL,
  request_id   TEXT NOT NULL,
  traceparent  TEXT NULL,
  payload      JSONB NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_outbox_request_id ON outbox_events (request_id);
```

## 8. Trace Tables (Naive vs Fixed)

| Step | Naive Approach | Fixed Approach |
| :--- | :--- | :--- |
| 1 | Client sends `POST /orders` with invalid/missing header. | Middleware generates `requestId = "9f2c..."` and `traceId = "4b1a..."`. |
| 2 | `console.log` prints plain text with no ID. | `logStructured` outputs JSON with `requestId` and `traceId`. |
| 3 | Outbound `fetch` sends no trace headers. | `tracedFetch` attaches `X-Request-Id` and `traceparent`. |
| 4 | Client receives `{ error: "Internal error" }`. | Client receives `X-Request-Id` header + Problem Details `{ traceId }`. |

## 9. Round Trips, Locks & Consistency Level
- **Round Trips:** Zero network round trips; ID generation and `AsyncLocalStorage` binding are purely in-memory.
- **Locks:** None.
- **Consistency Level:** Request-scoped immutable IDs; `AsyncLocalStorage` isolates concurrent async requests even across `await` boundaries.

## 10. Failure Modes & Edge Cases
- **Callback-Based Libraries Dropping Async Context:** Older callback-based DB drivers or event emitters can occasionally lose `AsyncLocalStorage` context; bind callbacks with `AsyncLocalStorage.bind()` or also pass `ctx` explicitly to domain services.
- **Queue / Worker Entry Points:** Workers have no HTTP edge. When dequeuing an `outbox_events` row, wrap the handler in `requestContextStorage.run({ requestId: job.request_id, traceParent: job.traceparent, tenantId: job.tenant_id }, ...)` so worker logs link back to the originating HTTP request.
- **Edge Proxy Overwrite:** Configure your reverse proxy (Nginx/ALB/Cloudflare) to preserve or generate `X-Request-Id` consistently so edge access logs and app logs share the same ID.

## 11. Security & Privacy Notes
- **Log Injection Prevention:** Strictly validate `X-Request-Id` with `^[A-Za-z0-9._-]{8,64}$`. Never log raw unvalidated headers, which could inject fake JSON lines or ANSI escape sequences.
- **Public vs Internal IDs:** `requestId` / `traceId` are opaque random identifiers and contain zero PII, making them safe to return in `500` Problem Details responses.

## 12. Datastore Variants
- **PostgreSQL / MySQL / SQLite:** Store `request_id` (and optional `traceparent`) as `TEXT` columns in `audit_logs` and `outbox_events` with an index on `request_id` for support lookups.
- **Redis:** When pushing background jobs to Redis Streams/BullMQ, include `{ requestId, traceParent, tenantId }` in the job envelope.
- **MongoDB / DynamoDB:** Include `requestId` in audit/outbox documents and structured log sinks.
- **Client State:** Frontend API clients can generate a per-action `X-Request-Id` UUID (or read the echoed response header) and display it in "Something went wrong (Ref: ...)" error banners.

## 13. Test Checklist
- [ ] Verify a request without `X-Request-Id` receives a generated UUID in the response `X-Request-Id` header.
- [ ] Verify a valid incoming `X-Request-Id` is preserved and echoed, while an invalid one (e.g., containing `\n` or `> 64` chars) is replaced with a fresh UUID.
- [ ] Verify `tracedFetch` includes `X-Request-Id` and `traceparent` headers on outbound calls.
- [ ] Verify two concurrent requests running `await` delays do not bleed each other's `AsyncLocalStorage` `requestId`.

## 14. When NOT to Use It
- Never skip correlation IDs in production APIs; the only thing to avoid is **over-sampling** full distributed spans (e.g., OpenTelemetry spans) at 100% under extreme throughput—keep `requestId` in logs at 100% while head/tail-sampling heavy trace spans.

## 15. Related Patterns
- [Audit Logging](./00-audit-logging.md)
- [Error Contract and Problem Details](../00-foundations/03-error-contract-and-problem-details.md)
- [Sending Webhooks](../02-integrations/01-sending-webhooks.md)

## 16. Interview Questions
1. **Why must you validate an incoming `X-Request-Id` header before logging or echoing it?**
   <details><summary>Answer</summary>An untrusted client can send megabytes of data, CRLF characters, or fake JSON in `X-Request-Id`, causing log injection, header bloat, or parser errors. Restricting it to `^[A-Za-z0-9._-]{8,64}$` and regenerating on mismatch neutralizes the risk.</details>
2. **How does `AsyncLocalStorage` help with correlation IDs in Node.js?**
   <details><summary>Answer</summary>It provides continuation-local storage across `async/await` boundaries so loggers, error formatters, and outbound HTTP clients can read the current request's `requestId` and `traceId` without threading them through every function parameter.</details>
3. **How do you preserve correlation across an asynchronous Outbox or message queue?**
   <details><summary>Answer</summary>Persist `request_id` and `traceparent` on the `outbox_events` row inside the producing transaction, and have the worker re-enter `AsyncLocalStorage.run(...)` with those IDs before executing the job.</details>

## 17. Exercises
1. Write a Vitest/Jest test that fires 20 parallel requests with distinct `X-Request-Id` headers through an `async` delay and asserts every log entry matches its own request.
2. Update your Outbox worker loop to extract `request_id` and `traceparent` from the event row and bind them into `requestContextStorage`.

## 18. Summary
- Accept (after strict validation) or generate `X-Request-Id` and W3C `traceparent` at the API edge.
- Bind the context with `AsyncLocalStorage` so structured logs, Problem Details `traceId`, `audit_logs`, Outbox events, and outbound HTTP calls all share the same correlation IDs.
- Always echo `X-Request-Id` in response headers for instant support and debugging.

## 19. Further Reading
- [W3C Trace Context Specification (`traceparent`)](https://www.w3.org/TR/trace-context/)
- [Node.js `AsyncLocalStorage` Documentation](https://nodejs.org/api/async_context.html)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)

---
**Navigation:** [Previous: Feature Flags](./03-feature-flags.md) | [Section Index](./README.md) | [Next: Config and Secrets Boundaries](./05-config-and-secrets-boundaries.md)
