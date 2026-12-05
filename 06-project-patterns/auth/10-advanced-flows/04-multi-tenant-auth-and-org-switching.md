# Multi-Tenant Auth & Org Switching

> **Intent:** Scope every authorization check and database query to `(userId, activeOrgId)` cleanly when users belong to multiple organizations.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Data Ownership](../01-fundamentals/04-data-ownership.md), [RBAC](../07-authorization/00-rbac.md) |
| **Datastores** | SQL, Session Store |
| **Estimated Time** | 15 min |

---

## 1. Pattern
- Store `memberships(user_id, org_id, role)` with `PRIMARY KEY (user_id, org_id)`.
- Pass active `org_id` via path (`/orgs/:orgId/...`) or session context, and verify membership + role on **every request** (`SELECT role FROM memberships WHERE user_id = :u AND org_id = :org`).
- **On Org Switch:** Re-issue/update session `activeOrgId` (or mint a new short-lived org-scoped access token) only after verifying membership; on the client, invalidate all cached server state (React/query cache) so Org A's data never bleeds into Org B's view.

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [SSO & SAML Overview](./03-sso-and-saml-overview.md) | [10 Advanced Flows](./README.md) | [Step-Up & Sensitive Action Reauth](./05-step-up-and-sensitive-action-reauth.md) |
