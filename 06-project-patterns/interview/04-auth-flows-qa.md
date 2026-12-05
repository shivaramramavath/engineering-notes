# Auth Flows Q&A

> **Intent:** Defeat timing-based user enumeration on login/signup with unconditional Argon2id hashing (~200 ms) and prevent OAuth account pre-hijacking via `email_verified` checks and permanent `(provider, sub)` linking.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Area** | Backend |
| **Prerequisites** | [Patterns Fundamentals Q&A](./00-patterns-fundamentals-qa.md), [Frontend Patterns Q&A](./03-frontend-patterns-qa.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite) + Argon2id + OIDC Provider |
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

Authentication endpoints leak security-critical signals through subtle timing and state-machine flaws:
1. **Timing-Based User Enumeration:** On `POST /login`, if the server returns `401` in 3 ms when an email is missing, versus 210 ms when the email exists (because it ran Argon2id), an attacker can enumerate every registered email in your database by measuring response latency. Similarly, on `POST /signup`, checking `SELECT` first and skipping Argon2id for existing emails leaks existence via both timing and `409` responses.
2. **OAuth Account Pre-Hijacking:** Attacker signs up with victim's email `alice@acme.com` and password `evilpass` *before* Alice ever registers, leaving the account unverified. Later, Alice clicks "Continue with Google." If the backend auto-links by email without clearing the attacker's unverified local password, the attacker can still log in as Alice using `evilpass`!

## 2. The Naive Approach (and Why It Fails)

```js
// Naive 1: Early-return on missing user leaks existence via ~200 ms timing gap
async function loginNaive(userStore, hasher, email, password) {
  const user = await userStore.findByEmail(email);
  if (!user) return { ok: false }; // Returns in 3 ms -> Attacker knows email is NOT registered!
  const valid = await hasher.verify(user.passwordHash, password); // Takes ~200 ms!
  return { ok: valid, userId: valid ? user.id : null };
}

// Naive 2: Blindly auto-linking OAuth by email without clearing unverified passwords
async function oauthLoginNaive(userStore, profile) {
  let user = await userStore.findByEmail(profile.email); // Trusts unverified email!
  if (!user) user = await userStore.createUser(profile.email);
  await userStore.linkOAuth(user.id, profile.provider, profile.sub);
  return user; // Attacker's unverified password_hash is STILL active on `user`!
}
```

**Why it fails:**
- **Side-channel timing oracle:** 3 ms vs 210 ms is trivially distinguishable over the internet even with jitter.
- **Pre-hijacking:** Linking an OAuth identity to an unverified local account—or trusting an OAuth provider that didn't set `email_verified: true`—lets an attacker retain password access (or claim a victim's email).

## 3. Forces and Constraints

- **Uniform Latency (~200 ms):** Both existing and non-existing accounts must execute Argon2id on login and signup.
- **Zero DB Connection Holding During Hashing:** Argon2id takes ~200 ms of CPU/RAM; *never* run it inside an open SQL transaction or you will exhaust the connection pool under load.
- **Strict OAuth Identity Binding:**
  - Always require `email_verified === true` from a trusted OIDC provider before any email-based lookup.
  - Permanently bind accounts on `(provider, sub)`, not mutable `email`.
  - Clear any unverified local `password_hash` when linking OAuth.

## 4. The Pattern

1. **Constant-Work Auth Pipeline:**
   - **Login:** Fetch user (or `null`); always call `hasher.verify(user?.passwordHash ?? DUMMY_ARGON2_HASH, password)` so both branches pay ~200 ms.
   - **Signup:** Normalize email (`trim().toLowerCase()`), run Argon2id *before* opening any DB write, execute 1-hit `INSERT ... ON CONFLICT (LOWER(email)) DO NOTHING RETURNING *`, and always return a uniform `202 Accepted` (sending either a verification email or an "already registered" notice via Outbox).
2. **Pre-Hijack-Safe OIDC Linking:** Look up `(provider, sub)` first. Only if absent and `profile.emailVerified === true`, match by normalized email inside a transaction that sets `email_verified_at = NOW()` and clears `password_hash = NULL` if the local account was previously unverified.

