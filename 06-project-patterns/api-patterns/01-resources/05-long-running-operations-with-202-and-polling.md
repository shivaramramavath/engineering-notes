# Long-Running Operations with `202` and Polling

> **Intent:** Decouple slow work (> 2–5 seconds) from HTTP request timeouts by returning `202 Accepted` with `Location` and `Retry-After` headers, persisting a job resource, and letting clients poll `GET /jobs/:id` with bounded backoff.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Backend API + Worker + Frontend Polling) |
| **Prerequisites** | [Enqueue via Outbox](../../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md), [Queue vs Inline](../../anti-patterns-and-decisions/14-queue-vs-inline.md) |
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

A user clicks "Export 250,000 Invoices to CSV" or uploads a video for transcoding. The work takes 15–90 seconds. If the API tries to complete it synchronously inside `POST /exports`:
1. **Gateway & Browser Timeouts:** CDNs, load balancers (AWS ALB default 60s, Cloudflare 100s), and mobile networks drop the connection with `504 Gateway Timeout`.
2. **Duplicate work on retry:** The client sees `504` and retries `POST /exports`, spawning a second 90-second export while the first is still burning CPU.
3. **Worker/thread starvation:** Holding open HTTP connections ties up Node/API worker slots and database connections.

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Synchronous heavy work inside HTTP request handler
async function createExportNaive(req, res, db) {
  const rows = await db.query('SELECT * FROM invoices WHERE tenant_id = $1', [req.tenantId]);
  const csv = convertRowsToCsv(rows); // Blocks event loop for 20s, OOMs on 250k rows
  const url = await uploadToS3(csv);  // Gateway times out at 60s -> 504!
  res.status(200).json({ downloadUrl: url });
}
```

Why this fails:
- **504 Gateway Timeout:** Upstream proxies sever the socket before `uploadToS3` finishes, leaving the client with no result and no handle to check progress.
- **No visibility:** Users cannot refresh the page and see whether their export is still running, completed, or failed.
- **Aggressive client polling:** Even when teams switch to async jobs, without `Retry-After` and client backoff, 1,000 clients polling every 200ms create a self-inflicted DDoS ("polling storm").

## 3. Forces and Constraints

- **Fast admission (< 100ms):** `POST /exports` must durably persist the job record (and outbox/queue message) and return `202 Accepted` immediately.
- **Standard HTTP headers:** Return `Location: /jobs/:id` and `Retry-After: 3` (in seconds) on `202` and `PENDING`/`RUNNING` poll responses.
- **Idempotent submission:** Support `Idempotency-Key` on `POST /exports` so network retries return the existing `jobId` instead of starting duplicate exports.
- **Explicit state machine:** `PENDING` -> `RUNNING` -> `COMPLETED` (with `result` / `downloadUrl`) or `FAILED` (with RFC 9457 `error` Problem Details).
- **Bounded polling:** Clients must respect `Retry-After` + exponential backoff with jitter + max poll budget.

## 4. The Pattern

1. **Enqueue & Return `202`:** Client sends `POST /exports`. Server inserts a `jobs` row with `status = 'PENDING'` (and outbox event in the same TX), then returns:
   - Status: **`202 Accepted`**
   - Headers: `Location: /jobs/job_123`, `Retry-After: 3`
   - Body: `{ jobId: "job_123", status: "PENDING" }`
2. **Background Execution:** A worker claims the job (`PENDING` -> `RUNNING`), executes the export, and transitions it to `COMPLETED` (storing `resultUrl`) or `FAILED` (storing sanitized Problem Details `error`).
3. **Poll `GET /jobs/:id`:** Client polls `GET /jobs/job_123` respecting `Retry-After` and backoff until `status` is terminal (`COMPLETED` or `FAILED`).

```mermaid
stateDiagram-v2
    [*] --> PENDING: "POST /exports -> 202 Accepted"
    PENDING --> RUNNING: "Worker claims job"
    RUNNING --> COMPLETED: "Result ready -> GET /jobs/:id returns result"
    RUNNING --> FAILED: "Permanent error -> GET /jobs/:id returns Problem Details"
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE JobStore
    FUNCTION createJobWithOutbox(tenantId, type, payload, idempotencyKey) -> Job
    FUNCTION getJob(tenantId, jobId) -> Job OR NULL
END INTERFACE

FUNCTION handleCreateExport(store, request)
    job = store.createJobWithOutbox(
        request.tenantId,
        "INVOICE_EXPORT",
        request.body,
        request.headers["idempotency-key"]
    )
    RETURN {
        status: 202,
        headers: {
            "Location": "/jobs/" + job.id,
            "Retry-After": "3"
        },
        body: { jobId: job.id, status: job.status }
    }
END FUNCTION

