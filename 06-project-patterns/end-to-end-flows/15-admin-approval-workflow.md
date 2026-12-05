# End-to-End Flow 15: Admin Approval Workflow

> **Intent:** Prevent conflicting concurrent admin decisions (Approve vs Reject) using optimistic-locked single-statement state transitions, transactional audit logging, and clear `409 Conflict` UI feedback.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Frontend + Backend + SQL) |
| **Prerequisites** | [State Transitions in One Statement](../data-access/02-update/02-state-transitions-in-one-statement.md), [Optimistic Locking with a Version Column](../data-access/02-update/04-optimistic-locking-with-a-version-column.md), [Conflict Handling 409/412 UI](../frontend/02-mutations/02-conflict-handling-409-412-ui.md) |
| **Datastores** | PostgreSQL / SQLite |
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
Two admins open the same pending payout or KYC request (`status = 'PENDING'`, `version = 4`). Admin A clicks **Approve**, and 500 ms later Admin B—whose screen still shows `PENDING`—clicks **Reject**. Without optimistic locking and state-guarded updates, Admin B silently overwrites Admin A's approval, leaving the audit log and downstream payout state corrupted.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Unconditional UPDATE (Last-Write-Wins) + separate audit insert
export async function reviewRequestNaive(db, req) {
  // Overwrites whatever status Admin A just set!
  await db.query(
    'UPDATE requests SET status = $1, reviewed_by = $2 WHERE id = $3',
    [req.decision, req.adminId, req.requestId]
  );
  // If process crashes here, request changed status with NO audit trail!
  await db.query(
    'INSERT INTO audit_logs (request_id, actor_id, action) VALUES ($1, $2, $3)',
    [req.requestId, req.adminId, req.decision]
  );
}
```
**Why the naive approach breaks:**
1. **Lost update / conflicting decision:** Admin B's `Reject` blindly overwrites Admin A's `Approve` because the `WHERE` clause only checks `id = $3`.
2. **Audit trail gap:** Writing `audit_logs` outside the transaction means a crash between queries leaves an un-audited state change.
3. **Confusing UI:** Admin B gets `200 OK` believing the request is rejected, while the payout worker may have already been triggered by Admin A.

## 3. Forces and Constraints
- **Terminal state integrity:** Only `PENDING` requests at the exact `version` seen by the admin may transition to `APPROVED` or `REJECTED`.
- **Atomic auditability:** The state transition and `audit_logs` entry (plus any `outbox` event) must commit in **1 ACID transaction**.
- **Actionable conflict UX:** When a transition fails because another admin acted first, the API must return `409 Conflict` with the current state (`"Already approved by Admin A"`) so the UI refreshes cleanly.

## 4. The Pattern
Use a **guarded Compare-And-Set `UPDATE` + transactional `audit_logs` insert**:
1. Both admins load the request (`status: 'PENDING'`, `version: 4`).
2. Admin A submits `POST /requests/:id/approve` with `{ version: 4 }`.
3. Inside **1 transaction**, the API executes:
   `UPDATE requests SET status = 'APPROVED', version = version + 1, reviewed_by = :adminA, reviewed_at = now() WHERE id = :id AND status = 'PENDING' AND version = 4 RETURNING *`
   and inserts into `audit_logs` (and `outbox` if downstream actions are needed).
4. Admin B submits `POST /requests/:id/reject` with `{ version: 4 }`. The guarded `UPDATE` affects **0 rows**. The API fetches the current row (`status: 'APPROVED'`, `reviewed_by: 'Admin A'`) and returns **`409 Conflict`**. Admin B's UI displays `"Already approved by Admin A"` and updates the view.

```mermaid
flowchart LR
    A["Admin A (version=4)"] -->|"POST /approve"| API["Approval API"]
    B["Admin B (version=4)"] -->|"POST /reject"| API
    API -->|"1 TX: UPDATE WHERE status='PENDING' AND version=4 + INSERT audit_logs"| DB[("PostgreSQL")]
    DB -->|"1 row (A)"| OK["200 OK (APPROVED)"]
    DB -->|"0 rows (B)"| Conflict["409 Conflict: Already approved by Admin A"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION decideRequest(db, requestId, adminId, expectedVersion, decision)
    IF decision NOT IN ["APPROVED", "REJECTED"] THEN RETURN Error(400, "Invalid decision")

    BEGIN TRANSACTION
        updated = db.execute(
            "UPDATE requests SET status = ?, version = version + 1, reviewed_by = ?, reviewed_at = NOW() " +
            "WHERE id = ? AND status = 'PENDING' AND version = ? RETURNING *",
            decision, adminId, requestId, expectedVersion
        )

        IF updated.rowCount == 1 THEN
            db.insertAuditLog(requestId, adminId, decision, expectedVersion)
            db.insertOutbox("request." + lowercase(decision), updated.row)
            COMMIT
            RETURN { status: 200, request: updated.row }
        END IF
    ROLLBACK

    current = db.findRequestById(requestId)
    IF current == NULL THEN RETURN Error(404, "Request not found")
    RETURN { status: 409, error: "Conflict", currentStatus: current.status, reviewedBy: current.reviewedBy }
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters implementation (ES2024+)
const ALLOWED_DECISIONS = new Set(['APPROVED', 'REJECTED']);

export async function reviewApprovalRequest(
  txStore,
  { requestId, adminId, expectedVersion, decision, reason = null }
) {
  if (!ALLOWED_DECISIONS.has(decision)) {
    return { status: 400, error: 'Decision must be APPROVED or REJECTED' };
  }
  if (!Number.isInteger(expectedVersion) || expectedVersion < 1) {
    return { status: 400, error: 'Valid expectedVersion is required' };
  }

  const updated = await txStore.runInTransaction(async (tx) => {
    // 1-hit guarded transition: only succeeds if still PENDING at expectedVersion
    const row = await tx.transitionRequestIfPending({
      requestId,
      expectedVersion,
      newStatus: decision,
      reviewedBy: adminId,
      reason,
    });

    if (!row) return null;

    await tx.insertAuditLog({
      entityType: 'approval_request',
      entityId: requestId,
      actorId: adminId,
      action: `request.${decision.toLowerCase()}`,
      metadata: { expectedVersion, newVersion: row.version, reason },
    });

    await tx.insertOutbox({
      eventType: `request.${decision.toLowerCase()}`,
      payload: { requestId, status: row.status, reviewedBy: adminId },
    });

    return row;
  });

  if (updated) {
    return { status: 200, request: updated };
  }

  // 0 rows updated: diagnose 404 vs 409 Conflict with helpful context for Admin B's UI
  const current = await txStore.findRequestWithReviewer(requestId);
  if (!current) {
    return { status: 404, error: 'Approval request not found' };
  }

  return {
    status: 409,
    error: `Already ${current.status.toLowerCase()} by ${current.reviewedByName}`,
    current,
  };
}
```

### Step-by-Step Explanation
1. **Guarded transition (`transitionRequestIfPending`):** The `WHERE id = $1 AND status = 'PENDING' AND version = $2` predicate ensures only the first concurrent admin wins; the second gets `null` (0 rows).
2. **Atomic audit & outbox:** `insertAuditLog` and `insertOutbox` run inside the exact same transaction as the `UPDATE`. If either fails, the status change rolls back.
3. **Informative `409 Conflict`:** When `updated` is `null`, the handler reads the current state outside the failed transaction and returns `409` with `"Already approved by Admin A"` so the UI can immediately show who resolved it.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant A as Admin A
    participant B as Admin B
    participant API as Approval API
    participant DB as PostgreSQL

    Note over A,B: Both view Request #99 (status=PENDING, version=4)
    A->>API: POST /requests/99/approve { version: 4 }
    API->>DB: BEGIN; UPDATE ... WHERE id=99 AND status='PENDING' AND version=4; INSERT audit_logs; COMMIT
    DB-->>API: 1 row (APPROVED, version=5)
    API-->>A: 200 OK

    B->>API: POST /requests/99/reject { version: 4 }
    API->>DB: UPDATE ... WHERE id=99 AND status='PENDING' AND version=4
    DB-->>API: 0 rows
    API->>DB: SELECT current state + reviewer
    DB-->>API: { status: APPROVED, reviewedBy: Admin A }
    API-->>B: 409 Conflict ("Already approved by Admin A")
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE approval_requests (
    id          UUID PRIMARY KEY,
    status      TEXT NOT NULL CHECK (status IN ('PENDING', 'APPROVED', 'REJECTED')),
    version     INTEGER NOT NULL DEFAULT 1,
    reviewed_by UUID,
    reviewed_at TIMESTAMPTZ,
    reason      TEXT
);

CREATE TABLE audit_logs (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    entity_type TEXT NOT NULL,
    entity_id   UUID NOT NULL,
    actor_id    UUID NOT NULL,
    action      TEXT NOT NULL,
    metadata    JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Guarded 1-hit transition
UPDATE approval_requests
SET status = $3,
    version = version + 1,
    reviewed_by = $4,
    reviewed_at = now(),
    reason = $5
WHERE id = $1
  AND status = 'PENDING'
  AND version = $2
RETURNING *;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Unconditional UPDATE):**
| Step | Admin A (`v=4`) | Admin B (`v=4`) | `approval_requests` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE SET status='APPROVED'` | — | `APPROVED` | A thinks it's approved |
| 2 | — | `UPDATE SET status='REJECTED'` | `REJECTED` | **B silently overwrites A!** |

**Fixed (Guarded `status='PENDING' AND version=4`):**
| Step | Admin A (`v=4`) | Admin B (`v=4`) | `approval_requests` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE status='PENDING' AND version=4` | — | `APPROVED, v=5` | A gets `200 OK` + audit log |
| 2 | — | `UPDATE ... WHERE status='PENDING' AND version=4` | `APPROVED, v=5` | 0 rows; **B gets `409 Conflict`** |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 2+ uncoordinated round trips.
- **Fixed round trips:** 1 transaction (1 `UPDATE` + `INSERT audit_logs` + `INSERT outbox`) on the winning path; +1 `SELECT` only on `409 Conflict`.
- **Locking / Isolation:** `READ COMMITTED`; PostgreSQL acquires a row-level lock during the `UPDATE`. If Admin A and Admin B hit the DB simultaneously, Admin B waits for A's commit, then re-evaluates the `WHERE` clause against the committed row (`version = 5 != 4`), updating 0 rows.
- **Consistency:** Linearizable single-row state machine.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Same admin double-clicks Approve** | Click 1 wins (`v=4 -> 5`), Click 2 sends `v=4` | Click 2 gets `409`; UI refreshes to show `APPROVED` (or use `Idempotency-Key` to return `200`) |
| **Self-approval attempt** | Request creator is also an admin | Add `AND requester_id <> $4` in `WHERE` clause or check in policy layer |
| **Deleted / missing request** | 0 rows updated | Follow-up `SELECT` returns `null` -> `404 Not Found` |

## 11. Security & Privacy Notes
- **Role & self-approval enforcement:** Verify admin RBAC role and forbid self-approval (`requester_id <> adminId`) on the server—never rely on hiding buttons in the UI.
- **Immutable audit logs:** Grant `INSERT` only (no `UPDATE`/`DELETE`) to the application DB role on `audit_logs`.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE ... WHERE id=$1 AND status='PENDING' AND version=$2 RETURNING *` | Re-evaluates `WHERE` after lock wait in `READ COMMITTED` |
| **MySQL** | `UPDATE ... WHERE id=? AND status='PENDING' AND version=?` | Check `affectedRows === 1`, then `SELECT` if needed |
| **SQLite** | Same SQL inside `BEGIN IMMEDIATE` | Single writer guarantees serialization |
| **MongoDB** | `findOneAndUpdate({ _id, status: 'PENDING', version: 4 }, { $set: { status: 'APPROVED' }, $inc: { version: 1 } })` | Audit log requires multi-document transaction on replica set |
| **DynamoDB** | `TransactWriteItems`: `Update` with `ConditionExpression: "#s = :pending AND version = :v"` + `Put` audit item | Atomic across both tables |
| **Redis** | `WATCH` / `MULTI` / `EXEC` or Lua CAS | Not recommended as primary system of record for compliance approvals |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Request `PENDING, v=4`, Admin A approves with `v=4` | `200 OK`, `APPROVED, v=5`, 1 `audit_logs` row |
| Concurrent conflict | Admin A approves (`v=4`), Admin B rejects (`v=4`) | A gets `200`, B gets `409 Conflict` with `"Already approved by Admin A"` |
| Missing request | Unknown `requestId` | `404 Not Found` |
| Invalid decision | `decision = 'MAYBE'` | `400 Bad Request` |

## 14. When NOT to Use It
- **Collaborative rich-text editing:** Optimistic locking on a whole document frustrates users; use CRDTs/OT instead of `409 Conflict`.
- **Single-owner draft saves where last-write-wins is desired:** Simpler `PUT` without `version` suffices.

## 15. Related Patterns
- [State Transitions in One Statement](../data-access/02-update/02-state-transitions-in-one-statement.md)
- [Optimistic Locking with a Version Column](../data-access/02-update/04-optimistic-locking-with-a-version-column.md)
- [Conflict Handling 409/412 UI](../frontend/02-mutations/02-conflict-handling-409-412-ui.md)
- [Audit Logging](../api-patterns/03-cross-cutting/00-audit-logging.md)

## 16. Interview Questions
<details>
<summary>1. Why check BOTH `status = 'PENDING'` AND `version = 4` in the `WHERE` clause?</summary>
Checking `status = 'PENDING'` enforces the state machine invariant (cannot approve an already-rejected request), while `version = 4` catches any intermediate metadata edits (like amount or reviewer notes changing) before the admin clicked Approve.
</details>

<details>
<summary>2. What happens in PostgreSQL `READ COMMITTED` if Admin A and Admin B execute the `UPDATE` at the exact same microsecond?</summary>
Admin A acquires the row lock first. Admin B blocks until Admin A commits. Once A commits `status = 'APPROVED', version = 5`, PostgreSQL re-evaluates B's `WHERE` clause against the newly committed row, sees `version != 4`, and updates 0 rows.
</details>

<details>
<summary>3. Why return `409 Conflict` with the current reviewer's name instead of a generic `400` or `500`?</summary>
`409 Conflict` tells the client the request failed due to a state conflict, and including `"Already approved by Admin A"` lets the UI immediately update its view and reassure Admin B that the item is already handled.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Extend the workflow to support a "Claim / Assign" step before Approval</summary>

```sql
UPDATE approval_requests
SET assigned_to = $2, version = version + 1
WHERE id = $1 AND status = 'PENDING' AND assigned_to IS NULL AND version = $3
RETURNING *;
```
</details>

## 18. Summary
- Guard every workflow transition with `WHERE id = :id AND status = 'PENDING' AND version = :expectedVersion`.
- Write `audit_logs` and `outbox` inside the same ACID transaction as the state change.
- Return `409 Conflict` with current state context when 0 rows match so the UI resolves cleanly.

## 19. Further Reading
- [PostgreSQL Transaction Isolation (Read Committed)](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)
- [MDN: 409 Conflict](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409)

---

**Navigation:** [Previous: 14-search-and-autocomplete](./14-search-and-autocomplete.md) | [Section Index](./README.md) | [Next: 16-subscription-billing-and-entitlements](./16-subscription-billing-and-entitlements.md)
