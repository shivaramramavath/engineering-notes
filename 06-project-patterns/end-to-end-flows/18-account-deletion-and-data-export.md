# End-to-End Flow 18: Account Deletion and Data Export

> **Intent:** Handle GDPR/privacy data exports asynchronously via `202 Accepted` + backoff polling for presigned URLs, and enforce account deletion with step-up re-authentication, immediate session/token revocation, and Outbox-driven PII purge.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Area** | Both (Frontend + Backend + Auth + SQL + Object Storage + Queue) |
| **Prerequisites** | [Step-Up Auth](../auth/05-mfa/05-step-up-auth.md), [Deactivation and Deletion](../auth/09-account-lifecycle/02-deactivation-and-deletion.md), [Long-Running Operations with 202 and Polling](../api-patterns/01-resources/05-long-running-operations-with-202-and-polling.md) |
| **Datastores** | PostgreSQL / SQLite, Redis (Sessions), Object Storage (S3), Outbox Queue |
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
Under GDPR/CCPA, users must be able to **export all their personal data** and **delete their account** permanently:
- **Export:** Gathering years of posts, comments, orders, and uploaded files into a ZIP archive takes seconds to minutes. Doing this synchronously inside `POST /me/export` hits HTTP gateway timeouts (`504`).
- **Delete:** Deleting a user touches dozens of tables and S3 objects, while an attacker with a hijacked cookie on an unlocked laptop must not be able to wipe an account with one click—and once deleted, all active sessions, refresh tokens, and API keys must stop working **immediately**.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Synchronous ZIP generation & unauthenticated-step-up cascading delete
export async function exportNaive(db, res) {
  const everything = await db.dumpAllUserData(req.userId); // OOM / 504 timeout!
  res.send(zip(everything));
}