FUNCTION handleGetJob(store, request)
    job = store.getJob(request.tenantId, request.params.id)
    IF job IS NULL THEN
        RETURN { status: 404, problem: "Job not found" }
    END IF

    IF job.status == "PENDING" OR job.status == "RUNNING" THEN
        RETURN {
            status: 200,
            headers: { "Retry-After": "3", "Cache-Control": "no-store" },
            body: { jobId: job.id, status: job.status, progress: job.progress }
        }
    END IF

    IF job.status == "COMPLETED" THEN
        RETURN {
            status: 200,
            headers: { "Cache-Control": "private, max-age=60" },
            body: { jobId: job.id, status: "COMPLETED", result: job.result }
        }
    END IF

    RETURN {
        status: 200,
        body: { jobId: job.id, status: "FAILED", error: job.errorProblemDetails }
    }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export async function handleCreateExport(store, req) {
  const idempotencyKey = req.headers?.['idempotency-key'] ?? null;
  const job = await store.createJob({
    tenantId: req.tenantId,
    type: 'INVOICE_EXPORT',
    params: req.body ?? {},
    idempotencyKey
  });

  return {
    status: 202,
    headers: {
      Location: `/jobs/${job.id}`,
      'Retry-After': '3'
    },
    body: {
      jobId: job.id,
      status: job.status // "PENDING"
    }
  };
}

export async function handleGetJob(store, req) {
  const job = await store.findJob(req.tenantId, req.params.id);
  if (!job) {
    return {
      status: 404,
      body: {
        type: 'https://example.com/probs/job-not-found',
        title: 'Not Found',
        status: 404,
        detail: `Job ${req.params.id} was not found.`
      }
    };
  }

  if (job.status === 'PENDING' || job.status === 'RUNNING') {
    return {
      status: 200,
      headers: {
        'Retry-After': String(job.recommendedPollSeconds ?? 3),
        'Cache-Control': 'no-store'
      },
      body: {
        jobId: job.id,
        status: job.status,
        progressPct: job.progressPct ?? 0
      }
    };
  }

  if (job.status === 'COMPLETED') {
    return {
      status: 200,
      headers: { 'Cache-Control': 'private, max-age=60' },
      body: {
        jobId: job.id,
        status: 'COMPLETED',
        result: job.result
      }
    };
  }

  return {
    status: 200,
    headers: { 'Cache-Control': 'private, max-age=60' },
    body: {
      jobId: job.id,
      status: 'FAILED',
      error: job.error // RFC 9457 Problem Details object
    }
  };
}

