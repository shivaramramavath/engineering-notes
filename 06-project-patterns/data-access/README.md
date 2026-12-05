# Data Access Patterns (`data-access/`)

> **The One-Database-Hit Playbook:** Combine validation, existence checks, locking, and mutations into single atomic datastore statements—backed by real constraints, trace tables, and dialect comparisons.

| Module | Topic | Link |
| :---: | :--- | :--- |
| `00` | Foundations (Round Trips, Races, Constraints, Isolation, Traces) | [00-foundations/README.md](./00-foundations/README.md) |
| `01` | Create Patterns (`ON CONFLICT`, `MERGE`, Bulk, Parent Checks) | [01-create/README.md](./01-create/README.md) |
| `02` | Update Patterns (Expressions, CAS, Counters, Optimistic Lock) | [02-update/README.md](./02-update/README.md) |
| `03` | Consume & Claim (`DELETE RETURNING`, `SKIP LOCKED`, Leases, Idempotency) | [03-consume-and-claim/README.md](./03-consume-and-claim/README.md) |
| `04` | Read Patterns (Existence, N+1, Keyset Pagination, Replica Lag, Soft Delete) | [04-read/README.md](./04-read/README.md) |
| `05` | Transactions (Scope, Retries, Outbox, Dual Writes, Savepoints) | [05-transactions/README.md](./05-transactions/README.md) |
| `06` | Datastore Variants (Postgres, MySQL, SQLite, MongoDB, DynamoDB, Redis) | [06-datastore-variants/README.md](./06-datastore-variants/README.md) |
