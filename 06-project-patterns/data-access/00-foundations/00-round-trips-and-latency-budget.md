# Round Trips and Latency Budget

> **Intent:** Cut endpoint latency and connection-pool pressure by replacing multi-query application loops with **one-database-hit** statements.

## Why Round Trips Dominate Latency
Each network round trip between API and database costs ~0.5–3 ms in the same availability zone (or 10–50 ms cross-AZ), plus pool checkout and serialization overhead. Doing 6 sequential queries (`SELECT` → `INSERT` → `SELECT` → `UPDATE` → `SELECT` → `COMMIT`) turns a 2 ms endpoint into 20 ms+ and holds connections 6x longer.

## Rules of Thumb
1. **Combine check + write** (`INSERT ... ON CONFLICT`, `UPDATE ... WHERE ... RETURNING`, `DELETE ... RETURNING`).
2. **Return what you wrote** (`RETURNING *`) instead of running a follow-up `SELECT`.
3. **Defer non-urgent writes** (`last_seen`, view counts, analytics) to Redis/queues.
