# Device & Session Management UI Contract

> **Intent:** Define the backend-frontend API contract for listing active devices, marking the current session, and revoking one or all other sessions safely.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner → Intermediate |
| **Area** | Both |
| **Prerequisites** | [Multi-Device Sessions](../04-sessions/03-multi-device.md) |
| **Datastores** | SQL, Redis |
| **Estimated Time** | 15 min |

---

## 1. API Contract
- `GET /me/sessions` → returns `[{ sessionId, deviceLabel, ipApprox, lastActiveAt, isCurrent }]` (**never** return raw `session_token` or `refresh_hash`!).
- `DELETE /me/sessions/:id` → enforces ownership (`WHERE id = :id AND user_id = :currentUserId`), returns `204 No Content`.
- `POST /me/sessions/revoke-others` → revokes all sessions where `user_id = :u AND id != :currentSessionId` (requires step-up if suspicious).

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Account Recovery](./03-account-recovery-without-weakening-security.md) | [09 Account Lifecycle](./README.md) | [10 Advanced Flows](../10-advanced-flows/README.md) |
