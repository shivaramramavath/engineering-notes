# Update and Return

> **Intent:** Return the updated row's new state (`RETURNING *`) in the same round trip as `UPDATE`, avoiding a stale or extra `SELECT` afterward.

```sql
UPDATE tasks
SET status = 'DONE', completed_at = CURRENT_TIMESTAMP
WHERE id = :id AND owner_id = :uid
RETURNING id, status, completed_at;
```
- **MySQL caveat:** Standard MySQL `UPDATE` does not support `RETURNING` (unlike PostgreSQL and SQLite 3.35+); use a transaction or `SELECT` only when computed server values are needed.
