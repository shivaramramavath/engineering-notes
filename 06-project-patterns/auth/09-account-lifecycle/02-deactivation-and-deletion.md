# Deactivation & Account Deletion

> **Intent:** Support reversible deactivation vs irreversible GDPR/compliance deletion—immediately revoking all active sessions/tokens and scrubbing PII safely.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Logout & Revocation](../04-sessions/04-logout-and-revocation.md) |
| **Datastores** | SQL, Redis, Queue |
| **Estimated Time** | 15 min |

---

## 1. Soft Deactivation vs Hard Deletion
- **Deactivation:** Set `status = 'deactivated'`, revoke all sessions/refresh tokens immediately (`DEL user:sessions:<id>` + SQL `UPDATE sessions SET status = 'revoked'`), and block login. Reversible.
- **Deletion:** Require step-up auth + optional grace period (`scheduled_delete_at`). On final execution: revoke all sessions/API keys/OAuth tokens, anonymize or delete PII (`email = 'deleted-' || id`), and enqueue async cleanup across object storage/search indexes via **Transactional Outbox**.

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Email Change & Reverification](./01-email-change-and-reverification.md) | [09 Account Lifecycle](./README.md) | [Account Recovery](./03-account-recovery-without-weakening-security.md) |
