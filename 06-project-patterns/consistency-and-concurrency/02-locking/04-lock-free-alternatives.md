# Lock-Free Alternatives

Before reaching for explicit locks, check if a **1-statement atomic SQL pattern** solves it lock-free:
- Uniqueness → `UNIQUE` index + `ON CONFLICT DO NOTHING`
- Counters/Stock → `UPDATE ... SET stock = stock - :qty WHERE stock >= :qty`
- State machine → `UPDATE ... SET status = 'PAID' WHERE status = 'PENDING'`
- Optimistic edits → `WHERE version = :v`
