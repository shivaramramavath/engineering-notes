# The SQL Query Pipeline

> **Summary:** A SQL query is declarative—specifying *what* data is wanted, not *how* to fetch it—so the DBMS translates SQL through parsing, binding, rewriting, cost-based optimisation, and physical execution to return results efficiently.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [SQL Essentials](../02-sql-essentials/README.md), [Storage & Indexing](../06-storage-and-indexing/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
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
The **Query Processing Pipeline** is the multi-stage compiler and runtime inside a DBMS that transforms a declarative SQL string into an executable physical operator tree and streams rows back to the client.

It consists of five main stages:
1. **Parser:** Lexes and parses SQL syntax into an **Abstract Syntax Tree (AST)**.
2. **Analyser / Binder:** Resolves table/column names and data types against the **system catalog** (metadata) and checks permissions, producing a **Query Tree** (logical algebra).
3. **Rewriter:** Expands views, applies rule-based simplifications (e.g., constant folding, predicate simplification).
4. **Planner / Optimiser:** Enumerates equivalent logical and physical execution plans, estimates their costs using statistics, and picks the cheapest **Physical Execution Plan**.
5. **Executor:** Runs the physical operator tree (via Volcano tuple-at-a-time iteration, vectorized batches, or JIT-compiled native code) against the storage engine and buffer pool.

## 2. Why It Exists
- **Physical Data Independence:** Application SQL does not break when you add an index, partition a table, or change storage layout—the optimiser automatically picks new physical plans.
- **Declarative Productivity:** Developers write *what* relationships to filter and join; the DBMS figures out *which* indexes, join orders, and algorithms (`Hash Join` vs. `Nested Loop`) minimize I/O and CPU.
- **Safety & Caching:** Separating parsing/binding from planning/execution enables **prepared statements** and **plan caching**, avoiding repeated compilation overhead for hot OLTP queries.

## 3. Intuition & Analogy
Ordering food at a restaurant:
- **SQL Query** = Your order ("I'd like a Margherita pizza, extra basil"). You don't specify which oven rack or which flour bin to use.
- **Parser & Binder** = The waiter checks that every item on your order is valid and actually exists on the menu (catalog).
- **Optimiser** = The head chef decides the fastest kitchen workflow (pre-heated stone oven vs. pan, dough batching) based on current kitchen load and ingredient stock (statistics).
- **Executor** = The line cooks passing ingredients step by step (`Scan` → `Filter` → `Join` → `Project`) until the dish reaches your table.

## 4. How It Works
```mermaid
flowchart LR
    SQL["SQL String"] --> P["1. Parser (Lex + Grammar -> AST)"]
    P --> B["2. Binder / Analyser (Catalog Lookup -> Query Tree)"]
    B --> R["3. Rewriter (Views, Constant Folding)"]
    R --> O["4. Optimiser (Logical -> Physical Plan)"]
    O --> E["5. Executor (Volcano / Vectorized / JIT)"]
    E --> RES["Result Tuples"]
```

### Stage-by-Stage Breakdown
1. **Parser:** Tokenizes keywords (`SELECT`, `FROM`), identifiers, and literals; checks grammar rules. Syntax errors (`SELEC *`) fail here before touching any table.
2. **Analyser / Binder:** Queries the system catalog (`pg_class`, `pg_attribute`, `information_schema`) to verify tables/columns exist, resolves ambiguous column names, checks types (`INT` vs `TEXT`), and checks user privileges.
3. **Rewriter:** Substitutes view definitions inline (view expansion), folds constants (`WHERE 1 + 1 = 2` → `TRUE`), and simplifies trivial predicates.
4. **Planner / Optimiser:** Converts the query tree into relational algebra ($\sigma, \pi, \bowtie$), applies equivalence transformations (e.g., predicate pushdown), and selects physical operators (`Index Scan`, `Hash Join`, `Sort`) using cost estimation.
5. **Executor Models:**
   - **Volcano (Iterator) Model:** Every operator implements `open()`, `next()`, and `close()`. The root operator pulls **1 tuple at a time** recursively from its children (pipelined, low memory, high virtual-call overhead).
   - **Vectorized (Batch) Model:** `next()` returns a batch of e.g. `1,024` or `2,048` tuples (columnar arrays), amortizing function-call overhead and enabling CPU SIMD instructions.
   - **Compiled (Codegen / JIT) Model:** Compiles the entire query plan into tight native machine loops (via LLVM) to eliminate virtual calls and keep tuples in CPU registers.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **AST (Abstract Syntax Tree)** | Structural tree representation of raw SQL syntax produced by the parser. |
| **System Catalog (Data Dictionary)** | Internal metadata tables storing schemas, column types, indexes, constraints, and statistics. |
| **Logical Plan** | Tree of relational algebra operators (e.g., Filter, Join, Project) specifying *what* operations occur without physical algorithms. |
| **Physical Plan** | Concrete execution tree specifying exact algorithms (`Index Scan`, `Hash Join`, `External Sort`) and access paths. |
| **Volcano (Iterator) Model** | Pull-based execution model where each operator exposes `open()`, `next()`, and `close()`, yielding one tuple per call. |
| **Materialization vs. Pipelining** | **Pipelining** passes tuples directly from one operator to the next in memory; **Materialization** buffers an operator's entire output (e.g., `Sort` or `Hash Build`) before passing rows upstream. |

## 6. Worked Example / Numerical
**Scenario:** Trace the query:
```sql
SELECT u.name, o.total
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE u.country = 'IN' AND o.total > 500;
```
1. **Parser:** Validates SQL grammar; builds AST with `SELECT`, `FROM`, `JOIN`, `WHERE`.
2. **Binder:** Confirms `users(id, name, country)` and `orders(user_id, total)` exist in catalog; verifies `'IN'` compares with `TEXT` and `500` compares with `NUMERIC/INT`.
3. **Optimiser (Logical → Physical):**
   - *Naive Logical:* `users × orders` → `Filter(u.id = o.user_id AND u.country='IN' AND o.total>500)` → `Project(name, total)`.
   - *Optimised Logical (Predicate Pushdown):* Push `u.country = 'IN'` below the join onto `users`, and `o.total > 500` onto `orders`.
   - *Physical Plan:* `Index Scan(users, idx_country='IN')` (say, 2,000 rows) → **Hash Join** (build hash table on filtered `users`) ← `Seq Scan + Filter(orders, total > 500)` → `Project(u.name, o.total)`.
4. **Executor (Volcano):** `Project.next()` calls `HashJoin.next()`. On the first call, `HashJoin` drains all 2,000 rows from `IndexScan(users)` into an in-memory hash table (pipeline breaker on build side), then streams matching rows from `orders` one tuple at a time.

## 7. Advantages, Disadvantages & Trade-Offs
- **Volcano (Tuple-at-a-Time):**
  - *Pro:* Simple, extensible, naturally supports `LIMIT N` (stops pulling immediately after $N$ rows), minimal memory footprint.
  - *Con:* Millions of virtual `next()` function calls per second cause poor CPU instruction-cache locality—slow for large OLAP scans.
- **Vectorized Execution:**
  - *Pro:* 10x–50x faster on analytical scans/aggregations via SIMD and cache locality.
  - *Con:* Slightly higher memory per operator (buffers a vector of ~1–2K values) and more complex operator implementation.
- **Prepared Statements (Plan Caching):**
  - *Pro:* Skips parsing, binding, and optimisation on repeated OLTP queries.
  - *Con:* A cached generic plan can be suboptimal for skewed parameters (parameter sniffing).

## 8. Comparison Table
| Execution Model | Granularity per `next()` | CPU / Cache Efficiency | `LIMIT` Short-Circuiting | Typical Workload | Examples |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Volcano (Iterator)** | 1 tuple | Low (virtual call overhead) | Excellent | OLTP | PostgreSQL, MySQL, SQLite |
| **Vectorized (Batch)** | 1,024–4,096 tuples | High (SIMD, tight loops) | Good (stops after batch) | OLAP / HTAP | DuckDB, ClickHouse, Snowflake |
| **Compiled (JIT / LLVM)** | Register-resident tuples | Very High (zero virtual calls) | Good | Mixed / Heavy Analytics | HyPer, PostgreSQL (JIT exprs), Spark Photon |

## 9. Real-World Usage
- **PostgreSQL:** Classic 5-stage pipeline (`raw_parser` → `parse_analyze` → `QueryRewrite` → `planner` → `Executor` using Volcano pull-based `ExecProcNode`, plus optional LLVM JIT for expression evaluation and tuple deforming on expensive queries).
- **MySQL:** Parses into `LEX` structure, resolves metadata, optimizes via cost-based planner, and executes via an iterator-based executor (modernized to Volcano-style `RowIterator` in MySQL 8.0+).
- **DuckDB:** Uses a vectorized execution engine (2,048-element vectors) over columnar storage, dramatically outperforming tuple-at-a-time engines on analytical aggregations.

## 10. Common Misconceptions
- *"SQL executes in the order it is written (`SELECT` first, then `FROM`, then `WHERE`)."* — **False!** Logical evaluation order is `FROM` / `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT`, and the physical optimiser may reorder joins and filters further as long as semantics remain identical.
- *"The parser checks if a table or column exists."* — **False.** The parser only checks **syntax** (grammar). The **Analyser / Binder** checks the system catalog for table/column existence and types.
- *"Every operator in a Volcano plan is pipelined."* — **False.** Blocking operators (**pipeline breakers**) like `Sort`, `Hash Join (build phase)`, and `Materialize` must consume all input from a child before yielding their first output row.

## 11. Quick Revision
- Pipeline stages: **Parser** (syntax → AST) → **Binder** (catalog/types → Query Tree) → **Rewriter** (views) → **Optimiser** (cost-based physical plan) → **Executor**.
- Logical SQL order (`FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`) explains why column aliases in `SELECT` aren't visible in `WHERE`.
- **Volcano model** pulls 1 tuple per `next()` (great for OLTP/`LIMIT`), while **Vectorized** and **JIT** models excel at OLAP.
- **Pipeline breakers** (`Sort`, `Hash Build`) must buffer input before producing output.
- **1-Minute Spoken Interview Answer:** "When a SQL query arrives, it passes through five stages: the Parser checks syntax and builds an AST; the Binder resolves table/column names and types against the system catalog; the Rewriter expands views and simplifies expressions; the Cost-Based Optimiser explores equivalent join orders and access paths to pick the lowest-cost physical plan; and finally the Executor runs that plan—typically using the pull-based Volcano iterator model in OLTP engines like PostgreSQL, or vectorized/JIT execution in analytical engines like DuckDB."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the five stages of SQL query processing?</summary>

- **Concise Answer (2–5 sentences):** (1) **Parsing** checks SQL syntax and builds an AST. (2) **Binding/Analysis** validates table/column names, types, and permissions against the system catalog. (3) **Rewriting** expands views and folds constants. (4) **Optimisation** chooses the lowest-cost physical execution plan. (5) **Execution** runs the physical operators and returns rows.
- **Go Deeper:** Prepared statements cache the parse/plan work across executions that only differ in parameter values.
- **Likely Follow-Up:** At which stage does `ERROR: column "foo" does not exist` happen? *Answer:* Binding/Analysis, not Parsing.
- **Common Trap:** Saying the Optimiser parses the SQL string directly.
</details>

<details>
<summary>2. [Basic] What is the logical execution order of a SQL query, and why does it matter?</summary>

- **Concise Answer (2–5 sentences):** Logically, SQL evaluates `FROM`/`JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT`. This explains why you cannot reference a `SELECT` column alias inside `WHERE` (because `WHERE` runs before `SELECT`), whereas you *can* reference it in `ORDER BY` (which runs after `SELECT`).
- **Go Deeper:** Note that the optimiser is free to change the *physical* order (e.g., pushing a filter into an index scan) as long as the logical result is identical.
- **Likely Follow-Up:** Why can't you put an aggregate like `COUNT(*) > 5` in `WHERE`? *Answer:* `WHERE` filters individual rows *before* `GROUP BY` forms groups; `HAVING` filters groups *after* `GROUP BY`.
- **Common Trap:** Confusing written clause order (`SELECT ... FROM ... WHERE`) with logical evaluation order.
</details>

<details>
<summary>3. [Intermediate] Explain the Volcano (Iterator) execution model and its pros/cons.</summary>

- **Concise Answer (2–5 sentences):** In the Volcano model, every physical operator (`SeqScan`, `Filter`, `HashJoin`, `Limit`) implements `open()`, `next()`, and `close()`. The top operator calls `next()` on its child, pulling one tuple at a time up the tree. It is simple, pipelines naturally, and short-circuits `LIMIT` immediately, but suffers high virtual-function-call overhead on millions of rows.
- **Go Deeper:** Because control flows top-down (pull) while data flows bottom-up, `LIMIT 10` stops calling `next()` after 10 rows without scanning the entire table (unless a pipeline breaker like `Sort` sits below it).
- **Likely Follow-Up:** How do modern OLAP engines fix Volcano's overhead? *Answer:* Vectorized execution (returning 1,024–4,096 tuples per `next()`) or LLVM JIT compilation.
- **Common Trap:** Thinking Volcano pushes tuples bottom-up; standard Volcano is **pull-based** (top-down `next()` calls).
</details>

<details>
<summary>4. [Intermediate] What is a "pipeline breaker" (blocking operator) in a query execution tree?</summary>

- **Concise Answer (2–5 sentences):** A pipeline breaker is a physical operator that cannot emit its first output tuple until it has consumed *all* input tuples from at least one child. Classic examples are `Sort`, `Hash Join` (the build side), and `Hash Aggregate`.
- **Go Deeper:** Pipeline breakers force materialization in memory (and spill to temporary disk files if `work_mem` is exceeded) and prevent `LIMIT` from short-circuiting the child below them.
- **Likely Follow-Up:** Is `Merge Join` a pipeline breaker? *Answer:* The merge step itself is pipelined (streaming two already-sorted inputs), *unless* it requires a `Sort` operator beneath it.
- **Common Trap:** Assuming `Hash Join` is a pipeline breaker on *both* inputs; only the **build** side is blocking—the **probe** side streams pipelined!
</details>

<details>
<summary>5. [Intermediate] How do prepared statements interact with the query pipeline?</summary>

- **Concise Answer (2–5 sentences):** Prepared statements (`PREPARE` / parameterized queries) parse and bind the SQL once, and can reuse the cached physical execution plan across repeated invocations with different parameter values. This eliminates CPU overhead in parsing and planning for high-QPS OLTP workloads and prevents SQL injection by separating code from data.
- **Go Deeper:** PostgreSQL generates custom plans for the first ~5 executions using actual parameter values, then switches to a cached generic plan only if its estimated cost is no worse than the average custom plan cost.
- **Likely Follow-Up:** When can plan caching hurt performance? *Answer:* When a column has skewed data (e.g., 99% `status = 'DONE'`, 1% `status = 'PENDING'`) and a generic plan locks in the wrong scan type ("parameter sniffing").
- **Common Trap:** Thinking prepared statements cache *query results*—they cache the **plan**, not the result rows.
</details>

<details>
<summary>6. [Intermediate] What happens during the Query Rewriter stage?</summary>

- **Concise Answer (2–5 sentences):** The Rewriter transforms the bound Query Tree before cost-based optimisation by expanding SQL views into their underlying subqueries, applying rule-based simplifications (like constant folding `1 + 2 -> 3`, removing redundant `WHERE TRUE`), and enforcing row-level security (RLS) predicates.
- **Go Deeper:** Because views are expanded here, predicates from the outer query can be pushed down inside the view's query tree by the optimiser.
- **Likely Follow-Up:** Does a Materialized View get expanded by the Rewriter? *Answer:* No—a materialized view is stored physically on disk like a table, so the planner reads its precomputed data directly.
- **Common Trap:** Confusing regular views (rewritten at query time) with materialized views (stored on disk).
</details>

<details>
<summary>7. [Advanced] Why does vectorized execution outperform Volcano tuple-at-a-time on analytical queries?</summary>

- **Concise Answer (2–5 sentences):** Vectorized execution processes arrays of ~1,024–2,048 column values per `next()` call instead of 1 row. This amortizes virtual function-call dispatch by 1,000x, keeps tight loops in CPU L1/L2 cache, avoids branch mispredictions, and allows compilers to auto-vectorize filters and aggregations using SIMD instructions (AVX2/NEON).
- **Go Deeper:** It pairs naturally with columnar storage formats (Parquet, DuckDB), where only referenced columns are loaded into vectors.
- **Likely Follow-Up:** Why don't all OLTP engines switch to vectorized execution? *Answer:* OLTP queries typically touch 1–10 rows via index lookups (`SELECT * FROM users WHERE id = 42`), where batching 1,024 rows adds overhead with zero benefit.
- **Common Trap:** Thinking vectorization reduces disk I/O; it primarily reduces **CPU** and memory-bandwidth overhead.
</details>

<details>
<summary>8. [Advanced] Explain push-based vs. pull-based query execution.</summary>

- **Concise Answer (2–5 sentences):** Pull-based (Volcano) execution calls `next()` top-down from root to leaves, which is easy to implement and great for `LIMIT`, but scatters control flow across operator boundaries. Push-based (data-centric, e.g., HyPer) drives execution bottom-up from scans into tightly fused compiled loops up to the next pipeline breaker, maximizing CPU register locality and code generation efficiency.
- **Go Deeper:** In push-based codegen, consecutive pipelined operators (`Scan` → `Filter` → `Project`) compile into a single `for` loop with zero intermediate tuple materialization.
- **Likely Follow-Up:** How does push-based execution handle `LIMIT 10`? *Answer:* The loop checks a counter and breaks early once 10 tuples are emitted.
- **Common Trap:** Confusing push-based execution with streaming/CDC pipelines outside the database.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A developer writes `SELECT id, price * 1.1 AS taxed FROM items WHERE taxed > 100;`. Which pipeline stage rejects this query and why?
   - **Solution:** The **Binder / Analyser** rejects it (`column "taxed" does not exist`) because logically `WHERE` is bound/evaluated *before* `SELECT` defines the alias `taxed`.
2. **Problem:** A query has `SELECT * FROM logs ORDER BY created_at DESC LIMIT 5;` and `logs` (10M rows) has **no index** on `created_at`. Can the Volcano executor stop after reading 5 rows?
   - **Solution:** **No.** Without an index, the executor must use a `Sort` operator (a pipeline breaker) on all 10M rows before `LIMIT 5` can emit the top 5 (though engines optimize this with a bounded Top-N heap sort of size 5 in memory instead of sorting all 10M rows).

## 14. Further Reading
- [PostgreSQL Documentation: Overview of PostgreSQL Internals (Query Pipeline)](https://www.postgresql.org/docs/current/overview.html)
- [Graefe (1994): Volcano—An Extensible and Parallel Query Evaluation System](https://dl.acm.org/doi/10.1109/69.273032)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Cost-Based Optimisation](./01-cost-based-optimisation.md)
