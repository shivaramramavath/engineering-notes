# Insert and Return to Avoid SELECT-After-Insert

> **Intent:** Return database-generated defaults (`id`, `serial`, `created_at`, computed columns) in the same round trip as `INSERT` using `RETURNING *`.

```sql
INSERT INTO orders (id, user_id, total_cents)
VALUES (:id, :uid, :total)
RETURNING id, user_id, total_cents, status, created_at;
```
- **MySQL caveat:** MySQL `INSERT` lacks `RETURNING` (uses `LAST_INSERT_ID()` for auto-increment IDs; MariaDB 10.5+ supports `INSERT ... RETURNING`).
- **SQLite:** Supported since **3.35.0** (verified on 3.50.4).
