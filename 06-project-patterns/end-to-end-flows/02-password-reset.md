# End-to-End Flow 02: Password Reset

> **Intent:** Issue hashed one-time reset tokens via Outbox with uniform `202` responses, protect tokens from email-scanner pre-consumption with `GET`-render / `POST`-consume, and atomically reset the password while revoking all active sessions.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Browser, API, Primary DB, Redis, Queue) |
| **Prerequisites** | [Atomic One-Time Token Consumption](../auth/03-tokens/10-atomic-one-time-token-consumption.md), [Reset Tokens](../auth/03-tokens/09-reset-tokens.md), [Outbox in the Same Transaction](../data-access/05-transactions/02-outbox-in-the-same-transaction.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis, Message Queue |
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

Password reset flows are a prime target for attackers and a frequent source of subtle user-facing bugs:

1. **Email scanner pre-consumption:** Corporate email gateways (Microsoft Defender Safe Links, Mimecast, etc.) automatically `GET` every link in incoming emails. If `GET /password-reset?token=...` consumes the token, the user clicks the link 30 seconds later and sees `"Token invalid or expired"`.
2. **Race-condition token reuse:** If token validation (`SELECT`) and consumption (`UPDATE used = true`) are separate queries, two concurrent `POST` requests can both use the same token.
3. **Orphaned attacker sessions:** Resetting a password without revoking all existing sessions leaves a thief's stolen refresh token or session cookie active.
4. **Email enumeration:** Returning `404 Email not found` on `POST /password-reset/request` lets attackers probe which emails are registered.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Enumeration leak, check-then-act token reuse, and no session revocation
async function naiveConfirmReset(db, token, newPassword) {
  const row = await db.query(
    'SELECT user_id, expires_at, used FROM reset_tokens WHERE token = $1',
    [token] // Raw token stored in DB!
  );
  if (!row.rows[0] || row.rows[0].used || row.rows[0].expires_at < new Date()) {
    return { status: 400, error: 'Invalid token' };
  }
  const hash = await argon2.hash(newPassword);
  await db.query('UPDATE users SET password_hash = $1 WHERE id = $2', [hash, row.rows[0].user_id]);
  await db.query('UPDATE reset_tokens SET used = true WHERE token = $1', [token]);
  // Bug: Existing sessions remain active!
  return { status: 200 };
}
```

**Why this fails:**
- **Raw token in DB:** A SQL injection or read-only backup leak exposes live reset tokens.
- **Check-then-act race:** Two parallel `POST /confirm` calls both read `used === false` before either sets `used = true`.
- **Sessions not revoked:** Compromised sessions stay logged in after the victim resets their password.

---

## 3. Forces and Constraints

- **Short token TTL:** Reset tokens should expire quickly (e.g., 15–30 minutes) and be strictly single-use.
- **Zero enumeration:** `POST /password-reset/request` must return `202 Accepted` in constant-ish time whether the email exists or not.
- **Atomic consumption + password update + session revocation:** Token consumption, password update, and DB session revocation must succeed or fail together in 1 ACID transaction, with Argon2id hashing performed *before* opening the transaction.
- **Redis session purge:** Active sessions in Redis must also be purged so even stateless/cached session lookups fail immediately.

---

## 4. The Pattern

1. **Request (`POST /password-reset/request`):** Always return `202 Accepted`. Look up `user_id` by normalized email; if found, generate a 32-byte CSPRNG token, store `SHA-256(token)` in `reset_tokens`, and insert an `'email.password_reset'` event into the `outbox` table in the same DB transaction.
2. **Render (`GET /password-reset/confirm`):** Serve the reset-password form without touching the database or consuming the token.
3. **Confirm (`POST /password-reset/confirm`):** Hash the new password with Argon2id **outside** the transaction. Then open **1 ACID transaction**:
   - `DELETE FROM reset_tokens WHERE token_hash = $1 AND expires_at > NOW() RETURNING user_id`
   - `UPDATE users SET password_hash = $2, failed_attempts = 0, locked_until = NULL WHERE id = $3`
   - `UPDATE sessions SET status = 'revoked' WHERE user_id = $3`
   After commit, purge all `session:<sid>` keys for that user in Redis.

```mermaid
flowchart LR
    B[Browser] -->|1. POST /request| API
    API -->|TX: INSERT reset_tokens + outbox| DB[(Primary DB)]
    API -->|202 Uniform| B
    W[Worker] -->|Send link with raw token| Email[User Inbox]
    B -->|2. GET /confirm| API2[Render Form Only]
    B -->|3. POST /confirm| API3[API]
    API3 -->|Argon2id outside TX| API3
    API3 -->|1 TX: DELETE token + UPDATE user + revoke sessions| DB
    API3 -->|Purge user:sessions:uid| R[(Redis)]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE PasswordResetRepo
    createTokenAndOutbox(email, tokenHash, expiresAt, rawToken) -> Boolean
    consumeAndResetInTx(tokenHash, newPasswordHash, now) -> UserId | NULL
END INTERFACE

INTERFACE SessionPurger
    revokeAllForUser(userId) -> VOID
END INTERFACE

FUNCTION requestPasswordReset(repo, tokenGen, hasher, clock, rawEmail)
    email = LOWER(TRIM(rawEmail))
    rawToken = CALL tokenGen.randomBytesBase64Url(32)
    tokenHash = CALL hasher.sha256(rawToken)
    expiresAt = CALL clock.now() + 900 // 15 minutes

    CALL repo.createTokenAndOutbox(email, tokenHash, expiresAt, rawToken)
    RETURN { status: 202, message: "If that email exists, a reset link has been sent." }
END FUNCTION

FUNCTION confirmPasswordReset(repo, hasher, sessions, clock, rawToken, newPassword)
    tokenHash = CALL hasher.sha256(rawToken)
    newPasswordHash = CALL hasher.argon2id(newPassword) // CPU work outside DB TX
    now = CALL clock.now()

    userId = CALL repo.consumeAndResetInTx(tokenHash, newPasswordHash, now)
    IF userId == NULL
        RETURN { status: 400, error: "Reset link is invalid or expired" }
    END IF

    CALL sessions.revokeAllForUser(userId)
    RETURN { status: 200, message: "Password updated; please log in again." }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Ports & Adapters implementation (ES2024+)
export async function requestPasswordReset(
  { resetRepo, randomToken, sha256, clock },
  { email: rawEmail }
) {
  const email = rawEmail.trim().toLowerCase();
  const rawToken = randomToken(32);
  const tokenHash = sha256(rawToken);
  const expiresAt = new Date(clock.now().getTime() + 15 * 60 * 1000);

  // Repo runs a single TX: if user exists, insert reset_tokens + outbox row.
  await resetRepo.createTokenWithOutbox({
    email,
    tokenHash,
    expiresAt,
    outboxPayload: { email, resetToken: rawToken, expiresAt: expiresAt.toISOString() },
  });

  return {
    status: 202,
    body: { message: 'If an account matches that email, a reset link has been sent.' },
  };
}

export async function confirmPasswordReset(
  { resetRepo, sha256, passwordHasher, sessionPurger, clock },
  { token: rawToken, newPassword }
) {
  if (!rawToken || !newPassword) {
    return { status: 400, body: { error: 'Token and new password are required' } };
  }

  const tokenHash = sha256(rawToken);
  // Hash outside the DB transaction to avoid holding locks during CPU work.
  const newPasswordHash = await passwordHasher.hash(newPassword);
  const now = clock.now();

  // 1 ACID TX: DELETE ... RETURNING -> UPDATE users -> revoke DB sessions
  const userId = await resetRepo.consumeTokenAndResetPassword({
    tokenHash,
    newPasswordHash,
    now,
  });

  if (!userId) {
    return { status: 400, body: { error: 'Invalid or expired reset token' } };
  }

  // Purge Redis sessions so all devices are logged out immediately.
  await sessionPurger.revokeAllForUser(userId);

  return {
    status: 200,
    body: { message: 'Password has been reset. Please log in with your new password.' },
  };
}
```

### Step-by-Step Explanation
1. **Uniform `202` on request:** `createTokenWithOutbox` only inserts a token and an outbox row if `email` matches a user, but the HTTP handler always returns `202 Accepted`.
2. **Token hashing:** Only `SHA-256(rawToken)` is stored in `reset_tokens`. The raw token only travels transiently in the outbox payload to the mail worker.
3. **Scanner-safe `GET`:** The `GET` route only renders the UI form; token consumption happens exclusively on `POST /password-reset/confirm`.
4. **Atomic `DELETE ... RETURNING`:** Inside `consumeTokenAndResetPassword`, `DELETE FROM reset_tokens WHERE token_hash = $1 AND expires_at > $2 RETURNING user_id` claims and destroys the token in one step.
5. **Full session revocation:** Both SQL `sessions` (inside the TX) and Redis `user:sessions:<uid>` (immediately after commit) are revoked so no prior session survives the reset.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant D as Primary DB
    participant R as Redis
    participant W as Outbox Worker

    B->>A: POST /password-reset/request (email)
    A->>D: TX: INSERT reset_tokens(hash) + INSERT outbox
    D-->>A: Committed
    A-->>B: 202 Accepted (uniform)
    W->>D: Poll outbox -> send reset email

    B->>A: GET /password-reset/confirm?token=T
    A-->>B: 200 Render form (token NOT consumed)

    B->>A: POST /password-reset/confirm (T, newPassword)
    A->>A: Argon2id(newPassword) outside TX
    A->>D: TX: DELETE reset_tokens RETURNING user_id
    A->>D: TX: UPDATE users SET password_hash = new
    A->>D: TX: UPDATE sessions SET status = 'revoked'
    D-->>A: Committed (user_id)
    A->>R: DEL all session:<sid> in user:sessions:<uid>
    A-->>B: 200 OK
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE reset_tokens (
    token_hash TEXT PRIMARY KEY,
    user_id    BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX ix_reset_tokens_user_id ON reset_tokens (user_id);
```

```sql
-- Atomic 1-TX confirmation sequence
BEGIN;

DELETE FROM reset_tokens
WHERE token_hash = $1
  AND expires_at > NOW()
RETURNING user_id;
-- Application checks 1 row returned; if 0 rows, ROLLBACK and return 400.

UPDATE users
SET password_hash = $2,
    failed_attempts = 0,
    locked_until = NULL
WHERE id = $3;

UPDATE sessions
SET status = 'revoked'
WHERE user_id = $3
  AND status = 'active';

COMMIT;
```

---

## 8. Trace Tables (Naive vs Fixed)

**Naive (Separate `SELECT` + `UPDATE used = true`):**

| Step | Request A | Request B | `reset_tokens` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` -> `used=false` | — | `(T1, used=false)` | A proceeds |
| 2 | — | `SELECT` -> `used=false` | `(T1, used=false)` | B proceeds |
| 3 | `UPDATE users` + `used=true` | — | `(T1, used=true)` | A sets `pwA` |
| 4 | — | `UPDATE users` + `used=true` | `(T1, used=true)` | **B overwrites with `pwB`!** |

**Fixed (`DELETE ... RETURNING` in 1 TX):**

| Step | Request A | Request B | `reset_tokens` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `DELETE WHERE token_hash=H(T1) RETURNING user_id` | `DELETE WHERE token_hash=H(T1) RETURNING user_id` (waits on row lock) | `(H(T1))` | A acquires row lock |
| 2 | Deletes row, returns `user_id=42` | — | `[]` | A updates password & commits |
| 3 | — | Resumes `DELETE`, sees 0 rows | `[]` | **B gets `0 rows` -> `400 Invalid`** |

---

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 4–5 separate queries without transaction boundaries.
- **Fixed round trips:** **1 ACID transaction** (3 statements pipelined or sequential on 1 connection) + 1 Redis purge call.
- **Locking / Isolation:** `DELETE ... WHERE token_hash = $1` acquires an exclusive row lock on the token row; any concurrent `DELETE` blocks until commit and then sees 0 rows under `READ COMMITTED`.
- **Consistency:** Strong consistency for token consumption, password update, and DB session revocation.

---

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Email link scanner hits `GET`** | Automated `GET` requests follow the link | `GET` only renders the form; `POST` consumes the token |
| **User requests reset 3 times** | Multiple tokens exist for `user_id` | Either delete prior tokens for `user_id` on new request or delete all `WHERE user_id = $uid` upon confirmation |
| **Redis purge fails after DB commit** | DB password & sessions updated, Redis still has `session:<sid>` | Enqueue a retryable `session.purge_all` outbox job or store `password_changed_at` in JWT/session check |
| **Expired tokens accumulate** | Table grows over time | Periodic cleanup `DELETE FROM reset_tokens WHERE expires_at < NOW()` |

---

## 11. Security & Privacy Notes

- **Never log raw tokens or outbox reset URLs** in application logs or APM traces.
- **Clear `locked_until` on reset:** A legitimate user who forgot their password after getting locked out should be able to log in with their newly reset password.
- **Invalidate old reset tokens** once one is consumed (`DELETE FROM reset_tokens WHERE user_id = $uid`) so older unused emails cannot be used later.

---

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `DELETE FROM reset_tokens WHERE token_hash = $1 AND expires_at > NOW() RETURNING user_id` | Single atomic statement |
| **MySQL** | `SELECT user_id FROM reset_tokens ... FOR UPDATE` + `DELETE` in TX (or MariaDB `DELETE ... RETURNING`) | MySQL 8.0 lacks `DELETE ... RETURNING`; wrap `SELECT ... FOR UPDATE` + `DELETE` in 1 TX |
| **SQLite** | `DELETE FROM reset_tokens WHERE token_hash = ? AND expires_at > ? RETURNING user_id` (3.35+) | Use `BEGIN IMMEDIATE` to serialize writers |
| **MongoDB** | `findOneAndDelete({ tokenHash, expiresAt: { $gt: now } })` | Atomic single-document consume; wrap user update in multi-doc TX if replica set |
| **DynamoDB** | `DeleteItem` with `ConditionExpression: "expiresAt > :now"` and `ReturnValues: "ALL_OLD"` | Use `TransactWriteItems` to atomically delete token + update user |
| **Redis** | `GETDEL reset:<sha256>` (Redis 6.2+) | Great for ephemeral tokens, but cannot share an ACID TX with SQL `users` table |

---

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Unknown email request | `POST /request` for `nobody@example.com` | `202 Accepted`, 0 rows in `reset_tokens`, 0 outbox rows |
| Email scanner pre-fetch | `GET /confirm?token=T` followed by `POST /confirm` | `GET` returns form; `POST` succeeds and updates password |
| Concurrent `POST /confirm` | 2 parallel `POST` requests with same token `T` | Exactly 1 returns `200`, the other returns `400` |
| Active session before reset | User logged in on 2 devices, then resets password | Both devices receive `401` on next request |

---

## 14. When NOT to Use It

- **Passwordless / Magic-Link-only apps:** There are no passwords to reset.
- **SSO / Enterprise SAML-only tenants:** Password management belongs to the customer's Identity Provider (Okta, Entra ID), not your application.

---

## 15. Related Patterns

- [Atomic One-Time Token Consumption](../auth/03-tokens/10-atomic-one-time-token-consumption.md)
- [Reset Tokens](../auth/03-tokens/09-reset-tokens.md)
- [Delete-Returning for One-Time Tokens](../data-access/03-consume-and-claim/00-delete-returning-for-one-time-tokens.md)
- [Outbox in the Same Transaction](../data-access/05-transactions/02-outbox-in-the-same-transaction.md)
- [Flow 03: Email Verification](./03-email-verification.md)

---

## 16. Interview Questions

<details>
<summary>1. Why must `GET /password-reset/confirm` never consume the reset token?</summary>
Enterprise email security scanners (like Microsoft Safe Links) automatically follow `GET` links in emails to check for phishing. If `GET` consumes the token, the human user's click fails. Rendering a form on `GET` and consuming on `POST` prevents this.
</details>

<details>
<summary>2. Why use `DELETE ... RETURNING` instead of `UPDATE reset_tokens SET used = true`?</summary>
`DELETE ... RETURNING` atomically removes and claims the token in one statement without leaving dead rows behind, and any concurrent transaction trying to delete the same row blocks and then receives 0 rows.
</details>

<details>
<summary>3. Why revoke all sessions during a password reset?</summary>
Password resets often happen because an account was compromised or a user suspects unauthorized access. Leaving existing refresh tokens or session cookies valid would allow an attacker to maintain access after the password change.
</details>

---

## 17. Exercises

<details>
<summary>Exercise 1: Delete all other unused reset tokens for the user on confirmation</summary>

```sql
WITH consumed AS (
    DELETE FROM reset_tokens
    WHERE token_hash = $1 AND expires_at > NOW()
    RETURNING user_id
),
purge_others AS (
    DELETE FROM reset_tokens
    WHERE user_id = (SELECT user_id FROM consumed)
)
UPDATE users
SET password_hash = $2, failed_attempts = 0, locked_until = NULL
WHERE id = (SELECT user_id FROM consumed)
RETURNING id;
```
</details>

---

## 18. Summary

- Always return `202 Accepted` on `POST /password-reset/request` and persist token + Outbox email in 1 transaction.
- Store only `SHA-256(token)` in `reset_tokens` with a short TTL (15 min).
- Keep `GET` read-only so email scanners cannot pre-consume tokens.
- Hash the new password outside the DB transaction, then atomically `DELETE ... RETURNING`, update `users`, and revoke all SQL + Redis sessions.

---

## 19. Further Reading

- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [PostgreSQL `DELETE ... RETURNING`](https://www.postgresql.org/docs/current/sql-delete.html)
- [Redis `GETDEL` Command](https://redis.io/docs/latest/commands/getdel/)

---

**Navigation:** [Previous: Logout and Refresh Rotation](./01-logout-and-refresh-rotation.md) | [Section Index](./README.md) | [Next: Email Verification](./03-email-verification.md)
