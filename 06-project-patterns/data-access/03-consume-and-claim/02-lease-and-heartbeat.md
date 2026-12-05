# Lease and Heartbeat

> **Intent:** Prevent crashed workers from stranding jobs in `'RUNNING'` forever by issuing a time-bounded `lease_until` + monotonic `attempt` / fencing token.

```sql
-- Claim new OR expired-lease job in 1 hit
WITH next_job AS (
    SELECT id FROM jobs
    WHERE (status = 'PENDING' OR (status = 'RUNNING' AND lease_until < CURRENT_TIMESTAMP))
      AND attempts < max_attempts
    ORDER BY run_at ASC
    LIMIT 1
    FOR UPDATE SKIP LOCKED
)
UPDATE jobs
SET status = 'RUNNING',
    attempts = attempts + 1,
    lease_until = :now_plus_30s,
    lease_token = lease_token + 1
FROM next_job
WHERE jobs.id = next_job.id
RETURNING jobs.*;
```
- **Heartbeat:** Worker extends `WHERE id = :id AND lease_token = :token` every 10 s.
- **Completion:** Worker marks `'DONE'` **only** `WHERE id = :id AND lease_token = :token` (fencing token prevents a zombie worker from overwriting a retried job!).
