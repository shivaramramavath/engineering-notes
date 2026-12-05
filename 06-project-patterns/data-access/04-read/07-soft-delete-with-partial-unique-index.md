# Soft Delete with Partial Unique Index

> **Intent:** Support soft deletes (`deleted_at`) while still allowing a deleted user's email or slug to be re-registered cleanly.

```sql
CREATE TABLE users (
    id TEXT PRIMARY KEY,
    email TEXT NOT NULL,
    deleted_at TIMESTAMP NULL
);

CREATE UNIQUE INDEX uq_users_active_email
ON users (LOWER(email))
WHERE deleted_at IS NULL;
```
- **Observed SQLite 3.50.4:** Inserting `('d1', 'a@x.com', '2026-01-01')` (soft-deleted) and `('d2', 'a@x.com', NULL)` (active) succeeded; attempting a second active row `('d3', 'a@x.com', NULL)` failed with `UNIQUE constraint failed: docs.email`.
- **MySQL caveat:** MySQL lacks partial indexes; use a generated column `active_email VARCHAR(255) GENERATED ALWAYS AS (IF(deleted_at IS NULL, LOWER(email), NULL)) STORED UNIQUE`.
