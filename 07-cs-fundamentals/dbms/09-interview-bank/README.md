# Module 09: DBMS Interview Question Bank (`09-interview-bank/`)

> **Scope:** 50 rapid-fire one-liners and 160 graded DBMS interview questions (`[Basic]`, `[Intermediate]`, `[Advanced]`) spanning ER modelling, SQL & 3VL, normalisation, ACID/MVCC/isolation, WAL/ARIES recovery, B+ trees & indexing, query optimisation, distributed data/CAP/NoSQL, and numerical/scenario problems.

---

## Contents
| # | Topic | Level | Status |
| :-: | :--- | :---: | :---: |
| 00 | [DBMS Interview Question Bank](./00-dbms-interview-bank.md) | Basic–Advanced | Complete |

---

## How to Use This Study Guide
1. **3-Step Answer Framework:** Always lead with a 1–2 sentence **Direct Answer**, follow with the internal **Mechanism** (e.g., MVCC snapshots, B+ tree splits, ARIES LSNs), and close with **Trade-Offs / Engine Differences** (e.g., PostgreSQL Read Committed vs MySQL InnoDB Repeatable Read + Next-Key Locks).
2. **Rapid-Fire Warmup:** Use Section 2 (50 one-liners) to test recall speed before interviews.
3. **Topic Drill:** Practice 10–15 `<details>` questions per topic, speaking your answer aloud before expanding the solution.
4. **Check Common Traps:** Pay special attention to the **Common Trap** bullet in each question—interviewers frequently probe edge cases like `NULL` in `NOT IN`, `Repeatable Read` write skew, or non-clustered index double lookups.

---

## Learning Outcomes
After completing this module, you will be able to:
- Answer core, intermediate, and senior-level DBMS interview questions concisely and accurately.
- Contrast PostgreSQL and MySQL (InnoDB) concurrency, locking, and recovery internals without conflating SQL standard definitions with engine defaults.
- Solve B+ tree order/height numericals, FD closure & BCNF decomposition problems, and transaction schedule serialisability checks on a whiteboard.

## Prerequisites
- Modules 00–08 of the DBMS track (or equivalent familiarity with relational theory, SQL, transactions, storage, and distributed databases).
- **Hands-On SQL Cross-Link:** [SQL Track](../../../01-languages/sql/README.md)

## Next Module
- [Module 10: DBMS Cheatsheets](../10-cheatsheets/README.md)
