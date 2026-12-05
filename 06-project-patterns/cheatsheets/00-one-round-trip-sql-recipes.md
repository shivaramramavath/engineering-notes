# One-Round-Trip SQL Recipes (Portable + Dialect Notes)

```sql
-- 1. Create-if-not-exists (1 hit)
INSERT INTO users (id, email) VALUES (:id, LOWER(:email))
ON CONFLICT (LOWER(email)) DO NOTHING RETURNING id;

-- 2. Guarded counter floor (1 hit)
UPDATE wallets SET balance = balance - :amt
WHERE id = :id AND balance >= :amt RETURNING balance;

-- 3. Optimistic lock CAS (1 hit)
UPDATE docs SET body = :body, version = version + 1
WHERE id = :id AND version = :v RETURNING version;

-- 4. Atomic one-time token consume (1 hit)
DELETE FROM tokens WHERE token_hash = :h AND expires_at > CURRENT_TIMESTAMP
RETURNING user_id;

-- 5. Claim next job (PostgreSQL / MySQL 8.0+)
WITH next_job AS (
    SELECT id FROM jobs WHERE status = 'PENDING' ORDER BY run_at LIMIT 1 FOR UPDATE SKIP LOCKED
)
UPDATE jobs SET status = 'RUNNING' FROM next_job WHERE jobs.id = next_job.id RETURNING jobs.*;
```
- **MySQL notes:** `INSERT IGNORE` (burns auto-inc IDs), no `RETURNING` on `UPDATE`/`DELETE`.
- **SQLite notes:** `ON CONFLICT` since 3.24.0; `RETURNING` since 3.35.0; no `SKIP LOCKED`.
