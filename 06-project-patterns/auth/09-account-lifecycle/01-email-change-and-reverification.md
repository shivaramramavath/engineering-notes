# Email Change & Reverification

> **Intent:** Prevent account hijacking during email updates by requiring step-up re-authentication, storing `pending_email` separately, and verifying ownership of the new address before swapping.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Atomic One-Time Token Consumption](../03-tokens/10-atomic-one-time-token-consumption.md) |
| **Datastores** | SQL, Queue (email) |
| **Estimated Time** | 15 min |

---

## 1. Pattern
1. Require **current password / recent MFA** (step-up) before initiating email change.
2. **Do NOT overwrite `users.email` immediately** — write `pending_email` + `email_change_tokens(token_hash, user_id, new_email, expires_at)`.
3. Send verification link to `new_email` AND a security alert to `old_email`.
4. On `POST /email-change/confirm`, atomically consume token and run `UPDATE users SET email = :new_email WHERE id = :uid` (catching `UNIQUE` conflict if another account registered `new_email` in the meantime).

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Invitations & Onboarding](./00-invitations-and-onboarding.md) | [09 Account Lifecycle](./README.md) | [Deactivation & Deletion](./02-deactivation-and-deletion.md) |
