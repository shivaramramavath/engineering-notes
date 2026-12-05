# PostgreSQL One-Hit Patterns

- **Default Isolation:** `READ COMMITTED`.
- **Create-if-not-exists:** `INSERT ... ON CONFLICT (...) DO NOTHING RETURNING *` (returns **0 rows** on conflict; **PG 19+** adds `ON CONFLICT (...) DO SELECT RETURNING *`).
- **`MERGE`:** Available since PG 15 (`RETURNING` since PG 17).
- **Queue Claiming:** `SELECT ... FOR UPDATE SKIP LOCKED` inside `UPDATE ... FROM`.
- **Partial Unique Indexes:** `CREATE UNIQUE INDEX ... WHERE deleted_at IS NULL`.
- **Upsert Signal:** `(xmax = 0) AS created` on `ON CONFLICT DO UPDATE ... RETURNING`.
