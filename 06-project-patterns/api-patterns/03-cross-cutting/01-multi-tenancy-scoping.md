# Multi-Tenancy Scoping

> **Intent:** Derive `tenantId` exclusively from the verified auth session/token (or verified path org membership), never from an unverified request body field, and enforce `WHERE tenant_id = :auth_tenant_id` in every repository query plus optional PostgreSQL Row-Level Security (RLS).

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend / Security & Data Isolation |
| **Prerequisites** | [Module Overview](./README.md), [Authorisation Enforcement Points](./02-authorisation-enforcement-points.md) |
| **Datastores** | Primary SQL DB (PostgreSQL with RLS, MySQL, SQLite) |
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
In a B2B SaaS application where thousands of organizations share the same database tables, a single missing `WHERE tenant_id = ...` clause—or trusting a `tenantId` sent in `req.body`—causes a catastrophic cross-tenant data leak (Broken Object Level Authorization / IDOR). Even if an engineer remembers to filter `SELECT` queries, forgetting `tenant_id` on an `UPDATE`, `DELETE`, or foreign-key reference lets Tenant A overwrite or link to Tenant B's records.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Trusting client-supplied tenantId + querying by primary key alone
export async function getInvoiceNaive(db, req) {
  // 1. Trusts req.query.tenantId or req.body.tenantId without verifying membership!
  // 2. Queries by invoice id alone: any authenticated user who guesses an ID reads another org's invoice.
  const { rows } = await db.query(
    'SELECT * FROM invoices WHERE id = $1',
    [req.params.invoiceId]
  );
  return rows[0];
}

