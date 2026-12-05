# Claim Next Job with `SKIP LOCKED`

> **Intent:** Let $N$ concurrent workers claim distinct pending jobs from a SQL table **without blocking each other or double-processing the same job**.

## Naive vs Fixed
```sql
-- ❌ NAIVE: Two workers SELECT the same oldest job, then both UPDATE it!
-- ✅ FIXED (PostgreSQL / MySQL 8.0+): 1 CTE statement!
WITH next_job AS (
    SELECT id FROM jobs
    WHERE status = 'PENDING' AND run_at <= CURRENT_TIMESTAMP
    ORDER BY run_at ASC
    LIMIT 1
    FOR UPDATE SKIP LOCKED
)
UPDATE jobs
SET status = 'RUNNING', locked_by = :worker_id, lease_until = :lease_ts
FROM next_job
WHERE jobs.id = next_job.id
RETURNING jobs.*;
```
- **`SKIP LOCKED`**: Skips rows currently locked by another worker's transaction rather than stalling.
- **SQLite / MongoDB note:** SQLite lacks `SKIP LOCKED` (serialize writes via `BEGIN IMMEDIATE` + `UPDATE ... WHERE id = (SELECT id ... LIMIT 1) RETURNING *`); MongoDB uses `findOneAndUpdate({ status: 'PENDING' }, { $set: { status: 'RUNNING' } })`.
- **Round trips:** **1**.
