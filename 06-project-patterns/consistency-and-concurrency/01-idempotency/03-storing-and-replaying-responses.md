# Storing and Replaying Responses

> **Intent:** Persist `(response_code, response_body, content_type)` in `idempotency_keys` inside the exact same ACID transaction as the business mutation, while stripping sensitive credentials before storage.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Dedupe Windows and Expiry](./02-dedupe-windows-and-expiry.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), MongoDB, DynamoDB |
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

A client retries `POST /transfers` after a dropped response. Even if you prevent the second transfer from executing, what should the server return?
- Returning a generic `200 OK { "status": "duplicate" }` breaks client parsers expecting `201 Created { "transferId": "tr_42", "balance": 500 }`.
- Saving the HTTP response *outside* the database transaction (e.g., in Redis or in a second SQL query after `COMMIT`) creates a **crash window**: if the process dies after committing the transfer and before saving the response, the retry either fails or executes the transfer a second time!
- Conversely, blindly serializing the full response body into `idempotency_keys` can leak one-time API secrets or session tokens if that table is queried by support tools or analytics pipelines.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: business TX commits first, response saved afterward in a separate call
export async function naiveSaveResponseAfterCommit(pool, redis, { tenantId, key, amount }) {
  const { rows } = await pool.query(
    'INSERT INTO transfers (tenant_id, amount) VALUES ($1, $2) RETURNING id',
    [tenantId, amount]
  ); // Committed immediately!

  const response = { status: 201, body: { transferId: rows[0].id } };

  // CRASH WINDOW: if Redis times out or process crashes here,
  // the transfer exists in Postgres, but no idempotency response was saved!
  await redis.set(`idem:${tenantId}:${key}`, JSON.stringify(response), 'EX', 86400);
  return response;
}
```

**Why it fails:**
1. **Non-atomic dual write:** Between `pool.query(...)` committing and `redis.set(...)` succeeding, a crash leaves the transfer committed with no saved response.
2. **Missing `content_type` and `response_code`:** Returning a `402` or `201` with `application/problem+json` vs `application/json` requires storing the exact `response_code` and `content_type` alongside `response_body`.
3. **PII / secret exposure:** If an endpoint returns `{ apiKey: "sk_live_..." }` on creation, storing that raw token in `idempotency_keys` persists a secret in a long-lived table.

## 3. Forces and Constraints

- **Exact replay fidelity:** A replayed response should match the original `response_code`, `content_type`, and `response_body` (optionally adding an `Idempotency-Replayed: true` header for observability).
- **Atomic commit:** The business state change and the saved `(response_code, response_body, content_type)` must commit or roll back **together** inside one ACID transaction.
- **Large payloads:** Avoid storing multi-megabyte binary responses in `idempotency_keys`; cap stored body size or store a resource reference (`resource_id`) and reconstruct if needed.
- **Secret hygiene:** Never persist raw credentials, passwords, or one-time secrets in `response_body` if `idempotency_keys` has broader read access than your secrets vault.

## 4. The Pattern

Wrap the idempotency claim, the business mutation, and the response persistence inside **one ACID database transaction**:
1. `BEGIN` transaction.
2. Claim `(tenant_id, idempotency_key)` with `ON CONFLICT DO NOTHING`. If it already exists, read `(status, response_code, response_body, content_type)` and replay.
3. Run the business `INSERT`/`UPDATE` on the same `client` transaction.
4. Redact any sensitive fields, then `UPDATE idempotency_keys SET status = 'COMPLETED', response_code = ..., response_body = ..., content_type = ...`.
5. `COMMIT` — both business state and replayable response become durable atomically.

```mermaid
flowchart TD
    Start["BEGIN ACID Transaction"] --> Claim["INSERT idempotency_keys<br/>ON CONFLICT DO NOTHING"]
    Claim -->|"Conflict"| Read["SELECT response_code, response_body, content_type"]
    Read --> Replay["COMMIT & Replay Exact Response<br/>(+ Idempotency-Replayed: true)"]
    Claim -->|"Acquired"| Mutate["Execute Business SQL<br/>(Same TX Client)"]
    Mutate --> Redact["Strip Sensitive Tokens<br/>from Stored Body"]
    Redact --> Save["UPDATE idempotency_keys<br/>SET status='COMPLETED', code, body, content_type"]
    Save --> Commit["COMMIT Transaction"]
    Commit --> Return["Return Original Response"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION executeWithAtomicReplay(db, tenantId, key, reqHash, businessWork)
    BEGIN TRANSACTION
        acquired = CALL db.tryInsertKey(tenantId, key, reqHash)
        IF NOT acquired THEN
            record = CALL db.getKey(tenantId, key)
            COMMIT
            IF record.requestHash != reqHash THEN RETURN status(422, "Payload mismatch")
            IF record.status == "IN_PROGRESS" THEN RETURN status(409, "In progress")
            RETURN response(record.responseCode, record.responseBody, record.contentType, replayed: true)
        END IF

        result = CALL businessWork(db)
        sanitizedBody = CALL redactSensitiveFields(result.body, ["secretToken", "apiKey"])

        CALL db.saveCompletedResponse(
            tenantId, key,
            result.statusCode, sanitizedBody, result.contentType
        )
    COMMIT
    RETURN response(result.statusCode, result.body, result.contentType, replayed: false)
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)
const SENSITIVE_KEYS = new Set(['apiKey', 'secretToken', 'password', 'accessToken']);

