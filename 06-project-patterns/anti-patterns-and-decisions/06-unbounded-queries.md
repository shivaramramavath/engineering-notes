# Anti-Pattern: Unbounded Queries

- **Symptom:** `SELECT * FROM orders WHERE tenant_id = :t` without `LIMIT`.
- **Fix:** Always enforce cursor pagination + server-side max `LIMIT 100`.
