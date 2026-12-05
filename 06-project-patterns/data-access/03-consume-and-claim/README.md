# Data Access 03: Consume & Claim Patterns

| # | Note | Focus |
| :---: | :--- | :--- |
| 00 | [Delete Returning for One-Time Tokens](./00-delete-returning-for-one-time-tokens.md) | Atomic consume in 1 hit |
| 01 | [Claim Next Job with `SKIP LOCKED`](./01-claim-next-job-with-skip-locked.md) | Non-blocking worker queue claiming |
| 02 | [Lease & Heartbeat](./02-lease-and-heartbeat.md) | Reclaiming crashed-worker jobs safely |
| 03 | [Idempotency Key Table](./03-idempotency-key-table.md) | Storing request hash + replayable response |
| 04 | [Inbox Table for Exactly-Once Effects](./04-inbox-table-for-exactly-once-effects.md) | Deduplicating webhook/queue deliveries |
| 05 | [Leader Election by Conditional Write](./05-leader-election-by-conditional-write.md) | Single-active-scheduler with fencing token |

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [02 Update](../02-update/README.md) | [Data Access](../README.md) | [04 Read](../04-read/README.md) |