export function redactForStorage(body) {
  if (!body || typeof body !== 'object') return body;
  if (Array.isArray(body)) return body.map(redactForStorage);

  const clean = {};
  for (const [k, v] of Object.entries(body)) {
    clean[k] = SENSITIVE_KEYS.has(k) ? '[REDACTED]' : redactForStorage(v);
  }
  return clean;
}

export class PostgresTransactionalIdempotency {
  constructor(pool) {
    this.pool = pool;
  }

  async run({ tenantId, idempotencyKey, reqHash, ttlHours = 24 }, businessWork) {
    const client = await this.pool.connect();
    try {
      await client.query('BEGIN');

      const claim = await client.query(
        `INSERT INTO idempotency_keys (tenant_id, idempotency_key, request_hash, status, expires_at)
         VALUES ($1, $2, $3, 'IN_PROGRESS', NOW() + ($4 || ' hours')::INTERVAL)
         ON CONFLICT (tenant_id, idempotency_key) DO NOTHING
         RETURNING id`,
        [tenantId, idempotencyKey, reqHash, String(ttlHours)]
      );

      if (claim.rowCount === 0) {
        const { rows } = await client.query(
          `SELECT request_hash, status, response_code, response_body, content_type
           FROM idempotency_keys
           WHERE tenant_id = $1 AND idempotency_key = $2`,
          [tenantId, idempotencyKey]
        );
        await client.query('COMMIT');

        const existing = rows[0];
        if (!existing || existing.status === 'IN_PROGRESS') {
          return { statusCode: 409, contentType: 'application/json', body: { error: 'Request in flight' }, replayed: false };
        }
        if (existing.request_hash !== reqHash) {
          return { statusCode: 422, contentType: 'application/json', body: { error: 'Payload mismatch' }, replayed: false };
        }
        return {
          statusCode: existing.response_code,
          contentType: existing.content_type,
          body: existing.response_body,
          replayed: true,
        };
      }

      // Execute business mutation on the SAME transaction client
      const result = await businessWork(client);
      const safeBody = redactForStorage(result.body);
      const contentType = result.contentType ?? 'application/json';

      await client.query(
        `UPDATE idempotency_keys
         SET status = 'COMPLETED',
             response_code = $3,
             response_body = $4,
             content_type = $5
         WHERE tenant_id = $1 AND idempotency_key = $2`,
        [tenantId, idempotencyKey, result.statusCode, JSON.stringify(safeBody), contentType]
      );

      await client.query('COMMIT');
      return {
        statusCode: result.statusCode,
        contentType,
        body: result.body,
        replayed: false,
      };
    } catch (err) {
      await client.query('ROLLBACK');
      throw err;
    } finally {
      client.release();
    }
  }
}
```

### Step-by-Step Explanation

1. **Same `client` connection:** `businessWork(client)` uses the exact same `BEGIN ... COMMIT` transaction as `idempotency_keys`.
2. **Atomic crash safety:** If the process crashes before `COMMIT`, PostgreSQL rolls back *both* the business mutation and the `idempotency_keys` row. It is impossible for a transfer to commit without its saved response.
3. **Full HTTP replay metadata:** Storing `(response_code, response_body, content_type)` lets the replay path reconstruct the exact status code (`201`, `402`, etc.) and `Content-Type` header (`application/json`, `application/problem+json`).
4. **`redactForStorage`:** Strips sensitive fields like `apiKey` or `secretToken` before writing `response_body` to `idempotency_keys`, while still returning the original `result.body` to the first caller.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Handler
    participant DB as PostgreSQL

    C->>API: POST /transfers (Key: K1)
    API->>DB: BEGIN
    API->>DB: INSERT idempotency_keys (K1, IN_PROGRESS)
    API->>DB: INSERT transfers (...) RETURNING id
    API->>DB: UPDATE idempotency_keys SET status=COMPLETED, code=201, body=..., content_type=...
    API->>DB: COMMIT
    DB-->>API: Atomic Commit OK
    API-->>C: 201 Created { transferId: 42 }

    Note over C: Response lost; client retries K1
    C->>API: POST /transfers (Key: K1)
    API->>DB: INSERT conflicts -> SELECT code, body, content_type
    DB-->>API: 201, { transferId: 42 }, application/json
    API-->>C: 201 Created (Idempotency-Replayed: true)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE idempotency_keys (
    id              BIGINT GENERATED ALWAYS AS IDENTITY,
    tenant_id       TEXT NOT NULL,
    idempotency_key TEXT NOT NULL,
    request_hash    TEXT NOT NULL,
    status          TEXT NOT NULL CHECK (status IN ('IN_PROGRESS', 'COMPLETED')),
    response_code   INT NULL,
    response_body   JSONB NULL,
    content_type    TEXT NOT NULL DEFAULT 'application/json',
    expires_at      TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, idempotency_key)
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Save Response to Redis After Postgres Commit):**
| Step | Action | Postgres `transfers` | Redis `idem:K1` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT transfer` commits | Row #42 committed | Empty | Process crashes before `redis.set` |
| 2 | Client retries `K1` | Empty check in Redis! | Empty | **Row #43 created (Double transfer!)** |

