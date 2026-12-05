# End-to-End Flow 17: Audit Trail and Activity Feed

> **Intent:** Separate urgent compliance audit trails (written synchronously inside the same ACID transaction as the mutation) from non-urgent social activity feeds (buffered via Outbox/Redis and projected asynchronously).

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend + SQL + Async Workers + Redis |
| **Prerequisites** | [Audit Logging](../api-patterns/03-cross-cutting/00-audit-logging.md), [Outbox in the Same Transaction](../data-access/05-transactions/02-outbox-in-the-same-transaction.md), [When Not to Defer](../async-and-caching/02-write-behind/04-when-not-to-defer.md) |
| **Datastores** | PostgreSQL / SQLite, Redis / Outbox Queue |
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
Engineering teams often conflate two very different "event logs":
1. **Compliance Audit Trail** (e.g., `"Admin A changed Role of User B to Owner"`, `"User C exported billing CSV"`): Must **never** be lost, even if a background queue or Redis crashes, because regulators and incident responders require an exact record of every committed sensitive mutation.
2. **Social Activity Feed** (e.g., `"Alice starred repo X"`, `"Bob commented on issue Y"`): High-volume, non-critical events fanned out to followers' timelines. Putting these in the synchronous request path slows down mutations and creates lock contention.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Fire-and-forget audit log in Redis/background, OR synchronous feed fan-out
export async function changeRoleNaive(db, redis, req) {
  await db.query('UPDATE memberships SET role = $1 WHERE user_id = $2', [req.role, req.targetId]);

  // DANGER 1: Audit log pushed to volatile Redis list; crash/restart loses compliance record!
  await redis.lpush('audit_queue', JSON.stringify({ actor: req.actorId, action: 'role.changed' }));

  // DANGER 2: Synchronous activity feed fan-out blocks response for 500 followers!
  await fanOutFeedSynchronously(db, req.actorId, 'role.changed');
}
```
**Why the naive approach breaks:**
1. **Compliance gap:** Deferring `audit_logs` to a volatile queue or separate post-commit call means a process crash or Redis eviction leaves a sensitive mutation with **zero audit trail**.
2. **Latency & failure coupling:** Conversely, synchronously fanning out a social activity feed inside the HTTP transaction couples user-facing latency to follower count.

## 3. Forces and Constraints
- **Zero-loss auditability:** Every committed sensitive mutation must have a corresponding immutable `audit_logs` row committed in the **same ACID transaction**.
- **Bounded request latency:** Social activity feeds must not block the primary mutation; they belong in an `outbox` / Redis stream processed asynchronously.
- **Append-only integrity:** Audit tables must never allow `UPDATE` or `DELETE` by the application role.

## 4. The Pattern
Apply a **two-tier durability split**:
- **Tier 1 — Compliance Audit Trail (Urgent / Synchronous):** Insert into `audit_logs` **inside the exact same SQL transaction** as the sensitive mutation (`UPDATE memberships`, `DELETE api_keys`, etc.). If either fails, both roll back.
- **Tier 2 — Social Activity Feed (Non-Urgent / Asynchronous):** Write an `outbox` row in the same transaction (or push to a Redis Stream for purely ephemeral feeds), and let a background worker project the activity into followers' `feed_items` timelines.

```mermaid
flowchart TB
    Mut["Sensitive Mutation"] -->|"1 ACID TX"| DB[("PostgreSQL")]
    subgraph SameTX["Same ACID Transaction"]
        B["Business Table UPDATE"]
        A["INSERT audit_logs (Never Dropped)"]
        O["INSERT outbox (activity.created)"]
    end
    DB --> SameTX
    O -->|"Async Worker"| Feed["Followers' Activity Feed (feed_items / Redis)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION updateMemberRole(db, actorId, orgId, targetUserId, newRole, correlationId)
    BEGIN TRANSACTION
        prev = db.updateMembershipRole(orgId, targetUserId, newRole)
        IF prev == NULL THEN
            ROLLBACK
            RETURN Error(404, "Membership not found")
        END IF

        // Tier 1: Urgent Compliance Audit Trail (same ACID TX, never deferred)
        db.insertAuditLog({
            orgId: orgId,
            actorId: actorId,
            action: "membership.role_changed",
            targetId: targetUserId,
            before: { role: prev.oldRole },
            after: { role: newRole },
            correlationId: correlationId
        })

        // Tier 2: Non-Urgent Activity Feed event (projected async)
        db.insertOutbox("activity.feed", {
            actorId: actorId,
            verb: "updated_role",
            objectId: targetUserId
        })
    COMMIT
    RETURN { status: 200 }
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters implementation (ES2024+)
export async function updateMemberRole(
  txStore,
  { orgId, actorId, targetUserId, newRole, correlationId, ipAddress }
) {
  return txStore.runInTransaction(async (tx) => {
    const change = await tx.updateRoleReturningOldAndNew({
      orgId,
      targetUserId,
      newRole,
    });

    if (!change) {
      return { status: 404, error: 'Member not found' };
    }

    // 1. URGENT: Compliance audit log in the SAME ACID transaction
    await tx.appendAuditLog({
      orgId,
      actorId,
      action: 'membership.role_changed',
      entityType: 'membership',
      entityId: targetUserId,
      beforeState: { role: change.oldRole },
      afterState: { role: change.newRole },
      correlationId,
      ipAddress,
    });

    // 2. NON-URGENT: Activity feed event enqueued via Outbox for async projection
    await tx.insertOutbox({
      eventType: 'activity.feed.emit',
      payload: {
        orgId,
        actorId,
        verb: 'changed_role',
        targetUserId,
      },
    });

    return { status: 200, role: change.newRole };
  });
}

// Background worker projecting non-urgent social/team activity feeds
export async function projectActivityFeed(feedStore, event) {
  const { orgId, actorId, verb, targetUserId } = event.payload;
  const followerIds = await feedStore.getFollowerIds(actorId);
  if (followerIds.length === 0) return 0;

  // Bulk insert into followers' timeline table / Redis ZSET
  return feedStore.bulkAppendTimeline({
    recipientIds: followerIds,
    eventKey: `activity:${event.id}`,
    orgId,
    actorId,
    verb,
    targetUserId,
  });
}
```

### Step-by-Step Explanation
1. **Same-TX Audit (`appendAuditLog`):** Because `appendAuditLog` executes inside `runInTransaction`, it is impossible for a role change to commit without an audit record—and if the role change rolls back, no phantom audit log is left behind.
2. **Before/After diff:** Capturing `beforeState` and `afterState` gives compliance reviewers an exact diff without reconstructing history.
3. **Async Activity Feed (`projectActivityFeed`):** Team/follower timelines are projected in the background from the `outbox`, keeping `updateMemberRole` fast and isolated from follower fan-out spikes.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant Admin as Admin Client
    participant API as Org API
    participant DB as PostgreSQL
    participant W as Feed Worker
    participant F as Feed Store / Redis

    Admin->>API: PATCH /orgs/o1/members/u2 { role: "admin" }
    API->>DB: BEGIN
    API->>DB: UPDATE memberships ... RETURNING old_role, new_role
    API->>DB: INSERT INTO audit_logs (same TX!)
    API->>DB: INSERT INTO outbox ('activity.feed.emit')
    API->>DB: COMMIT
    API-->>Admin: 200 OK
    W->>DB: Claim outbox job
    W->>F: Bulk project to followers' activity feeds
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE audit_logs (
    id             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    org_id         UUID NOT NULL,
    actor_id       UUID NOT NULL,
    action         TEXT NOT NULL,
    entity_type    TEXT NOT NULL,
    entity_id      UUID NOT NULL,
    before_state   JSONB,
    after_state    JSONB,
    correlation_id TEXT,
    ip_address     INET,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_logs_org_created ON audit_logs (org_id, created_at DESC, id DESC);

-- Enforce append-only at the DB privilege level
REVOKE UPDATE, DELETE ON audit_logs FROM app_user;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Async Audit Log + Sync Feed):**
| Step | Action | DB `memberships` | `audit_logs` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE role='admin'` | `admin` | 0 rows | Mutation committed |
| 2 | Process crashes before Redis `LPUSH` | `admin` | **0 rows** | **Un-audited privilege escalation!** |

**Fixed (Same-TX Audit + Outbox Feed):**
| Step | Action | DB `memberships` | `audit_logs` | `outbox` | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `BEGIN; UPDATE; INSERT audit_logs; INSERT outbox; COMMIT` | `admin` | 1 row | 1 row | **100% atomic auditability** |
| 2 | Feed worker runs later | `admin` | 1 row | processed | Followers' feeds updated |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 1 SQL + 1 Redis + `N` sync feed writes.
- **Fixed round trips:** 1 SQL transaction (can be pipelined/batched in 1 network round trip via CTE if desired).
- **Locking / Isolation:** `audit_logs` is append-only (`INSERT` only), so it never contends on existing rows.
- **Consistency:** Strict ACID consistency for `audit_logs`; eventual consistency for social `activity_feed`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Audit insert fails (e.g., disk full)** | Entire transaction rolls back | Sensitive mutation is aborted rather than proceeding un-audited |
| **Feed worker lags behind** | Followers see activity 2–5 s later | Acceptable for social feeds; scale worker concurrency if lag grows |
| **PII in `before_state` / `after_state`** | GDPR deletion later needs to scrub PII | Store user IDs (not emails/names) in `audit_logs` or redact on export/purge |

## 11. Security & Privacy Notes
- **Append-only permissions:** Revoke `UPDATE` and `DELETE` on `audit_logs` from the application DB user so even a compromised app server cannot erase tracks.
- **Secret redaction:** Never log passwords, tokens, API keys, or raw credit card numbers in `before_state` / `after_state`.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Same-TX `INSERT INTO audit_logs` + `outbox`; partition `audit_logs` monthly | Monthly range partitioning makes retention archiving (`DROP PARTITION`) instant |
| **MySQL** | Same-TX `INSERT INTO audit_logs` + `outbox` | Use `InnoDB` for ACID guarantees |
| **SQLite** | Same-TX `INSERT` inside `BEGIN IMMEDIATE` | Good for single-node apps; archive old rows periodically |
| **MongoDB** | Multi-doc TX (`withTransaction`) for business doc + `audit_logs` | Requires replica set |
| **DynamoDB** | `TransactWriteItems` (business `Update` + `Put` audit item) | Max 100 items per transaction |
| **Redis** | `XADD` / `ZADD` for **non-urgent** social activity feeds only | Never use Redis as the sole store for compliance `audit_logs` |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Change member role | `memberships` updated, `audit_logs` has before/after, `outbox` has feed event |
| Simulated audit failure | Force constraint error in `audit_logs` | `memberships` change rolls back completely |
| Append-only check | Attempt `DELETE FROM audit_logs` as `app_user` | Permission denied by DB |

## 14. When NOT to Use It
- **High-frequency read/telemetry events (e.g., page views, mouse clicks):** Do not write every page view to `audit_logs` in SQL; stream telemetry to a log/analytics pipeline.

## 15. Related Patterns
- [Audit Logging](../api-patterns/03-cross-cutting/00-audit-logging.md)
- [Outbox in the Same Transaction](../data-access/05-transactions/02-outbox-in-the-same-transaction.md)
- [When Not to Defer](../async-and-caching/02-write-behind/04-when-not-to-defer.md)
- [Notifications Fan-Out](./11-notifications-fan-out.md)

## 16. Interview Questions
<details>
<summary>1. Why must compliance `audit_logs` be written inside the same transaction as the mutation, rather than via an async queue?</summary>
If you write `audit_logs` asynchronously after commit, a crash between the commit and the queue push loses the audit record permanently. Putting it in the same ACID transaction guarantees either both commit or neither commits.
</details>

<details>
<summary>2. How do you keep `audit_logs` from growing unboundedly and slowing down queries?</summary>
Partition `audit_logs` by month (`created_at`), keep hot indexes minimal (`(org_id, created_at DESC)`), and detach/archive old partitions to cold object storage (S3/Parquet) after the compliance retention window.
</details>

<details>
<summary>3. Why should `audit_logs` store `actor_id` and `entity_id` instead of full user email/name snapshots?</summary>
Storing immutable IDs avoids duplicating mutable PII across millions of audit rows, which simplifies GDPR right-to-erasure workflows and keeps row sizes small.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Write a single-statement CTE that updates a role and inserts the audit log</summary>

```sql
WITH updated AS (
    UPDATE memberships
    SET role = $3
    WHERE org_id = $1 AND user_id = $2
    RETURNING org_id, user_id, role AS new_role
)
INSERT INTO audit_logs (org_id, actor_id, action, entity_type, entity_id, after_state)
SELECT org_id, $4, 'membership.role_changed', 'membership', user_id, jsonb_build_object('role', new_role)
FROM updated
RETURNING *;
```
</details>

## 18. Summary
- **Urgent compliance audit logs** belong in the **same ACID transaction** as the mutation, in an append-only table.
- **Non-urgent social activity feeds** belong in the **Outbox / Redis** for async fan-out.
- Never let a sensitive state change commit without its audit record.

## 19. Further Reading
- [PostgreSQL Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

---

**Navigation:** [Previous: 16-subscription-billing-and-entitlements](./16-subscription-billing-and-entitlements.md) | [Section Index](./README.md) | [Next: 18-account-deletion-and-data-export](./18-account-deletion-and-data-export.md)
