# Upsert and MERGE

> **Intent:** Atomically insert a new record or update specific columns if it already exists—avoiding check-then-insert/update races.

## Portable Upsert vs SQL `MERGE`
```sql
-- PostgreSQL / SQLite (3.24+): ON CONFLICT DO UPDATE
INSERT INTO user_settings (user_id, theme, updated_at)
VALUES (:uid, :theme, CURRENT_TIMESTAMP)
ON CONFLICT (user_id) DO UPDATE
SET theme = EXCLUDED.theme,
    updated_at = EXCLUDED.updated_at
RETURNING user_id, theme;
```
- **SQL `MERGE` (PostgreSQL 15+, `RETURNING` in PG 17+):** Use when syncing a staging batch with `WHEN MATCHED THEN UPDATE ... WHEN NOT MATCHED THEN INSERT ... WHEN NOT MATCHED BY SOURCE THEN DELETE`.
- **MongoDB:** `findOneAndUpdate(filter, { $set: ..., $setOnInsert: ... }, { upsert: true, returnDocument: 'after' })` wrapped in an `E11000` retry on unique index collision.
