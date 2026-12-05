# Decision Guide: Optimistic vs Pessimistic Locking

- **Optimistic (`version` / `ETag`):** Default for web CRUD, low contention, and multi-step HTTP `GET -> edit -> PUT`.
- **Pessimistic (`FOR UPDATE` / `SKIP LOCKED`):** High-contention hot rows, queue workers, or multi-row financial transfers where retry thrashing is worse than brief row locks.
