# Soft Delete and Restore

> **Intent:** Support reversible deletions and auditability via `deleted_at` timestamps, partial unique indexes for active rows, and conflict-safe `POST /items/:id/restore` semantics.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [CRUD with Conflict Semantics](./00-crud-with-conflict-semantics.md), [Audit Logging](../03-cross-cutting/00-audit-logging.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis, MongoDB, DynamoDB, Client State |
| **Estimated Time** | 25–30 min |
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

A user accidentally deletes a project or workspace item (`DELETE /items/itm_42`) and immediately clicks "Undo" (`POST /items/itm_42/restore`). Meanwhile, another user might have created a brand-new active item using the same unique `slug` or `email` while the original item was in the trash.

If you implement soft delete with a naive `is_deleted BOOLEAN` and a global `UNIQUE (tenant_id, slug)` constraint:
1. **Unique-key lockouts:** Deleting `slug = 'billing'` still blocks anyone from creating a new active item with `slug = 'billing'`.
2. **Restore crashes (`500`):** If you use a partial unique index (`WHERE deleted_at IS NULL`) so new items can reuse `'billing'`, then restoring the old item collides with the new active item and throws an unhandled `23505` unique violation.
3. **Leaked deleted rows:** Forgetting `AND deleted_at IS NULL` in even one `SELECT` or `JOIN` leaks trashed records into search results and reports.

## 2. The Naive Approach (and Why It Fails)

```sql
-- NAIVE: Global UNIQUE constraint + boolean flag without conflict handling
CREATE TABLE items (
    id TEXT PRIMARY KEY,
    tenant_id TEXT NOT NULL,
    slug TEXT NOT NULL,
    is_deleted BOOLEAN NOT NULL DEFAULT FALSE,
    UNIQUE (tenant_id, slug) -- Blocks creating a new 'billing' item after soft delete!
);
```

Why this fails:
- **Blocks slug/email reuse:** A soft-deleted user (`alice@acme.com`) permanently blocks re-inviting `alice@acme.com`.
- **Non-idempotent / sloppy timestamping:** Overwriting `deleted_at = NOW()` without `AND deleted_at IS NULL` corrupts the original deletion timestamp if `DELETE` is retried.
- **Unhandled restore collision:** Clearing `deleted_at = NULL` without catching `23505` turns a normal domain conflict into a `500 Internal Server Error`.

## 3. Forces and Constraints

- **Partial unique index:** Enforce uniqueness only on active rows (`WHERE deleted_at IS NULL`) so deleted slugs/emails can be reused by new records.
- **Timestamp over boolean:** Store `deleted_at TIMESTAMPTZ NULL` (and optionally `deleted_by`) so you know *when* it was deleted and can schedule retention purges.
- **Idempotent vs strict `DELETE`:** `DELETE /items/:id` updates `WHERE id = :id AND deleted_at IS NULL` and returns `204 No Content` (either strictly `404` if already deleted, or idempotent `204`—choose one explicitly; `WHERE id = :id AND deleted_at IS NULL` prevents clobbering the original `deleted_at`).
- **Conflict-safe restore:** `POST /items/:id/restore` executes `WHERE id = :id AND deleted_at IS NOT NULL RETURNING *` and translates unique-index violations (`23505`) into `409 Conflict`.

## 4. The Pattern

1. **Delete (`DELETE /items/:id`):** Atomically set `deleted_at = NOW()` where `id = $1 AND tenant_id = $2 AND deleted_at IS NULL`. Return `204 No Content` on success (or `404 Not Found` if missing/already deleted, depending on idempotency contract).
2. **Restore (`POST /items/:id/restore`):** Atomically clear `deleted_at = NULL` where `id = $1 AND tenant_id = $2 AND deleted_at IS NOT NULL RETURNING *`. Catch unique-constraint violation (`23505`) and return `409 Conflict` with Problem Details explaining that an active item already owns the unique key.
3. **Active-only read views / partial index:** Create `CREATE UNIQUE INDEX ... ON items (tenant_id, slug) WHERE deleted_at IS NULL` and scope all standard queries with `deleted_at IS NULL`.

```mermaid
stateDiagram-v2
    [*] --> Active: "POST /items (deleted_at = NULL)"
    Active --> SoftDeleted: "DELETE /items/:id -> 204 No Content"
    SoftDeleted --> Active: "POST /items/:id/restore -> 200 OK"
    SoftDeleted --> Conflict409: "Restore when slug reused -> 409 Conflict"
    SoftDeleted --> Purged: "Retention Worker (> 30d) -> Hard DELETE"
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE ItemStore
    FUNCTION softDelete(tenantId, itemId, deletedBy) -> Boolean
    FUNCTION restore(tenantId, itemId) -> { restoredRow OR NULL }
    FUNCTION findStatus(tenantId, itemId) -> { exists, isDeleted }
END INTERFACE

FUNCTION handleDeleteItem(store, request)
    deleted = store.softDelete(request.tenantId, request.params.id, request.userId)
    IF deleted THEN
        RETURN { status: 204 }
    END IF
    RETURN { status: 404, problem: "Item not found" }
END FUNCTION

FUNCTION handleRestoreItem(store, request)
    TRY
        row = store.restore(request.tenantId, request.params.id)
        IF row IS PRESENT THEN
            RETURN { status: 200, body: row }
        END IF

        diag = store.findStatus(request.tenantId, request.params.id)
        IF NOT diag.exists THEN
            RETURN { status: 404, problem: "Item not found" }
        END IF
        RETURN { status: 409, problem: "Item is already active" }
    CATCH UniqueConstraintError
        RETURN { status: 409, problem: "Cannot restore: slug is already used by an active item" }
    END TRY
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export async function handleDeleteItem(store, req) {
  const deleted = await store.softDelete({
    tenantId: req.tenantId,
    itemId: req.params.id,
    deletedBy: req.userId
  });

  if (!deleted) {
    return {
      status: 404,
      body: {
        type: 'https://example.com/probs/not-found',
        title: 'Not Found',
        status: 404,
        detail: `Active item ${req.params.id} was not found.`
      }
    };
  }

  return { status: 204 };
}

export async function handleRestoreItem(store, req) {
  try {
    const restored = await store.restore({
      tenantId: req.tenantId,
      itemId: req.params.id
    });

    if (restored) {
      return { status: 200, body: restored };
    }

    const status = await store.findStatus(req.tenantId, req.params.id);
    if (!status.exists) {
      return {
        status: 404,
        body: {
          type: 'https://example.com/probs/not-found',
          title: 'Not Found',
          status: 404,
          detail: `Item ${req.params.id} was not found.`
        }
      };
    }

    return {
      status: 409,
      body: {
        type: 'https://example.com/probs/already-active',
        title: 'Conflict',
        status: 409,
        detail: `Item ${req.params.id} is already active.`
      }
    };
  } catch (err) {
    // PostgreSQL 23505 / SQLite SQLITE_CONSTRAINT_UNIQUE / MySQL ER_DUP_ENTRY
    if (err.code === '23505' || err.code === 'SQLITE_CONSTRAINT_UNIQUE' || err.errno === 1062) {
      return {
        status: 409,
        body: {
          type: 'https://example.com/probs/slug-conflict',
          title: 'Conflict',
          status: 409,
          detail: 'Cannot restore item because another active item now uses its unique slug.'
        }
      };
    }
    throw err;
  }
}
```

### Step-by-Step Explanation

1. **`handleDeleteItem`:** Calls `store.softDelete`, which runs `UPDATE items SET deleted_at = NOW(), deleted_by = $3 WHERE id = $1 AND tenant_id = $2 AND deleted_at IS NULL`. Returning `204 No Content` signals successful deletion with an empty body.
2. **`handleRestoreItem`:** Calls `store.restore`, which runs `UPDATE items SET deleted_at = NULL, deleted_by = NULL WHERE id = $1 AND tenant_id = $2 AND deleted_at IS NOT NULL RETURNING *`.
3. **Diagnostic & Conflict Handling:** If `restore` returns `null`, `findStatus` distinguishes `404` (never existed or already purged) from `409` (already active). If the database throws a unique-constraint error (`23505`) because another active item claimed the slug while this item was deleted, it returns `409 Conflict`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant U1 as User 1
    participant U2 as User 2
    participant API as Items API
    participant DB as PostgreSQL

    U1->>API: DELETE /items/itm_1 (slug="billing")
    API->>DB: UPDATE items SET deleted_at = NOW() WHERE id='itm_1' AND deleted_at IS NULL
    DB-->>API: 1 row updated
    API-->>U1: 204 No Content

    U2->>API: POST /items { slug: "billing" }
    API->>DB: INSERT INTO items (slug="billing", deleted_at=NULL)
    DB-->>API: OK (partial unique index allows because itm_1 has deleted_at IS NOT NULL)
    API-->>U2: 201 Created (itm_2)

    U1->>API: POST /items/itm_1/restore
    API->>DB: UPDATE items SET deleted_at = NULL WHERE id='itm_1' AND deleted_at IS NOT NULL RETURNING *
    DB-->>API: Error 23505 (partial unique index collision with itm_2)
    API-->>U1: 409 Conflict (slug "billing" already in use)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE items (
    id          TEXT PRIMARY KEY,
    tenant_id   TEXT NOT NULL,
    slug        TEXT NOT NULL,
    name        TEXT NOT NULL,
    deleted_at  TIMESTAMPTZ NULL,
    deleted_by  TEXT NULL,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partial unique index: enforces uniqueness ONLY among active (non-deleted) rows
CREATE UNIQUE INDEX uq_items_tenant_slug_active
    ON items (tenant_id, slug)
    WHERE deleted_at IS NULL;

-- Partial index for fast active list queries
CREATE INDEX idx_items_tenant_active
    ON items (tenant_id, updated_at DESC)
    WHERE deleted_at IS NULL;

-- Soft delete statement
UPDATE items
SET deleted_at = NOW(), deleted_by = $3, updated_at = NOW()
WHERE id = $1 AND tenant_id = $2 AND deleted_at IS NULL;

-- Restore statement
UPDATE items
SET deleted_at = NULL, deleted_by = NULL, updated_at = NOW()
WHERE id = $1 AND tenant_id = $2 AND deleted_at IS NOT NULL
RETURNING *;
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Global `UNIQUE(tenant_id, slug)` + `is_deleted`):**

| Step | Action | DB State | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | `DELETE /items/itm_1` (`slug='billing'`) | `itm_1 (is_deleted=true, slug='billing')` | `204` |
| 2 | `POST /items { slug: 'billing' }` | Global `UNIQUE` rejects insert | **`409` / `500` — cannot reuse slug!** |

**Fixed (Partial Unique Index `WHERE deleted_at IS NULL` + Conflict-Safe Restore):**

| Step | Action | DB State | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | `DELETE /items/itm_1` (`slug='billing'`) | `itm_1 (deleted_at=T1, slug='billing')` | `204 No Content` |
| 2 | `POST /items { slug: 'billing' }` | `itm_2 (deleted_at=NULL, slug='billing')` | `201 Created` (partial index allows) |
| 3 | `POST /items/itm_1/restore` | `23505` on `uq_items_tenant_slug_active` | `409 Conflict` (clean Problem Details) |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 (`SELECT` to check `is_deleted` + `UPDATE`).
- **Fixed round trips:** 1 (`UPDATE ... WHERE deleted_at IS NULL` / `IS NOT NULL RETURNING *`), with 1 optional diagnostic `SELECT` only on the 0-row failure path.
- **Locking / Isolation:** Row-level `EXCLUSIVE` lock on the target row; partial unique index takes a brief index-insertion lock on `restore` under `READ COMMITTED`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Foreign key children** | Parent `project` is soft-deleted, but child `tasks` still have `deleted_at IS NULL` | Either cascade `deleted_at` in the same TX or filter child queries by parent `deleted_at IS NULL` |
| **Duplicate `DELETE` retry** | Network drops `204`; client retries `DELETE` | If strict `WHERE deleted_at IS NULL` returns `404`, client must treat `404` on `DELETE` as idempotent success, or return `204` when already deleted |
| **Unbounded trash growth** | Table bloats with millions of soft-deleted rows | Run a scheduled retention purge (`DELETE FROM items WHERE deleted_at < NOW() - INTERVAL '30 days'`) |
| **GDPR / Right-to-Erasure** | Soft delete keeps PII indefinitely | Hard-delete or crypto-shred PII fields immediately on GDPR erasure requests |

## 11. Security & Privacy Notes

- **GDPR / CCPA compliance:** Soft delete is **not** data deletion. If a user exercises Right-to-Erasure, hard-delete PII or overwrite PII columns (`email = 'deleted_' || id`) while retaining only anonymized audit IDs.
- **Authorization on Trash & Restore:** Enforce the same `tenant_id` and RBAC checks on `POST /items/:id/restore` and `GET /items?trashed=true` as on `DELETE`.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `CREATE UNIQUE INDEX ... ON items (tenant_id, slug) WHERE deleted_at IS NULL` | Native partial unique indexes; zero extra columns needed |
| **MySQL** | Generated column `active_marker TINYINT AS (IF(deleted_at IS NULL, 1, NULL)) STORED` + `UNIQUE (tenant_id, slug, active_marker)` | MySQL lacks `WHERE` on indexes; `NULL` values in `UNIQUE` indexes do not collide |
| **SQLite** | `CREATE UNIQUE INDEX ... ON items (tenant_id, slug) WHERE deleted_at IS NULL` | Partial indexes supported since SQLite 3.8.0 |
| **MongoDB** | `createIndex({ tenantId: 1, slug: 1 }, { unique: true, partialFilterExpression: { deletedAt: null } })` | `partialFilterExpression` only indexes `null` if field exists and is `null` |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "attribute_not_exists(deletedAt)"`; move/mirror unique lock item in `TransactWriteItems` | Use a separate `SLUG#<tenant>#<slug>` lock item deleted on soft-delete |
| **Redis** | Remove slug from `SADD active_slugs:<tenant>` on soft delete; `SADD` atomically on restore | Check `SADD` return value (`1` = acquired, `0` = `409 Conflict`) |
| **Client State** | Remove item from active list immediately; show "Undo" toast storing `itemId` for 10s calling `POST /items/:id/restore` | Handle `409` on Undo by prompting user to rename or view conflicting item |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Soft delete active item | `DELETE /items/itm_1` | `204 No Content`, `deleted_at` populated, excluded from `GET /items` |
| Reuse slug after soft delete | Soft-delete `slug='a'`, then `POST /items { slug: 'a' }` | `201 Created` |
| Restore with no conflict | `POST /items/itm_1/restore` when slug is free | `200 OK`, `deleted_at` is `NULL` |
| Restore with slug collision | `POST /items/itm_1/restore` after `itm_2` took `slug='a'` | `409 Conflict` Problem Details |
| Restore nonexistent item | `POST /items/itm_missing/restore` | `404 Not Found` |

## 14. When NOT to Use It

- **Immutable ledgers / event logs:** Financial transactions and audit trails should never be deleted or restored—append compensating/reversal entries instead.
- **Ephemeral caches / sessions / OTPs:** Hard-delete or TTL-expire immediately.
- **Strict regulatory erasure:** When legal requirements mandate immediate physical removal of records.

## 15. Related Patterns

- [CRUD with Conflict Semantics](./00-crud-with-conflict-semantics.md)
- [Audit Logging](../03-cross-cutting/00-audit-logging.md)
- [Multi-Tenancy Scoping](../03-cross-cutting/01-multi-tenancy-scoping.md)

## 16. Interview Questions

<details>
<summary>1. How do you allow creating a new user with email alice@acme.com after soft-deleting the old alice@acme.com?</summary>

Use a **partial unique index** (`CREATE UNIQUE INDEX uq_users_email_active ON users (tenant_id, email) WHERE deleted_at IS NULL` in PostgreSQL/SQLite, or a generated `NULL`-on-deleted column in MySQL). Uniqueness is enforced only for active rows, so soft-deleted rows do not block new registrations.

</details>

<details>
<summary>2. What should POST /items/:id/restore do if another active item reused the slug in the meantime?</summary>

The `UPDATE items SET deleted_at = NULL ...` will hit the partial unique index and raise a unique-constraint violation (`23505`). Catch that specific error code and return **`409 Conflict`** with a clear Problem Details message (or offer a `?newSlug=` override if the product supports renaming on restore).

</details>

<details>
<summary>3. Why is deleted_at TIMESTAMPTZ preferred over is_deleted BOOLEAN?</summary>

`deleted_at` records both *whether* the row is deleted (`IS NOT NULL`) and *when* it was deleted, enabling 30-day retention purge jobs, audit timelines, and MySQL generated-column unique-index tricks without adding a second column.

</details>

## 17. Exercises

<details>
<summary>Exercise 1: Write a retention purge query that safely deletes in small batches</summary>

```sql
-- Purge up to 500 soft-deleted items older than 30 days without locking the table
DELETE FROM items
WHERE id IN (
    SELECT id
    FROM items
    WHERE deleted_at IS NOT NULL
      AND deleted_at < NOW() - INTERVAL '30 days'
    LIMIT 500
    FOR UPDATE SKIP LOCKED
);
```

</details>

## 18. Summary

- `DELETE /items/:id` sets `deleted_at = NOW()` (`WHERE id = :id AND deleted_at IS NULL`) and returns **`204 No Content`**.
- `POST /items/:id/restore` clears `deleted_at = NULL` (`WHERE id = :id AND deleted_at IS NOT NULL RETURNING *`), catching unique-index conflicts and returning **`409 Conflict`** if another active item reused the slug/email.
- Pair `deleted_at` with partial unique indexes (`WHERE deleted_at IS NULL`) and scheduled hard-delete retention purges.

## 19. Further Reading

- [PostgreSQL Partial Indexes Documentation](https://www.postgresql.org/docs/current/indexes-partial.html)
- [Brandur — Soft Deletion Probably Isn't Worth It (Trade-offs & Patterns)](https://brandur.org/soft-deletion)

---

**Navigation:** [Previous: Partial Failure in Bulk Endpoints](./03-partial-failure-in-bulk-endpoints.md) | [Section Index](./README.md) | [Next: Long-Running Operations with 202 and Polling](./05-long-running-operations-with-202-and-polling.md)
