# Authorisation Enforcement Points

- **Route/Middleware:** Coarse authentication + role gate.
- **Service / Domain Layer:** Object-level ownership & policy checks (`canEdit(actor, resource)`), so background jobs and CLI callers also enforce authorization!
