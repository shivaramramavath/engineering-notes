# Get-or-Create Returning the Row

> **Intent:** Atomically insert a row if missing—or return the existing row if it already exists—in **one round trip**.

## Problem
`INSERT ... ON CONFLICT DO NOTHING RETURNING *` returns **0 rows** when the row already exists! If the caller needs the existing `id` (e.g., tags, OAuth identities, idempotent lookups), `DO NOTHING` forces a second `SELECT` unless handled in one statement.

## Solutions by Dialect
1. **PostgreSQL 19+ (`ON CONFLICT DO SELECT`):**
```sql
INSERT INTO tags (id, name) VALUES (:id, :name)
ON CONFLICT (name) DO SELECT
RETURNING id, name;
```
2. **PostgreSQL <19 / SQLite 3.35+ CTE Pattern (no bloat on conflict):**
```sql
WITH ins AS (
    INSERT INTO tags (id, name) VALUES (:id, :name)
    ON CONFLICT (name) DO NOTHING
    RETURNING id, name
)
SELECT id, name FROM ins
UNION ALL
SELECT id, name FROM tags WHERE name = :name
LIMIT 1;
```
3. **Avoid Dummy Update (`DO UPDATE SET name = EXCLUDED.name`):** Works in PG/SQLite, but writes a dead tuple/WAL entry on every conflict.

## Round Trips & Caveat
- **1 round trip**; note in concurrent PG `<19` under `READ COMMITTED`, if another uncommitted TX just inserted `:name` and hasn't committed yet when CTE runs, retry once if `SELECT` returns 0 rows.
