# MySQL (InnoDB) One-Hit Patterns

- **Default Isolation:** `REPEATABLE READ`.
- **`INSERT IGNORE` vs `ON DUPLICATE KEY UPDATE`:**
  - `INSERT IGNORE`: skips conflicts (`ROW_COUNT()` = `1` inserted, `0` skipped); silences non-key warnings too — prefer `ON DUPLICATE KEY UPDATE id = id` if you only want duplicate-key handling.
  - `ON DUPLICATE KEY UPDATE`: `ROW_COUNT()` = **`1`** (insert), **`2`** (update with changes), **`0`** (no-op update).
  - **Auto-increment Gaps:** Both burn `AUTO_INCREMENT` IDs before detecting a conflict!
- **Queue Claiming:** `SELECT ... FOR UPDATE SKIP LOCKED` supported in **MySQL 8.0+**.
- **`RETURNING`:** Standard MySQL lacks `INSERT/UPDATE/DELETE ... RETURNING`.
