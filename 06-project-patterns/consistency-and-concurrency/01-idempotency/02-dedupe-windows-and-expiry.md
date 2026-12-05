# Dedupe Windows and Expiry

- Keep `idempotency_keys` for **24–72 hours** (long enough for mobile offline retries & webhook retry schedules) with `expires_at` indexed for batched cleanup (`DELETE ... WHERE id IN (SELECT id ... LIMIT 1000)`).
- Scope keys per tenant/user (`PRIMARY KEY (tenant_id, idempotency_key)`) so two tenants using the same UUID never collide.
