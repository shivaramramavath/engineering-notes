# Savepoints for Partial Failure

> **Intent:** Roll back a failing sub-step inside an open transaction (`SAVEPOINT sp1; ... ROLLBACK TO SAVEPOINT sp1;`) without aborting the entire outer transaction.

- **PostgreSQL quirk:** In PostgreSQL, **any** SQL error inside a transaction puts the TX into `aborted` state until `ROLLBACK` or `ROLLBACK TO SAVEPOINT`. Wrapping optional/fallible steps in a `SAVEPOINT` lets you recover cleanly.
- **Overhead warning:** Avoid creating thousands of savepoints inside tight loops in PostgreSQL (can overflow subtransaction caches).
