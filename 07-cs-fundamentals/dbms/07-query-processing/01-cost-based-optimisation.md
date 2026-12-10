# Cost-Based Optimisation (CBO)

> **Summary:** Cost-Based Optimisation evaluates logically equivalent query plans—generated via relational algebra rewrite rules and join-order enumeration—using a mathematical I/O + CPU cost model and table statistics to pick the fastest physical execution plan.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [The SQL Query Pipeline](./00-query-pipeline.md), [Relational Algebra](../01-er-and-relational-model/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
**Cost-Based Optimisation (CBO)** is the query-planning strategy used by all modern relational DBMSs to choose an optimal physical execution plan for a SQL query. Rather than relying solely on rigid heuristics (**Rule-Based Optimisation**), a CBO:
1. Generates **logically equivalent** query plans using relational algebra laws (e.g., predicate pushdown, join reordering).
2. Assigns **physical operators** (access paths like `Seq Scan` vs. `Index Scan`, and join algorithms like `Hash Join` vs. `Nested Loop`).
3. Estimates each plan's **execution cost** (a weighted sum of disk I/O and CPU work) using catalog statistics, and selects the plan with the **minimum estimated cost**.

## 2. Why It Exists
- **Same Result, Orders-of-Magnitude Different Runtime:** A 3-table join can have thousands of valid join orders and access paths. Picking the wrong plan can turn a 5 ms query into a 5-minute full-table scan.
- **Data-Dependent Decisions:** An index scan is faster than a sequential scan when a `WHERE` clause matches 0.1% of rows, but **slower** when it matches 50% of rows (due to random I/O). Static rules cannot know selectivity—only statistics + cost models can.
- **Combinatorial Explosion:** With $N$ tables, there are $\frac{(2(N-1))!}{(N-1)!}$ bushy join trees (and $N!$ left-deep trees). Dynamic programming or memoized search is needed to prune bad subplans without testing every combination.

## 3. Intuition & Analogy
Using a GPS navigation app:
- **Rule-Based Optimisation (RBO)** is like a rigid rule: *"Always take highways over city streets."* That fails miserably when the highway is jammed at rush hour or your destination is 2 blocks away.
- **Cost-Based Optimisation (CBO)** is like Google Maps: it knows all valid routes (equivalent plans), checks live traffic and speed limits (table statistics & cost constants), and picks the route with the lowest estimated travel time (minimum total cost).

## 4. How It Works
```mermaid
flowchart TD
    QT["Logical Query Tree"] --> EQ["Apply Equivalence Rules (Pushdown Selections/Projections)"]
    EQ --> EN["Enumerate Plans (System R DP / Cascades Top-Down)"]
    EN --> ST["Query Catalog Statistics (Row Counts, Histograms, NDV)"]
    ST --> CM["Cost Model: Cost = I/O_pages * w_io + CPU_tuples * w_cpu"]
    CM -->|"Prune Expensive Subplans"| BEST["Lowest-Cost Physical Plan"]
```

### Key Relational Algebra Equivalence Rules
1. **Selection Pushdown (Cascade & Commute):** $\sigma_{p \land q}(R) \equiv \sigma_p(\sigma_q(R))$; push $\sigma$ below $\bowtie$ whenever $p$ references only attributes of one side: $\sigma_{p(R)}(R \bowtie S) \equiv \sigma_{p(R)}(R) \bowtie S$.
2. **Projection Pushdown:** Eliminate unused columns early before joins/sorts to shrink intermediate tuple width.
3. **Join Commutativity & Associativity:** $R \bowtie S \equiv S \bowtie R$, and $(R \bowtie S) \bowtie T \equiv R \bowtie (S \bowtie T)$.

### Search Strategies
1. **System R (Bottom-Up Dynamic Programming):**
   - Restricts search space to **left-deep join trees** (right child of every join is a base table, keeping intermediate results pipelined).
   - Computes optimal plans for 1-table, then 2-table, ..., up to $N$-table subsets, pruning inferior plans except when they produce an **interesting order** (e.g., sorted output that avoids a later `Sort` for `ORDER BY` or `Merge Join`).
2. **Volcano / Cascades (Top-Down Memoization):**
   - Applies transformation rules (logical → logical) and implementation rules (logical → physical) top-down with **branch-and-bound pruning** and a memo table, naturally supporting **bushy trees** (e.g., $(A \bowtie B) \bowtie (C \bowtie D)$).

### Generic Cost Model
$$\text{Total Cost} = (N_{\text{seq\_pages}} \times C_{\text{seq}}) + (N_{\text{rand\_pages}} \times C_{\text{rand}}) + (N_{\text{tuples}} \times C_{\text{cpu}})$$
*(In PostgreSQL defaults: `seq_page_cost = 1.0`, `random_page_cost = 4.0`—often lowered to `1.1` on NVMe SSDs—`cpu_tuple_cost = 0.01`.)*

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Rule-Based Optimiser (RBO)** | Legacy optimiser using fixed heuristics (e.g., "always use an index if available") without statistics. |
| **Left-Deep Join Tree** | Join tree where the right input of every join is always a base relation, allowing the left side to pipeline. |
| **Bushy Join Tree** | General join tree where both inputs to a join can be intermediate join results (enables parallel execution of subtrees). |
| **Interesting Order** | A physical sort order produced by a subplan (e.g., `Index Scan`) that is useful to a parent operator (`Merge Join`, `GROUP BY`, `ORDER BY`). |
| **Predicate Pushdown** | Moving `WHERE` filters as close to the table scan as possible to shrink intermediate row counts early. |
| **Startup Cost vs. Total Cost** | Cost to emit the *first* row (e.g., high for `Sort`, near-zero for `Seq Scan`) vs. cost to emit *all* rows. |

## 6. Worked Example / Numerical
**Scenario:** Should the optimiser use `Seq Scan` or `Index Scan` on table `orders` (100,000 rows, 2,000 pages) for `WHERE status = 'CANCELLED'`?
Assume PostgreSQL-like cost weights: `seq_page_cost = 1.0`, `random_page_cost = 4.0`, `cpu_tuple_cost = 0.01`, `cpu_index_tuple_cost = 0.005`.
- **Case A: Selectivity = 0.5% (500 matching rows, ~500 random heap page fetches + 3 index pages):**
  - `Seq Scan`: $2,000 \times 1.0 + 100,000 \times 0.01 = 2,000 + 1,000 = \mathbf{3,000}$.
  - `Index Scan`: $(3 + 500) \times 4.0 + 500 \times 0.015 \approx 2,012 + 7.5 = \mathbf{2,019.5}$ → **Index Scan wins!**
- **Case B: Selectivity = 15% (15,000 matching rows, ~1,900 distinct heap pages touched randomly):**
  - `Seq Scan`: $\mathbf{3,000}$ (same full scan).
  - `Index Scan`: $1,900 \times 4.0 + 15,000 \times 0.015 = 7,600 + 225 = \mathbf{7,825}$ → **Seq Scan wins** (unless a Bitmap Heap Scan turns random I/O into sorted page reads).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Adapts automatically as data grows or skews without rewriting SQL.
  - Balances I/O, CPU, memory, and sort orders holistically.
- **Disadvantages:**
  - **Garbage-In, Garbage-Out:** Sensitive to stale statistics, correlated columns, and bad selectivity estimates.
  - **Planning Overhead:** For 10+ table joins, dynamic programming (`O(3^N)` or `O(2^N)`) becomes slow, forcing engines to fall back to genetic/greedy search (e.g., PostgreSQL `GEQO` at `geqo_threshold = 12`).

## 8. Comparison Table
| Dimension | Rule-Based Optimiser (RBO) | System R (Bottom-Up DP) | Cascades / Volcano (Top-Down) |
| :--- | :--- | :--- | :--- |
| **Uses Statistics?** | No | Yes | Yes |
| **Join Tree Shape** | Fixed / Heuristic | Left-deep only | Bushy + Left-deep |
| **Pruning** | None | Prunes dominated subplans (keeps interesting orders) | Branch-and-bound + Memoization |
| **Extensibility** | Hard-coded rules | Moderate | High (modular rules) |
| **Examples** | Oracle 7 (legacy) | PostgreSQL, IBM DB2, System R | SQL Server, CockroachDB, DuckDB, Calcite |

## 9. Real-World Usage
- **PostgreSQL:** Uses a System R-style bottom-up dynamic programming join planner up to `geqo_threshold` (12 tables), switching to a Genetic Query Optimiser (`GEQO`) above 12 tables.
- **SQL Server & CockroachDB:** Use Cascades-style top-down cost-based optimisers.
- **Apache Calcite:** Open-source Cascades-based CBO framework powering Hive, Flink, Trino/Presto variants, and Druid.

## 10. Common Misconceptions
- *"Adding an index always makes the optimiser use it."* — False! If a query returns >5–15% of a table, a `Seq Scan` is often cheaper than random `Index Scan` heap lookups.
- *"The cost numbers in `EXPLAIN` (e.g., `cost=0.00..3000.00`) are milliseconds."* — **False.** They are arbitrary dimensionless units relative to `seq_page_cost = 1.0`.
- *"Join order in the SQL `FROM` clause dictates execution order."* — False (for `INNER JOIN`); the CBO reorders inner joins freely (unless constrained by `JOIN` hints or PostgreSQL `join_collapse_limit`).

## 11. Quick Revision
- CBO = **Equivalent Plan Generation** (relational algebra) + **Statistics** + **Cost Model** ($\text{I/O} + \text{CPU}$).
- **Predicate pushdown** and **projection pushdown** shrink intermediate data early.
- **System R** uses bottom-up DP over **left-deep** trees (preserving **interesting orders**); **Cascades** uses top-down memoization supporting **bushy** trees.
- High-selectivity (few rows) favors **Index Scan**; low-selectivity (many rows) favors **Seq Scan** or **Bitmap Scan**.
- **1-Minute Spoken Interview Answer:** "Cost-Based Optimisation finds the fastest physical execution plan for a declarative SQL query without relying on rigid heuristics. It uses relational algebra rules like predicate pushdown and join commutativity to generate equivalent plans, consults catalog statistics to estimate row counts, and scores each physical plan—such as Index Scan vs. Seq Scan or Hash Join vs. Nested Loop—using an I/O and CPU cost model. Engines like PostgreSQL use System R-style dynamic programming over left-deep join trees, while engines like SQL Server and DuckDB use Cascades top-down memoization."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why did databases move from Rule-Based Optimisation (RBO) to Cost-Based Optimisation (CBO)?</summary>

- **Concise Answer (2–5 sentences):** RBO relies on static heuristics like "always use an index if one exists," which fails when a predicate matches a large fraction of the table or when join order depends on table sizes. CBO uses actual table statistics and an I/O + CPU cost model to pick the plan that minimizes real work for the current data distribution.
- **Go Deeper:** Even a tiny change—like a table growing from 100 rows to 10 million rows—flips the optimal join algorithm from Nested Loop to Hash Join; CBO adapts automatically.
- **Likely Follow-Up:** Are any rule-based steps still used inside a CBO? *Answer:* Yes—logical rewrites like predicate pushdown, constant folding, and `NOT IN` / outer-join simplifications are applied as always-beneficial rules before cost search.
- **Common Trap:** Thinking CBO never uses heuristics; it combines always-good algebraic rewrites with cost-based physical selection.
</details>

<details>
<summary>2. [Basic] Why might the optimiser choose a Sequential Scan even when an index exists on the `WHERE` column?</summary>

- **Concise Answer (2–5 sentences):** An `Index Scan` performs random I/O to jump between index leaf pages and heap pages for each matching row. When the predicate matches a significant percentage of rows (e.g., >10–20%) or when the table is tiny (fits in 1–2 pages), reading the table sequentially is cheaper than thousands of random page fetches.
- **Go Deeper:** On SSDs, `random_page_cost` is much closer to `seq_page_cost` (e.g., `1.1` vs `1.0` instead of `4.0` vs `1.0`), so tuning `random_page_cost` makes the optimiser favor indexes appropriately on NVMe storage.
- **Likely Follow-Up:** What if the query only selects the indexed column? *Answer:* Then an **Index-Only Scan** avoids heap lookups altogether and is almost always cheaper than a Seq Scan.
- **Common Trap:** Assuming an ignored index is always a bug or stale stats—often the Seq Scan genuinely is faster.
</details>

<details>
<summary>3. [Intermediate] What is an "interesting order" in System R dynamic programming?</summary>

- **Concise Answer (2–5 sentences):** Normally, dynamic programming prunes any subplan for a table subset that has a higher cost than the cheapest subplan for that same subset. However, if the slightly more expensive subplan produces rows already **sorted** on a join key, `GROUP BY` key, or `ORDER BY` key (an "interesting order"), the optimiser keeps it because it may eliminate an expensive `Sort` operator higher up in the tree.
- **Go Deeper:** For example, an `Index Scan` costing 500 might beat a `Seq Scan` costing 300 if it avoids a `Sort` costing 800 for a parent `Merge Join` or `ORDER BY`.
- **Likely Follow-Up:** Does `Hash Join` produce an interesting order? *Answer:* No—hash tables destroy sort order.
- **Common Trap:** Thinking DP always keeps only *one* best plan per relation subset.
</details>

<details>
<summary>4. [Intermediate] Compare left-deep join trees vs. bushy join trees.</summary>

- **Concise Answer (2–5 sentences):** In a **left-deep tree**, the right input of every join is always a base table, which shrinks the search space from $\frac{(2(N-1))!}{(N-1)!}$ to $N!$ and allows intermediate results to pipeline on the left. A **bushy tree** allows both inputs to be intermediate joins (e.g., $(A \bowtie B) \bowtie (C \bowtie D)$), which can drastically reduce intermediate sizes and enable parallel subtree execution.
- **Go Deeper:** PostgreSQL historically favored left-deep trees (with some bushy support for explicit parentheses/subqueries), whereas Cascades optimisers explore bushy trees naturally.
- **Likely Follow-Up:** Why did System R restrict to left-deep trees? *Answer:* In the 1970s, memory was tiny; pipelining the left child avoided materializing multiple intermediate join results at once.
- **Common Trap:** Thinking left-deep trees are always optimal—when joining two large fact tables each with a small dimension table, a bushy tree is often much faster.
</details>

<details>
<summary>5. [Intermediate] What is the difference between Startup Cost and Total Cost, and when does Startup Cost dominate?</summary>

- **Concise Answer (2–5 sentences):** **Startup Cost** is the estimated work before the operator can return its *first* row (e.g., building a hash table or sorting). **Total Cost** is the work to return *all* rows. When a query has `LIMIT 10`, the optimiser weights Startup Cost heavily (e.g., preferring an `Index Scan` with 0 startup cost over `Seq Scan + Sort`).
- **Go Deeper:** A `Seq Scan` has near-zero startup cost, whereas `Sort` has startup cost roughly equal to scanning + sorting its entire input.
- **Likely Follow-Up:** Why might `ORDER BY x LIMIT 1` choose an `Index Scan` on `x` even if `x` is unselective? *Answer:* Because it can stop after finding the very first matching row in `x`'s sorted order!
- **Common Trap:** Assuming the optimiser always minimizes Total Cost regardless of `LIMIT`.
</details>

<details>
<summary>6. [Intermediate] Why is predicate pushdown almost always beneficial?</summary>

- **Concise Answer (2–5 sentences):** Predicate pushdown moves `WHERE` filters below joins, projections, and unions so non-matching rows are discarded as early as possible. This reduces the number of tuples entering expensive `Join` and `Sort` operators and may allow the scan itself to use an index.
- **Go Deeper:** One exception: pushing a very expensive user-defined function (UDF) below a selective join could actually run the UDF *more* times; optimisers track function cost (`COST` in PostgreSQL) to avoid pushing expensive predicates prematurely.
- **Likely Follow-Up:** Can you push a `WHERE` filter on the nullable side of a `LEFT OUTER JOIN` below the join? *Answer:* Pushing `WHERE right.col = 5` converts the `LEFT JOIN` into an `INNER JOIN` (since `NULL = 5` is false), which is valid; pushing `WHERE right.col IS NULL` below the join is **invalid**!
- **Common Trap:** Blindly pushing outer-join filters without checking `NULL` semantics.
</details>

<details>
<summary>7. [Advanced] What happens when a query joins 15+ tables in a CBO?</summary>

- **Concise Answer (2–5 sentences):** Exact dynamic programming scales exponentially ($O(3^N)$ for general trees, $O(N \cdot 2^N)$ for left-deep), making exhaustive search too slow beyond ~10–12 tables. When the table count exceeds a threshold (`geqo_threshold = 12` in PostgreSQL), the CBO switches to heuristic, greedy, or randomized/genetic algorithms (`GEQO`) to find a good plan in bounded planning time.
- **Go Deeper:** This is why auto-generated ORM queries with 20 joins can suddenly produce erratic plans if `geqo` picks different random seeds.
- **Likely Follow-Up:** How can you control join-order planning time vs. quality in PostgreSQL? *Answer:* Adjust `geqo_threshold`, `join_collapse_limit`, or `geqo_effort`.
- **Common Trap:** Assuming the optimiser always guarantees the mathematically global-optimal plan for 20-table joins.
</details>

<details>
<summary>8. [Advanced] Why do modern engines still struggle with optimal plans despite sophisticated CBOs?</summary>

- **Concise Answer (2–5 sentences):** The cost model is only as good as its **cardinality estimates** (row counts). Because of the independence assumption across columns, stale statistics, complex UDFs, and compounding errors across multi-way joins, cardinality estimates can be off by orders of magnitude—causing the CBO to pick a Nested Loop instead of a Hash Join.
- **Go Deeper:** Modern systems mitigate this with **Adaptive Query Execution (AQE)** (switching join algorithms mid-flight in Spark/SQL Server 2019+) and multi-column statistics (`CREATE STATISTICS`).
- **Likely Follow-Up:** Which matters more in practice: a super-accurate cost formula or accurate cardinality estimates? *Answer:* Accurate cardinality estimates—if row counts are off by 1,000x, no cost formula can save the plan.
- **Common Trap:** Blaming the cost constants (`cpu_tuple_cost`) when the real culprit is a 100x cardinality misestimate.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A table `events` has `10,000` pages and `1,000,000` rows. `seq_page_cost = 1.0`, `random_page_cost = 4.0`, `cpu_tuple_cost = 0.01`. Estimate the `Seq Scan` total cost.
   - **Solution:** $\text{Cost} = (10,000 \times 1.0) + (1,000,000 \times 0.01) = 10,000 + 10,000 = \mathbf{20,000}$.
2. **Problem:** Suppose a query joins 4 tables `A`, `B`, `C`, `D` using only inner joins. How many distinct **left-deep** join orders exist?
   - **Solution:** $4! = \mathbf{24}$ left-deep join orders.

## 14. Further Reading
- [PostgreSQL Documentation: Planner/Optimizer Internals](https://www.postgresql.org/docs/current/planner-optimizer.html)
- [Selinger et al. (1979): Access Path Selection in a Relational Database Management System (System R)](https://dl.acm.org/doi/10.1145/582095.582099)

---
**Navigation:** [Previous: The SQL Query Pipeline](./00-query-pipeline.md) | [Module Index](./README.md) | [Next: Join Algorithms](./02-join-algorithms.md)
