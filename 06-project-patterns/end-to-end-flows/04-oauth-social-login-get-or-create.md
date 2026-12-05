# End-to-End Flow 04: OAuth Social Login (Get-or-Create)

> **Intent:** Authenticate users via OIDC with PKCE and `state`, block unverified-email account linking and pre-hijack attacks, and resolve or provision `(provider, sub)` + `user` in 1 database statement.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Area** | Both (Browser, API, IdP, Primary DB, Redis) |
| **Prerequisites** | [Authorization Code + PKCE](../auth/06-oauth/01-authorization-code-pkce.md), [Social Login](../auth/06-oauth/03-social-login.md), [Account Linking](../auth/06-oauth/04-account-linking.md), [Get-or-Create Returning the Row](../data-access/01-create/01-get-or-create-returning-the-row.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis |
| **Estimated Time** | 30–40 min |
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

Social login ("Continue with Google / GitHub / Apple") introduces subtle security and concurrency hazards when mapping an external identity `(provider, sub)` to a local `users` row:

1. **Email-based account takeover:** Linking a social login to an existing local user by `email` without checking `email_verified === true` from the Identity Provider (IdP) lets an attacker register `victim@company.com` on a lax IdP and take over the victim's account.
2. **Pre-hijack attack:** An attacker signs up locally with `victim@gmail.com` and a password, leaves it unverified, and waits. Later, the victim signs in with Google (`victim@gmail.com`). If your app links Google to the existing row without clearing the unverified `password_hash`, the attacker can still log in with their password!
3. **Concurrent callback races:** Double-clicking or refreshing `/oauth/callback` sends two requests with the same `(provider, sub)` or `email`. Naive `SELECT` -> `INSERT` flows crash with duplicate key errors.
4. **Login CSRF / Code interception:** Omitting `state` or PKCE (`code_verifier`) allows attackers to bind their own social account to a victim's session or intercept authorization codes.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: No PKCE/state check, links by unverified email, check-then-insert race
async function naiveOAuthCallback(db, idpClient, code) {
  const tokens = await idpClient.exchangeCode(code); // No code_verifier!
  const profile = decodeJwtUnsafe(tokens.id_token);  // No signature/aud/iss check!

  let user = await db.query('SELECT id FROM users WHERE email = $1', [profile.email]);
  if (user.rows.length === 0) {
    user = await db.query('INSERT INTO users (email) VALUES ($1) RETURNING id', [profile.email]);
  }
  // Bug 1: Never stored (provider, sub) -> breaks if user changes email at IdP!
  // Bug 2: Didn't check profile.email_verified or clear unverified password_hash!
  return createSession(user.rows[0].id);
}
```

**Why this fails:**
- **Broken identity key:** Keying on `email` instead of immutable `(provider, sub)` breaks when a user changes their email at the IdP.
- **Unverified JWT & email:** Trusting an unverified ID token or `email_verified: false` enables account takeover.
- **Pre-hijack vulnerability:** An existing unverified local `password_hash` remains active.
- **Race condition:** Two concurrent callbacks for a new user collide on `INSERT INTO users`.

---

## 3. Forces and Constraints

- **External network calls outside DB transactions:** Token exchange with the IdP (`POST /token`) and JWKS signature verification must finish **before** opening any database transaction.
- **Immutable subject key:** Always key external accounts on `(provider, sub)`, never solely on mutable `email`.
- **Single-use `state` & PKCE:** `state` must be bound to the browser session and consumed atomically on callback (`GETDEL`).
- **One-statement get-or-create:** Resolving an existing `(provider, sub)` or creating a new `user` + `oauth_identities` row should happen in 1 atomic SQL statement/CTE.

---

## 4. The Pattern

1. **Initiate (`/oauth/:provider/start`):** Generate `state`, `nonce`, and PKCE `code_verifier` (`code_challenge = BASE64URL(SHA256(code_verifier))`). Store `{ state, nonce, codeVerifier }` in Redis with a 5-minute TTL (bound to a browser cookie) and redirect to the IdP's `/authorize` endpoint.
2. **Callback (`/oauth/:provider/callback`):** Atomically consume `state` from Redis (`GETDEL`), exchange `(code, code_verifier)` at the IdP's token endpoint, and cryptographically verify the OIDC ID token (`iss`, `aud`, `exp`, `nonce`).
3. **Safety checks:** Require `claims.email_verified === true`.
4. **1-Hit Get-or-Create CTE:** In a single SQL statement:
   - Look up `oauth_identities` by `(provider, sub)`.
   - If absent, upsert `users` by `LOWER(email)`—clearing `password_hash = NULL` if `email_verified_at IS NULL` (pre-hijack defence!) and setting `email_verified_at = NOW()`.
   - Insert into `oauth_identities (provider, sub, user_id)` with `ON CONFLICT DO NOTHING` and return `user_id`.
5. **Session creation:** Create a rotated session in Redis and set the `HttpOnly` cookie.

```mermaid
flowchart LR
    B[Browser] -->|1. Start OAuth| API
    API -->|SET oauth_tx:state| R[(Redis)]
    API -->|Redirect + code_challenge + state| IdP[OIDC Provider]
    IdP -->|2. Callback code + state| B
    B -->|GET /callback| API
    API -->|GETDEL oauth_tx:state| R
    API -->|Exchange code + code_verifier| IdP
    API -->|Verify ID token + email_verified| API
    API -->|3. 1-Hit Get-or-Create CTE| DB[(Primary DB)]
    API -->|4. SET session + Cookie| B
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE OAuthTxStore
    saveTx(state, payload, ttlSeconds) -> VOID
    consumeTx(state) -> OAuthTx | NULL
END INTERFACE

INTERFACE OidcClient
    exchangeAndVerify(provider, code, codeVerifier, expectedNonce) -> OidcClaims
END INTERFACE

INTERFACE OAuthIdentityRepo
    getOrCreateUserByIdentity(provider, sub, email, now) -> UserId
END INTERFACE

FUNCTION handleOAuthCallback(txStore, oidc, repo, sessions, provider, code, state, cookieState)
    IF state == NULL OR state != cookieState
        RETURN { status: 400, error: "Invalid OAuth state" }
    END IF

    tx = CALL txStore.consumeTx(state) // Atomic GETDEL
    IF tx == NULL
        RETURN { status: 400, error: "OAuth transaction expired" }
    END IF

    claims = CALL oidc.exchangeAndVerify(provider, code, tx.codeVerifier, tx.nonce)
    IF NOT claims.emailVerified
        RETURN { status: 403, error: "Provider email is not verified" }
    END IF

    // 1 DB hit: resolve (provider, sub) or upsert user (clearing unverified password) + link
    userId = CALL repo.getOrCreateUserByIdentity(provider, claims.sub, LOWER(TRIM(claims.email)), NOW())
    sid = CALL sessions.createSession(userId, { provider: provider })
    RETURN { status: 302, location: "/dashboard", sessionId: sid }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Ports & Adapters implementation (ES2024+)
export async function handleOAuthCallback(
  { oauthTxStore, oidcClient, identityRepo, sessionStore, clock },
  { provider, code, state, boundState }
) {
  if (!code || !state || state !== boundState) {
    return { status: 400, body: { error: 'Invalid or mismatched OAuth state' } };
  }

  // Atomic single-use consume (Redis GETDEL) prevents replay of callback URL.
  const tx = await oauthTxStore.consume(state);
  if (!tx) {
    return { status: 400, body: { error: 'OAuth session expired or already used' } };
  }

  // Network call to IdP happens strictly OUTSIDE any database transaction.
  const claims = await oidcClient.exchangeCodeAndVerifyIdToken({
    provider,
    code,
    codeVerifier: tx.codeVerifier,
    expectedNonce: tx.nonce,
  });

  if (claims.emailVerified !== true || !claims.email || !claims.sub) {
    return {
      status: 403,
      body: { error: 'Verified email from identity provider is required' },
    };
  }

  const normalizedEmail = claims.email.trim().toLowerCase();
  const now = clock.now();

  // Single SQL CTE resolves existing (provider, sub) or creates/links user safely.
  const { userId } = await identityRepo.getOrCreateByOAuthIdentity({
    provider,
    providerSubject: claims.sub,
    email: normalizedEmail,
    now,
  });

  const session = await sessionStore.createSession({
    userId,
    createdAt: now,
    authMethod: `oauth:${provider}`,
  });

  return {
    status: 302,
    location: '/dashboard',
    sessionId: session.id,
  };
}
```

### Step-by-Step Explanation
1. **State binding:** `state !== boundState` ensures the browser that started the OAuth flow is the same browser completing it (defeating Login CSRF).
2. **Atomic `GETDEL`:** `oauthTxStore.consume(state)` retrieves and deletes `codeVerifier` and `nonce` in one Redis command so a replayed callback URL fails immediately.
3. **External calls before DB:** `exchangeCodeAndVerifyIdToken` performs the HTTP token exchange and JWKS verification before any DB connection is acquired.
4. **`emailVerified === true` gate:** Refuses auto-linking if the IdP has not verified the email address.
5. **1-hit CTE with pre-hijack defence:** `getOrCreateByOAuthIdentity` atomically resolves `(provider, sub)`, upserts `users`, clears any unverified `password_hash`, and inserts the `oauth_identities` row.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant R as Redis
    participant I as IdP (Google/GitHub)
    participant D as Primary DB

    B->>A: GET /oauth/google/start
    A->>R: SET oauth_tx:<state> {verifier, nonce} EX 300
    A-->>B: 302 Redirect to IdP (/authorize + challenge + state)
    B->>I: User authenticates & consents
    I-->>B: 302 Redirect to /oauth/google/callback?code=C&state=S
    B->>A: GET /oauth/google/callback?code=C&state=S
    A->>R: GETDEL oauth_tx:<state>
    R-->>A: { verifier, nonce }
    A->>I: POST /token (code, code_verifier)
    I-->>A: Verified ID Token (sub, email, email_verified=true)
    A->>D: 1-Hit CTE: resolve (provider, sub) or upsert user + link
    D-->>A: userId
    A->>R: SET session:<sid> { userId }
    A-->>B: 302 /dashboard (Set-Cookie: sid; HttpOnly)
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE oauth_identities (
    provider         TEXT NOT NULL,
    provider_subject TEXT NOT NULL,
    user_id          BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (provider, provider_subject)
);

CREATE INDEX ix_oauth_identities_user_id ON oauth_identities (user_id);
```

```sql
-- 1-Hit PostgreSQL CTE: Get-or-Create with Pre-Hijack Defence
WITH existing_identity AS (
    SELECT user_id
    FROM oauth_identities
    WHERE provider = $1 AND provider_subject = $2
),
upserted_user AS (
    INSERT INTO users (email, password_hash, email_verified_at)
    SELECT $3, NULL, $4
    WHERE NOT EXISTS (SELECT 1 FROM existing_identity)
    ON CONFLICT (LOWER(email)) DO UPDATE
        -- Pre-hijack defence: wipe unverified local password on trusted OAuth takeover
        SET password_hash = CASE
                WHEN users.email_verified_at IS NULL THEN NULL
                ELSE users.password_hash
            END,
            email_verified_at = COALESCE(users.email_verified_at, $4)
    RETURNING id
),
resolved_user AS (
    SELECT user_id AS id FROM existing_identity
    UNION ALL
    SELECT id FROM upserted_user
    LIMIT 1
),
linked_identity AS (
    INSERT INTO oauth_identities (provider, provider_subject, user_id)
    SELECT $1, $2, id FROM resolved_user
    ON CONFLICT (provider, provider_subject) DO NOTHING
)
SELECT id AS user_id FROM resolved_user;
```

---

## 8. Trace Tables (Naive vs Fixed)

**Naive (Pre-Hijack Attack + Concurrent Callback):**

| Step | Actor | Action | `users` State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Attacker | Signs up with `alice@gmail.com` + `pw="evil"`, never verifies | `(alice, pw="evil", verified=NULL)` | Attacker waits |
| 2 | Alice | Logs in with Google (`alice@gmail.com`, `email_verified=true`) | `(alice, pw="evil", verified=NOW())` | **Attacker's password still works!** |

**Fixed (Pre-Hijack Defence + 1-Hit CTE):**

| Step | Actor | Action | `users` State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Attacker | Signs up with `alice@gmail.com` + `pw="evil"`, never verifies | `(alice, pw="evil", verified=NULL)` | Unverified row |
| 2 | Alice | Logs in with Google (`alice@gmail.com`, `email_verified=true`) | `(alice, pw=NULL, verified=NOW())` | **Unverified password wiped; attacker locked out** |

---

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2–4 DB round trips (`SELECT` identity, `SELECT` user, `INSERT` user, `INSERT` identity).
- **Fixed round trips:** **1 Redis `GETDEL`** + **1 IdP HTTP call** + **1 DB CTE round trip** + **1 Redis session `SET`**.
- **Locking / Isolation:** `ON CONFLICT` acquires row/index locks only for the duration of the single CTE statement under `READ COMMITTED`.

---

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **User changes email at Google** | `claims.email` differs from `users.email` | `existing_identity` matches `(provider, sub)` directly, so login still succeeds |
| **IdP returns `email_verified: false`** | Unverified email could be spoofed | Reject auto-linking (`403`) or require user to sign in locally first |
| **Concurrent duplicate callback** | User refreshes callback URL | `GETDEL` rejects the 2nd request before hitting DB; even without `GETDEL`, `ON CONFLICT` prevents duplicates |
| **IdP is slow or down** | `/token` request times out | Set strict 3–5s HTTP timeout on IdP calls; no DB connection is held during this time |

---

## 11. Security & Privacy Notes

- **PKCE (`S256`) + `state` + `nonce`:** Always use all three for OIDC flows, even with confidential server-side clients.
- **Verify ID token signatures:** Validate against the IdP's JWKS, checking `iss`, `aud`, `exp`, and `nonce`.
- **Pre-hijack defence:** Never leave an unverified `password_hash` intact when a verified OAuth login claims that email.

---

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Single writable CTE (`existing_identity` + `upserted_user` + `linked_identity`) | 1 round trip total |
| **MySQL** | `INSERT ... ON DUPLICATE KEY UPDATE` inside 1 explicit transaction | No writable CTEs; run 2–3 statements in 1 TX |
| **SQLite** | `INSERT ... ON CONFLICT DO UPDATE` inside `BEGIN IMMEDIATE` | Writable CTEs with `INSERT` are not supported in SQLite |
| **MongoDB** | `findOneAndUpdate` on `users` (`upsert: true`) + `updateOne` on `oauth_identities` | Wrap in multi-doc TX on replica set |
| **DynamoDB** | `TransactWriteItems` with `PutItem` (`attribute_not_exists`) on both identity & user items | Use separate `IDENTITY#provider#sub` item pointing to `userId` |
| **Redis** | `GETDEL oauth_tx:<state>` for short-lived PKCE/state storage | Automatically expires after 300s |

---

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Brand-new OAuth user | No `users` or `oauth_identities` row | Creates 1 `users` row (`email_verified_at` set) + 1 `oauth_identities` row |
| Returning OAuth user | `(provider, sub)` exists, email changed at IdP | Resolves existing `user_id` via `existing_identity`, no duplicate user |
| Pre-hijack defence | Local unverified user with `password_hash` exists | OAuth login sets `password_hash = NULL` and `email_verified_at = NOW()` |
| Unverified IdP email | `claims.email_verified = false` | `403 Forbidden`, no user created or linked |
| Replayed `state` | Same callback URL called twice | 1st succeeds, 2nd fails `GETDEL` with `400` |

---

## 14. When NOT to Use It

- **Strict enterprise SSO where JIT provisioning is disabled:** If only pre-invited employees may enter, do not auto-create `users`; require an existing `users` or `invitations` row (see [Flow 05](./05-invite-and-onboard-team-member.md)).

---

## 15. Related Patterns

- [Authorization Code + PKCE](../auth/06-oauth/01-authorization-code-pkce.md)
- [Social Login](../auth/06-oauth/03-social-login.md)
- [Account Linking](../auth/06-oauth/04-account-linking.md)
- [OAuth Security](../auth/06-oauth/05-oauth-security.md)
- [Locks Held Across Network Calls](../anti-patterns-and-decisions/08-locks-held-across-network-calls.md)

---

## 16. Interview Questions

<details>
<summary>1. What is an OAuth pre-hijack attack and how do you defend against it?</summary>
An attacker pre-registers `victim@gmail.com` with a password and leaves it unverified. When the victim later signs in with Google, naive account linking keeps the attacker's password active. Defence: when a verified OAuth login matches an unverified local account, clear `password_hash = NULL` and set `email_verified_at = NOW()`.
</details>

<details>
<summary>2. Why should you key `oauth_identities` on `(provider, sub)` instead of `email`?</summary>
Emails can change at the IdP or be recycled, whereas `(provider, sub)` is an immutable, globally unique identifier within that provider.
</details>

<details>
<summary>3. Why must the `/token` exchange happen before opening a database transaction?</summary>
The `/token` call is an external network request that can take 100–2,000 ms. Holding a DB connection or lock across a network call risks exhausting the DB connection pool under load.
</details>

---

## 17. Exercises

<details>
<summary>Exercise 1: Add an explicit check to refuse linking to a *verified* local account unless the user confirms</summary>

```pseudo
// Strict policy: only auto-link if the user is new OR existing account is unverified
IF existingUser != NULL AND existingUser.emailVerifiedAt != NULL AND existingIdentity == NULL
    RETURN { status: 409, error: "Please log in with your password to link this social provider." }
END IF
```
</details>

---

## 18. Summary

- Use PKCE (`S256`), `state` (consumed via Redis `GETDEL`), and `nonce` on every OIDC flow.
- Perform all IdP network calls and JWT verification **before** opening a DB transaction.
- Require `email_verified === true`, key on `(provider, sub)`, and wipe any unverified local `password_hash` to block pre-hijack attacks.
- Resolve or provision `users` + `oauth_identities` in 1 atomic CTE statement.

---

## 19. Further Reading

- [RFC 7636: Proof Key for Code Exchange (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636)
- [OpenID Connect Core 1.0 Specification](https://openid.net/specs/openid-connect-core-1_0.html)
- [Pre-Hijacking Attacks Explained](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

---

**Navigation:** [Previous: Email Verification](./03-email-verification.md) | [Section Index](./README.md) | [Next: Invite and Onboard Team Member](./05-invite-and-onboard-team-member.md)
