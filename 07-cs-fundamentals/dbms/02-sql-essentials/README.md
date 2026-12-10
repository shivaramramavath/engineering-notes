# Module 02: SQL Essentials (`02-sql-essentials/`)

> **Scope:** Core SQL command categories, joins, grouping and filtering, subqueries, set operations, views, `DELETE` vs `TRUNCATE` vs `DROP`, NULLs and three-valued logic, procedural SQL objects (procedures, functions, triggers, cursors), and classic SQL interview problem patterns.

**Cross-Link:** For hands-on PostgreSQL, MySQL, and SQLite query execution and syntax drills, see the [SQL Track](../../../01-languages/sql/README.md).

---

## Contents

| # | Topic | Interview Importance | Status |
| :-: | :--- | :--- | :---: |
| 00 | [SQL Command Categories (DDL, DML, DQL, DCL, TCL)](./00-sql-command-categories.md) | Editorial judgement: Core | Complete |
| 01 | [Joins Explained (Inner, Outer, Cross, Self, Natural, Semi/Anti)](./01-joins-explained.md) | Editorial judgement: Core | Complete |
| 02 | [Aggregation, `GROUP BY`, and `HAVING`](./02-aggregation-group-by-having.md) | Editorial judgement: Core | Complete |
| 03 | [Subqueries and Correlated Subqueries](./03-subqueries-and-correlated-subqueries.md) | Editorial judgement: Core | Complete |
| 04 | [Set Operations (`UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`)](./04-set-operations.md) | Editorial judgement: Common | Complete |
| 05 | [Views (Standard vs Materialized Views)](./05-views.md) | Editorial judgement: Common | Complete |
| 06 | [`DELETE` vs `TRUNCATE` vs `DROP`](./06-delete-vs-truncate-vs-drop.md) | Editorial judgement: Core | Complete |
| 07 | [NULLs and Three-Valued Logic (3VL)](./07-nulls-and-three-valued-logic.md) | Editorial judgement: Core | Complete |
| 08 | [Stored Procedures, Functions, Triggers, and Cursors](./08-stored-procedures-functions-triggers-cursors.md) | Editorial judgement: Common | Complete |
| 09 | [Classic SQL Interview Problems](./09-classic-sql-interview-problems.md) | Editorial judgement: Core | Complete |

---

## Learning Outcomes
After completing this module, you will be able to:
1. Classify SQL statements into DDL, DML, DQL, DCL, and TCL and explain their transactional and locking implications.
2. Trace SQL's logical query execution order (`FROM` -> `JOIN` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` -> `DISTINCT` -> `ORDER BY` -> `LIMIT`) to debug grouping and filtering bugs.
3. Choose accurately between `INNER`, `LEFT`/`RIGHT`/`FULL OUTER`, `CROSS`, `SELF`, semi-joins (`EXISTS`), and anti-joins (`NOT EXISTS` / `LEFT JOIN ... IS NULL`).
4. Reason rigorously about `NULL` propagation and Three-Valued Logic (`TRUE`, `FALSE`, `UNKNOWN`), especially the `NOT IN` with `NULL`s trap.
5. Contrast `DELETE`, `TRUNCATE`, and `DROP` across logging, rollback, triggers, locks, and space reclamation.
6. Solve classic SQL interview patterns—Nth highest salary, duplicate detection/removal, top-N per group, and gaps-and-islands—using CTEs and window functions.

---

## Prerequisites
- [Module 00: DBMS Foundations](../00-foundations/README.md)
- [Module 01: ER and Relational Model](../01-er-and-relational-model/README.md)

---

**Next Module:** [Module 03: Normalisation](../03-normalisation/README.md)
