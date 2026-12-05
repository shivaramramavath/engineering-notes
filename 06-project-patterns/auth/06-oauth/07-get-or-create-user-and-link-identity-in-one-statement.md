# Get-or-Create User & Link OAuth Identity in One Statement

> **Intent:** Atomically resolve or provision a user + external OAuth identity (`provider`, `provider_sub`) without check-then-insert races or duplicate user creation on concurrent OAuth callbacks.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate → Advanced |
| **Area** | Backend |
| **Prerequisites** | [03-social-login.md](./03-social-login.md), [04-account-linking.md](./04-account-linking.md), [Get-or-Create Returning the Row](../../data-access/01-create/02-get-or-create-returning-the-row.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), MongoDB |
| **Estimated Time** | 25 min |
| **Status** | Complete |

---

## 1. Problem
Two concurrent OAuth callbacks for the same `(provider, provider_sub)` (e.g. user double-clicking or browser retry) can both query `oauth_identities`, see no row, and both insert a new `users` row—leaving an orphaned user or crashing on a `UNIQUE (provider, provider_sub)` constraint.

## 2. The Pattern
Use a single SQL transaction / CTE with `UNIQUE (provider, provider_sub)`:
1. `INSERT INTO oauth_identities (provider, provider_sub, user_id) ... ON CONFLICT DO NOTHING RETURNING user_id` (or `INSERT INTO users ... ON CONFLICT DO NOTHING`).
2. If conflict occurred, return the existing `user_id` cleanly (`SELECT` fallback or PostgreSQL 19+ `ON CONFLICT DO SELECT RETURNING`).

```sql
-- Portable SQLite 3.35+ / PostgreSQL CTE pattern
WITH existing AS (
    SELECT user_id FROM oauth_identities
    WHERE provider = :provider AND provider_sub = :sub
),
ins_user AS (
    INSERT INTO users (id, email)
    SELECT :new_user_id, :verified_email
    WHERE NOT EXISTS (SELECT 1 FROM existing)
    ON CONFLICT (LOWER(email)) DO NOTHING
    RETURNING id
)
SELECT COALESCE(
    (SELECT user_id FROM existing),
    (SELECT id FROM ins_user),
    (SELECT id FROM users WHERE LOWER(email) = LOWER(:verified_email))
) AS resolved_user_id;
```

## 3. Pseudocode
```pseudo
INTERFACE OAuthIdentityStore
    FUNCTION resolveOrCreateUser(provider, sub, verifiedEmail, newUserId) -> String
END INTERFACE

FUNCTION handleOAuthLogin(store, idGen, provider, claims)
    IF NOT claims.emailVerified
        RETURN error(403, "Verified email required for automatic account linking")
    END IF
    userId = CALL store.resolveOrCreateUser(provider, claims.sub, claims.email, CALL idGen.nextId())
    RETURN ok(userId)
END FUNCTION
```

## 4. Trace Table & Round Trips
- **Naive:** 3–4 round trips (`SELECT identity` → `SELECT user` → `INSERT user` → `INSERT identity`), races on step 3.
- **Fixed:** **1 transaction / statement** backed by `UNIQUE (provider, provider_sub)` and `UNIQUE (LOWER(email))`.

## 5. Failure Modes & Security
- **Unverified email takeover:** Never link to an existing `users` row by `email` unless `email_verified == true` from a trusted OIDC issuer (see [08-account-linking-takeover-defences.md](./08-account-linking-takeover-defences.md)).

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Machine-to-Machine](./06-machine-to-machine.md) | [06 OAuth](./README.md) | [Account-Linking Takeover Defences](./08-account-linking-takeover-defences.md) |
