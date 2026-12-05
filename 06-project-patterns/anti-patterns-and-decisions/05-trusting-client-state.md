# Anti-Pattern: Trusting Client State

- **Symptom:** Accepting `price`, `role`, `tenantId`, or `userId` from request body without server verification.
- **Fix:** Recompute prices from catalog DB; derive `userId`/`tenantId` from verified session/token.
