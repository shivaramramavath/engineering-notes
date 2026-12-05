# Audit Logging

- Record `(actor_id, impersonator_id, tenant_id, action, target_type, target_id, request_id, timestamp)` into an append-only `audit_logs` table inside the same TX for critical mutations.
- Never log raw passwords, tokens, or unredacted PII.
