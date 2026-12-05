# DTO vs Domain vs Persistence Models

- **Request/Response DTO:** Public wire contract (explicit fields, excludes `password_hash`).
- **Domain Model:** Core invariants & state transitions.
- **Persistence Row:** Table/document mapping; keeps schema refactors internal.
