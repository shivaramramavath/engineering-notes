# One-Query List with Aggregates

> **Intent:** Fetch paginated parent rows and child summary counts/totals in **1 query** instead of firing N child count queries.

```sql
SELECT p.id, p.title, COUNT(c.id) AS comment_count
FROM posts p
LEFT JOIN comments c ON c.post_id = p.id
WHERE p.tenant_id = :tid
GROUP BY p.id, p.title
ORDER BY p.created_at DESC
LIMIT 20;
```
- For complex per-parent top-N children, use **`LATERAL` joins** (PostgreSQL / MySQL 8.0.14+) or a **2-query batch** (`SELECT posts` + `SELECT comments WHERE post_id IN (...)`).