**Fixed (Save Response Inside Same ACID Transaction):**
| Step | Action | Postgres `transfers` | Postgres `idempotency_keys` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `BEGIN`, insert `K1`, insert `#42`, update `K1=201` | Uncommitted | Uncommitted | Crash before `COMMIT` rolls back **both** |
| 2 | `COMMIT` succeeds | Row #42 committed | `K1: COMPLETED (201)` | Atomic durability |
| 3 | Client retries `K1` | Row #42 untouched | Reads `201 { transferId: 42 }` | **Exact 201 replayed!** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 across 2 separate datastores (unsafe).
- **Fixed round trips:** 4–5 statements over 1 pooled connection inside a single `BEGIN ... COMMIT` transaction.
- **Locking / Isolation:** Works under `READ COMMITTED`. Note that if a concurrent retry arrives *while* the first transaction is open, `INSERT ... ON CONFLICT DO NOTHING` blocks on the unique index until the first transaction commits or rolls back—then immediately reads the committed `COMPLETED` row (no `409` needed for fast local DB transactions!).

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **External HTTP call inside SQL transaction** | Holds DB connection and row locks for seconds while waiting on Stripe/SendGrid | Do NOT hold SQL TX open across external HTTP calls; use [Outbox and Inbox](../04-workflows/01-outbox-and-inbox.md) or the 2-phase `tryAcquire` / `complete` pattern |
| **Oversized `response_body` (e.g., 5 MB PDF)** | Bloats `idempotency_keys` table | Store only a pointer/ID or reject caching bodies > 64 KB |
| **Non-JSON responses (`204 No Content`)** | `response_body` is `null` | Allow `response_body NULL` when `response_code = 204` |

## 11. Security & Privacy Notes

- **Credential redaction:** Never store raw API keys, OAuth tokens, or password-reset secrets inside `response_body` if `idempotency_keys` can be read by support/ops dashboards. If an endpoint creates a one-time secret, either omit it from replay (return `201` with `[REDACTED]` on replay) or encrypt `response_body` at rest.
- **Replay headers:** Add `Idempotency-Replayed: true` so clients and observability tools can distinguish fresh executions from replays.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Single `BEGIN ... COMMIT` with `JSONB` `response_body` | `JSONB` compresses/validates JSON; use `TEXT` if exact byte formatting matters |
| **MySQL (InnoDB)** | Single `START TRANSACTION ... COMMIT` with `JSON` column | Check `affectedRows` on `INSERT IGNORE` |
| **SQLite** | `BEGIN IMMEDIATE ... COMMIT` | `response_body` stored as `TEXT` |
| **MongoDB** | `session.withTransaction()` updating business collection + `idempotency_keys` | Requires replica set |
| **DynamoDB** | `TransactWriteItems` (`Put` business item + `Update` idempotency item) | 100-item / 4 MB transaction limit |
| **Redis** | Only atomic if business state is *also* in Redis (Lua script) | Never use Redis alone for idempotency if business state is in SQL |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Atomic rollback | Throw error after `businessWork` before `COMMIT` | Neither business row nor `idempotency_keys` row exists |
| Exact replay | Complete `201` with `application/problem+json` or `application/json` | Replay returns exact `statusCode`, `contentType`, `body`, `replayed: true` |
| Secret redaction | `businessWork` returns `{ id: 1, apiKey: 'sk_123' }` | First response has `'sk_123'`; DB `response_body` has `'[REDACTED]'` |

