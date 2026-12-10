# Database Management Systems (`dbms/`)

> **Scope:** Relational theory, SQL interview patterns, normalisation, ACID/MVCC concurrency, WAL recovery, B+ tree indexing, query optimisation, distributed data & NoSQL, plus 150+ interview Q&As and rapid-revision cheatsheets.

## Modules
| # | Module | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-foundations`](./00-foundations/README.md) | DBMS vs files, three-schema architecture, data independence, data models, DDL/DML/DCL/TCL, users & roles | Complete |
| 01 | [`01-er-and-relational-model`](./01-er-and-relational-model/README.md) | ER/EER modelling, ER-to-relational mapping, keys in depth, integrity constraints, relational algebra & calculus | Complete |
| 02 | [`02-sql-essentials`](./02-sql-essentials/README.md) | SQL command categories, joins, grouping, subqueries, set ops, views, DELETE vs TRUNCATE vs DROP, 3VL NULLs, triggers, classic SQL interview problems | Complete |
| 03 | [`03-normalisation`](./03-normalisation/README.md) | FD closure, Armstrong axioms, candidate keys, 1NF–BCNF, 4NF/5NF, lossless join, canonical cover, denormalisation | Complete |
| 04 | [`04-transactions-and-concurrency`](./04-transactions-and-concurrency/README.md) | ACID, transaction states, serialisability, strict schedules, 2PL, timestamp ordering, MVCC, isolation levels, deadlocks | Complete |
| 05 | [`05-recovery`](./05-recovery/README.md) | Write-ahead logging, undo/redo checkpoints, ARIES, shadow paging, PITR backups | Complete |
| 06 | [`06-storage-and-indexing`](./06-storage-and-indexing/README.md) | Disks & buffer pool, file org, ordered indexes, B/B+ trees (with numericals), hashing, bitmap, covering indexes, index trade-offs | Complete |
| 07 | [`07-query-processing`](./07-query-processing/README.md) | Query pipeline, cost-based optimisation, join algorithms, reading EXPLAIN plans, statistics & cardinality | Complete |
| 08 | [`08-distributed-and-nosql`](./08-distributed-and-nosql/README.md) | Replication, sharding, CAP/PACELC, ACID vs BASE, 2PC vs Saga, consistency models, NoSQL types, SQL vs NoSQL, OLTP vs OLAP | Complete |
| 09 | [`09-interview-bank`](./09-interview-bank/README.md) | 150+ graded DBMS interview questions, rapid-fire one-liners, and mock sets | Complete |
| 10 | [`10-cheatsheets`](./10-cheatsheets/README.md) | ACID & isolation, normal forms, index types, SQL commands, anomaly tables | Complete |

**Cross-Link:** For hands-on PostgreSQL/MySQL/SQLite query execution, see [SQL Track](../../01-languages/sql/README.md).
