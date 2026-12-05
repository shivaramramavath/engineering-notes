# Account Recovery Without Weakening Security

> **Intent:** Recover lost access (lost MFA device, forgotten password) using single-use recovery codes, passkey backups, or time-delayed verified flows—never security questions.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Recovery Codes](../05-mfa/02-recovery-codes.md) |
| **Datastores** | SQL, Queue |
| **Estimated Time** | 15 min |

---

## 1. Anti-Patterns vs Safe Recovery
- **Never use security questions** ("Mother's maiden name"): low entropy and publicly searchable.
- **Never let email reset alone bypass MFA** without either: (a) a single-use **Recovery Code**, (b) a secondary **Passkey**, or (c) an explicit **cooldown + security alert** + full session revocation upon recovery.
- **Consume recovery codes atomically** (`UPDATE recovery_codes SET used_at = :now WHERE user_id = :u AND code_hash = :h AND used_at IS NULL RETURNING id`).

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Deactivation & Deletion](./02-deactivation-and-deletion.md) | [09 Account Lifecycle](./README.md) | [Device & Session Management UI Contract](./04-device-and-session-management-ui-contract.md) |
