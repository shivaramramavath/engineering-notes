# Data Access 04: Read Patterns

| # | Note | Focus |
| :---: | :--- | :--- |
| 00 | [Cheap Existence Checks](./00-cheap-existence-checks.md) | `SELECT 1 ... LIMIT 1` vs `COUNT(*)` |
| 01 | [One-Query List with Aggregates](./01-one-query-list-with-aggregates.md) | Window functions / lateral / correlated counts |
| 02 | [Avoiding N+1 Queries](./02-avoiding-n-plus-one.md) | `JOIN`, `WHERE id IN (...)` batching, DataLoader concept |
| 03 | [Keyset (Cursor) Pagination](./03-keyset-pagination.md) | `WHERE (ts, id) > (:ts, :id)` vs slow `OFFSET` |
| 04 | [Count Without Counting](./04-count-without-counting.md) | `limit + 1` hasMore, estimates, Redis counters |
| 05 | [Read-Your-Writes & Replica Lag](./05-read-your-writes-and-replica-lag.md) | Routing recent writers to primary / LSN pinning |
| 06 | [Selecting Only Needed Columns](./06-selecting-only-needed-columns.md) | Avoiding `SELECT *` & covering indexes |
| 07 | [Soft Delete with Partial Unique Index](./07-soft-delete-with-partial-unique-index.md) | `WHERE deleted_at IS NULL` |
| 08 | [Tenant-Scoped Queries](./08-tenant-scoped-queries.md) | Mandatory `tenant_id` predicates & RLS |

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [03 Consume & Claim](../03-consume-and-claim/README.md) | [Data Access](../README.md) | [05 Transactions](../05-transactions/README.md) |