## 14. When NOT to Use It

- **Long-running external API calls:** Never hold a SQL transaction open while calling a slow third-party API (you will exhaust the DB connection pool). Use two-phase `tryAcquire` / `complete` with a lease timeout instead.
- **Binary file downloads:** Streaming responses shouldn't be buffered into a `JSONB` column.

## 15. Related Patterns

- [Idempotency Keys End-to-End](./00-idempotency-keys-end-to-end.md)
- [Dedupe Windows and Expiry](./02-dedupe-windows-and-expiry.md)
- [Atomicity vs Isolation vs Idempotency](../00-foundations/01-atomicity-vs-isolation-vs-idempotency.md)
- [Outbox and Inbox](../04-workflows/01-outbox-and-inbox.md)

## 16. Interview Questions

<details>
<summary>1. Why must `(response_code, response_body, content_type)` be saved in the same ACID transaction as the business mutation?</summary>
If saved in a separate transaction or in Redis after `COMMIT`, a crash or network blip between the two writes leaves the business mutation committed with no idempotency record—causing the client's retry to execute the mutation a second time.
</details>

<details>
<summary>2. Why should you store `response_code` and `content_type` in addition to `response_body`?</summary>
An idempotent endpoint might return `201 Created`, `200 OK`, `204 No Content`, or `402 Payment Required` (`application/problem+json`). Replaying with the wrong HTTP status code or `Content-Type` breaks client retry logic and deserializers.
</details>

<details>
<summary>3. What is the security risk of storing `response_body` in `idempotency_keys`?</summary>
If an endpoint returns a newly minted API key, session token, or PII, persisting it in `idempotency_keys` expands the blast radius to anyone or any service with read access to that table. Always redact sensitive tokens before storing `response_body`.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add `Idempotency-Key` response replay to an existing transfer transaction</summary>
Given a transfer function that debits `fromAccount` and credits `toAccount` inside `BEGIN ... COMMIT`, add atomic response storage and replay.

```pseudo
FUNCTION transferWithAtomicReplay(db, tenantId, key, reqHash, fromAcc, toAcc, amount)
    BEGIN TRANSACTION
        IF NOT CALL db.tryInsertKey(tenantId, key, reqHash) THEN
            rec = CALL db.selectKey(tenantId, key)
            COMMIT
            RETURN response(rec.responseCode, rec.responseBody, rec.contentType)
        END IF

        debited = CALL db.debit(fromAcc, amount)
        IF NOT debited THEN
            res = { code: 402, body: { error: "Insufficient funds" }, type: "application/problem+json" }
        ELSE
            CALL db.credit(toAcc, amount)
            res = { code: 201, body: { status: "TRANSFERRED", amount }, type: "application/json" }
        END IF

        CALL db.markKeyCompleted(tenantId, key, res.code, res.body, res.type)
    COMMIT
    RETURN response(res.code, res.body, res.type)
END FUNCTION
```
</details>

## 18. Summary

- Store `(response_code, response_body, content_type)` in `idempotency_keys` inside the **same ACID transaction** as the business mutation.
- Strip/redact sensitive credentials and tokens before persisting `response_body`.
- Never hold a SQL transaction open across slow external HTTP calls; keep atomic response storage for local database mutations.

## 19. Further Reading

- [IETF Draft: Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [Brandur Leach: Implementing Stripe-like Idempotency Keys in Postgres](https://brandur.org/idempotency-keys)

---

**Navigation:** [Previous: Dedupe Windows and Expiry](./02-dedupe-windows-and-expiry.md) | [Section Index](./README.md) | [Next: Idempotent Webhooks](./04-idempotent-webhooks.md)