```mermaid
flowchart TD
    OAuth["OIDC Callback (provider, sub, email, email_verified)"] --> BySub{"Found in oauth_identities\n(provider, sub)?"}
    BySub -->|"Yes"| Session["Issue Session"]
    BySub -->|"No"| Verified{"email_verified == true?"}
    Verified -->|"No"| Reject["Reject / Require manual email verify"]
    Verified -->|"Yes"| MatchEmail{"Local user exists\nfor LOWER(email)?"}
    MatchEmail -->|"No"| Create["Create user + link (provider, sub)"]
    MatchEmail -->|"Yes"| CheckLocal{"Was local user\nunverified?"}
    CheckLocal -->|"Yes"| Scrub["Clear password_hash = NULL + mark verified + link"]
    CheckLocal -->|"No (verified)"| Link["Link (provider, sub) or require step-up"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
CONSTANT DUMMY_HASH = "$argon2id$v=19$m=19456,t=2,p=1$..."

FUNCTION login(userStore, hasher, email, password)
    normalized = lowercase(trim(email))
    user = userStore.findByEmail(normalized)
    targetHash = user ? user.passwordHash : DUMMY_HASH
    valid = hasher.verify(targetHash, password) // always ~200 ms
    IF NOT user OR NOT valid THEN RETURN { ok: FALSE, error: "INVALID_CREDENTIALS" }
    RETURN { ok: TRUE, userId: user.id }
END FUNCTION

FUNCTION signup(userStore, hasher, email, password)
    normalized = lowercase(trim(email))
    hash = hasher.hash(password) // ~200 ms OUTSIDE DB transaction
    result = userStore.insertIfAbsentAndEnqueueEmail(normalized, hash)
    RETURN { status: 202, message: "If eligible, check your email." }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters Auth Service (ES2024+)
const DUMMY_ARGON2ID_HASH =
  "$argon2id$v=19$m=19456,t=2,p=1$c29tZXNhbHQxMjM0NTY$AAAAAAAAAAAAAAAAAAAAAAAAAAA";

export class AuthService {
  /**
   * @param {{ findByEmail: Function, createIfAbsent: Function, linkOidcAccount: Function }} userStore
   * @param {{ hash: (pw: string) => Promise<string>, verify: (hash: string, pw: string) => Promise<boolean> }} hasher
   */
  constructor(userStore, hasher) {
    this.userStore = userStore;
    this.hasher = hasher;
  }

  async login(email, password) {
    const normalizedEmail = String(email ?? "").trim().toLowerCase();
    const user = await this.userStore.findByEmail(normalizedEmail);

    // Always run Argon2id verify to keep latency uniform (~200 ms)
    const hashToVerify = user?.passwordHash ?? DUMMY_ARGON2ID_HASH;
    const passwordMatches = await this.hasher.verify(hashToVerify, String(password ?? ""));

    if (!user || !passwordMatches) {
      throw new Error("INVALID_CREDENTIALS");
    }
    return { userId: user.id };
  }

  async signup(email, password) {
    const normalizedEmail = String(email ?? "").trim().toLowerCase();
    // Hash OUTSIDE any DB transaction so pool connections aren't held for 200 ms
    const passwordHash = await this.hasher.hash(String(password ?? ""));

    // 1-hit INSERT ... ON CONFLICT (LOWER(email)) DO NOTHING + Outbox email
    await this.userStore.createIfAbsent(normalizedEmail, passwordHash);

    // Uniform 202 response prevents account enumeration
    return { status: 202, message: "Check your email to continue." };
  }

  async completeOidcLogin({ provider, sub, email, emailVerified }) {
    if (!provider || !sub) throw new Error("INVALID_OIDC_CLAIMS");

    // 1. Always try permanent (provider, sub) binding first
    const existingLink = await this.userStore.findByOidcIdentity(provider, sub);
    if (existingLink) {
      return { userId: existingLink.userId };
    }

    // 2. Prevent pre-hijacking: never auto-link unverified emails
    if (emailVerified !== true || !email) {
      throw new Error("OIDC_EMAIL_NOT_VERIFIED");
    }

    const normalizedEmail = email.trim().toLowerCase();
    // 3. Store atomically links (provider, sub) and clears any unverified local password_hash
    return this.userStore.linkOidcClearingUnverifiedPassword({
      provider,
      sub,
      email: normalizedEmail,
    });
  }
}
```

