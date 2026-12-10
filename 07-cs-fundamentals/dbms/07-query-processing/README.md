# Module 07: Query Processing (`07-query-processing/`)

> **Scope:** How a declarative SQL query is compiled and executed: the 5-stage query pipeline, Volcano vs. vectorized/JIT execution, Cost-Based Optimisation (System R DP vs. Cascades), physical join algorithms (Nested Loop, Sort-Merge, Grace Hash Join), reading `EXPLAIN (ANALYZE, BUFFERS)` plans, and statistics & cardinality estimation.

## Contents
| # | Note | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [The SQL Query Pipeline](./00-query-pipeline.md) | Parser, Binder, Rewriter, Optimiser, Executor (Volcano vs. Vectorized vs. JIT), pipeline breakers | Complete |
| 01 | [Cost-Based Optimisation](./01-cost-based-optimisation.md) | RBO vs. CBO, algebraic equivalence, System R DP (left-deep, interesting orders) vs. Cascades, cost model | Complete |
| 02 | [Join Algorithms](./02-join-algorithms.md) | Simple/Block/Index Nested Loop, Sort-Merge, In-Memory & Grace Hash Join, I/O numericals | Complete |
| 03 | [Reading EXPLAIN Plans](./03-reading-explain-plans-concept.md) | `EXPLAIN` vs. `EXPLAIN ANALYZE`, scan/join operators, loops, buffers, red flags | Complete |
| 04 | [Statistics and Cardinality Estimation](./04-statistics-and-cardinality.md) | NDV, MCVs, equi-depth histograms, selectivity formulas, correlation & extended stats, parameter sniffing | Complete |

## Learning Outcomes
- Trace a SQL query from raw text through parsing, binding, rewriting, cost-based planning, and Volcano/vectorized execution.
- Explain how a **Cost-Based Optimiser** uses relational algebra rewrites, interesting orders, and an I/O + CPU cost model to choose physical operators.
- Compare **Nested Loop**, **Sort-Merge**, and **Hash Join** (including **Grace Hash Join**), and compute their page I/O costs.
- Diagnose slow queries using **`EXPLAIN (ANALYZE, BUFFERS)`** by spotting row misestimates, `loops` multipliers, disk spills, and wasted heap fetches.
- Explain why cardinality misestimates occur (stale stats, independence assumption, non-SARGable predicates) and how **MCVs**, **equi-depth histograms**, and **extended statistics** fix them.

## Prerequisites
- [Module 02: SQL Essentials](../02-sql-essentials/README.md)
- [Module 06: Storage & Indexing](../06-storage-and-indexing/README.md)

---
**Next Module:** [Module 08: Distributed & NoSQL](../08-distributed-and-nosql/README.md)
