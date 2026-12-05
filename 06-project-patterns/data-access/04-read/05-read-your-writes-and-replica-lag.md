# Read-Your-Writes and Replica Lag

> **Intent:** Prevent users from seeing stale data ("I just saved my profile, why did it disappear?") when reading from asynchronous read replicas.

## Patterns
1. **Return Created/Updated State Directly (`RETURNING *`):** Client uses the mutation response instead of immediately re-fetching from a replica.
2. **Primary Pinning Window:** Record `lastWriteAt` (in session/cookie/Redis) for 2–5 seconds after a mutation and route that user's reads to the **primary** until lag passes.
3. **LSN / GTID Causal Consistency:** Wait on replica only up to the write's WAL LSN (with tight timeout fallback to primary).
