# Module 04: Transactions and Concurrency (`04-transactions-and-concurrency/`)

> **Scope:** ACID properties, transaction lifecycle states, schedules and conflict/view serialisability, recoverable/cascadeless/strict schedules, Two-Phase Locking (2PL) variants, timestamp ordering, MVCC & snapshot isolation, SQL isolation levels and anomalies, and database deadlocks.

---

## Contents

| # | Topic | Interview Importance | Status |
| :-: | :--- | :--- | :---: |
| 00 | [ACID in Depth](./00-acid-in-depth.md) | Editorial judgement: Core | Complete |
| 01 | [Transaction States](./01-transaction-states.md) | Editorial judgement: Common | Complete |
| 02 | [Schedules and Serialisability](./02-schedules-and-serialisability.md) | Editorial judgement: Core | Complete |
| 03 | [Recoverable, Cascadeless, and Strict Schedules](./03-recoverable-cascadeless-and-strict-schedules.md) | Editorial judgement: Common | Complete |
| 04 | [Two-Phase Locking (2PL) Variants](./04-two-phase-locking-variants.md) | Editorial judgement: Core | Complete |
| 05 | [Timestamp Ordering](./05-timestamp-ordering.md) | Editorial judgement: Common | Complete |
| 06 | [MVCC and Snapshot Isolation](./06-mvcc-and-snapshot-isolation.md) | Editorial judgement: Core | Complete |
| 07 | [Isolation Levels and Concurrency Anomalies](./07-isolation-levels-and-anomalies.md) | Editorial judgement: Core | Complete |
| 08 | [Deadlocks in Databases](./08-deadlocks-in-databases.md) | Editorial judgement: Core | Complete |

---

## Learning Outcomes
After completing this module, you will be able to:
1. Explain ACID properties and how logging/locking/MVCC implement each guarantee.
2. Trace transaction state transitions and test schedules for conflict serialisability via precedence graphs.
3. Classify schedules as recoverable, cascadeless, or strict and explain why production DBMSs enforce strictness.
4. Contrast pessimistic concurrency control (Strict 2PL, Next-Key Locking) with optimistic/timestamp/MVCC approaches (Snapshot Isolation, SSI).
5. Map SQL isolation levels (`Read Uncommitted`, `Read Committed`, `Repeatable Read`, `Serializable`) to concurrency anomalies and compare PostgreSQL vs MySQL InnoDB defaults.
6. Diagnose, prevent, and recover from database deadlocks using Wait-For Graphs, Wait-Die/Wound-Wait, and canonical lock ordering.

---

## Prerequisites
- [Module 02: SQL Essentials](../02-sql-essentials/README.md)
- [Module 03: Normalisation](../03-normalisation/README.md)

---

**Next Module:** [Module 05: Recovery](../05-recovery/README.md)