### Step-by-Step Explanation
1. **`DUMMY_ARGON2ID_HASH` on `login`:** Even when `user` is `null`, `hasher.verify` executes full Argon2id key derivation (~200 ms), neutralizing timing side channels.
2. **Argon2id before `createIfAbsent`:** Hashing happens before touching the database, keeping SQL transactions sub-millisecond and returning a uniform `202` regardless of whether the email already existed.
3. **`(provider, sub)` primary lookup:** Once linked, future OIDC logins never depend on `email` (which can change at the IdP).
4. **Pre-hijack defense in `linkOidcClearingUnverifiedPassword`:** Requires `emailVerified === true` and inside SQL executes `SET password_hash = CASE WHEN email_verified_at IS NULL THEN NULL ELSE password_hash END, email_verified_at = COALESCE(email_verified_at, NOW())`, erasing any attacker-planted unverified password.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant Attacker as Attacker / User
    participant API as AuthService
    participant Argon as Argon2id (~200 ms)
    participant DB as PostgreSQL

    Attacker->>API: POST /login (unknown@acme.com, "pw")
    API->>DB: SELECT id, password_hash FROM users WHERE LOWER(email) = $1
    DB-->>API: 0 rows
    API->>Argon: verify(DUMMY_ARGON2ID_HASH, "pw")
    Argon-->>API: false (~200 ms)
    API-->>Attacker: 401 Invalid credentials (same ~200 ms latency!)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE users (
    id                UUID PRIMARY KEY,
    email             TEXT NOT NULL,
    password_hash     TEXT NULL, -- NULL for OAuth-only or scrubbed unverified accounts
    email_verified_at TIMESTAMPTZ NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX uq_users_email_lower ON users (LOWER(email));

CREATE TABLE oauth_identities (
    provider   TEXT NOT NULL,
    sub        TEXT NOT NULL,
    user_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (provider, sub)
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (OAuth Auto-Link Without Scrubbing Unverified Password):**

| Step | Actor | Action | `users` State (`alice@acme.com`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Attacker | Signs up with `alice@acme.com` + `evilpass` | `password_hash=H(evilpass)`, `verified=NULL` | Unverified account sits idle |
| 2 | Alice | Clicks "Sign in with Google" | `oauth_identities` linked to `user_id` | Alice thinks account is hers |
| 3 | Attacker | Calls `POST /login` with `alice@acme.com` + `evilpass` | `password_hash` is STILL `H(evilpass)`! | **Attacker logs into Alice's account!** |

**Fixed (Clear Unverified `password_hash` on OAuth Link):**

| Step | Actor | Action | `users` State (`alice@acme.com`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Attacker | Signs up with `alice@acme.com` + `evilpass` | `password_hash=H(evilpass)`, `verified=NULL` | Unverified account |
| 2 | Alice | OIDC login (`email_verified=true`) | `password_hash=NULL`, `verified=NOW()`, `(google, sub)` linked | Attacker's password erased |
| 3 | Attacker | Calls `POST /login` with `evilpass` | `password_hash` is `NULL` (uses `DUMMY_HASH`) | **401 Rejected in ~200 ms!** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 1 `SELECT` (fast fail) on login; 2+ on naive signup (`SELECT` then `INSERT`).
- **Fixed round trips:** 1 `SELECT` + 1 Argon2id call on login; 1 Argon2id call + 1 DB transaction (`INSERT ... ON CONFLICT DO NOTHING` + `outbox`) on signup.
- **Locking / Isolation:** Unique index `uq_users_email_lower` and primary key `(provider, sub)` prevent duplicate user/identity rows under `READ COMMITTED`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Argon2id CPU/Memory DoS** | 1,000 concurrent logins exhaust RAM (`19 MiB * 1000`) | Rate-limit per IP/email and bound Argon2id concurrency via a semaphore/worker pool |
| **OIDC provider omits `email_verified`** | Some enterprise SAML/OAuth providers don't set it | Reject auto-linking unless explicitly `true` from a vetted OIDC issuer |
| **User has `password_hash = NULL` (OAuth-only)** | Tries password login | `user?.passwordHash ?? DUMMY_ARGON2ID_HASH` runs dummy verify and returns uniform `401` |
| **Case-insensitive email variants** | `Alice@Acme.com` vs `alice@acme.com` | Always normalize `trim().toLowerCase()` and index `LOWER(email)` |

## 11. Security & Privacy Notes

- **Argon2id parameters (OWASP baseline):** Minimum `m=19456` (19 MiB), `t=2` iterations, `p=1` parallelism.
- **Never log passwords, hashes, or OIDC `id_token`s:** Log only `userId` (or hashed email) and outcome codes.
- **Require PKCE (`S256`) + `state` + `nonce`** on all browser OAuth2/OIDC flows to block authorization-code interception and CSRF login attacks.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `CREATE UNIQUE INDEX uq_users_email_lower ON users (LOWER(email))` | Functional unique index handles case-insensitivity natively |
| **MySQL** | `VARCHAR(255)` with `utf8mb4_0900_as_ci` collation or generated `email_lower` column | Case-insensitive collation avoids needing functional indexes |
| **SQLite** | `email TEXT NOT NULL UNIQUE COLLATE NOCASE` | `COLLATE NOCASE` handles ASCII emails cleanly |
| **Redis** | Rate-limit counters (`INCR` + `EXPIRE`) for brute-force protection | Never store authoritative user credentials in Redis |
| **MongoDB** | Unique index on `email_lower` + `oauth_identities: [{ provider, sub }]` | Multi-key unique index on `(oauth_identities.provider, oauth_identities.sub)` |
| **Client State** | PKCE `code_verifier` + `state` in `sessionStorage` during redirect | Clear immediately after token exchange |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Timing parity on login | Measure 20 logins for existing vs non-existing emails | Latency distribution ~200 ms for both (no 3 ms fast-fail) |
| Duplicate signup | Sign up twice with `Alice@x.com` and `alice@x.com` | Only 1 user row created; both return `202` |
| Pre-hijack attempt | Unverified local signup, then OIDC login with `email_verified=true` | `password_hash` becomes `NULL`; old password fails |
| Unverified OIDC claim | OIDC callback with `email_verified: false` | Throws `OIDC_EMAIL_NOT_VERIFIED`, no account linked |

## 14. When NOT to Use It

- **API keys / high-entropy machine tokens:** Do not hash 256-bit random API keys with Argon2id (200 ms per API call would destroy throughput); use fast `HMAC-SHA256` or `SHA-256` for high-entropy random tokens.

## 15. Related Patterns

- [Frontend Patterns Q&A](./03-frontend-patterns-qa.md)
- [Patterns Fundamentals Q&A](./00-patterns-fundamentals-qa.md)
- [OAuth Redirect & PKCE in a SPA](../frontend/03-auth-in-the-client/06-oauth-redirect-and-pkce-in-a-spa.md)
- [System & Low-Level Design Cases](./05-design-cases.md)

## 16. Interview Questions

<details>
<summary>1. Why hash passwords with Argon2id before checking if the email exists on signup/login?</summary>
Running Argon2id unconditionally keeps latency uniform (~200 ms) whether the account exists or not, preventing timing-based user enumeration. On signup, hashing before opening a DB write also avoids holding a database connection open for 200 ms.
</details>

<details>
<summary>2. How do you prevent pre-hijacking during OAuth auto-linking?</summary>
Require `email_verified == true` from a trusted OIDC provider, link permanently on `(provider, sub)`, and clear any unverified local password (`password_hash = NULL`) before linking.
</details>

<details>
<summary>3. Why shouldn't you use Argon2id for API keys or session tokens?</summary>
Argon2id is intentionally slow (~200 ms) to resist brute-forcing low-entropy human passwords. High-entropy random tokens (256-bit) cannot be brute-forced, so fast `SHA-256` / `HMAC-SHA256` lookup is both secure and sub-millisecond.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Write the PostgreSQL query for `linkOidcClearingUnverifiedPassword`</summary>

```sql
WITH updated_user AS (
    UPDATE users
    SET password_hash = CASE WHEN email_verified_at IS NULL THEN NULL ELSE password_hash END,
        email_verified_at = COALESCE(email_verified_at, NOW())
    WHERE LOWER(email) = LOWER($1)
    RETURNING id
),
inserted_user AS (
    INSERT INTO users (id, email, email_verified_at)
    SELECT $2, LOWER($1), NOW()
    WHERE NOT EXISTS (SELECT 1 FROM updated_user)
    RETURNING id
),
target_user AS (
    SELECT id FROM updated_user UNION ALL SELECT id FROM inserted_user
)
INSERT INTO oauth_identities (provider, sub, user_id)
SELECT $3, $4, id FROM target_user
ON CONFLICT (provider, sub) DO NOTHING
RETURNING user_id;
```
</details>

## 18. Summary

- **Uniform ~200 ms latency:** Always run Argon2id (using a dummy hash when the user is missing) and return `202` on signup to stop timing and response enumeration.
- **Hash outside DB transactions:** Never hold a SQL pool connection while burning 200 ms in Argon2id.
- **Stop OAuth pre-hijacking:** Require `email_verified === true`, bind permanently on `(provider, sub)`, and wipe any unverified local `password_hash`.

## 19. Further Reading

- [OWASP Password Storage Cheat Sheet (Argon2id)](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Authentication Cheat Sheet (Enumeration Prevention)](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OpenID Connect Core 1.0 (`sub` & `email_verified`)](https://openid.net/specs/openid-connect-core-1_0.html)

---

**Navigation:** [Previous: Frontend Patterns Q&A](./03-frontend-patterns-qa.md) | [Section Index](./README.md) | [Next: System & Low-Level Design Cases](./05-design-cases.md)
