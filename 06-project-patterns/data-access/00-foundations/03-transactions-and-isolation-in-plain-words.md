# Transactions and Isolation in Plain Words

> **Intent:** Choose the right SQL isolation level (`READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE`) without assuming `BEGIN ... COMMIT` magically prevents all races.

| Isolation Level | Default In | Prevents Dirty Read? | Prevents Non-Repeatable Read / Lost Update? | Prevents Write Skew? |
| :--- | :--- | :---: | :---: | :---: |
| **`READ COMMITTED`** | PostgreSQL | Yes | **No** | No |
| **`REPEATABLE READ`** | MySQL (InnoDB) | Yes | Snapshot prevents non-repeatable read; InnoDB locks prevent lost update on `FOR UPDATE`, snapshot isolation in PG aborts concurrent updates (`40001`) | **No** (in PG MVCC) |
| **`SERIALIZABLE`** | — | Yes | Yes | **Yes** (requires retry loop on `40001`) |

## Key Takeaway
Under PostgreSQL's default `READ COMMITTED`, a plain `BEGIN; SELECT ...; INSERT ...; COMMIT;` **still races**. You need either a **single atomic statement + constraint**, explicit `FOR UPDATE`, or `SERIALIZABLE` with retries.
