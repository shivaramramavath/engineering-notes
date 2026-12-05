# Passwordless Magic Links

> **Intent:** Authenticate users via short-lived (10–15 min), single-use hashed email links consumed atomically on `POST` so email scanners cannot pre-consume them.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Atomic One-Time Token Consumption](../03-tokens/10-atomic-one-time-token-consumption.md) |
| **Datastores** | SQL / Redis, Queue |
| **Estimated Time** | 15 min |

---

## 1. Key Security Rules
1. Store `SHA-256(rawToken)` with a 10–15 minute TTL; never store raw token.
2. **Defend against Email Pre-Fetchers:** `GET /magic-link?token=...` renders a "Sign In" button; `POST /magic-link/verify` performs the atomic `DELETE ... RETURNING` consumption!
3. **Bind to Browser Context (Optional High-Security):** Require a matching `__Host-magic_nonce` cookie set when the user requested the link, or show a 6-digit confirmation code to prevent cross-device phishing.
4. **Uniform Response:** Always return `202 Accepted` on `POST /magic-link/request` regardless of whether the email exists.

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| — | [10 Advanced Flows](./README.md) | [API Keys & Service-to-Service Auth](./01-api-keys-and-service-to-service-auth.md) |
