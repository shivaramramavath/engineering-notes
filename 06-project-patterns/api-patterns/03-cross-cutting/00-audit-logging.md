# Audit Logging

> **Intent:** Record `(actor_id, impersonator_id, tenant_id, action, target_type, target_id, request_id, timestamp)` into an append-only `audit_logs` table inside the same database transaction as critical mutations, while redacting secrets and raw PII.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend / Security & Compliance |
| **Prerequisites** | [Module Overview](./README.md), [Request Context & Correlation IDs](./04-request-context-and-correlation-ids.md) |
| **Datastores** | Primary SQL DB (PostgreSQL/MySQL/SQLite), Optional Cold Archive / SIEM |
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
When a customer asks "Who deleted our billing webhook at 03:14 UTC?" or an auditor investigates an unauthorized role escalation, application debug logs (`console.log`) are not enough. Debug logs are ephemeral, unstructured, sampled, and often omit *who* acted on *behalf* of whom (such as support impersonation). Conversely, if audit events are emitted asynchronously after a mutation commits, a process crash between the business write and the audit write leaves a permanent compliance blind spot. Worse, logging raw request payloads into an audit table leaks passwords, API keys, and unredacted PII to anyone with read access to the audit trail.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Separate post-commit audit call + raw payload dump
export async function revokeApiKeyNaive(db, auditHttpClient, req) {
  await db.query('UPDATE api_keys SET revoked_at = NOW() WHERE id = $1', [req.params.id]);

  // 1. Separate network call AFTER commit: if process crashes or client times out, no audit record!
  // 2. Dumps raw req.body / headers, leaking Authorization tokens or secrets.
  // 3. No impersonator_id or tenant_id; impossible to tell if support acted for the user.
  await auditHttpClient.post('/audit', {
    userId: req.user.id,
    action: 'api_key.revoked',
    payload: req.body,
    headers: req.headers,
  });
}
```
**Why the naive approach breaks:**
- **Dual-write gap:** The `UPDATE` commits, and then `auditHttpClient.post` fails due to a transient network error or pod restart. The key is revoked with zero audit trail.
- **False-positive audit records:** If someone writes to the audit log *before* the business mutation and the mutation rolls back (e.g., constraint violation), the audit log falsely claims an action occurred.
- **Secret and PII leakage:** Dumping `req.body` or `req.headers` stores bearer tokens, passwords, or national IDs in plaintext inside a long-retention table.
- **Mutability:** Standard CRUD tables allow `UPDATE` and `DELETE`, meaning a compromised admin account or buggy migration can rewrite history.

## 3. Forces and Constraints
- **Transactional Atomicity:** For critical state-changing mutations (role changes, key revocations, payouts, deletions), the business mutation and the audit row must commit or roll back together.
- **Append-Only Integrity:** Audit rows must never be updated or deleted by the application role (`INSERT` + `SELECT` only).
- **Minimal Sensitive Surface:** Store structured `metadata` diffs using an explicit allowlist/redaction filter—never raw passwords, tokens, or unredacted PII.
- **Impersonation Attribution:** Both `actor_id` (the effective user) and `impersonator_id` (nullable, the support/admin operator acting as `actor_id`) must be recorded so accountability is unambiguous.

## 4. The Pattern
Wrap the business mutation and the `INSERT INTO audit_logs` inside the **same database transaction**. Pull `actor_id`, `impersonator_id`, `tenant_id`, and `request_id` from the verified request context, sanitize `metadata` through a strict redactor, and restrict the application DB user to `INSERT` and `SELECT` on `audit_logs`.

```mermaid
flowchart TD
    Req["Authenticated Request + RequestContext"] --> Tx["BEGIN Database Transaction"]
    Tx --> Mut["Execute Business Mutation (e.g., UPDATE api_keys)"]
    Mut --> Redact["Redact Metadata (Strip tokens, passwords, raw PII)"]
    Redact --> Insert["INSERT INTO audit_logs (actor, impersonator, tenant, action, target, request_id)"]
    Insert --> Commit{"COMMIT succeeds?"}
    Commit -->|Yes| Done["200 OK (Mutation + Audit guaranteed atomic)"]
    Commit -->|No| Rollback["ROLLBACK (Neither mutation nor audit persists)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
SENSITIVE_KEYS = {"password", "secret", "token", "authorization", "ssn", "creditCard"}

function redactMetadata(obj):
  if obj is null or not map: return {}
  result = {}
  for (key, value) in obj:
    if lowercase(key) in SENSITIVE_KEYS:
      result[key] = "[REDACTED]"
    else if value is map:
      result[key] = redactMetadata(value)
    else:
      result[key] = value
  return result

function recordAudit(tx, ctx, event):
  safeMeta = redactMetadata(event.metadata)
  tx.execute(
    "INSERT INTO audit_logs (actor_id, impersonator_id, tenant_id, action, target_type, target_id, request_id, metadata, created_at) " +
    "VALUES (?, ?, ?, ?, ?, ?, ?, ?, NOW())",
    ctx.actorId, ctx.impersonatorId, ctx.tenantId,
    event.action, event.targetType, event.targetId,
    ctx.requestId, toJson(safeMeta)
  )

function changeMemberRole(db, ctx, memberId, newRole):
  return db.transaction(tx => {
    oldRow = tx.queryOne("SELECT role FROM memberships WHERE id = ? AND tenant_id = ? FOR UPDATE", memberId, ctx.tenantId)
    if not oldRow: throw NotFound()
    tx.execute("UPDATE memberships SET role = ? WHERE id = ? AND tenant_id = ?", newRole, memberId, ctx.tenantId)
    recordAudit(tx, ctx, {
      action: "membership.role_changed",
      targetType: "membership",
      targetId: memberId,
      metadata: { previousRole: oldRow.role, newRole: newRole }
    })
  })
```

### Clean JavaScript Implementation
```js
const SENSITIVE_KEYS = new Set([
  'password',
  'passwordhash',
  'token',
  'accesstoken',
  'refreshtoken',
  'secret',
  'apikey',
  'authorization',
  'cookie',
  'ssn',
]);

export function redactAuditMetadata(value, depth = 0) {
  if (value === null || value === undefined) return null;
  if (depth > 4) return '[TRUNCATED]';
  if (Array.isArray(value)) {
    return value.map((item) => redactAuditMetadata(item, depth + 1));
  }
  if (typeof value === 'object') {
    const clean = {};
    for (const [key, val] of Object.entries(value)) {
      if (SENSITIVE_KEYS.has(key.toLowerCase())) {
        clean[key] = '[REDACTED]';
      } else {
        clean[key] = redactAuditMetadata(val, depth + 1);
      }
    }
    return clean;
  }
  return value;
}

export async function appendAuditLog(tx, ctx, event) {
  if (!ctx?.tenantId || !ctx?.actorId || !ctx?.requestId) {
    throw new Error('Audit log requires tenantId, actorId, and requestId in context');
  }

  const sanitizedMetadata = redactAuditMetadata(event.metadata ?? {});

  const sql = `
    INSERT INTO audit_logs (
      actor_id,
      impersonator_id,
      tenant_id,
      action,
      target_type,
      target_id,
      request_id,
      metadata
    ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8::jsonb)
    RETURNING id, created_at
  `;

  const params = [
    ctx.actorId,
    ctx.impersonatorId ?? null,
    ctx.tenantId,
    event.action,
    event.targetType,
    String(event.targetId),
    ctx.requestId,
    JSON.stringify(sanitizedMetadata),
  ];

  const { rows } = await tx.query(sql, params);
  return rows[0];
}

export async function updateMemberRole(pool, ctx, memberId, newRole) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');

    const { rows } = await client.query(
      `SELECT id, role
       FROM memberships
       WHERE id = $1 AND tenant_id = $2
       FOR UPDATE`,
      [memberId, ctx.tenantId]
    );

    if (rows.length === 0) {
      await client.query('ROLLBACK');
      return { ok: false, error: 'NOT_FOUND' };
    }

    const previousRole = rows[0].role;

    await client.query(
      `UPDATE memberships
       SET role = $1, updated_at = NOW()
       WHERE id = $2 AND tenant_id = $3`,
      [newRole, memberId, ctx.tenantId]
    );

    await appendAuditLog(client, ctx, {
      action: 'membership.role_changed',
      targetType: 'membership',
      targetId: memberId,
      metadata: { previousRole, newRole },
    });

    await client.query('COMMIT');
    return { ok: true, previousRole, newRole };
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

### Step-by-Step Explanation
1. **`redactAuditMetadata`:** Recursively walks objects and arrays up to a bounded depth (`4`), replacing any key matching `SENSITIVE_KEYS` (case-insensitive) with `'[REDACTED]'` so secrets never enter `audit_logs`.
2. **Context Guard:** `appendAuditLog` fails fast if `tenantId`, `actorId`, or `requestId` is missing from `ctx`, preventing anonymous or un-correlatable audit rows.
3. **Single Transaction (`BEGIN ... COMMIT`):** `updateMemberRole` locks the target membership row with `FOR UPDATE`, captures `previousRole`, performs the `UPDATE`, and calls `appendAuditLog` on the *same* `client` connection.
4. **Atomic Rollback:** If either the `UPDATE` or the `INSERT INTO audit_logs` throws, `ROLLBACK` ensures neither the role change nor the audit entry survives.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant API as Membership Service
    participant DB as PostgreSQL (Single TX)

    Client->>API: PATCH /members/m_42 { role: "admin" } (X-Request-Id: req_99)
    API->>DB: BEGIN
    API->>DB: SELECT role FROM memberships WHERE id='m_42' AND tenant_id='t_1' FOR UPDATE
    DB-->>API: { role: "editor" }
    API->>DB: UPDATE memberships SET role='admin' WHERE id='m_42' AND tenant_id='t_1'
    DB-->>API: 1 row updated
    API->>DB: INSERT INTO audit_logs (actor_id, impersonator_id, tenant_id, action, target_type, target_id, request_id, metadata)
    DB-->>API: 1 audit row inserted
    API->>DB: COMMIT
    DB-->>API: Committed
    API-->>Client: 200 OK { previousRole: "editor", newRole: "admin" }
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE audit_logs (
  id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  actor_id        UUID NOT NULL,
  impersonator_id UUID NULL,
  tenant_id       UUID NOT NULL,
  action          TEXT NOT NULL CHECK (action ~ '^[a-z0-9_]+\.[a-z0-9_]+$'),
  target_type     TEXT NOT NULL,
  target_id       TEXT NOT NULL,
  request_id      TEXT NOT NULL,
  metadata        JSONB NOT NULL DEFAULT '{}'::jsonb,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Primary query patterns: tenant timeline & target history
CREATE INDEX idx_audit_logs_tenant_created
  ON audit_logs (tenant_id, created_at DESC);

CREATE INDEX idx_audit_logs_target
  ON audit_logs (tenant_id, target_type, target_id, created_at DESC);

CREATE INDEX idx_audit_logs_request_id
  ON audit_logs (request_id);

-- Enforce append-only semantics at the database privilege level
REVOKE UPDATE, DELETE, TRUNCATE ON audit_logs FROM app_user;
GRANT INSERT, SELECT ON audit_logs TO app_user;
```

## 8. Trace Tables (Naive vs Fixed)

| Step | Naive Approach (Post-Commit HTTP Audit) | Fixed Approach (Same-TX Append-Only Table) |
| :--- | :--- | :--- |
| 1 | `UPDATE api_keys SET revoked_at = NOW()` commits immediately. | `BEGIN` starts transaction. |
| 2 | Process crashes or audit service returns `503` before `POST /audit`. | `UPDATE` and `INSERT INTO audit_logs` execute on same connection. |
| 3 | Key is revoked; `audit_logs` has **0 rows** for the event. | If `INSERT` fails, `ROLLBACK` reverts `UPDATE`; if `COMMIT` succeeds, both persist. |
| 4 | Raw `req.body` containing `secret` is logged in plaintext if call succeeded. | `redactAuditMetadata` replaces `secret` with `'[REDACTED]'` before `INSERT`. |

## 9. Round Trips, Locks & Consistency Level
- **Round Trips:** Adds 1 `INSERT` statement inside the existing write transaction (zero extra connections or network hops).
- **Locks:** `INSERT INTO audit_logs` only acquires a row-level lock on the newly appended row; it does not contend with other tenants' audit inserts.
- **Consistency Level:** `READ COMMITTED` is sufficient for the `audit_logs` insert itself; pair with `FOR UPDATE` on the business row if capturing `previousRole` before updating.

## 10. Failure Modes & Edge Cases
- **Table Bloat & Retention:** `audit_logs` grows monotonically. Partition by month (`PARTITION BY RANGE (created_at)`) and detach/archive partitions older than your compliance window (e.g., 1–7 years) to object storage rather than running `DELETE`.
- **Failed Auth / Read-Only Security Events:** Login failures or permission denials do not have a business mutation transaction; record them in a standalone single-statement `INSERT` (still using `redactAuditMetadata`) or ship to a security log stream if high-volume brute-force traffic could exhaust DB connections.
- **Bulk Operations:** Updating 5,000 rows in a batch should emit 1 summary audit event (with `count` and `filterCriteria`) or batch-insert audit rows, not 5,000 sequential round trips.

## 11. Security & Privacy Notes
- **Never log secrets or raw PII:** Passwords, MFA seeds, session tokens, API keys, and `Authorization` headers must never appear in `metadata`. Mask emails or tax IDs if local privacy regulations (GDPR) require data minimization.
- **Tamper Resistance:** Revoking `UPDATE`/`DELETE`/`TRUNCATE` from `app_user` ensures SQL injection or application bugs cannot alter past audit records. For higher assurance, export hashes or stream to an immutable WORM bucket (S3 Object Lock).
- **Impersonation Clarity:** Always distinguish `actor_id` (customer account) from `impersonator_id` (internal staff). Never let support impersonation hide behind the customer's ID alone.

## 12. Datastore Variants
- **PostgreSQL:** `BIGINT GENERATED ALWAYS AS IDENTITY`, `JSONB` for `metadata`, native range partitioning by `created_at`, and `REVOKE UPDATE, DELETE ON audit_logs FROM app_user`.
- **MySQL:** `BIGINT AUTO_INCREMENT`, `JSON` column type, `REVOKE UPDATE, DELETE ON app.audit_logs FROM 'app_user'@'%'`.
- **SQLite:** `INTEGER PRIMARY KEY AUTOINCREMENT`, `TEXT` storing JSON, and `BEFORE UPDATE` / `BEFORE DELETE` triggers calling `RAISE(ABORT, 'audit_logs is append-only')`.
- **Redis:** Not suitable as the primary durable audit store (volatile memory/eviction); use only as an optional fast buffer if explicitly shipping non-transactional telemetry.
- **MongoDB / DynamoDB:** Use multi-document transactions (`session.withTransaction` in MongoDB, `TransactWriteItems` in DynamoDB) to write the domain document and the `audit_logs` item atomically, with IAM policies denying `UpdateItem`/`DeleteItem`.
- **Client State:** Clients never generate or store authoritative audit logs; clients only pass correlation headers or UI reason strings (validated server-side).

## 13. Test Checklist
- [ ] Verify that when a business mutation succeeds, exactly one `audit_logs` row is created with matching `actor_id`, `impersonator_id`, `tenant_id`, `action`, `target_type`, `target_id`, and `request_id`.
- [ ] Verify that if `appendAuditLog` throws inside the transaction, the business mutation is rolled back.
- [ ] Verify that if the business mutation fails (e.g., `NOT_FOUND` or constraint error), no `audit_logs` row is persisted.
- [ ] Verify `redactAuditMetadata` replaces `password`, `token`, `apiKey`, and nested `authorization` keys with `'[REDACTED]'`.
- [ ] Verify the application database role receives a permission-denied error when attempting `UPDATE` or `DELETE` on `audit_logs`.

## 14. When NOT to Use It
- High-frequency, non-security telemetry (e.g., mouse clicks, video heartbeats, or `GET` page views) — writing those to a primary OLTP `audit_logs` table will saturate disk I/O and connection pools; use an analytics pipeline instead.
- Ephemeral debug diagnostics — use structured application logs with correlation IDs rather than immutable compliance tables.

## 15. Related Patterns
- [Multi-Tenancy Scoping](./01-multi-tenancy-scoping.md)
- [Authorisation Enforcement Points](./02-authorisation-enforcement-points.md)
- [Request Context and Correlation IDs](./04-request-context-and-correlation-ids.md)
- [Dual Writes Anti-Pattern](../../anti-patterns-and-decisions/02-dual-writes.md)

## 16. Interview Questions
1. **Why write audit logs inside the same SQL transaction instead of publishing them to Kafka/HTTP after commit?**
   <details><summary>Answer</summary>Writing after commit is a dual-write: if the process crashes or the message broker is unreachable after the SQL `COMMIT`, the business state changed without an audit record. Sharing the transaction guarantees atomicity—either both commit or both roll back.</details>
2. **How do you prevent an attacker with a compromised application process from erasing their tracks in `audit_logs`?**
   <details><summary>Answer</summary>Connect the application using a least-privilege DB role that has `INSERT` and `SELECT` privileges on `audit_logs` but has `UPDATE`, `DELETE`, and `TRUNCATE` revoked (or blocked by triggers), and periodically archive/replicate logs to an external immutable store.</details>
3. **What is the difference between `actor_id` and `impersonator_id`?**
   <details><summary>Answer</summary>`actor_id` is the user account whose permissions and tenancy are being exercised, while `impersonator_id` records the internal admin or support engineer who initiated the impersonation session. Recording both prevents support actions from being misattributed to the customer.</details>

## 17. Exercises
1. Write a SQL migration that creates a monthly-partitioned `audit_logs` table in PostgreSQL and revokes `UPDATE`/`DELETE` from `app_role`.
2. Extend `redactAuditMetadata` to mask email addresses (e.g., `a***@example.com`) while preserving domain names for debugging.
3. Add an integration test that injects a failure into `appendAuditLog` and asserts the preceding `UPDATE` was rolled back.

## 18. Summary
- Record `(actor_id, impersonator_id, tenant_id, action, target_type, target_id, request_id, created_at)` in an append-only `audit_logs` table.
- Execute the audit `INSERT` inside the **same database transaction** as critical mutations to eliminate dual-write gaps.
- Always redact passwords, tokens, and sensitive PII before persisting `metadata`, and revoke `UPDATE`/`DELETE` permissions on `audit_logs` from the application DB user.

## 19. Further Reading
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [PostgreSQL Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/publications/detail/sp/800-92/final)

---
**Navigation:** [Previous: —](./README.md) | [Section Index](./README.md) | [Next: Multi-Tenancy Scoping](./01-multi-tenancy-scoping.md)
