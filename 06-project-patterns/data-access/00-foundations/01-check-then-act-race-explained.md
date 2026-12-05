# Check-Then-Act Race Explained

> **Intent:** Understand why `SELECT` followed by `INSERT` or `UPDATE` fails under concurrency—even inside a `READ COMMITTED` transaction.

## The Anatomy of Check-Then-Act
1. Request A reads state (`SELECT`).
2. Request B reads the **same** state (`SELECT`) before A writes.
3. Both act on stale assumptions (`INSERT` duplicate or `UPDATE` overwriting A's change).

## Observed SQLite 3.50.4 Proof
Running `SELECT balance` → `UPDATE balance = old - amt` across two concurrent `sqlite3` connections starting at `100` (withdrawing `30` and `40`) yielded final balance **`60`** instead of `30`—a silent **lost update** of `30`.

## Fix
Never make decisions in application memory on stale reads. Push the condition into the **same statement** (`WHERE balance >= :amt`, `ON CONFLICT DO NOTHING`, `WHERE version = :v`) or lock explicitly (`FOR UPDATE`).
