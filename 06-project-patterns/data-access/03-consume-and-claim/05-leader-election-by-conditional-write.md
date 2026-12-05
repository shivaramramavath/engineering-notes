# Leader Election by Conditional Write

> **Intent:** Ensure only one cron/scheduler instance runs a singleton job at a time using a conditional lease `UPDATE`/`INSERT` returning a monotonic `fencing_token`.

```sql
INSERT INTO leader_leases (lock_name, owner_id, expires_at, fencing_token)
VALUES (:name, :my_id, :now_plus_15s, 1)
ON CONFLICT (lock_name) DO UPDATE
SET owner_id = EXCLUDED.owner_id,
    expires_at = EXCLUDED.expires_at,
    fencing_token = leader_leases.fencing_token + 1
WHERE leader_leases.expires_at < CURRENT_TIMESTAMP
   OR leader_leases.owner_id = EXCLUDED.owner_id
RETURNING fencing_token;
```
- **1 row returned** → you are the leader with `fencing_token`.
- **0 rows returned** → another active instance holds the lease.
