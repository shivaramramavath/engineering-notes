# Data Access & Race Conditions Q&A

<details><summary>1. Why does `INSERT ... ON CONFLICT DO NOTHING RETURNING *` return 0 rows on conflict, and how do you get the existing row?</summary>
`DO NOTHING` skips writing the conflicting row so `RETURNING` emits nothing. Use a CTE (`ins UNION ALL SELECT ... LIMIT 1`) or PostgreSQL 19+ `ON CONFLICT DO SELECT RETURNING`.
</details>

<details><summary>2. How do `SKIP LOCKED` and `NOWAIT` differ in job queues?</summary>
`SKIP LOCKED` skips rows locked by other workers so every worker grabs the next free job without blocking; `NOWAIT` fails immediately if the target row is locked.
</details>

<details><summary>3. Why does Keyset Pagination beat `OFFSET` at scale?</summary>
`OFFSET 100000` still scans and discards 100,000 index entries and drifts when new rows are inserted; keyset `(created_at, id) < (:ts, :id)` seeks directly in $O(\log N)$.
</details>
