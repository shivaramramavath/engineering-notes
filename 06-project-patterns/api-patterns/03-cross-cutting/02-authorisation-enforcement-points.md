# Authorisation Enforcement Points

> **Intent:** Enforce coarse authentication and role gates at the Route/Middleware boundary, and enforce object-level ownership and domain policy checks (`canEdit(actor, resource)`) inside the Service/Domain layer so background jobs and CLI callers also enforce authorization.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend / Security & Architecture |
| **Prerequisites** | [Module Overview](./README.md), [Multi-Tenancy Scoping](./01-multi-tenancy-scoping.md) |
| **Datastores** | Primary SQL DB, Optional Policy Cache (Redis) |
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
Teams often put all authorization logic into HTTP middleware (`requireRole('admin')`). That works for coarse endpoint gates, but it breaks down in two ways: (1) HTTP middleware does not have the domain object loaded yet, so it cannot check resource-level rules like "an editor can only edit documents they created unless the document is locked"; and (2) when the same service function is invoked by a webhook handler, a GraphQL resolver, a CLI script, or a queue worker, HTTP middleware is completely bypassed.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Authz only in Express middleware; service assumes caller is authorized
app.patch('/documents/:id', requireAuth, requireRole('editor', 'admin'), async (req, res) => {
  // Middleware checked role, NOT ownership or document lock state!
  const updated = await documentService.updateTitle(req.params.id, req.body.title);
  res.json(updated);
});

