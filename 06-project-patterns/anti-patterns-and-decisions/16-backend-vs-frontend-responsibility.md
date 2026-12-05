# Decision Guide: Backend vs Frontend Responsibility

| Concern | Frontend | Backend |
| :--- | :--- | :--- |
| **Input Validation** | Instant UX feedback | **Authoritative enforcement** |
| **Auth / RBAC / Prices** | Hide/disable UI controls | **Enforce & recompute** |
| **Idempotency** | Generate UUID per click & reuse on retry | **Deduplicate & replay via DB constraint** |
| **Optimistic UI** | Render immediate feedback + rollback | **Return `409`/`412` + latest `version`** |
