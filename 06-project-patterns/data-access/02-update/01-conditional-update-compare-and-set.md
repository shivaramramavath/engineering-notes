# Conditional Update (Compare-and-Set / CAS)

> **Intent:** Atomically update a row **only if** its current state still matches an expected value (`WHERE id = :id AND col = :expected RETURNING *`) in **1 round trip**.

```sql
UPDATE sessions
SET refresh_hash = :new_hash
WHERE id = :session_id AND refresh_hash = :old_hash
RETURNING user_id;
```
- **1 row returned:** Swap succeeded.
- **0 rows returned:** Concurrent writer already changed `refresh_hash` (or row missing).
- **Round trips:** 1 (vs 2 for `SELECT` + `UPDATE`).
