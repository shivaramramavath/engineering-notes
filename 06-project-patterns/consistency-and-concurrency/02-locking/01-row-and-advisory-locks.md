# Row and Advisory Locks

- **Row Locks (`SELECT ... FOR UPDATE`):** Lock specific rows inside a transaction; combine with `NOWAIT` (fail fast) or `SKIP LOCKED` (queue workers).
- **Advisory Locks (`pg_advisory_xact_lock(key)`):** Application-named integer locks managed by PostgreSQL when no single row exists yet (e.g., per-tenant migration). Released automatically on `COMMIT`/`ROLLBACK` when using `_xact_`.
