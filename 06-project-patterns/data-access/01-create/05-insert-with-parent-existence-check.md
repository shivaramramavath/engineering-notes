# Insert with Parent Existence and Ownership Check

> **Intent:** Verify a parent resource exists (and belongs to the current tenant/user) AND insert a child row in **one SQL statement**.

## Pattern
```sql
INSERT INTO comments (id, post_id, author_id, body)
SELECT :comment_id, p.id, :author_id, :body
FROM posts p
WHERE p.id = :post_id
  AND p.tenant_id = :tenant_id
  AND p.locked_at IS NULL
RETURNING id;
```
- **1 row returned** → parent existed, was unlocked, belonged to tenant, and comment was inserted atomically!
- **0 rows returned** → parent missing, wrong tenant, or locked (`404`/`403`/`409`).
- **Round trips:** Reduced from 2 (`SELECT post` + `INSERT comment`) to **1**.