// Client-side polling helper with Retry-After + exponential backoff + jitter
export async function pollJobUntilDone(fetchJson, jobPath, { maxWaitMs = 120_000, signal } = {}) {
  const deadline = Date.now() + maxWaitMs;
  let attempt = 0;

  while (Date.now() < deadline) {
    const { status, headers, body } = await fetchJson(jobPath, { signal });
    if (status === 404) {
      throw new Error(`Job not found at ${jobPath}`);
    }
    if (body.status === 'COMPLETED') {
      return body.result;
    }
    if (body.status === 'FAILED') {
      const err = new Error(body.error?.detail || 'Async job failed');
      err.problem = body.error;
      throw err;
    }

    const retryAfterSec = Number(headers?.['retry-after']) || 3;
    const backoffMs = Math.min(retryAfterSec * 1000 * Math.pow(1.5, attempt), 15_000);
    const jitterMs = Math.floor(Math.random() * 500);
    attempt += 1;

    await new Promise((resolve) => setTimeout(resolve, backoffMs + jitterMs));
  }

  throw new Error('Polling timed out waiting for job completion.');
}
```

### Step-by-Step Explanation

1. **`handleCreateExport` (`202 Accepted`):** Creates the job row (deduplicating via `idempotencyKey` if provided) and immediately returns `202` with `Location: /jobs/:id`, `Retry-After: 3`, and `{ jobId, status: "PENDING" }`.
2. **`handleGetJob`:** Returns `no-store` while `PENDING` or `RUNNING` so browsers/CDNs never cache an in-progress status, and returns `result` on `COMPLETED` or RFC 9457 Problem Details `error` on `FAILED`.
3. **`pollJobUntilDone`:** Respects the server's `Retry-After` header, applies capped exponential backoff (`1.5^attempt`, max 15s) plus random jitter (`0–500ms`), and enforces a `maxWaitMs` deadline and `AbortSignal`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Jobs API
    participant DB as PostgreSQL
    participant W as Worker

    C->>API: POST /exports (Idempotency-Key: k1)
    API->>DB: INSERT jobs (PENDING) + outbox_events in 1 TX
    DB-->>API: job_123
    API-->>C: 202 Accepted, Location: /jobs/job_123, Retry-After: 3

    W->>DB: Claim job_123 (PENDING -> RUNNING)
    C->>API: GET /jobs/job_123 (after 3s)
    API->>DB: SELECT status FROM jobs WHERE id='job_123'
    DB-->>API: RUNNING (45%)
    API-->>C: 200 OK { status: "RUNNING", progressPct: 45 }, Retry-After: 3

    W->>DB: UPDATE jobs SET status='COMPLETED', result={ downloadUrl }
    C->>API: GET /jobs/job_123 (after backoff)
    API->>DB: SELECT * FROM jobs WHERE id='job_123'
    DB-->>API: COMPLETED
    API-->>C: 200 OK { status: "COMPLETED", result: { downloadUrl } }
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE jobs (
    id              TEXT PRIMARY KEY,
    tenant_id       TEXT NOT NULL,
    type            TEXT NOT NULL,
    status          TEXT NOT NULL CHECK (status IN ('PENDING', 'RUNNING', 'COMPLETED', 'FAILED')),
    progress_pct    INTEGER NOT NULL DEFAULT 0 CHECK (progress_pct BETWEEN 0 AND 100),
    idempotency_key TEXT NULL,
    result          JSONB NULL,
    error           JSONB NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX uq_jobs_tenant_idempotency
    ON jobs (tenant_id, idempotency_key)
    WHERE idempotency_key IS NOT NULL;

CREATE INDEX idx_jobs_tenant_created
    ON jobs (tenant_id, created_at DESC);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Synchronous `POST /exports`):**

| Step | Time | Client | Server | Gateway | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `0s` | `POST /exports` | Queries 250k rows | Open connection | Waiting |
| 2 | `60s` | Waiting | Still building CSV | Hits 60s timeout | **`504 Gateway Timeout`** |
| 3 | `62s` | Retries `POST /exports` | Starts 2nd export | 2 jobs burning CPU | Duplicate work + failure |

**Fixed (`202 Accepted` + `Location` + Backoff Polling):**

| Step | Time | Client | Server / Worker | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `0.05s` | `POST /exports` | Inserts `job_123 (PENDING)` | `202 Accepted, Location: /jobs/job_123, Retry-After: 3` |
| 2 | `3.1s` | `GET /jobs/job_123` | Worker is `RUNNING (40%)` | `200 OK { status: "RUNNING" }` |
| 3 | `8.0s` | `GET /jobs/job_123` | Worker finished (`COMPLETED`) | `200 OK { status: "COMPLETED", result: { downloadUrl } }` |

## 9. Round Trips, Locks & Consistency Level

- **Submission round trips:** 1 ACID transaction inserting `jobs` + `outbox_events`.
- **Poll round trips:** 1 primary-key indexed `SELECT` per poll interval (`Cache-Control: no-store` while active).
- **Locking / Isolation:** Worker uses `UPDATE jobs SET status = 'RUNNING' WHERE id = $1 AND status = 'PENDING'` (or `FOR UPDATE SKIP LOCKED`) so two workers never execute the same job.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Worker crashes mid-job** | Job stays `RUNNING` forever | Store `lease_expires_at`; reaper resets expired `RUNNING` jobs to `PENDING` or `FAILED` |
| **Client closes tab** | Polling stops, but job still completes | List recent jobs at `GET /jobs` so user can download on return |
| **Polling storm** | Thousands of clients poll every 200ms | Return `Retry-After: 3–10` and enforce server-side rate limits on `GET /jobs/:id` |
| **Expired download URL** | Signed S3 URL in `result` expires after 15 min | Regenerate a fresh short-lived signed URL on `GET /jobs/:id` rather than persisting expired URLs |

## 11. Security & Privacy Notes

- **Tenant scoping on `GET /jobs/:id`:** Always query `WHERE id = $1 AND tenant_id = $2`. Never allow unauthenticated or cross-tenant access to `Location: /jobs/:id` (use unguessable UUIDv4/ULID job IDs).
- **Sanitized `FAILED` errors:** Store internal stack traces in structured logs, and persist only safe, user-facing Problem Details in `jobs.error`.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `jobs` + `outbox_events` in 1 TX; `JSONB` for `result`/`error` | Use `FOR UPDATE SKIP LOCKED` if polling DB directly as a queue |
| **MySQL** | `jobs` table + `JSON` columns (`8.0+`) | Use `SKIP LOCKED` (`8.0.1+`) for worker claims |
| **SQLite** | `jobs` table with `TEXT` JSON columns | Single-writer lock; keep poll reads fast with WAL mode |
| **MongoDB** | `jobs` collection with TTL index `{ expiresAt: 1 }` (`expireAfterSeconds: 0`) | Auto-purges old completed job records after 7 days |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(id)"` + DynamoDB TTL attribute | Enable DynamoDB Streams to trigger Lambda worker without separate outbox |
| **Redis** | `HSET job:<id>` with `EX 86400` + `LPUSH`/`XADD` stream | Only use Redis alone if losing in-flight job status on Redis restart is acceptable |
| **Client State** | Track `jobId` + `status` in query cache; cancel `setTimeout` on component unmount via `AbortController` | Stop polling immediately when tab unmounts or `maxWaitMs` expires |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Job submission | `POST /exports` | `202 Accepted`, `Location: /jobs/...`, `Retry-After: 3`, `{ jobId, status: "PENDING" }` |
| Idempotent retry | `POST /exports` twice with same `Idempotency-Key` | Both return same `jobId`; only 1 job row created |
| Poll while running | `GET /jobs/:id` when `RUNNING` | `200 OK`, `Cache-Control: no-store`, `Retry-After` header |
| Poll on completion | `GET /jobs/:id` when `COMPLETED` | `200 OK`, `status: "COMPLETED"`, `result` present |
| Poll on failure | `GET /jobs/:id` when `FAILED` | `200 OK`, `status: "FAILED"`, Problem Details `error` present |
| Cross-tenant access | Tenant B calls `GET /jobs/:id` owned by Tenant A | `404 Not Found` |

