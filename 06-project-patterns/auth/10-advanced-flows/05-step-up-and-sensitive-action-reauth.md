# Step-Up & Sensitive Action Re-Authentication

> **Intent:** Require fresh proof of identity (`auth_time` within 5 minutes, or MFA/passkey challenge) before allowing high-risk actions like exporting API keys, changing payout bank accounts, or deleting an organization.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [05-mfa/05-step-up-auth.md](../05-mfa/05-step-up-auth.md) |
| **Datastores** | Session Store / SQL |
| **Estimated Time** | 15 min |

---

## 1. Backend ↔ Frontend Step-Up Contract
1. Client sends `DELETE /orgs/123`.
2. Backend checks `now - session.lastStepUpAt <= 5 MINUTES`.
3. If stale, backend returns **`403 Forbidden`** with Problem Details `{ type: "step_up_required", methods: ["passkey", "totp", "password"] }`.
4. Frontend opens a re-auth modal, completes `POST /auth/step-up`, which updates `session.lastStepUpAt = now`, and retries `DELETE /orgs/123`.

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Multi-Tenant Auth & Org Switching](./04-multi-tenant-auth-and-org-switching.md) | [10 Advanced Flows](./README.md) | [Data Access Track](../../data-access/README.md) |
