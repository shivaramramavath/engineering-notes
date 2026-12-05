# Impersonation & Support Access

> **Intent:** Allow authorized support engineers to inspect a customer's view safely using time-boxed, explicitly audited, dual-identity sessions (`actorId` + `subjectId`).

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Area** | Both |
| **Prerequisites** | [Logging & Audit](../08-hardening/05-logging-and-audit.md) |
| **Datastores** | SQL, Redis |
| **Estimated Time** | 15 min |

---

## 1. Rules for Safe Impersonation
1. **Dual Identity Claims:** Session/token must carry **both** `actorId` (support engineer) and `subjectId` (target customer), never overwriting who performed the action.
2. **Short TTL + Read-Only Default:** Cap impersonation sessions at 15–30 minutes and block destructive/billing/password changes unless explicitly escalated.
3. **Immutable Audit Trail:** Log `IMPERSONATION_STARTED` and every mutation with `actorId`, `subjectId`, ticket/reason ID, and IP.
4. **Clear UI Banner:** Frontend shows a persistent `"Viewing as <user> (Support Mode) — Exit"` banner.

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [API Keys & S2S Auth](./01-api-keys-and-service-to-service-auth.md) | [10 Advanced Flows](./README.md) | [SSO & SAML Overview](./03-sso-and-saml-overview.md) |
