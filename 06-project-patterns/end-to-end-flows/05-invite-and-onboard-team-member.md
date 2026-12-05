# End-to-End Flow 05: Invite and Onboard Team Member

> **Intent:** Invite collaborators to an organization with hashed single-use tokens, enforce email-match verification before burning the invite, and upsert org membership atomically.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Browser, API, Primary DB, Queue) |
| **Prerequisites** | [Atomic One-Time Token Consumption](../auth/03-tokens/10-atomic-one-time-token-consumption.md), [Outbox in the Same Transaction](../data-access/05-transactions/02-outbox-in-the-same-transaction.md), [Flow 03: Email Verification](./03-email-verification.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Message Queue |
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

Multi-tenant B2B apps let admins invite teammates by email (`POST /orgs/:orgId/invites`). Naive implementations break in four ways:

1. **Wrong-account acceptance:** Bob is logged into his personal account (`bob@gmail.com`) in the browser, clicks an invite sent to `bob@acme.com`, and accidentally joins Acme Corp with his personal account—or worse, an attacker who intercepts an invite link accepts it with their own account.
2. **Burning the invite on mismatch:** If the server deletes the invite token *before* checking `user.email === invite.invited_email`, a logged-in user who clicked the link with the wrong account permanently destroys their invite!
3. **Duplicate membership crashes:** Two concurrent acceptances or an admin inviting an already-joined member causes a `23505 unique_violation` on `memberships(org_id, user_id)`.
4. **Lost invite emails:** Creating the `invitations` row and calling SMTP separately risks a dangling DB record with no email sent (dual-write bug).

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Deletes invite before checking email match, no role check, dual-write email
async function naiveAcceptInvite(db, currentUser, token) {
  const invite = await db.query('DELETE FROM invitations WHERE token = $1 RETURNING *', [token]);
  if (!invite.rows[0]) return { status: 400, error: 'Invalid invite' };

  // Bug 1: Never verified currentUser.email === invite.rows[0].invited_email!
  // Bug 2: Even if we check it here, the invite was ALREADY deleted outside a TX!
  await db.query(
    'INSERT INTO memberships (org_id, user_id, role) VALUES ($1, $2, $3)',
    [invite.rows[0].org_id, currentUser.id, invite.rows[0].role]
  );
  return { status: 200 };
}
```

**Why this fails:**
- **Authorization bypass:** Any authenticated user who obtains the token can join the org if `invited_email` is not enforced.
- **Unrecoverable burn:** Deleting outside a rolled-back transaction destroys the invite when the wrong account is signed in.
- **Duplicate membership crash:** No `ON CONFLICT DO NOTHING` on `(org_id, user_id)`.

---

## 3. Forces and Constraints

- **Authorization at invite creation:** Only an org `ADMIN` or `OWNER` may issue invites for `orgId`.
- **Atomic email-gated consumption:** Either check `LOWER(invited_email) = LOWER(:userEmail)` directly inside the `DELETE ... WHERE` predicate, or roll back the transaction on mismatch so the invite remains valid for the intended recipient.
- **Idempotent membership upsert:** Accepting an invite when already a member should not crash (`ON CONFLICT (org_id, user_id) DO NOTHING`).
- **Outbox delivery:** Write the invite email job to `outbox` in the same transaction as inserting `invitations`.

---

## 4. The Pattern

1. **Create Invite (`POST /orgs/:orgId/invites`):** Verify the caller has `ADMIN`/`OWNER` membership in `orgId`. Generate a 32-byte token, store `SHA-256(token)` in `invitations (token_hash, org_id, invited_email, role, expires_at)` (upserting if an active invite for `(org_id, invited_email)` already exists), and insert `'org.invite_sent'` into `outbox` in **1 ACID transaction**.
2. **Render (`GET /invites/accept?token=...`):** Render the onboarding/confirmation screen without consuming the token. If the user is not signed in, prompt them to sign in or sign up with `invited_email`.
3. **Accept (`POST /invites/accept`):** Require an authenticated user (`currentUser`). In **1 ACID transaction**:
   - `DELETE FROM invitations WHERE token_hash = $1 AND expires_at > NOW() AND LOWER(invited_email) = LOWER($2) RETURNING org_id, role`
   - If 0 rows returned, check whether the token exists for a *different* email (return `403 Email mismatch` without burning the token) or is missing/expired (`400 Invalid or expired invite`).
   - `INSERT INTO memberships (org_id, user_id, role) VALUES ($1, $2, $3) ON CONFLICT (org_id, user_id) DO NOTHING RETURNING *`.

```mermaid
flowchart LR
    Admin[Admin] -->|POST /orgs/:id/invites| API
    API -->|1 TX: UPSERT invite + INSERT outbox| DB[(Primary DB)]
    W[Worker] -->|Send invite link| Invitee
    Invitee -->|Sign in/up + POST /invites/accept| API2[API]
    API2 -->|1 TX: DELETE WHERE hash & email match + INSERT membership ON CONFLICT DO NOTHING| DB
    API2 -->|200 Joined Org| Invitee
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE InviteRepo
    createInviteWithOutbox(orgId, invitedEmail, role, tokenHash, expiresAt, rawToken, inviterId) -> InviteId
    acceptInviteInTx(tokenHash, userId, userEmail, now) -> { status: "ACCEPTED" | "EMAIL_MISMATCH" | "INVALID", orgId, role }
END INTERFACE

FUNCTION sendInvite(repo, tokenGen, hasher, clock, actorMembership, orgId, rawEmail, role)
    IF actorMembership == NULL OR actorMembership.role NOT IN ["OWNER", "ADMIN"]
        RETURN { status: 403, error: "Forbidden" }
    END IF

    invitedEmail = LOWER(TRIM(rawEmail))
    rawToken = CALL tokenGen.randomBytesBase64Url(32)
    tokenHash = CALL hasher.sha256(rawToken)
    expiresAt = CALL clock.now() + 604800 // 7 days

    CALL repo.createInviteWithOutbox(orgId, invitedEmail, role, tokenHash, expiresAt, rawToken, actorMembership.userId)
    RETURN { status: 201, message: "Invitation sent" }
END FUNCTION

FUNCTION acceptInvite(repo, hasher, clock, currentUser, rawToken)
    tokenHash = CALL hasher.sha256(rawToken)
    now = CALL clock.now()

    result = CALL repo.acceptInviteInTx(tokenHash, currentUser.id, LOWER(TRIM(currentUser.email)), now)
    IF result.status == "INVALID"
        RETURN { status: 400, error: "Invite is invalid or expired" }
    ELSE IF result.status == "EMAIL_MISMATCH"
        RETURN { status: 403, error: "Please sign in with the invited email address" }
    END IF

    RETURN { status: 200, orgId: result.orgId, role: result.role }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Ports & Adapters implementation (ES2024+)
const ALLOWED_INVITE_ROLES = new Set(['MEMBER', 'ADMIN']);

export async function createOrgInvite(
  { inviteRepo, randomToken, sha256, clock },
  { actorMembership, orgId, email: rawEmail, role }
) {
  if (!actorMembership || !['OWNER', 'ADMIN'].includes(actorMembership.role)) {
    return { status: 403, body: { error: 'Insufficient permissions to invite members' } };
  }
  if (!ALLOWED_INVITE_ROLES.has(role)) {
    return { status: 400, body: { error: 'Invalid role requested' } };
  }

  const invitedEmail = rawEmail.trim().toLowerCase();
  const rawToken = randomToken(32);
  const tokenHash = sha256(rawToken);
  const expiresAt = new Date(clock.now().getTime() + 7 * 24 * 60 * 60 * 1000);

  await inviteRepo.upsertInviteWithOutbox({
    orgId,
    invitedEmail,
    role,
    tokenHash,
    expiresAt,
    invitedByUserId: actorMembership.userId,
    outboxPayload: { orgId, invitedEmail, role, inviteToken: rawToken },
  });

  return { status: 201, body: { invitedEmail, role, expiresAt: expiresAt.toISOString() } };
}

export async function acceptOrgInvite(
  { inviteRepo, sha256, clock },
  { currentUser, token: rawToken }
) {
  if (!currentUser) {
    return { status: 401, body: { error: 'Authentication required to accept invite' } };
  }
  if (!rawToken) {
    return { status: 400, body: { error: 'Invite token is required' } };
  }

  const tokenHash = sha256(rawToken);
  const userEmail = currentUser.email.trim().toLowerCase();
  const now = clock.now();

  // Repo runs 1 TX:
  // DELETE FROM invitations WHERE token_hash = $1 AND expires_at > $2 AND LOWER(invited_email) = $3 RETURNING *
  // -> INSERT INTO memberships ... ON CONFLICT DO NOTHING
  const outcome = await inviteRepo.consumeInviteAndJoin({
    tokenHash,
    userId: currentUser.id,
    userEmail,
    now,
  });

  if (outcome.status === 'EMAIL_MISMATCH') {
    return {
      status: 403,
      body: { error: 'You are signed in with a different email than the invitation' },
    };
  }
  if (outcome.status === 'INVALID') {
    return { status: 400, body: { error: 'Invitation is invalid or has expired' } };
  }

  return {
    status: 200,
    body: { orgId: outcome.orgId, role: outcome.role, joined: true },
  };
}
```

### Step-by-Step Explanation
1. **Role validation at creation:** Only `OWNER` or `ADMIN` can invite, and they cannot escalate someone to `OWNER` via an invite.
2. **Atomic Outbox invite:** `upsertInviteWithOutbox` stores `SHA-256(rawToken)` and queues the email in the `outbox` table in 1 transaction.
3. **Email-gated `DELETE`:** Adding `AND LOWER(invited_email) = LOWER($email)` to the `DELETE ... RETURNING` predicate guarantees that a wrong-account click **never** consumes the invite token.
4. **Idempotent membership insert:** `INSERT INTO memberships ... ON CONFLICT (org_id, user_id) DO NOTHING` safely handles the case where the user was already added to the org.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant Ad as Admin Browser
    participant A as API
    participant D as Primary DB
    participant W as Outbox Worker
    participant In as Invitee Browser

    Ad->>A: POST /orgs/9/invites (bob@acme.com, MEMBER)
    A->>D: TX: UPSERT invitations(hash) + INSERT outbox
    D-->>A: Committed
    A-->>Ad: 201 Created
    W->>D: Poll outbox -> email invite link to bob@acme.com

    In->>A: GET /invites/accept?token=T
    A-->>In: 200 Render accept page (token NOT consumed)
    In->>A: POST /invites/accept (signed in as bob@acme.com, token=T)
    A->>D: TX: DELETE invitations WHERE hash & email match RETURNING *
    A->>D: TX: INSERT memberships ON CONFLICT DO NOTHING
    D-->>A: Committed (org_id=9, role=MEMBER)
    A-->>In: 200 OK (Joined Org 9)
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE invitations (
    id                 BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    token_hash         TEXT NOT NULL UNIQUE,
    org_id             BIGINT NOT NULL REFERENCES orgs(id) ON DELETE CASCADE,
    invited_email      TEXT NOT NULL,
    role               TEXT NOT NULL CHECK (role IN ('MEMBER', 'ADMIN')),
    invited_by_user_id BIGINT NOT NULL REFERENCES users(id),
    expires_at         TIMESTAMPTZ NOT NULL,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- One active invite per (org, email); allows clean resend/upsert
CREATE UNIQUE INDEX ux_invitations_org_email
    ON invitations (org_id, LOWER(invited_email));

CREATE TABLE memberships (
    org_id     BIGINT NOT NULL REFERENCES orgs(id) ON DELETE CASCADE,
    user_id    BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role       TEXT NOT NULL CHECK (role IN ('OWNER', 'ADMIN', 'MEMBER')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (org_id, user_id)
);
```

```sql
-- Atomic 1-statement acceptance in PostgreSQL
WITH consumed AS (
    DELETE FROM invitations
    WHERE token_hash = $1
      AND expires_at > NOW()
      AND LOWER(invited_email) = LOWER($2)
    RETURNING org_id, role
),
joined AS (
    INSERT INTO memberships (org_id, user_id, role)
    SELECT org_id, $3, role FROM consumed
    ON CONFLICT (org_id, user_id) DO NOTHING
    RETURNING org_id, role
)
SELECT
    (SELECT org_id FROM consumed) AS org_id,
    (SELECT role FROM consumed) AS role;
```

---

## 8. Trace Tables (Naive vs Fixed)

**Naive (Delete First, Check Email Later):**

| Step | Actor | Action | `invitations` | `memberships` | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Bob (`bob@gmail.com`) | Clicks invite for `bob@acme.com` | `[T1]` -> `[]` (deleted!) | `[]` | Invite burned! |
| 2 | Bob (`bob@acme.com`) | Signs into work account & retries | `[]` | `[]` | **`400 Invalid` — invite lost** |

**Fixed (Email-Gated `DELETE` in 1 TX/CTE):**

| Step | Actor | Action | `invitations` | `memberships` | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Bob (`bob@gmail.com`) | Clicks invite for `bob@acme.com` | `[T1]` (untouched) | `[]` | `403 Email mismatch` |
| 2 | Bob (`bob@acme.com`) | Signs into work account & retries | `[T1]` -> `[]` | `[(org=9, bob, MEMBER)]` | **`200 Joined Org 9`** |

---

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 3–4 separate queries without rollback protection.
- **Fixed round trips:** **1 DB transaction** (2 statements or 1 PostgreSQL writable CTE) for acceptance; **1 DB transaction** for invite creation + Outbox.
- **Locking / Isolation:** Row lock on `invitations(token_hash)` + unique index lock on `memberships(org_id, user_id)` under `READ COMMITTED`.

---

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **User accepts with unverified account** | Invitee signed up with `bob@acme.com` without verifying email | Require `currentUser.emailVerifiedAt != NULL` (or mark `email_verified_at = NOW()` if clicking the emailed invite proves inbox ownership) |
| **Admin revokes invite before acceptance** | `DELETE FROM invitations WHERE id = $1 AND org_id = $2` | Next `POST /invites/accept` returns `400 Invalid` |
| **Admin resends invite** | Same `(org_id, invited_email)` invited again | `ON CONFLICT (org_id, LOWER(invited_email)) DO UPDATE SET token_hash = EXCLUDED.token_hash, expires_at = EXCLUDED.expires_at` |

---

## 11. Security & Privacy Notes

- **Never auto-accept by token alone:** Always enforce `LOWER(invited_email) = LOWER(currentUser.email)` so a leaked/forwarded invite link cannot be redeemed by a third party.
- **Role escalation guard:** Validate `role` against an allowlist (`MEMBER`, `ADMIN`) and verify the inviter is an `OWNER`/`ADMIN` of `orgId`.
- **Seat limits:** If the org has a billing seat cap, check/increment seats inside the same transaction with a floor/ceiling guard.

---

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Writable CTE: `DELETE ... WHERE token_hash = $1 AND LOWER(invited_email) = LOWER($2)` + `INSERT ... ON CONFLICT DO NOTHING` | 1 round trip |
| **MySQL** | `BEGIN; SELECT ... FOR UPDATE; DELETE ...; INSERT IGNORE INTO memberships ...; COMMIT;` | Use `INSERT ... ON DUPLICATE KEY UPDATE org_id = org_id` to avoid `INSERT IGNORE` hiding other errors |
| **SQLite** | `DELETE ... RETURNING` + `INSERT ... ON CONFLICT DO NOTHING` in `BEGIN IMMEDIATE` | Store `invited_email` lowercase |
| **MongoDB** | `findOneAndDelete({ tokenHash, invitedEmail, expiresAt: { $gt: now } })` + `updateOne(..., { $setOnInsert }, { upsert: true })` | Wrap in multi-doc TX |
| **DynamoDB** | `TransactWriteItems`: `Delete` invite (`ConditionExpression: invitedEmail = :email AND expiresAt > :now`) + `Put` membership | Single atomic transaction |
| **Redis** | Queue/Outbox trigger only | Keep `invitations` and `memberships` in the primary DB for ACID join |

---

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Admin invites `bob@acme.com`; Bob signs in as `bob@acme.com` and accepts | `200 OK`, invite deleted, `memberships` row created |
| Wrong email logged in | Signed in as `bob@gmail.com` | `403 Email mismatch`, invite row **still exists** |
| Concurrent accept | 2 parallel `POST /invites/accept` as `bob@acme.com` | 1 returns `200`, 1 returns `400`; 1 `memberships` row |
| Non-admin invite | `MEMBER` calls `POST /orgs/:id/invites` | `403 Forbidden` |

---

## 14. When NOT to Use It

- **Open / public invite links (Discord-style):** If anyone with a URL should be able to join without an email check, model it as a multi-use `invite_codes` table with `uses_remaining` instead of email-bound single-use `invitations`.

---

## 15. Related Patterns

- [Atomic One-Time Token Consumption](../auth/03-tokens/10-atomic-one-time-token-consumption.md)
- [Outbox in the Same Transaction](../data-access/05-transactions/02-outbox-in-the-same-transaction.md)
- [Tenant-Scoped Queries](../data-access/04-read/08-tenant-scoped-queries.md)
- [Flow 03: Email Verification](./03-email-verification.md)

---

## 16. Interview Questions

<details>
<summary>1. Why must email matching happen *before* (or inside the same predicate as) deleting the invite?</summary>
If you delete the invite first and then check `user.email === invite.invited_email` in application code without a transaction rollback, a user who happens to be logged into their personal account will permanently destroy their work invite.
</details>

<details>
<summary>2. How do you handle an admin clicking "Resend Invite" for the same email?</summary>
Put a `UNIQUE INDEX` on `(org_id, LOWER(invited_email))` and use `INSERT ... ON CONFLICT DO UPDATE` to rotate `token_hash` and `expires_at`, then write a new email job to `outbox`.
</details>

<details>
<summary>3. Should accepting an email invite also mark `users.email_verified_at`?</summary>
If the invite was delivered to `invited_email` and the user proved possession of the token from that inbox while signed in with the matching email, yes—you can safely verify `email_verified_at` in the same transaction.
</details>

---

## 17. Exercises

<details>
<summary>Exercise 1: Enforce an organization seat limit atomically during invite acceptance</summary>

```sql
-- Inside the acceptance TX, acquire org row lock or atomic counter update:
UPDATE orgs
SET seats_used = seats_used + 1
WHERE id = $orgId
  AND seats_used < seat_limit
RETURNING id;
-- If 0 rows returned, ROLLBACK and return 409 ("Organization seat limit reached").
```
</details>

---

## 18. Summary

- Authorize `OWNER`/`ADMIN` before creating invites, hash tokens with SHA-256, and queue emails via `outbox`.
- Protect `GET /invites/accept` as read-only; consume only on `POST /invites/accept`.
- Gate `DELETE FROM invitations` on `LOWER(invited_email) = LOWER(currentUser.email)` so wrong-account clicks never burn the invite.
- Upsert `memberships` with `ON CONFLICT DO NOTHING` in the same ACID transaction.

---

## 19. Further Reading

- [OWASP Multi-Tenant Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [PostgreSQL `INSERT ... ON CONFLICT`](https://www.postgresql.org/docs/current/sql-insert.html)

---

**Navigation:** [Previous: OAuth Social Login (Get-or-Create)](./04-oauth-social-login-get-or-create.md) | [Section Index](./README.md) | [Next: Create Order with Idempotency](./06-create-order-with-idempotency.md)
