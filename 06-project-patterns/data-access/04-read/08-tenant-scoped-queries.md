# Tenant-Scoped Queries

> **Intent:** Prevent cross-tenant data leaks (BOLA/IDOR) by enforcing `tenant_id` on every query, composite index, and database Row-Level Security (RLS) policy.

```sql
-- Always include tenant_id in primary/foreign lookup predicates
SELECT id, total_cents FROM invoices WHERE id = :invoice_id AND tenant_id = :auth_tenant_id;
```
- **Defense in Depth:** Combine Repository-enforced `tenant_id` parameters with PostgreSQL **Row-Level Security (RLS)** (`SET LOCAL app.tenant_id = :tid`) so even a forgotten `WHERE` clause cannot leak another tenant's rows.
