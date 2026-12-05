# Consistency & Concurrency Patterns (`consistency-and-concurrency/`)

> Patterns for eliminating race conditions, making retries safe with idempotency keys, choosing locks vs lock-free CAS, enforcing quotas/inventory/wallets, and coordinating multi-step workflows.

| Module | Topic | Link |
| :---: | :--- | :--- |
| `00` | Foundations (Races, Atomicity vs Isolation vs Idempotency, Clocks) | [00-foundations/README.md](./00-foundations/README.md) |
| `01` | Idempotency (Keys, Endpoints, Replay, Webhooks, Consumers) | [01-idempotency/README.md](./01-idempotency/README.md) |
| `02` | Locking (Optimistic vs Pessimistic, Advisory, Fencing Tokens, Deadlocks) | [02-locking/README.md](./02-locking/README.md) |
| `03` | Limits & Quotas (Rate Limiting, Stock, Seat Holds, Double-Spend) | [03-limits-and-quotas/README.md](./03-limits-and-quotas/README.md) |
| `04` | Workflows (Saga, Outbox/Inbox, Compensation, State Machines, Timeouts) | [04-workflows/README.md](./04-workflows/README.md) |
