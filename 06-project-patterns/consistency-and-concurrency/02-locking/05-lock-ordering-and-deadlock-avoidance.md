# Lock Ordering and Deadlock Avoidance

- **Canonical Ordering:** When locking multiple accounts (`fromId`, `toId`) or bulk-updating SKUs, always sort IDs ascending (`first = MIN(a, b); second = MAX(a, b)`) before acquiring locks.
- **Timeouts + Retries:** Always set `lock_timeout` and retry `40P01` / `1213` deadlocks with jitter.
