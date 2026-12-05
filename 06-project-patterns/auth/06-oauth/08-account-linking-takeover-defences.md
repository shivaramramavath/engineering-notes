# Account-Linking Takeover Defences

> **Intent:** Prevent pre-hijacking and cross-provider account takeover when linking OAuth/social identities to existing password or SSO accounts.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate → Advanced |
| **Area** | Backend / Security |
| **Prerequisites** | [04-account-linking.md](./04-account-linking.md), [05-oauth-security.md](./05-oauth-security.md) |
| **Datastores** | SQL, Session Store |
| **Estimated Time** | 20 min |
| **Status** | Complete |

---

## 1. Threat: Pre-Hijacking & Unverified Email Linking
1. **Unverified Email Linking:** Attacker creates an account on Provider X with victim's email `alice@company.com` (unverified), logs into your app via Provider X, and your app auto-links by email—giving the attacker full access to Alice's account.
2. **Pre-Account Takeover:** Attacker signs up on your app with `alice@company.com` and a password, leaves the email unverified, and later Alice logs in with Google OAuth; if your app auto-links Google to the unverified password account, the attacker's password still works!

## 2. Defences (Checklist & Pseudocode)
1. **Link ONLY on `(provider, provider_sub)`** once linked—never re-match by mutable email afterward.
2. **Require `email_verified == true`** from an allow-listed OIDC provider before any automatic email match.
3. **Never auto-merge into an unverified local password account:** Either overwrite/clear the unverified password credential on verified OAuth login OR require explicit re-authentication + email confirmation.
4. **Explicit In-App Linking Requires Step-Up + CSRF `state`:** User must already have an authenticated session + recent auth (`max_age`) to link a new provider.

```pseudo
FUNCTION safeAutoLink(userRepo, provider, sub, email, emailVerified)
    IF NOT emailVerified
        RETURN error(403, "Cannot auto-link unverified email")
    END IF
    existing = CALL userRepo.findByEmail(LOWERCASE(email))
    IF existing IS NOT NULL AND NOT existing.emailVerified
        // Pre-hijack defence: invalidate unverified password before linking
        CALL userRepo.clearPasswordAndVerifyEmail(existing.id)
    END IF
    RETURN CALL userRepo.linkOAuthIdentity(existing.id, provider, sub)
END FUNCTION
```

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Get-or-Create User & Link](./07-get-or-create-user-and-link-identity-in-one-statement.md) | [06 OAuth](./README.md) | [07 Authorization](../07-authorization/README.md) |