export async function deleteAccountNaive(db, req) {
  // No step-up re-auth! Stolen cookie can delete account!
  // Synchronous CASCADE across 20 tables + S3 locks DB and times out!
  await db.query('DELETE FROM users WHERE id = $1', [req.userId]);
  // Forgot to revoke Redis sessions / API keys!
}
```
**Why the naive approach breaks:**
1. **HTTP timeouts & OOM:** Streaming gigabytes of user data or cascading deletes across 20 tables inside an HTTP request causes `504` timeouts and holds long DB locks.
2. **Account takeover blast radius:** Allowing account deletion without step-up re-authentication (password/WebAuthn/TOTP) lets an opportunistic attacker destroy the account from an unattended browser.
3. **Zombie access:** If Redis sessions, refresh tokens, or API keys aren't revoked immediately, a deleted user's tokens remain valid until expiry.

## 3. Forces and Constraints
- **Export UX:** `POST /me/export` must return `202 Accepted` + `jobId` in `< 30 ms`; the client polls `GET /me/export/:jobId` with backoff until a short-lived **presigned S3 URL** is ready.
- **Deletion security:** Require fresh **step-up authentication** (e.g., `stepUpVerifiedAt` within the last 5 minutes).
- **Immediate lockout + async purge:** Synchronously mark the user `pending_deletion`, revoke all sessions/tokens/API keys, and enqueue an **Outbox** job to scrub PII across tables and object storage asynchronously.

## 4. The Pattern
Split both workflows into a **fast, secure synchronous boundary** and an **idempotent Outbox worker**:
1. **Data Export (`POST /me/export`):** Inserts an `export_jobs` row (`PENDING`) + `outbox` event in 1 TX and returns `202 Accepted { jobId }`. The worker streams user data to a private S3 object, updates `export_jobs.status = 'READY'`, and the polling endpoint returns a short-lived presigned download URL.
2. **Account Deletion (`POST /me/delete`):** Verifies recent step-up auth (`<= 5 min`), then in **1 transaction** marks `users.status = 'pending_deletion'`, revokes refresh tokens/API keys, and inserts `user.purge` into `outbox`. Immediately after commit, deletes active Redis sessions. The Outbox worker idempotently scrubs PII across domain tables and S3, then marks the user `deleted`.

```mermaid
flowchart LR
    Export["POST /me/export"] -->|"1 TX: job + outbox"| DB[("PostgreSQL")]
    Export -->|"202 Accepted (jobId)"| Client["Client (Poll w/ Backoff)"]
    DB -->|"Worker streams ZIP"| S3[("Object Storage")]
    Client -->|"GET /me/export/:id"| S3

    Delete["POST /me/delete (Step-Up Auth)"] -->|"1 TX: pending_deletion + revoke keys + outbox"| DB
    Delete -->|"Immediate DEL sessions"| Redis[("Redis Sessions")]
    DB -->|"Outbox Purge Worker"| Purge["Scrub PII + S3 Objects"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION requestDataExport(db, userId)
    BEGIN TRANSACTION
        job = db.insertExportJob(userId, status = "PENDING")
        db.insertOutbox("user.export", { jobId: job.id, userId: userId })
    COMMIT
    RETURN { status: 202, jobId: job.id }
END FUNCTION

FUNCTION requestAccountDeletion(db, sessionStore, userId, session)
    IF now() - session.stepUpVerifiedAt > 5 MINUTES THEN
        RETURN Error(403, "Step-up authentication required")
    END IF

    BEGIN TRANSACTION
        updated = db.markUserPendingDeletion(userId)
        IF NOT updated THEN RETURN Error(409, "Deletion already in progress")
        db.revokeAllRefreshTokensAndApiKeys(userId)
        db.insertOutbox("user.purge", { userId: userId })
    COMMIT

    sessionStore.revokeAllUserSessions(userId)
    RETURN { status: 202, statusText: "Account scheduled for deletion" }
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters implementation (ES2024+)
const STEP_UP_MAX_AGE_MS = 5 * 60 * 1000;

export async function requestDataExport(txStore, { userId }) {
  const job = await txStore.runInTransaction(async (tx) => {
    const created = await tx.createExportJob({ userId, status: 'PENDING' });
    await tx.insertOutbox({
      eventType: 'user.export.requested',
      payload: { jobId: created.id, userId },
    });
    return created;
  });

  return { status: 202, jobId: job.id };
}

export async function getExportJobStatus(exportStore, storage, { userId, jobId }) {
  const job = await exportStore.findByIdAndUser(jobId, userId);
  if (!job) return { status: 404, error: 'Export job not found' };

  if (job.status !== 'READY') {
    return { status: 200, jobStatus: job.status };
  }

  // Generate short-lived presigned URL (e.g., 15 min) on demand
  const downloadUrl = await storage.createPresignedGetUrl(job.objectKey, { expiresInSeconds: 900 });
  return { status: 200, jobStatus: 'READY', downloadUrl };
}

export async function requestAccountDeletion(txStore, sessionStore, { userId, session, nowMs = Date.now() }) {
  if (!session?.stepUpVerifiedAt || nowMs - session.stepUpVerifiedAt > STEP_UP_MAX_AGE_MS) {
    return { status: 403, error: 'Fresh step-up authentication is required to delete account' };
  }

  const marked = await txStore.runInTransaction(async (tx) => {
    // Guarded transition: ACTIVE -> PENDING_DELETION
    const user = await tx.markPendingDeletion(userId);
    if (!user) return false;

    await tx.revokeRefreshTokens(userId);
    await tx.revokeApiKeys(userId);
    await tx.insertOutbox({
      eventType: 'user.pii.purge',
      payload: { userId },
    });
    return true;
  });

  if (!marked) {
    return { status: 409, error: 'Account is already pending deletion' };
  }

  // Immediately invalidate all active Redis sessions so attacker/user is logged out everywhere
  await sessionStore.revokeAllForUser(userId);
  return { status: 202, statusText: 'Account deletion initiated' };
}
```

### Step-by-Step Explanation
1. **Async export (`requestDataExport`):** Commits `export_jobs` and `outbox` in 1 transaction and returns `202 Accepted` with `jobId`.
2. **On-demand presigned URL (`getExportJobStatus`):** Only the owning `userId` can poll `jobId`; once `READY`, the API mints a 15-minute presigned S3 URL rather than storing a long-lived public link.
3. **Step-up gate (`requestAccountDeletion`):** Verifies `stepUpVerifiedAt` is within 5 minutes before allowing destructive action.
4. **Immediate revocation + Outbox purge:** Revokes refresh tokens and API keys inside the SQL transaction, invalidates all Redis sessions immediately after commit, and delegates heavy multi-table/S3 PII scrubbing to the idempotent Outbox worker.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User Client
    participant API as Account API
    participant DB as PostgreSQL
    participant R as Redis Sessions
    participant W as Outbox Worker
    participant S3 as Object Storage

    Note over U,API: Data Export Flow
    U->>API: POST /me/export
    API->>DB: BEGIN; INSERT export_jobs; INSERT outbox; COMMIT
    API-->>U: 202 Accepted { jobId }
    W->>DB: Stream user rows -> build ZIP
    W->>S3: Upload private archive
    W->>DB: UPDATE export_jobs SET status='READY'
    U->>API: GET /me/export/:jobId (poll w/ backoff)
    API-->>U: 200 OK { jobStatus: 'READY', downloadUrl }

    Note over U,API: Account Deletion Flow
    U->>API: POST /me/delete (with fresh step-up auth)
    API->>DB: BEGIN; status='pending_deletion'; revoke tokens/keys; INSERT outbox; COMMIT
    API->>R: DEL all user sessions
    API-->>U: 202 Accepted
    W->>DB: Anonymize / purge PII across tables
    W->>S3: Delete user media objects
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE users (
    id                 UUID PRIMARY KEY,
    email              TEXT UNIQUE,
    status             TEXT NOT NULL DEFAULT 'ACTIVE'
                       CHECK (status IN ('ACTIVE', 'PENDING_DELETION', 'DELETED')),
    deleted_at         TIMESTAMPTZ
);

CREATE TABLE export_jobs (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id    UUID NOT NULL REFERENCES users(id),
    status     TEXT NOT NULL DEFAULT 'PENDING' CHECK (status IN ('PENDING', 'READY', 'FAILED', 'EXPIRED')),
    object_key TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Guarded transition for deletion
UPDATE users
SET status = 'PENDING_DELETION'
WHERE id = $1 AND status = 'ACTIVE'
RETURNING id;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (No Step-Up, Sync Delete, No Session Revocation):**
| Step | Action | DB `users` | Redis Sessions | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Hijacked cookie calls `POST /me/delete` | Deleting 20 tables... | Still active | **No re-auth check** |
| 2 | DB times out at table #12 | Partial delete / `504` | Still active | **Corrupted state & active sessions** |

**Fixed (Step-Up + Immediate Revoke + Outbox Purge):**
| Step | Action | DB `users` | Redis Sessions | Outbox | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `POST /me/delete` (step-up < 5 min) | `PENDING_DELETION` | Revoked (`DEL`) | `user.pii.purge` | `202 Accepted` in `< 20 ms` |
| 2 | Any API call with old cookie/token | Blocked | Rejected | Pending | **Immediate global lockout** |
| 3 | Outbox worker runs | `DELETED` (PII scrubbed) | Revoked | Done | **Complete, resumable purge** |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** Unbounded cascading locks and S3 calls inside HTTP request.
- **Fixed round trips:** 1 SQL transaction + 1 Redis session revocation on `POST /me/delete`; 1 SQL transaction on `POST /me/export`.
- **Locking / Isolation:** `READ COMMITTED`; `WHERE id = $1 AND status = 'ACTIVE'` prevents concurrent duplicate deletion jobs.
- **Consistency:** Immediate consistency for authentication lockout; eventual consistency (seconds to minutes) for full PII purge and ZIP export generation.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Purge worker crashes mid-table** | Some tables scrubbed, others not | Make every purge step idempotent (`UPDATE ... SET email = NULL`, `DELETE WHERE user_id = $1`) so retry finishes cleanly |
| **Export archive never downloaded** | S3 storage accumulates | Set S3 lifecycle rule to auto-expire export objects after 24–72 hours |
| **User has active paid subscription** | Billing continues after deletion | Cancel external Stripe/billing subscription in the purge worker before scrubbing customer ID |
| **Compliance audit logs** | Cannot delete immutable financial/audit records | Anonymize PII fields or retain pseudonymous `user_id` per legal retention rules |

## 11. Security & Privacy Notes
- **Step-up authentication:** Always require recent password/passkey/MFA verification (`<= 5 min`) before `POST /me/delete`.
- **Private export buckets:** Store export ZIPs in a non-public bucket with server-side encryption and short-lived presigned URLs (`<= 15 min`), never predictable URLs.
- **Ownership check:** `GET /me/export/:jobId` must verify `job.user_id === authenticatedUserId` to prevent IDOR access to another user's export.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Guarded `UPDATE users ... WHERE status = 'ACTIVE'` + `outbox` | Avoid `ON DELETE CASCADE` on huge tables; batch-delete in worker |
| **MySQL** | Same guarded `UPDATE` + `DELETE ... LIMIT 1000` loops in purge worker | Batched deletes avoid blowing undo/redo logs |
| **SQLite** | Same guarded `UPDATE` + `outbox` | Run `VACUUM` or `auto_vacuum = INCREMENTAL` if reclaiming space matters |
| **MongoDB** | `findOneAndUpdate({ _id, status: 'ACTIVE' }, ...)` + outbox | Purge worker uses `deleteMany` / `$unset` PII fields |
| **DynamoDB** | `TransactWriteItems` status update + outbox item | Purge worker queries GSIs and `BatchWriteItem` deletes |
| **Redis** | `DEL` / `UNLINK` user session keys immediately on deletion | Also maintain a short-lived `revoked_user:<id>` blocklist for stateless JWTs |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Export happy path | `POST /me/export`, run worker, poll | `202` -> `PENDING` -> `READY` with working presigned URL |
| Export IDOR check | User B polls User A's `jobId` | `404 Not Found` |
| Delete without step-up | `stepUpVerifiedAt` older than 5 min | `403 Forbidden`, user remains `ACTIVE` |
| Delete happy path | Fresh step-up, `POST /me/delete` | `202`, Redis sessions deleted, tokens revoked, worker scrubs PII |

## 14. When NOT to Use It
- **Tiny single-table user profiles with no S3 files:** If a user only has 1 row and no legal/billing retention constraints, a simple step-up-guarded soft delete suffices without an export ZIP pipeline.

## 15. Related Patterns
- [Step-Up Auth](../auth/05-mfa/05-step-up-auth.md)
- [Deactivation and Deletion](../auth/09-account-lifecycle/02-deactivation-and-deletion.md)
- [Long-Running Operations with 202 and Polling](../api-patterns/01-resources/05-long-running-operations-with-202-and-polling.md)
- [Logout and Revocation](../auth/04-sessions/04-logout-and-revocation.md)

## 16. Interview Questions
<details>
<summary>1. Why return `202 Accepted` with a presigned URL for data exports instead of streaming the ZIP in `POST /me/export`?</summary>
Building a full export archive can take 10–120 seconds, exceeding API gateway timeouts and tying up app server workers. `202 Accepted` + async worker + presigned S3 URL offloads the heavy I/O and lets the browser download directly from Object Storage.
</details>

<details>
<summary>2. Why mark a user `PENDING_DELETION` and purge via Outbox instead of `DELETE FROM users` with `ON DELETE CASCADE`?</summary>
`ON DELETE CASCADE` across dozens of large tables holds long locks, can trigger deadlocks or timeouts, and cannot delete external S3 objects or cancel Stripe subscriptions. `PENDING_DELETION` + immediate session revocation locks the user out in milliseconds while the Outbox worker purges data safely in batches.
</details>

<details>
<summary>3. If you use stateless JWTs, how do you enforce immediate lockout when an account is deleted?</summary>
Keep access token TTLs short (5–15 min) AND check a fast Redis revocation set (`SISMEMBER revoked_users <userId>` or `GET user_revoked_after:<userId>`) in auth middleware for sensitive/authenticated routes, while revoking all refresh tokens in SQL.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Design an idempotent PII anonymization query for `users`</summary>

```sql
UPDATE users
SET email = 'deleted-' || id || '@anonymized.invalid',
    status = 'DELETED',
    deleted_at = COALESCE(deleted_at, now())
WHERE id = $1 AND status = 'PENDING_DELETION';
```
</details>

## 18. Summary
- Use `202 Accepted` + backoff polling + short-lived presigned URLs for data exports.
- Gate account deletion behind **step-up re-authentication** (`<= 5 min`).
- Immediately revoke sessions, refresh tokens, and API keys, mark `PENDING_DELETION`, and run idempotent PII/S3 purges via the **Outbox**.

## 19. Further Reading
- [GDPR Article 17 — Right to Erasure](https://gdpr-info.eu/art-17-gdpr/)
- [AWS S3 Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)

---

**Navigation:** [Previous: 17-audit-trail-and-activity-feed](./17-audit-trail-and-activity-feed.md) | [Section Index](./README.md) | —