## 14. When NOT to Use It

- **Fast operations (< 500ms):** Returning `202` and forcing a poll round trip adds unnecessary latency for operations that finish well within HTTP budgets.
- **True real-time streaming:** If the client needs sub-second token-by-token updates (e.g., LLM streaming or live chat), use SSE or WebSockets instead of polling.

## 15. Related Patterns

- [Enqueue via Outbox](../../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)
- [Polling Storms Anti-Pattern](../../anti-patterns-and-decisions/10-polling-storms.md)
- [Queue vs Inline](../../anti-patterns-and-decisions/14-queue-vs-inline.md)
- [File Upload with Presigned and Resumable Uploads](./06-file-upload-with-presigned-and-resumable-uploads.md)

## 16. Interview Questions

<details>
<summary>1. Why return 202 Accepted instead of 200 OK or 201 Created when starting an async job?</summary>

`200 OK` implies the operation is complete; `201 Created` implies the target resource (e.g., the exported file) already exists. `202 Accepted` (RFC 9110) specifically means the request has been accepted for processing, processing has not completed, and the `Location` header points to a status monitor (`/jobs/:id`).

</details>

<details>
<summary>2. How do you prevent clients from DDoSing GET /jobs/:id with polling storms?</summary>

Return a `Retry-After` header (e.g., `3` seconds) on `202` and `RUNNING` responses, instruct clients to use exponential backoff with random jitter, set a maximum poll timeout, and apply per-user rate limiting on `GET /jobs/:id`.

</details>

<details>
<summary>3. Should GET /jobs/:id return 500 or 200 when the background job FAILED?</summary>

Return **`200 OK`** with `{ status: "FAILED", error: { ...ProblemDetails } }` because the `GET /jobs/:id` request itself succeeded in retrieving the job's terminal state. Returning `500` would trick HTTP clients and proxies into thinking the status endpoint is broken and retrying `GET /jobs/:id`.

</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add a cancel endpoint POST /jobs/:id/cancel</summary>

```pseudo
FUNCTION handleCancelJob(store, request)
    updated = store.cancelIfPendingOrRunning(request.tenantId, request.params.id)
    IF updated THEN
        RETURN { status: 200, body: { jobId: request.params.id, status: "CANCELLED" } }
    END IF

    job = store.findJob(request.tenantId, request.params.id)
    IF job IS NULL THEN
        RETURN { status: 404, problem: "Job not found" }
    END IF
    RETURN { status: 409, problem: "Job already in terminal state: " + job.status }
END FUNCTION
```

</details>

## 18. Summary

- Offload work taking > 2–5 seconds to a background worker and return **`202 Accepted`** with `Location: /jobs/:id`, `Retry-After: 3`, and `{ jobId, status: "PENDING" }`.
- Persist the job record (and outbox event) atomically in 1 transaction, supporting `Idempotency-Key` on submission.
- Poll `GET /jobs/:id` with `Retry-After` + exponential backoff + jitter until `COMPLETED` (returns `result`) or `FAILED` (returns Problem Details).

## 19. Further Reading

- [RFC 9110 — 202 Accepted](https://www.rfc-editor.org/rfc/rfc9110#name-202-accepted)
- [Azure Architecture Center — Asynchronous Request-Reply Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/async-request-reply)

---

**Navigation:** [Previous: Soft Delete and Restore](./04-soft-delete-and-restore.md) | [Section Index](./README.md) | [Next: File Upload with Presigned and Resumable Uploads](./06-file-upload-with-presigned-and-resumable-uploads.md)