// Service has zero authorization checks:
export async function updateTitle(docId, title) {
  return db.query('UPDATE documents SET title = $1 WHERE id = $2 RETURNING *', [title, docId]);
}
```
**Why the naive approach breaks:**
- **Broken Object-Level Authorization (BOLA):** Any `editor` can overwrite another editor's draft or a locked document because the middleware only checked the user's static role.
- **Non-HTTP bypass:** A background job or internal RPC calling `documentService.updateTitle(...)` bypasses Express middleware entirely, executing un-authorized mutations.
- **Duplicate DB queries:** Putting object-level checks in middleware forces the middleware to `SELECT` the document, and then the service `SELECT`s it again.

## 3. Forces and Constraints
- **Fail-Closed Default:** Deny by default if actor context is missing or policy returns `false`.
- **Two-Layer Responsibility:**
  - **Route / Middleware:** Coarse authentication (valid token/session) + static role/scope check (`requireAuth`, `requireScope('billing:write')`).
  - **Service / Domain Layer:** Fine-grained, object-level policy (`canEditDocument(actor, doc)`) executed on the fetched entity before mutating.
- **Pure Policy Functions:** Keep `canEdit(actor, resource)` as pure, synchronous functions where possible so they are trivial to unit test without HTTP or DB mocks.

## 4. The Pattern
Split authorization into two explicit enforcement points: a **coarse transport gate** in middleware and a **fine-grained policy gate** inside the domain service.

```mermaid
flowchart TD
    Req["Caller (HTTP / Queue / CLI)"] --> Transport{"HTTP Route?"}
    Transport -->|Yes| MW["Middleware: Verify Auth + Coarse Role/Scope"]
    MW -->|401/403| Reject1["Reject Early"]
    MW -->|Pass| Svc["Service Layer: Load Resource (Tenant-Scoped)"]
    Transport -->|No (Job/CLI)| Svc
    Svc --> Policy["Domain Policy: canEdit(actor, resource)"]
    Policy -->|False| Reject2["Throw ForbiddenError (403)"]
    Policy -->|True| Mutate["Execute Mutation"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// Pure domain policy
function canEditDocument(actor, doc):
  if actor.tenantId != doc.tenantId: return false
  if doc.status == "locked": return actor.role == "admin"
  if actor.role == "admin": return true
  if actor.role == "editor": return doc.ownerId == actor.id
  return false

// Service layer enforcement
function updateDocumentTitle(repo, actor, docId, newTitle):
  doc = repo.findById(actor.tenantId, docId)
  if not doc: throw NotFoundError()
  if not canEditDocument(actor, doc):
    throw ForbiddenError("Actor cannot edit this document")
  return repo.updateTitle(actor.tenantId, docId, newTitle)
```

### Clean JavaScript Implementation
```js
export class ForbiddenError extends Error {
  constructor(message = 'Forbidden') {
    super(message);
    this.name = 'ForbiddenError';
    this.status = 403;
  }
}

export class NotFoundError extends Error {
  constructor(message = 'Not Found') {
    super(message);
    this.name = 'NotFoundError';
    this.status = 404;
  }
}

// 1. Coarse Transport Middleware (HTTP boundary)
export function requireRoles(...allowedRoles) {
  const allowed = new Set(allowedRoles);
  return (req, res, next) => {
    if (!req.ctx?.actorId) {
      return res.status(401).json({ title: 'Unauthorized', status: 401 });
    }
    if (!allowed.has(req.ctx.role)) {
      return res.status(403).json({ title: 'Insufficient role', status: 403 });
    }
    return next();
  };
}

// 2. Pure Domain Policy (Reusable across HTTP, Jobs, CLI)
export function canEditDocument(actor, doc) {
  if (!actor || !doc) return false;
  if (actor.tenantId !== doc.tenantId) return false;
  if (doc.isLocked) return actor.role === 'admin';
  if (actor.role === 'admin') return true;
  if (actor.role === 'editor') return doc.ownerId === actor.actorId;
  return false;
}

// 3. Service-Layer Enforcement
export function createDocumentService(docRepo) {
  return {
    async updateTitle(actor, docId, newTitle) {
      if (!actor?.actorId || !actor?.tenantId) {
        throw new ForbiddenError('Authenticated actor context required');
      }

      const doc = await docRepo.findById(actor.tenantId, docId);
      if (!doc) {
        throw new NotFoundError('Document not found');
      }

      if (!canEditDocument(actor, doc)) {
        throw new ForbiddenError('You do not have permission to edit this document');
      }

      return docRepo.updateTitle(actor.tenantId, docId, newTitle, doc.version);
    },
  };
}
```

### Step-by-Step Explanation
1. **`requireRoles` (Middleware):** Rejects unauthenticated callers (`401`) and roles like `viewer` (`403`) at the HTTP edge before any database query runs.
2. **`canEditDocument` (Pure Policy):** Encodes object-level rules—tenant match, lock status (`isLocked`), admin override, and editor ownership (`doc.ownerId === actor.actorId`). Zero side effects, zero DB dependencies.
3. **`createDocumentService.updateTitle` (Service Gate):** Enforces that `actor` context exists (protecting CLI/job callers), loads the document once via tenant-scoped `docRepo.findById`, evaluates `canEditDocument(actor, doc)`, and passes `doc.version` for optimistic concurrency on update.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    participant Client as Editor (user_1)
    participant MW as Route Middleware
    participant Svc as DocumentService
    participant Policy as canEditDocument()
    participant DB as DocumentRepo

    Client->>MW: PATCH /documents/doc_9 { title: "New" }
    MW->>MW: Verify auth + role in ['editor', 'admin'] -> Pass
    MW->>Svc: updateTitle(actor=user_1, "doc_9", "New")
    Svc->>DB: findById(tenant_1, "doc_9")
    DB-->>Svc: { id: "doc_9", ownerId: "user_2", isLocked: false }
    Svc->>Policy: canEditDocument(user_1, doc_9)
    Policy-->>Svc: false (ownerId "user_2" != "user_1")
    Svc-->>Client: 403 Forbidden
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE documents (
  id         UUID PRIMARY KEY,
  tenant_id  UUID NOT NULL,
  owner_id   UUID NOT NULL,
  title      TEXT NOT NULL,
  is_locked  BOOLEAN NOT NULL DEFAULT FALSE,
  version    INT NOT NULL DEFAULT 1,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_documents_tenant_owner
  ON documents (tenant_id, owner_id);
```

## 8. Trace Tables (Naive vs Fixed)

| Step | Naive (Middleware-Only Authz) | Fixed (Middleware + Service Policy) |
| :--- | :--- | :--- |
| 1 | `editor_1` calls `PATCH /documents/doc_2` (owned by `editor_2`). | `editor_1` calls `PATCH /documents/doc_2`. |
| 2 | Middleware checks `role === 'editor'` -> passes. | Middleware checks `role === 'editor'` -> passes. |
| 3 | Service runs `UPDATE documents SET title = ...` with no ownership check. | Service loads `doc_2`, runs `canEditDocument(editor_1, doc_2)` -> `false`. |
| 4 | **Result:** `editor_1` overwrites `editor_2`'s document. | **Result:** Throws `ForbiddenError` (`403`), zero mutation. |

## 9. Round Trips, Locks & Consistency Level
- **Round Trips:** Loading the resource once in the service for both policy evaluation and versioned update avoids the double-fetch caused by object-level middleware.
- **Locks:** Use optimistic concurrency (`WHERE id = $1 AND tenant_id = $2 AND version = $3`) on the update so an admin locking the document concurrently prevents a stale editor write.
- **Consistency Level:** `READ COMMITTED` with optimistic version check (`version = $3`).

## 10. Failure Modes & Edge Cases
- **TOCTOU Between Policy Check and Update:** If an admin locks a document between `findById` and `updateTitle`, optimistic locking (`WHERE version = :v AND is_locked = FALSE`) catches the race at the DB boundary.
- **System / Cron Actors:** Automated background jobs (e.g., auto-archiver) should pass an explicit system actor (`{ actorId: 'system:archiver', role: 'system', tenantId }`) rather than bypassing policy checks with `skipAuth: true` flags.
- **UI Desync:** The frontend may hide an "Edit" button, but the backend must still enforce `canEditDocument` because clients can craft raw HTTP requests.

## 11. Security & Privacy Notes
- **Never Rely on UI Hiding:** Hiding buttons in React/Vue is UX, not security. Every mutation endpoint and service method must enforce authorization.
- **Attribute-Based / ReBAC Scaling:** When rules grow beyond simple owner/role checks (e.g., shared folders, group hierarchies), keep the exact same service-layer `canEdit(actor, resource)` interface and swap the implementation to query a relationship table or policy engine (e.g., OPA/Cedar).

## 12. Datastore Variants
- **PostgreSQL / MySQL / SQLite:** Store `owner_id`, `role`, and resource state (`is_locked`, `status`) on the entity row; evaluate policy in the service and guard writes with `WHERE tenant_id = ? AND version = ?`.
- **Redis:** Cache user role/permissions briefly (with invalidation on role change) for coarse middleware, but evaluate object ownership against authoritative DB state.
- **MongoDB / DynamoDB:** Fetch the document, evaluate `canEdit(actor, doc)` in the service, and apply conditional write (`ConditionExpression: "version = :v"`).
- **Client State:** Client receives computed `permissions: { canEdit: true, canDelete: false }` in DTOs for UI rendering, while the server remains the sole enforcement authority.

## 13. Test Checklist
- [ ] Unit test `canEditDocument` for all role × state combinations (`admin`, `editor` owner, `editor` non-owner, `viewer`, `isLocked = true`, cross-tenant).
- [ ] Integration test that `requireRoles('admin', 'editor')` returns `401` without auth and `403` for `viewer`.
- [ ] Integration test calling `documentService.updateTitle` directly (bypassing HTTP) with an unauthorized actor throws `ForbiddenError`.
- [ ] Integration test verifying `404` is returned when `docId` belongs to another tenant.

## 14. When NOT to Use It
- **Public read endpoints** (e.g., `GET /health`, `GET /public/pricing`) where no user identity or object ownership applies.
- **Purely static RBAC CRUD** where every resource in a tenant is equally editable by all admins and there are no per-object ownership/state rules (though keeping a `canAccess(actor, resource)` hook in the service is still cheap and future-proof).

## 15. Related Patterns
- [Multi-Tenancy Scoping](./01-multi-tenancy-scoping.md)
- [Audit Logging](./00-audit-logging.md)
- [Layers and Interfaces](../00-foundations/00-layers-and-interfaces.md)

## 16. Interview Questions
1. **Why shouldn't object-level ownership checks (`doc.ownerId === user.id`) live in Express/HTTP middleware?**
   <details><summary>Answer</summary>First, middleware would have to query the database for the resource, causing a duplicate query when the service loads it again. Second, any non-HTTP caller (queue worker, cron job, CLI) would bypass the HTTP middleware and skip the ownership check.</details>
2. **How do you handle authorization for background workers that have no HTTP user?**
   <details><summary>Answer</summary>Construct an explicit `actor` context (either the originating user's `actorId` + `tenantId` serialized in the job payload, or a scoped `system` actor) and pass it through the same service-layer policy checks.</details>
3. **Why keep policy predicates like `canEditDocument(actor, doc)` as pure functions?**
   <details><summary>Answer</summary>Pure functions have no I/O dependencies, making it fast and trivial to exhaustively unit-test every role, ownership, and state edge case.</details>

## 17. Exercises
1. Extend `canEditDocument` to support a `collaboratorIds` array on `doc` so invited editors can also edit unlocked documents.
2. Add an `audit_logs` call inside `documentService.updateTitle` so both `403` denials (optional security log) and successful edits are traceable.

## 18. Summary
- **Route/Middleware:** Enforce coarse authentication and static role/scope gates early.
- **Service/Domain Layer:** Enforce object-level ownership and state policies (`canEdit(actor, resource)`) so all callers—HTTP, jobs, CLI—are protected.
- **Pure Policies:** Keep policy functions pure and fail-closed.

## 19. Further Reading
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Martin Fowler — PresentationDomainDataLayering](https://martinfowler.com/bliki/PresentationDomainDataLayering.html)

---
**Navigation:** [Previous: Multi-Tenancy Scoping](./01-multi-tenancy-scoping.md) | [Section Index](./README.md) | [Next: Feature Flags](./03-feature-flags.md)
