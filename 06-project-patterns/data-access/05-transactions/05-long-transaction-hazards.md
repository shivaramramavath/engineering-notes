# Long Transaction Hazards

> **Intent:** Avoid multi-second or idle-in-transaction sessions that block `VACUUM`, exhaust connection pools, and cause lock-wait cascades.

- **Hazards:** Connection pool starvation, table bloat (PostgreSQL autovacuum cannot reclaim dead tuples newer than the oldest open snapshot), and lock queues blocking unrelated queries.
- **Fixes:** Set `idle_in_transaction_session_timeout` and `statement_timeout`; move HTTP calls, file uploads, and heavy CPU work outside transactions.