export async function createProjectNaive(db, req) {
  // Trusts req.body.tenantId directly — attacker supplies victim's tenantId!
  return db.query(
    'INSERT INTO projects (tenant_id, name) VALUES ($1, $2) RETURNING *',
    [req.body.tenantId, req.body.name]
  );
}
```
**Why the naive approach breaks:**
- **Tenant spoofing:** An attacker authenticates as Tenant A, sends `{ "tenantId": "tenant_b_uuid", "name": "evil" }` in the request body, and writes into Tenant B's workspace.
- **Missing query scope:** Querying `WHERE id = $1` without `AND tenant_id = $2` exposes any tenant's data if IDs are sequential or leaked.
- **No defense-in-depth:** If a developer forgets `AND tenant_id = $2` in one repository method, nothing at the database layer stops the cross-tenant read or write.

## 3. Forces and Constraints
- **Verified Tenant Derivation:** `tenantId` must come from the signed JWT/session claim or be verified against a `memberships` table when supplied via URL path (`/orgs/:orgId/...`).
- **Mandatory Repository Scoping:** Every repository method must require `ctx.tenantId` and include `tenant_id = $N` in `SELECT`, `UPDATE`, and `DELETE` predicates.
- **Composite Integrity:** Foreign keys between tenant-owned tables should include `tenant_id` (`FOREIGN KEY (tenant_id, project_id) REFERENCES projects(tenant_id, id)`) so a row in Tenant A can never reference a parent row in Tenant B.
- **Database Defense-in-Depth:** PostgreSQL Row-Level Security (RLS) provides a second safety net if an application query omits the `WHERE` clause.

## 4. The Pattern
Resolve `tenantId` once at the authentication/membership middleware boundary into an immutable `RequestContext`. Pass `ctx.tenantId` into every service and repository call, enforce `WHERE tenant_id = $N` in all SQL statements, and optionally bind `app.current_tenant_id` per transaction for PostgreSQL RLS.

```mermaid
flowchart LR
    Client["Client Request"] --> Auth["Auth Middleware (Verify JWT / Session)"]
    Auth --> OrgCheck{"Path :orgId present?"}
    OrgCheck -->|Yes| VerifyMember["Verify (user_id, org_id) in memberships"]
    OrgCheck -->|No| TokenTenant["Read tenant_id from verified token"]
    VerifyMember --> Ctx["Immutable ctx.tenantId"]
    TokenTenant --> Ctx
    Ctx --> Repo["Repository: WHERE tenant_id = $ctx.tenantId"]
    Repo --> RLS["PostgreSQL RLS: tenant_id = current_setting('app.current_tenant_id')"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
function resolveTenantContext(authSession, pathOrgId):
  if pathOrgId is present:
    membership = db.queryOne(
      "SELECT tenant_id, role FROM memberships WHERE user_id = ? AND tenant_id = ?",
      authSession.userId, pathOrgId
    )
    if not membership: throw Forbidden("Not a member of this organization")
    return { userId: authSession.userId, tenantId: membership.tenant_id, role: membership.role }
  else:
    if not authSession.tenantId: throw Unauthorized("Missing tenant claim")
    return { userId: authSession.userId, tenantId: authSession.tenantId, role: authSession.role }

function listInvoices(db, ctx, limit):
  return db.query(
    "SELECT id, amount_cents, status FROM invoices WHERE tenant_id = ? ORDER BY created_at DESC LIMIT ?",
    ctx.tenantId, limit
  )
```

### Clean JavaScript Implementation
```js
export async function resolveTenantMiddleware(pool, req, res, next) {
  // req.auth is populated by verified JWT/session middleware
  const auth = req.auth;
  if (!auth?.userId) {
    return res.status(401).json({ title: 'Unauthorized', status: 401 });
  }

  let tenantId = auth.tenantId;
  let role = auth.role;

  // If route is org-scoped (/orgs/:orgId/...), verify membership in DB
  if (req.params?.orgId) {
    const { rows } = await pool.query(
      `SELECT tenant_id, role
       FROM memberships
       WHERE user_id = $1 AND tenant_id = $2`,
      [auth.userId, req.params.orgId]
    );
    if (rows.length === 0) {
      return res.status(403).json({ title: 'Forbidden', status: 403 });
    }
    tenantId = rows[0].tenant_id;
    role = rows[0].role;
  }

  if (!tenantId) {
    return res.status(403).json({ title: 'Tenant context required', status: 403 });
  }

  // Never read tenantId from req.body or req.query
  req.ctx = Object.freeze({
    actorId: auth.userId,
    impersonatorId: auth.impersonatorId ?? null,
    tenantId,
    role,
    requestId: req.ctx?.requestId,
  });

  return next();
}

export function createInvoiceRepository(pool) {
  async function withTenantTx(ctx, fn) {
    if (!ctx?.tenantId) {
      throw new Error('Repository call rejected: missing ctx.tenantId');
    }
    const client = await pool.connect();
    try {
      await client.query('BEGIN');
      // Optional defense-in-depth for PostgreSQL RLS
      await client.query(`SELECT set_config('app.current_tenant_id', $1, true)`, [ctx.tenantId]);
      const result = await fn(client);
      await client.query('COMMIT');
      return result;
    } catch (err) {
      await client.query('ROLLBACK');
      throw err;
    } finally {
      client.release();
    }
  }

  return {
    async findById(ctx, invoiceId) {
      return withTenantTx(ctx, async (client) => {
        const { rows } = await client.query(
          `SELECT id, tenant_id, amount_cents, status, created_at
           FROM invoices
           WHERE id = $1 AND tenant_id = $2`,
          [invoiceId, ctx.tenantId]
        );
        return rows[0] ?? null;
      });
    },

    async deleteDraft(ctx, invoiceId) {
      return withTenantTx(ctx, async (client) => {
        const { rowCount } = await client.query(
          `DELETE FROM invoices
           WHERE id = $1 AND tenant_id = $2 AND status = 'draft'`,
          [invoiceId, ctx.tenantId]
        );
        return rowCount > 0;
      });
    },
  };
}
```

### Step-by-Step Explanation
1. **`resolveTenantMiddleware`:** Extracts `userId` from `req.auth` (verified token/session). If the URL specifies `:orgId`, it queries `memberships` to prove the user belongs to that tenant; otherwise it uses the signed `auth.tenantId`. It explicitly ignores `req.body.tenantId` and `req.query.tenantId`.
2. **Frozen Context (`Object.freeze`):** Prevents downstream handlers from mutating `req.ctx.tenantId`.
3. **Repository Guard:** `withTenantTx` throws immediately if `ctx.tenantId` is missing, ensuring no un-scoped call can accidentally run.
4. **Defense-in-Depth (`set_config` + `WHERE`):** Every query includes `AND tenant_id = $2`, *and* `set_config('app.current_tenant_id', $1, true)` scopes the transaction for PostgreSQL RLS (`true` = transaction-local, so pooled connections never leak tenant state).

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    participant Attacker as Client (Tenant A Token)
    participant MW as Tenant Middleware
    participant Repo as Invoice Repository
    participant DB as PostgreSQL (with RLS)

    Attacker->>MW: GET /invoices/inv_B { body: { tenantId: "tenant_B" } }
    MW->>MW: Ignore body.tenantId; read ctx.tenantId = "tenant_A"
    MW->>Repo: findById(ctx, "inv_B")
    Repo->>DB: BEGIN; SELECT set_config('app.current_tenant_id', 'tenant_A', true)
    Repo->>DB: SELECT ... FROM invoices WHERE id = 'inv_B' AND tenant_id = 'tenant_A'
    DB-->>Repo: 0 rows (both WHERE and RLS block Tenant B row)
    Repo->>DB: COMMIT
    Repo-->>Attacker: 404 Not Found
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE invoices (
  id           UUID PRIMARY KEY,
  tenant_id    UUID NOT NULL REFERENCES tenants(id),
  amount_cents BIGINT NOT NULL CHECK (amount_cents >= 0),
  status       TEXT NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  -- Composite unique key enables tenant-safe foreign keys from child tables
  UNIQUE (tenant_id, id)
);

-- Always lead composite indexes with tenant_id for partition/range efficiency
CREATE INDEX idx_invoices_tenant_created
  ON invoices (tenant_id, created_at DESC);

-- Enable PostgreSQL Row-Level Security (RLS)
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy ON invoices
  USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid)
  WITH CHECK (tenant_id = current_setting('app.current_tenant_id', true)::uuid);
```

## 8. Trace Tables (Naive vs Fixed)

| Step | Naive Approach | Fixed Approach |
| :--- | :--- | :--- |
| 1 | Tenant A sends `POST /projects` with `body.tenantId = "tenant_B"`. | `resolveTenantMiddleware` ignores `body.tenantId`; sets `ctx.tenantId = "tenant_A"`. |
| 2 | Naive handler inserts row with `tenant_id = "tenant_B"`. | Repository inserts with `ctx.tenantId` (`"tenant_A"`). |
| 3 | Tenant A queries `GET /invoices/inv_B` (`WHERE id = 'inv_B'`). | Repository queries `WHERE id = 'inv_B' AND tenant_id = 'tenant_A'`. |
| 4 | **Result:** Tenant A creates data in Tenant B and reads Tenant B's invoice. | **Result:** Tenant A cannot write to Tenant B and receives `404` on `inv_B`. |

## 9. Round Trips, Locks & Consistency Level
- **Round Trips:** For token-scoped routes, 0 extra round trips; for `/orgs/:orgId/...` routes, 1 indexed membership lookup (cacheable in Redis with short TTL or token claims). If using `set_config`, batch it in the transaction preamble or `BEGIN` block.
- **Locks:** Leading indexes with `(tenant_id, ...)` keeps index scans tight and prevents cross-tenant lock contention.
- **Consistency Level:** `READ COMMITTED` is sufficient; `set_config(..., true)` ensures transaction-local isolation across PgBouncer/connection pools.

## 10. Failure Modes & Edge Cases
- **Connection Pool Leakage with `SET`:** Using `SET app.current_tenant_id = '...'` (session-level) instead of `SET LOCAL` / `set_config(..., true)` (transaction-local) leaks the previous request's tenant onto the next request reusing the pooled connection! Always use transaction-local `set_config(..., true)`.
- **Table Owner Bypassing RLS:** In PostgreSQL, the table owner and `SUPERUSER` bypass RLS by default unless `FORCE ROW LEVEL SECURITY` is enabled and the app connects as a non-superuser role.
- **Background Jobs:** Cron jobs and queue workers have no HTTP request. Always store `tenant_id` in the job payload and pass a constructed `ctx = { tenantId: job.tenantId, ... }` into the same tenant-scoped repositories.

## 11. Security & Privacy Notes
- **404 vs 403 on Cross-Tenant IDs:** Return `404 Not Found` (not `403 Forbidden`) when `WHERE id = $1 AND tenant_id = $2` returns 0 rows, so attackers cannot probe whether a specific UUID exists in another tenant.
- **Never Trust Client Headers/Body:** Even an internal `X-Tenant-Id` header must be stripped at the edge unless signed by an authenticated API gateway.

## 12. Datastore Variants
- **PostgreSQL:** `WHERE tenant_id = $N` + `ENABLE/FORCE ROW LEVEL SECURITY` with `set_config('app.current_tenant_id', $1, true)`.
- **MySQL:** No native RLS; enforce `WHERE tenant_id = ?` in repositories and use composite `(tenant_id, id)` foreign keys.
- **SQLite:** Single-file/per-tenant DB is viable for small deployments; in shared SQLite tables, enforce `WHERE tenant_id = ?` in a wrapper query builder.
- **Redis:** Prefix every key with the tenant ID: `tenant:{tenantId}:rate_limit:{key}` so keyspaces cannot collide.
- **MongoDB / DynamoDB:** Include `tenantId` in every query filter (`{ _id, tenantId }`) and use `tenantId` as the DynamoDB Partition Key (`PK = TENANT#<id>`).
- **Client State:** Client stores active `orgId` only for UI routing/display; the server always re-verifies membership or signed token claims.

## 13. Test Checklist
- [ ] Verify sending `tenantId` in `req.body` or `req.query` for another tenant has zero effect on created or queried records.
- [ ] Verify Tenant A requesting Tenant B's resource ID returns `404` (not `200` and not `500`).
- [ ] Verify PostgreSQL RLS blocks a raw query executed inside a transaction with `app.current_tenant_id = 'tenant_A'` even if the SQL omits `WHERE tenant_id = ...`.
- [ ] Verify connection pooling does not leak `app.current_tenant_id` from Request 1 to Request 2 on the same pool connection.
- [ ] Verify background job handlers reject jobs missing `tenantId`.

## 14. When NOT to Use It
- **Public, non-tenant catalog data** (e.g., global currency codes, country lists, public documentation) — those tables have no `tenant_id` column and should be explicitly separated from tenant-scoped tables.
- **Single-tenant dedicated deployments** where each customer has an isolated physical database and application instance.

## 15. Related Patterns
- [Audit Logging](./00-audit-logging.md)
- [Authorisation Enforcement Points](./02-authorisation-enforcement-points.md)
- [Trusting Client State Anti-Pattern](../../anti-patterns-and-decisions/05-trusting-client-state.md)

## 16. Interview Questions
1. **Why is `SET LOCAL` (or `set_config(..., true)`) critical when using PostgreSQL RLS with a connection pool?**
   <details><summary>Answer</summary>Session-level `SET` persists on the underlying TCP connection after it returns to the pool, causing the next request from a different tenant to inherit the wrong `app.current_tenant_id`. Transaction-local settings automatically reset at `COMMIT` or `ROLLBACK`.</details>
2. **Why should foreign keys in a multi-tenant schema include `tenant_id` as a composite key?**
   <details><summary>Answer</summary>A single-column FK `REFERENCES projects(id)` allows a bug in Tenant A to insert an invoice pointing to a `project_id` owned by Tenant B. A composite FK `(tenant_id, project_id) REFERENCES projects(tenant_id, id)` makes cross-tenant references impossible at the schema level.</details>
3. **Why return `404` instead of `403` when a tenant-scoped lookup finds no matching row?**
   <details><summary>Answer</summary>Returning `403` confirms to an attacker that the requested ID exists in another tenant (ID enumeration), whereas `404` leaks nothing about other tenants' records.</details>

## 17. Exercises
1. Add a composite foreign key `(tenant_id, project_id)` to a `tasks` table in SQL and test that inserting a task with Tenant A's ID and Tenant B's `project_id` fails with a FK violation.
2. Write a test that runs two concurrent requests through a 1-connection `pg.Pool` (`max: 1`) for Tenant A and Tenant B, asserting zero cross-tenant leakage.

## 18. Summary
- Derive `tenantId` solely from verified auth tokens/sessions or verified `memberships` records—never from `req.body` or `req.query`.
- Enforce `WHERE tenant_id = $N` in every repository query and lead composite indexes with `tenant_id`.
- Pair application scoping with PostgreSQL `FORCE ROW LEVEL SECURITY` and transaction-local `set_config(..., true)` for defense-in-depth.

## 19. Further Reading
- [PostgreSQL Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [OWASP Broken Object Level Authorization (API1:2023)](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- [AWS SaaS Tenant Isolation Strategies](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/tenant-isolation.html)

---
**Navigation:** [Previous: Audit Logging](./00-audit-logging.md) | [Section Index](./README.md) | [Next: Authorisation Enforcement Points](./02-authorisation-enforcement-points.md)
