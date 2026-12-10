# Module 08: Distributed Databases & NoSQL (`08-distributed-and-nosql/`)

> **Scope:** Replication topologies & quorums, horizontal partitioning & consistent hashing, CAP theorem & PACELC, ACID vs. BASE, distributed transactions (2PC vs. Saga), distributed consistency models, NoSQL families, SQL vs. NoSQL decision framework, and OLTP vs. OLAP & data warehousing.

---

## Contents
| # | Topic | Level | Status |
| :-: | :--- | :---: | :---: |
| 00 | [Database Replication](./00-replication.md) | Intermediate | Complete |
| 01 | [Partitioning & Sharding](./01-partitioning-and-sharding.md) | Intermediate | Complete |
| 02 | [CAP Theorem & PACELC](./02-cap-theorem-and-pacelc.md) | Intermediate | Complete |
| 03 | [ACID vs. BASE](./03-acid-vs-base.md) | Beginner | Complete |
| 04 | [Two-Phase Commit (2PC) & Saga Pattern](./04-two-phase-commit-and-saga.md) | Intermediate | Complete |
| 05 | [Distributed Consistency Models](./05-consistency-models.md) | Advanced | Complete |
| 06 | [NoSQL Database Types](./06-nosql-types.md) | Beginner | Complete |
| 07 | [SQL vs. NoSQL Decision Framework](./07-sql-vs-nosql-decision.md) | Intermediate | Complete |
| 08 | [OLTP vs. OLAP & Data Warehousing](./08-oltp-vs-olap-and-warehousing.md) | Intermediate | Complete |

---

## Learning Outcomes
After completing this module, you will be able to:
- Design single-leader, multi-leader, and leaderless quorum ($W + R > N$) replication topologies and mitigate replication lag anomalies.
- Partition datasets using range, hash, and consistent hashing with virtual nodes, and handle celebrity hot keys and secondary indexes.
- Apply **CAP** (distinguishing CAP's **Linearizability** from ACID's **Invariant Consistency**) and **PACELC** to classify and design distributed data stores.
- Contrast **ACID** and **BASE**, and choose between blocking **2PC** (consensus-backed) and non-blocking **Sagas** (Choreography/Orchestration + Transactional Outbox).
- Distinguish **Strict Serializability**, **Linearizability**, **Sequential**, **Causal**, **Session Guarantees**, and **Eventual Consistency**.
- Select the right engine across **Relational SQL**, **Distributed SQL**, **Key-Value**, **Document**, **Wide-Column**, **Graph**, and **Columnar OLAP** warehouses.

---

## Prerequisites
- [Module 00: DBMS Foundations](../00-foundations/README.md)
- [Module 04: Transactions & Concurrency](../04-transactions-and-concurrency/README.md)
- [Module 06: Storage & Indexing](../06-storage-and-indexing/README.md)

---
**Next Module:** [Module 09: Interview Bank](../09-interview-bank/README.md)
