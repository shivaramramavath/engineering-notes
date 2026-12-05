# Queue vs Cache vs Database Decision

| Need | Store | Why |
| :--- | :--- | :--- |
| **Source of truth / ACID invariants** | Primary SQL DB | Constraints, transactions, durability |
| **Fast ephemeral reads / hot counters** | Redis Cache / Write-Behind | Sub-ms latency, TTLs, atomic `INCR`/`HINCRBY` |
| **Reliable background work** | Outbox + Queue / Broker | Retries, backoff, DLQs, backpressure |
