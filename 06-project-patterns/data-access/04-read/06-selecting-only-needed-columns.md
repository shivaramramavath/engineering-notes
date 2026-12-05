# Selecting Only Needed Columns

> **Intent:** Never use `SELECT *` in production queries—project only required columns to save network I/O, avoid fetching huge `TEXT`/`BLOB`s, and enable **index-only (covering) scans**.

```sql
-- Covering index: (tenant_id, status) INCLUDE (id, total_cents)
SELECT id, total_cents FROM orders WHERE tenant_id = :tid AND status = 'OPEN';
```
- **Bonus:** Prevents accidental PII/secret (`password_hash`) exposure if a column is added later.
