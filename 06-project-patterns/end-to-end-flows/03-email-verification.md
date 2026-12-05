# End-to-End Flow 03: Email Verification

> **Intent:** Verify user email ownership without falling prey to email-scanner pre-consumption or double-verification races, using `POST`-only consumption and a single atomic transaction.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Both (Browser, API, Primary DB, Queue) |
| **Prerequisites** | [Email Verification Tokens](../auth/03-tokens/08-email-verification-tokens.md), [Atomic One-Time Token Consumption](../auth/03-tokens/10-atomic-one-time-token-consumption.md), [Flow 00: Signup and Login](./00-signup-and-login.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Message Queue |
| **Estimated Time** | 20–25 min |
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

Confirming that a user actually controls their email address seems simple until it meets real-world email infrastructure:

1. **Link-scanner auto-verification or token burn:** Corporate mail filters pre-fetch `GET /verify-email?token=...`. If `GET` verifies the account, an attacker who signed up with a victim's email gets auto-verified; if `GET` burns the token and fails on the second click, the real user is locked out.
2. **Double-click / retry races:** Clicking the "Verify Email" button twice fires two concurrent requests. Without atomic consumption, one succeeds and the second may throw a confusing error.
3. **Resend spam:** Unthrottled "Resend verification email" endpoints can be abused to mail-bomb victims.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: GET endpoint mutates state and burns token on scanner pre-fetch
async function naiveVerifyGet(req, res, db) {
  const { token } = req.query;
  const row = await db.query('SELECT user_id FROM verification_tokens WHERE token = $1', [token]);
  if (!row.rows[0]) return res.status(400).send('Invalid or expired link');

  await db.query('UPDATE users SET email_verified_at = NOW() WHERE id = $1', [row.rows[0].user_id]);
  await db.query('DELETE FROM verification_tokens WHERE token = $1', [token]);
  return res.redirect('/dashboard?verified=1');
}
```

**Why this fails:**
- **GET mutates state:** Violates HTTP idempotency and allows automated email scanners to verify accounts without human interaction.
- **Unbound `UPDATE`:** Re-running `UPDATE users SET email_verified_at = NOW()` overwrites the original verification timestamp if multiple tokens exist.
- **3 separate DB round trips** with no transaction boundary.

---

## 3. Forces and Constraints

- **Human-in-the-loop confirmation:** `GET /verify-email?token=...` must only render a confirmation page (or SPA route) with a button that submits `POST /verify-email`.
- **Single-use hashed tokens:** Store `SHA-256(token)` with a 24-hour TTL (`expires_at`).
- **Idempotent UX vs strict token consumption:** If the user is already verified (`email_verified_at IS NOT NULL`), handle gracefully without corrupting the original timestamp.
- **Rate-limited resend:** Resending verification emails must be rate-limited per user/email and return a uniform `202 Accepted`.

---

## 4. The Pattern

1. **Issue on Signup (or Resend):** Generate a 32-byte CSPRNG token, insert `SHA-256(token)` into `email_verification_tokens`, and enqueue the verification email via Outbox/Queue.
2. **Render (`GET /verify-email?token=...`):** Serve the verification page containing the token in a hidden form field or SPA state.
3. **Consume (`POST /verify-email`):** In **1 ACID transaction** (or 1 CTE):
   - `DELETE FROM email_verification_tokens WHERE token_hash = $1 AND expires_at > NOW() RETURNING user_id`
   - `UPDATE users SET email_verified_at = NOW() WHERE id = $2 AND email_verified_at IS NULL`

```mermaid
flowchart LR
    S[Signup / Resend] -->|INSERT token_hash + Outbox| DB[(Primary DB)]
    W[Worker] -->|Email link| U[User Browser]
    U -->|GET /verify-email?token=T| UI[Render Confirm Button]
    UI -->|POST /verify-email T| API
    API -->|1 TX: DELETE token RETURNING + UPDATE users| DB
    API -->|200 Verified| U
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE VerificationRepo
    createTokenAndOutbox(userId, email, tokenHash, expiresAt, rawToken) -> VOID
    consumeAndVerifyUser(tokenHash, now) -> { verified: Boolean, userId: UserId | NULL }
END INTERFACE

FUNCTION verifyEmail(repo, hasher, clock, rawToken)
    IF rawToken == NULL OR rawToken == ""
        RETURN { status: 400, error: "Verification token is required" }
    END IF

    tokenHash = CALL hasher.sha256(rawToken)
    now = CALL clock.now()

    result = CALL repo.consumeAndVerifyUser(tokenHash, now)
    IF result.userId == NULL
        RETURN { status: 400, error: "Verification link is invalid or expired" }
    END IF

    RETURN { status: 200, userId: result.userId, newlyVerified: result.verified }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Ports & Adapters implementation (ES2024+)
export async function issueVerificationEmail(
  { verificationRepo, randomToken, sha256, clock },
  { userId, email }
) {
  const rawToken = randomToken(32);
  const tokenHash = sha256(rawToken);
  const expiresAt = new Date(clock.now().getTime() + 24 * 60 * 60 * 1000);

  await verificationRepo.saveTokenWithOutbox({
    userId,
    tokenHash,
    expiresAt,
    outboxPayload: { userId, email: email.trim().toLowerCase(), token: rawToken },
  });

  return { status: 202 };
}

export async function verifyEmail(
  { verificationRepo, sha256, clock },
  { token: rawToken }
) {
  if (typeof rawToken !== 'string' || rawToken.length === 0) {
    return { status: 400, body: { error: 'Verification token is required' } };
  }

  const tokenHash = sha256(rawToken);
  const now = clock.now();

  // Single atomic CTE / transaction:
  // DELETE ... RETURNING user_id -> UPDATE users ... WHERE email_verified_at IS NULL
  const result = await verificationRepo.consumeAndMarkVerified({ tokenHash, now });

  if (!result) {
    return { status: 400, body: { error: 'Verification link is invalid or expired' } };
  }

  return {
    status: 200,
    body: {
      userId: result.userId,
      verified: true,
      alreadyVerified: !result.newlyVerified,
    },
  };
}
```

### Step-by-Step Explanation
1. **24-hour token TTL:** Verification links have a longer TTL than password reset links (24 hours vs 15 minutes) because users may not check their inbox immediately after signup.
2. **SHA-256 at rest:** Only `tokenHash` is persisted in `email_verification_tokens`.
3. **Atomic consume + verify:** `consumeAndMarkVerified` runs `DELETE ... RETURNING user_id` and `UPDATE users SET email_verified_at = NOW() WHERE id = $1 AND email_verified_at IS NULL` in one atomic unit.
4. **Preserves original timestamp:** The `AND email_verified_at IS NULL` guard ensures a second token from an earlier resend cannot overwrite the original `email_verified_at` timestamp.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant D as Primary DB
    participant W as Outbox Worker

    Note over A,D: On Signup or Resend
    A->>D: TX: INSERT email_verification_tokens(hash) + outbox
    W->>D: Poll outbox -> send verification email

    Note over B,A: User clicks link in email
    B->>A: GET /verify-email?token=T
    A-->>B: 200 OK (Render "Confirm Email" button)

    B->>A: POST /verify-email { token: T }
    A->>D: 1 TX / CTE: DELETE token RETURNING user_id + UPDATE users
    D-->>A: { userId, newlyVerified }
    A-->>B: 200 OK (Email Verified)
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE email_verification_tokens (
    token_hash TEXT PRIMARY KEY,
    user_id    BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX ix_evt_user_id ON email_verification_tokens (user_id);
```

```sql
-- Single-statement PostgreSQL CTE (1 DB round trip)
WITH consumed AS (
    DELETE FROM email_verification_tokens
    WHERE token_hash = $1
      AND expires_at > NOW()
    RETURNING user_id
),
updated AS (
    UPDATE users
    SET email_verified_at = NOW()
    WHERE id = (SELECT user_id FROM consumed)
      AND email_verified_at IS NULL
    RETURNING id
)
SELECT
    (SELECT user_id FROM consumed) AS user_id,
    EXISTS (SELECT 1 FROM updated) AS newly_verified;
```

---

## 8. Trace Tables (Naive vs Fixed)

**Naive (`GET` endpoint + separate queries):**

| Step | Actor | Action | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Email Scanner | `GET /verify-email?token=T` | `email_verified_at = NOW()`, token deleted | **Account verified without user!** |
| 2 | Real User | Clicks link in email | Token missing | User sees `400 Invalid` |

**Fixed (`GET` renders + `POST` atomic CTE):**

| Step | Actor | Action | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Email Scanner | `GET /verify-email?token=T` | Token intact, `email_verified_at = NULL` | Scanner gets static HTML form |
| 2 | Real User | Clicks link -> submits `POST /verify-email` | Token deleted, `email_verified_at = NOW()` | User verified (`200 OK`) |
| 3 | Double-click | Second `POST /verify-email` | Token already gone | Returns `400` (UI can show "Already verified" if logged in) |

---

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 3 sequential DB statements (`SELECT`, `UPDATE`, `DELETE`).
- **Fixed round trips:** **1 DB round trip** in PostgreSQL/SQLite using a writable CTE (`WITH consumed AS (DELETE ... RETURNING) UPDATE ...`).
- **Locking / Isolation:** Exclusive row lock on `email_verification_tokens` row, then row lock on `users(id)` for microseconds. Safe under `READ COMMITTED`.

---

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **User changes email before verifying** | Old token points to `user_id` | Store `email` on `email_verification_tokens` and add `AND LOWER(users.email) = LOWER(consumed.email)` to the `UPDATE` |
| **Token expired after 24h** | `DELETE` returns 0 rows | Prompt user to click "Resend verification email" |
| **Resend button spammed** | Dozens of emails sent | Rate-limit resend to 1 per 60s per user/IP via Redis `SETNX` with 60s TTL |

---

## 11. Security & Privacy Notes

- **Bind token to email if email changes are allowed:** Always check that the verified email matches the user's current email, otherwise a user could request a verification link for `a@example.com`, change their email to `victim@example.com`, and click the old link.
- **No auto-login on verification:** Verifying an email proves inbox access, not possession of the account password (unless explicitly designing a passwordless magic-link flow).

---

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Writable CTE: `WITH consumed AS (DELETE ... RETURNING) UPDATE users ...` | 1 round trip total |
| **MySQL** | `BEGIN; SELECT user_id ... FOR UPDATE; DELETE ...; UPDATE users ...; COMMIT;` | No writable CTEs; requires 1 explicit transaction |
| **SQLite** | `DELETE ... RETURNING` + `UPDATE users` inside `BEGIN IMMEDIATE` | Writable CTEs with `DELETE` are not supported in SQLite |
| **MongoDB** | `findOneAndDelete` + `updateOne({ _id, emailVerifiedAt: null }, { $set: { emailVerifiedAt: now } })` | Wrap in a multi-document TX on a replica set |
| **DynamoDB** | `TransactWriteItems`: `Delete` token (`ConditionExpression: expiresAt > :now`) + `Update` user | `ConditionExpression: attribute_not_exists(emailVerifiedAt)` |
| **Redis** | `GETDEL verify:<sha256>` -> SQL `UPDATE users` | Prefer SQL table so token + user update share 1 ACID TX |

---

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Valid token `T`, `email_verified_at IS NULL` | `200 OK`, `email_verified_at` set, token deleted |
| Scanner pre-fetch | `GET /verify-email?token=T` | `email_verified_at` remains `NULL`, token still exists |
| Expired token | `expires_at` in the past | `400 Bad Request`, `email_verified_at` remains `NULL` |
| Concurrent `POST` | 2 parallel `POST /verify-email` with `T` | 1 succeeds (`200`), 1 returns `400` |

---

## 14. When NOT to Use It

- **Trusted OIDC/OAuth logins where `email_verified: true`:** Social providers (Google, Apple, Microsoft) already assert email verification; don't force a second verification email (see [Flow 04](./04-oauth-social-login-get-or-create.md)).

---

## 15. Related Patterns

- [Email Verification Tokens](../auth/03-tokens/08-email-verification-tokens.md)
- [Atomic One-Time Token Consumption](../auth/03-tokens/10-atomic-one-time-token-consumption.md)
- [Delete-Returning for One-Time Tokens](../data-access/03-consume-and-claim/00-delete-returning-for-one-time-tokens.md)
- [Flow 00: Signup and Login](./00-signup-and-login.md)
- [Flow 02: Password Reset](./02-password-reset.md)

---

## 16. Interview Questions

<details>
<summary>1. Why can't we just verify the user on `GET /verify-email?token=...`?</summary>
Automated email security scanners, link previewers, and browser pre-fetchers issue `GET` requests to URLs in emails. A mutating `GET` endpoint lets scanners verify accounts without the user ever clicking, or consumes the one-time token before the user clicks it.
</details>

<details>
<summary>2. How do you prevent a user from verifying a *changed* email address with an old token?</summary>
Store the target `email` alongside `user_id` in `email_verification_tokens`, and include `AND LOWER(users.email) = LOWER(consumed.email)` in the `UPDATE users` predicate.
</details>

<details>
<summary>3. Why use a writable CTE in PostgreSQL for email verification?</summary>
A writable CTE (`WITH consumed AS (DELETE ... RETURNING) UPDATE users ...`) executes both the token consumption and the user verification in **1 database round trip** while remaining atomic.
</details>

---

## 17. Exercises

<details>
<summary>Exercise 1: Add email-match protection to the verification CTE</summary>

```sql
WITH consumed AS (
    DELETE FROM email_verification_tokens
    WHERE token_hash = $1 AND expires_at > NOW()
    RETURNING user_id, email
)
UPDATE users u
SET email_verified_at = NOW()
FROM consumed c
WHERE u.id = c.user_id
  AND LOWER(u.email) = LOWER(c.email)
  AND u.email_verified_at IS NULL
RETURNING u.id;
```
</details>

---

## 18. Summary

- Serve a confirmation form on `GET /verify-email` and only consume tokens on `POST /verify-email`.
- Hash tokens with SHA-256 and enforce a 24-hour expiry.
- Use `DELETE ... RETURNING` + `UPDATE users WHERE email_verified_at IS NULL` in 1 atomic statement/TX.
- Rate-limit resend requests to prevent inbox flooding.

---

## 19. Further Reading

- [OWASP Input Validation & Email Verification](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [PostgreSQL Writable CTEs (`WITH` Queries)](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH-MODIFYING)

---

**Navigation:** [Previous: Password Reset](./02-password-reset.md) | [Section Index](./README.md) | [Next: OAuth Social Login (Get-or-Create)](./04-oauth-social-login-get-or-create.md)
