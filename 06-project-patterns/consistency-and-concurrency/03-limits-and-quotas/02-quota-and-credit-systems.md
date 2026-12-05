# Quota and Credit Systems

- Enforce monthly/daily quotas atomically in 1 statement:
```sql
UPDATE tenant_quotas
SET used_units = used_units + :cost
WHERE tenant_id = :tid AND used_units + :cost <= limit_units
RETURNING used_units, limit_units;
```
- **0 rows returned** → return `402` / `429` Quota Exceeded immediately.
