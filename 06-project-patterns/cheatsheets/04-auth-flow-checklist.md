# Auth Flow Checklist

> **Intent:** Harden password hashing, login timing, token storage, refresh rotation, and OAuth 2.1 account linking against credential stuffing, enumeration, token theft, and CSRF/XSS.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Module Index](./README.md), [Signup and Login](../end-to-end-flows/00-signup-and-login.md) |
| **Datastores** | Primary SQL DB, Redis (optional session/rate-limit), Browser Cookies |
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
Authentication endpoints are the most heavily probed surface of any web application. Common shortcuts—fast hashes (`SHA-256` for passwords), early-return login checks, plaintext refresh tokens in the database, non-atomic refresh rotation, or trusting unverified OAuth emails—lead directly to offline cracking, user enumeration, session hijacking, and account takeover.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Timing enumeration, plaintext token lookup, non-atomic refresh rotation
export async function loginNaive(db, email, password) {
  const user = await db.queryOne('SELECT id, pw_hash FROM users WHERE email = $1', [email]);
  if (!user) return { status: 401, error: 'Invalid credentials' }; // Fast 2ms return leaks existence!
  if (!(await verifyPassword(password, user.pw_hash))) {             // Slow 200ms return!
    return { status: 401, error: 'Invalid credentials' };
  }
  const refresh = crypto.randomUUID();
  await db.execute('INSERT INTO refresh_tokens (token, user_id) VALUES ($1, $2)', [refresh, user.id]);
  return { status: 200, refresh };
}
```
**Why the naive approach breaks:**
- **Timing oracle enumeration:** Returning in `2ms` when `user` is missing vs `200ms` when Argon2id runs lets attackers enumerate valid emails statistically. Synchronous email sending on signup/reset creates the same timing leak.
- **Plaintext token storage:** Storing raw `refresh` tokens or API keys in SQL means a read-only SQL injection or DB backup leak immediately compromises all active sessions.
- **Refresh race:** Without atomic compare-and-swap (CAS) rotation, two concurrent refresh requests can both mint new tokens from the same old token, or falsely trigger reuse revocation.
- **OAuth pre-hijacking:** Linking an OAuth login to an existing account solely by `email` without checking `email_verified === true` lets an attacker register an unverified email at an IdP and take over the victim's account.

## 3. Forces and Constraints
- **Memory-hard password hashing:** Use **Argon2id** (OWASP minimum `19 MiB` memory, `t=2` iterations, `p=1` parallelism, tuned to `100–500 ms` on production hardware).
- **Constant-time login path:** Always run a dummy Argon2id verification when the email does not exist, and enqueue emails asynchronously via Outbox.
- **Digest-only token persistence:** Store `SHA-256(rawToken)` in the database; send the raw token to the client once over TLS.
- **Atomic refresh rotation + cookie hygiene:** Rotate refresh tokens via single-statement atomic CAS (`UPDATE ... WHERE token_hash = $1 AND revoked_at IS NULL RETURNING *`), and deliver session/refresh cookies with `HttpOnly; Secure; SameSite=Lax` (or `Strict`).
- **OAuth 2.1 hardening:** Enforce **PKCE** (`S256`), `state` CSRF binding, and `email_verified === true` before account linking.

## 4. The Pattern
Enforce the **5-Point Auth Flow Checklist**:
- [ ] Passwords hashed with **Argon2id** (OWASP min `19 MiB`, `t=2`, `p=1`; tuned to `100–500 ms`).
- [ ] Constant-time dummy hash verification & async emails to prevent timing enumeration.
- [ ] Tokens/API keys stored as `SHA-256` digests, never raw secrets.
- [ ] Refresh rotation via atomic CAS; session cookies `HttpOnly; Secure; SameSite`.
- [ ] OAuth 2.1 uses **PKCE** + `state` + `email_verified` checks before account linking.

```mermaid
flowchart TD
    Login["POST /login (email, password)"] --> Lookup["SELECT id, pw_hash FROM users WHERE email = LOWER($1)"]
    Lookup -->|"Found"| VerifyReal["Argon2id.verify(pw_hash, password)"]
    Lookup -->|"Not Found"| VerifyDummy["Argon2id.verify(DUMMY_HASH, password)"]
    VerifyDummy --> Reject["401 Invalid Credentials (~200ms)"]
    VerifyReal -->|"Mismatch"| Reject
    VerifyReal -->|"Match"| Mint["Generate 32B random refresh + SHA-256 digest"]
    Mint --> Cookie["Set HttpOnly; Secure; SameSite=Lax Cookie"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
CONSTANT DUMMY_ARGON2ID_HASH = "$argon2id$v=19$m=19456,t=2,p=1$..."

FUNCTION login(userRepo, tokenRepo, hasher, email, password)
    user = CALL userRepo.findByEmail(LOWER(email))
    hashToCheck = user ? user.passwordHash : DUMMY_ARGON2ID_HASH
    valid = CALL hasher.verifyArgon2id(hashToCheck, password)
    IF NOT user OR NOT valid THEN
        RETURN { status: 401, error: "INVALID_CREDENTIALS" }
    END IF
    rawRefresh = RANDOM_BYTES_BASE64URL(32)
    CALL tokenRepo.insertHash(user.id, SHA256(rawRefresh), familyId)
    RETURN { status: 200, cookie: buildSecureCookie(rawRefresh) }
END FUNCTION

FUNCTION rotateRefresh(tokenRepo, rawRefresh)
    digest = SHA256(rawRefresh)
    rotated = CALL tokenRepo.atomicConsumeAndRotate(digest, NEW_DIGEST)
    IF rotated.reusedDetected THEN
        CALL tokenRepo.revokeFamily(rotated.familyId)
        RETURN { status: 401, error: "TOKEN_REUSE_REVOKED" }
    END IF
    RETURN { status: 200, cookie: buildSecureCookie(rotated.newRaw) }
END FUNCTION
```

### Clean JavaScript Implementation
```js
import { createHash, randomBytes, timingSafeEqual } from 'node:crypto';

// Precomputed Argon2id hash (m=19456 KiB / 19 MiB, t=2, p=1) for constant-time unknown-user path
const DUMMY_ARGON2ID_HASH =
  '$argon2id$v=19$m=19456,t=2,p=1$c29tZXNhbHR2YWx1ZQ$dummyhashplaceholderforconstanttime';

export function sha256Hex(rawSecret) {
  return createHash('sha256').update(rawSecret).digest('hex');
}

export function buildSessionCookie(name, value, maxAgeSeconds) {
  return `${name}=${value}; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=${maxAgeSeconds}`;
}

export async function loginWithConstantTime({ userRepo, tokenRepo, argon2, email, password }) {
  const user = await userRepo.findByEmail(email.trim().toLowerCase());
  const targetHash = user ? user.passwordHash : DUMMY_ARGON2ID_HASH;

  // Always execute Argon2id verification so response time does not leak email existence
  const passwordValid = await argon2.verify(targetHash, password);
  if (!user || !passwordValid) {
    return { status: 401, body: { error: 'Invalid email or password' } };
  }

  const rawRefresh = randomBytes(32).toString('base64url');
  const tokenHash = sha256Hex(rawRefresh);
  const familyId = randomBytes(16).toString('hex');

  await tokenRepo.createRefreshToken({ userId: user.id, tokenHash, familyId });

  return {
    status: 200,
    headers: { 'Set-Cookie': buildSessionCookie('refresh_token', rawRefresh, 60 * 60 * 24 * 14) },
    body: { userId: user.id },
  };
}

export async function rotateRefreshTokenAtomic({ db, rawRefresh }) {
  const oldHash = sha256Hex(rawRefresh);
  const newRaw = randomBytes(32).toString('base64url');
  const newHash = sha256Hex(newRaw);

  // Atomic CAS: only one concurrent caller can flip used_at from NULL to NOW()
  const consumed = await db.queryOne(
    `UPDATE refresh_tokens
     SET used_at = CURRENT_TIMESTAMP
     WHERE token_hash = $1 AND used_at IS NULL AND revoked_at IS NULL AND expires_at > CURRENT_TIMESTAMP
     RETURNING user_id, family_id`,
    [oldHash],
  );

  if (!consumed) {
    // Check if this was a reuse of an already-used token; if so, revoke the whole family
    const existing = await db.queryOne('SELECT family_id, used_at FROM refresh_tokens WHERE token_hash = $1', [oldHash]);
    if (existing?.used_at) {
      await db.execute('UPDATE refresh_tokens SET revoked_at = CURRENT_TIMESTAMP WHERE family_id = $1', [
        existing.family_id,
      ]);
    }
    return { status: 401, body: { error: 'Session expired or revoked' } };
  }

  await db.execute(
    'INSERT INTO refresh_tokens (token_hash, user_id, family_id, expires_at) VALUES ($1, $2, $3, $4)',
    [newHash, consumed.user_id, consumed.family_id, new Date(Date.now() + 14 * 86400 * 1000)],
  );

  return {
    status: 200,
    headers: { 'Set-Cookie': buildSessionCookie('refresh_token', newRaw, 60 * 60 * 24 * 14) },
    body: { ok: true },
  };
}

export function verifyPkceChallenge(codeVerifier, expectedChallenge) {
  const computed = createHash('sha256').update(codeVerifier).digest('base64url');
  const a = Buffer.from(computed);
  const b = Buffer.from(expectedChallenge);
  return a.length === b.length && timingSafeEqual(a, b);
}
```

### Step-by-Step Explanation
1. **`loginWithConstantTime`**: Normalizes email, fetches the user, and unconditionally invokes `argon2.verify()` against `DUMMY_ARGON2ID_HASH` when no user is found. This eliminates timing differences between existing and non-existing accounts.
2. **`sha256Hex`**: Refresh tokens (32 random bytes = 256 bits of entropy) are hashed with `SHA-256` before DB storage. Unlike passwords, high-entropy random tokens do not need slow KDFs like Argon2id.
3. **`rotateRefreshTokenAtomic`**: Uses a single `UPDATE ... WHERE token_hash = $1 AND used_at IS NULL ... RETURNING` statement. If a stolen token is replayed after the legitimate user already rotated it, `existing.used_at` is non-null and the entire `family_id` is revoked immediately.
4. **`buildSessionCookie`**: Sets `HttpOnly` (blocks JS/XSS reads), `Secure` (TLS only), and `SameSite=Lax` (mitigates CSRF on state-changing cross-site POSTs).
5. **`verifyPkceChallenge`**: Uses `SHA-256` base64url + `timingSafeEqual` to validate OAuth 2.1 PKCE verifiers.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User Agent
    participant A as Auth API
    participant DB as SQL DB (refresh_tokens)

    U->>A: POST /auth/refresh (Cookie: rawRefresh_1)
    A->>DB: UPDATE refresh_tokens SET used_at=NOW() WHERE token_hash=H1 AND used_at IS NULL RETURNING user_id, family_id
    DB-->>A: { user_id, family_id } (Atomic CAS Won)
    A->>DB: INSERT refresh_tokens (H2, family_id)
    A-->>U: 200 OK (Set-Cookie: rawRefresh_2, HttpOnly; Secure; SameSite=Lax)
    Note over U,A: Attacker replays rawRefresh_1
    U->>A: POST /auth/refresh (rawRefresh_1)
    A->>DB: UPDATE ... WHERE token_hash=H1 AND used_at IS NULL -> 0 rows!
    A->>DB: SELECT family_id, used_at -> used_at IS NOT NULL (Reuse!)
    A->>DB: UPDATE refresh_tokens SET revoked_at=NOW() WHERE family_id=...
    A-->>U: 401 Unauthorized (Entire family revoked)
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email TEXT NOT NULL,
    password_hash TEXT, -- NULL allowed for OAuth-only accounts
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
CREATE UNIQUE INDEX idx_users_email_lower ON users (LOWER(email));

CREATE TABLE refresh_tokens (
    token_hash CHAR(64) PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    family_id CHAR(32) NOT NULL,
    used_at TIMESTAMPTZ,
    revoked_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_refresh_family ON refresh_tokens (family_id);

CREATE TABLE oauth_identities (
    provider TEXT NOT NULL,
    provider_subject TEXT NOT NULL,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    PRIMARY KEY (provider, provider_subject)
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Non-atomic refresh rotation):**
| Step | Legitimate Client | Attacker (Stolen `R1`) | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` sees `R1` valid | `SELECT` sees `R1` valid | `R1` active | Both pass check |
| 2 | Inserts `R2`, deletes `R1` | Inserts `R3`, deletes `R1` | `R2` and `R3` active | **Attacker holds valid `R3`!** |

**Fixed (Atomic CAS + Family Revocation):**
| Step | Legitimate Client | Attacker (Stolen `R1`) | DB State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE used_at IS NULL` wins | `UPDATE ... WHERE used_at IS NULL` gets `0` rows | `R1.used_at = NOW()`, `R2` active | Client gets `R2` |
| 2 | — | Reuse detected (`R1.used_at != NULL`) | `family_id` revoked | **Both `R2` & `R1` invalidated** |

## 9. Round Trips, Locks & Consistency Level
- **Login:** 1 `SELECT` + 1 `INSERT` (plus Argon2id CPU time `100–500 ms` outside any DB lock).
- **Refresh rotation:** 1 atomic CAS `UPDATE` + 1 `INSERT` (or 1 `UPDATE` family revocation on reuse).
- **Locking / Isolation:** Row-level lock on `token_hash` PK serializes concurrent refresh calls under `READ COMMITTED`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client sends 2 parallel `/refresh` calls** | Second call sees `used_at != NULL` and revokes the family | Pair with frontend single-flight refresh (`03-frontend-async-checklist.md`) or a short 5s grace window if needed. |
| **OAuth `email_verified: false`** | Attacker creates unverified IdP account with victim's email | Reject auto-linking unless `email_verified === true`; require password login to link manually. |
| **Argon2id DoS** | Attacker floods `/login` with 10KB passwords | Cap password input length (e.g., max 128 bytes) and rate-limit `/login` by IP + email. |
| **CSRF on cookie endpoints** | Cross-site form posts to `/auth/refresh` or `/logout` | Use `SameSite=Lax` (or `Strict`), check `Origin`/`Referer`, or require a custom header / CSRF token. |

## 11. Security & Privacy Notes
- **Never log raw secrets:** Redact `Authorization`, `Cookie`, `password`, `code_verifier`, and `rawRefresh` from structured logs.
- **Account enumeration:** Return identical HTTP `401` messages for "email not found" and "wrong password", and identical `202 Accepted` messages on `/forgot-password` regardless of whether the email exists.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE refresh_tokens SET used_at = NOW() WHERE token_hash = $1 AND used_at IS NULL RETURNING ...` | Run Argon2id *outside* any DB transaction so connections aren't held for `200ms`. |
| **MySQL 8.0+** | `UPDATE refresh_tokens SET used_at = NOW() WHERE token_hash = ? AND used_at IS NULL` + `ROW_COUNT()` | Check `ROW_COUNT() = 1` before issuing new token. |
| **SQLite** | `UPDATE ... RETURNING` (3.35+) | Single-writer lock means Argon2id must run before `BEGIN IMMEDIATE`. |
| **Redis** | Lua script (`EVALSHA`) doing `HGET`, checking `used`, setting `used=1`, and returning `family_id` | Enable AOF persistence (`appendfsync everysec`) if Redis holds active refresh families. |
| **MongoDB** | `findOneAndUpdate({ _id: hash, usedAt: null }, { $set: { usedAt: new Date() } })` | Single-doc atomic CAS; family revocation is a multi-doc `updateMany`. |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: attribute_not_exists(used_at)` | Atomic per item; use a GSI on `family_id` to revoke all tokens in a family. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Timing parity | Measure 50 logins with valid email + wrong password vs non-existent email | Both take `~100–500 ms`; no statistically significant timing gap |
| Token storage | Inspect `refresh_tokens` after login | Only 64-char hex `SHA-256` digest stored; raw token absent |
| Concurrent refresh | Fire 2 parallel `rotateRefreshTokenAtomic` calls with same `rawRefresh` | 1 succeeds; 1 fails and revokes `family_id` |
| OAuth unverified email | IdP claims `email: victim@co.com, email_verified: false` | Account linking blocked; new user not merged into victim |

## 14. When NOT to Use It
- **Internal service-to-service mTLS:** Machine-to-machine auth over mutual TLS or short-lived OIDC workload identities does not use browser cookies or Argon2id passwords.

## 15. Related Patterns
- [Frontend Async Checklist](./03-frontend-async-checklist.md)
- [Signup and Login](../end-to-end-flows/00-signup-and-login.md)
- [Logout and Refresh Rotation](../end-to-end-flows/01-logout-and-refresh-rotation.md)
- [Single-Flight Token Refresh](../frontend/03-auth-in-the-client/02-single-flight-token-refresh.md)
- [OAuth Redirect and PKCE in a SPA](../frontend/03-auth-in-the-client/06-oauth-redirect-and-pkce-in-a-spa.md)

## 16. Interview Questions
<details>
<summary>1. Why do we use Argon2id for passwords but plain SHA-256 for refresh tokens and API keys?</summary>
User passwords have low entropy and are vulnerable to offline GPU/ASIC brute-force attacks if a database leaks, requiring a slow, memory-hard KDF like Argon2id. Refresh tokens and API keys have 256 bits of cryptographic randomness (`randomBytes(32)`), making brute force infeasible; a fast `SHA-256` digest protects the raw secret at rest without adding 200ms latency to every API request.
</details>

<details>
<summary>2. How does refresh token family revocation detect token theft?</summary>
Each login starts a `family_id`. Every valid refresh marks the previous token `used_at` atomically and issues a child token in the same `family_id`. If an attacker (or victim) replays an already-used token, the server detects `used_at IS NOT NULL` and immediately revokes every token sharing that `family_id`, forcing re-authentication.
</details>

<details>
<summary>3. Why is PKCE required even for confidential OAuth clients in OAuth 2.1?</summary>
PKCE binds the authorization code issued on the front-channel redirect to the `code_verifier` held by the initiating client, preventing authorization code interception and injection attacks even if a redirect URI or client secret is compromised.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Constant-time API key lookup</summary>
Write a JavaScript function that authenticates an `x-api-key` header against a `SHA-256` digest store without leaking raw keys in logs or DB dumps.

```js
export async function authenticateApiKey(db, rawKey) {
  if (!rawKey || !rawKey.startsWith('sk_live_')) return null;
  const keyHash = sha256Hex(rawKey);
  return db.queryOne(
    'SELECT tenant_id, scopes FROM api_keys WHERE key_hash = $1 AND revoked_at IS NULL',
    [keyHash],
  );
}
```
</details>

## 18. Summary
- Hash passwords with Argon2id (`>= 19 MiB`, `t=2`, `p=1`, `100–500 ms`); run dummy verification + async emails to prevent timing enumeration.
- Store `SHA-256` digests of tokens/API keys, never raw secrets.
- Rotate refresh tokens via atomic CAS with family revocation; set `HttpOnly; Secure; SameSite` cookies; enforce PKCE + `state` + `email_verified` on OAuth 2.1.

## 19. Further Reading
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [IETF OAuth 2.1 Draft Specification](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1)

---

**Navigation:** [Previous: Frontend Async Checklist](./03-frontend-async-checklist.md) | [Section Index](./README.md) | [Next: HTTP Status Codes for Conflicts](./05-http-status-for-conflicts.md)
