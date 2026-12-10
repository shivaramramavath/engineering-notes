# Statistics and Cardinality Estimation

> **Summary:** Cardinality estimation predicts how many rows each query operator will output using catalog statistics—histograms, Most Common Values, and distinct-value counts—because inaccurate row estimates are the #1 cause of bad query plans.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Cost-Based Optimisation](./01-cost-based-optimisation.md), [Reading EXPLAIN Plans](./03-reading-explain-plans-concept.md) |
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
**Cardinality Estimation** is the process by which a Cost-Based Optimiser predicts the number of rows (**cardinality**) surviving each filter, join, and aggregation step. It relies on **column and table statistics** collected asynchronously by `ANALYZE` (and stored in the system catalog, e.g., `pg_statistic` / `mysql.innodb_index_stats`):
- **Row & Page Counts ($N, P$):** Total tuples and pages in each table.
- **NDV (Number of Distinct Values):** Count of unique values in a column.
- **MCVs (Most Common Values):** Frequencies of the heaviest-hitters in skewed columns.
- **Histograms (Equi-Depth / Equi-Width):** Compact summaries of value distribution for range predicates (`<`, `>`, `BETWEEN`).
- **Null Fraction (`null_frac`):** Percentage of rows where the column is `NULL`.

## 2. Why It Exists
- **Every Optimiser Decision Depends on Row Counts:**
  - `Seq Scan` vs. `Index Scan` depends on selectivity.
  - `Nested Loop` vs. `Hash Join` depends on outer/inner row counts.
  - Which table is the **build** side of a `Hash Join` depends on which is smaller.
  - Memory allocation (`work_mem` / hash table sizing) depends on expected rows.
- **Error Compounding Across Joins:** If two base-table estimates are each off by 5x, a 3-way join estimate can be off by $5^3 = 125\times$ or more, causing catastrophic plan regressions.

## 3. Intuition & Analogy
Imagine a caterer estimating food for a wedding:
- You don't interview every guest individually (scanning the whole table at plan time would be too slow).
- Instead, you keep a **summary sheet** (statistics): "Total guests = 1,000; 10% vegetarian; ages grouped into 10 equal-sized brackets (equi-depth histogram); 80% live in the city (MCV)."
- **Trap (Independence Assumption):** If 50% of guests are under 30 and 20% are students, assuming independence predicts $0.5 \times 0.2 = 10\%$ are students under 30. In reality, almost *all* students are under 30 (~20%), so the independent estimate is off by 2x!

## 4. How It Works
```mermaid
flowchart LR
    T["Table Data"] -->|"ANALYZE (Random Page Sample)"| STAT["System Catalog Stats (NDV, MCVs, Equi-Depth Histogram)"]
    Q["SQL Predicate (WHERE a = 5 AND b > 10)"] --> EST["Selectivity Formulas"]
    STAT --> EST
    EST --> CARD["Estimated Rows = N * Selectivity"]
    CARD --> CBO["CBO Chooses Scan, Join Order & Join Algorithm"]
```

### Standard Selectivity Formulas ($s \in [0, 1]$, $\text{Rows} = N \times s$)
1. **Equality (`col = val`):**
   - If `val` is in **MCV list**: $s = \text{freq}(\text{val})$ directly!
   - Otherwise (uniformity assumption over non-MCV values):
     $$s = \frac{1 - \text{null\_frac} - \sum \text{MCV\_freqs}}{\text{NDV} - |\text{MCV}|}$$
   - Simplified uniform case (no MCVs/NULLs): $s = \frac{1}{\text{NDV}}$.
2. **Range (`col < val` or `col BETWEEN a AND b`):**
   - Sum frequencies of MCVs matching the range + interpolate across the **Equi-Depth Histogram** buckets (each bucket holds $\frac{1}{k}$ of non-MCV, non-null rows).
3. **Boolean Combinations (assuming column independence):**
   - `P1 AND P2`: $s_1 \times s_2$
   - `P1 OR P2`: $s_1 + s_2 - (s_1 \times s_2)$
   - `NOT P1`: $1 - s_1$
4. **Equijoin (`R.a = S.b`) — Containment Assumption:**
   $$|R \bowtie S| \approx \frac{|R| \times |S|}{\max(\text{NDV}(R.a), \text{NDV}(S.b))}$$

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Selectivity** | Fraction of rows ($0.0$ to $1.0$) satisfying a predicate. |
| **Cardinality** | Estimated (or actual) number of rows output by an operator ($\text{Cardinality} = N \times \text{Selectivity}$). |
| **NDV (Number of Distinct Values)** | Count of unique non-null values in a column (`n_distinct` in PostgreSQL). |
| **MCV (Most Common Values)** | List of the top-$k$ most frequent values and their exact frequencies, critical for skewed data. |
| **Equi-Depth (Height-Balanced) Histogram** | Divides sorted values into $k$ buckets each containing roughly the **same number of rows** (unlike equi-width, handles skew well). |
| **Independence Assumption** | Planner assumption that predicates on different columns are statistically independent ($P(A \land B) = P(A) \cdot P(B)$). |
| **Extended / Multi-Column Statistics** | Joint statistics (`CREATE STATISTICS` in PostgreSQL, column-group histograms in MySQL) capturing correlations across columns. |

## 6. Worked Example / Numerical
**Scenario:** Table `cars` has $N = 1,000,000$ rows, no `NULL`s:
- Column `make`: 10 distinct makes (`NDV = 10`, uniform: 10% each).
- Column `model`: 100 distinct models (`NDV = 100`, uniform: 1% each).
- Query: `SELECT * FROM cars WHERE make = 'Honda' AND model = 'Civic';`
1. **Default Planner (Independence Assumption):**
   - $s(\text{make='Honda'}) = 1/10 = 0.10$.
   - $s(\text{model='Civic'}) = 1/100 = 0.01$.
   - Combined selectivity = $0.10 \times 0.01 = 0.001$ → Estimated rows = $1,000,000 \times 0.001 = \mathbf{1,000}$ rows!
2. **Reality (Functional Dependency: `'Civic'` implies `'Honda'`):**
   - Every `'Civic'` is a `'Honda'`, so actual rows = $1,000,000 \times 0.01 = \mathbf{10,000}$ rows (**10x underestimate**!).
   - With **Extended Statistics** (`CREATE STATISTICS s1 (dependencies) ON make, model FROM cars;`), PostgreSQL learns `model -> make` and estimates **10,000** rows accurately.

**Join Example:** Join `orders` ($|R| = 500,000$, $\text{NDV}(\text{user\_id}) = 50,000$) with `users` ($|S| = 50,000$, $\text{NDV}(\text{id}) = 50,000$):
- Estimated join cardinality = $\frac{500,000 \times 50,000}{\max(50,000, 50,000)} = \mathbf{500,000}$ rows (every order matches 1 user).

## 7. Advantages, Disadvantages & Trade-Offs
- **Equi-Depth Histograms + MCVs:**
  - *Pro:* Compact (a few KB per column), fast to sample (`ANALYZE`), handles skewed data much better than equi-width histograms.
  - *Con:* Single-column stats miss cross-column correlations; sampling misses rare values unless `default_statistics_target` is raised.
- **Extended / Multi-Column Statistics:**
  - *Pro:* Fixes independence-assumption errors on correlated columns (`city` + `state`, `make` + `model`).
  - *Con:* Increases `ANALYZE` time and catalog size; must be explicitly created by the DBA/developer in PostgreSQL.

## 8. Comparison Table
| Histogram / Stat Type | Bucket Rule | Handles Skew? | Captures Correlation? | Best For |
| :--- | :--- | :---: | :---: | :--- |
| **Uniformity ($1/\text{NDV}$)** | No buckets | Poor | No | Uniformly distributed keys |
| **Equi-Width Histogram** | Equal value-range width per bucket | Poor (some buckets nearly empty) | No | Uniform numeric ranges |
| **Equi-Depth Histogram** | Equal row count per bucket | **Good** | No | Skewed ranges (`created_at`, `price`) |
| **MCV List** | Top-$k$ most frequent values | **Excellent** | No | Skewed categoricals (`status`, `country`) |
| **Extended Stats (MCV / Dependencies)** | Joint distribution across 2+ cols | **Excellent** | **Yes** | Correlated columns (`city`, `zip`) |

## 9. Real-World Usage
- **PostgreSQL:** `ANALYZE` (and autovacuum auto-analyze) samples ~30,000 rows by default (`default_statistics_target = 100` buckets/MCVs) into `pg_statistic` (readable via `pg_stats`). Supports `CREATE STATISTICS` for functional dependencies, joint `ndistinct`, and joint `mcv`.
- **MySQL 8.0+:** InnoDB maintains persistent index stats (`innodb_stats_persistent = ON`); `ANALYZE TABLE col UPDATE HISTOGRAM` builds singleton/equi-height histograms for non-indexed columns.
- **HyperLogLog (HLL):** Used by modern analytical engines (Redshift, BigQuery, DuckDB) to estimate NDV in a single streaming pass using tiny fixed memory.

## 10. Common Misconceptions
- *"PostgreSQL updates column statistics on every `INSERT` or `UPDATE`."* — False! Exact row-by-row updates would kill write throughput. `ANALYZE` (or autovacuum auto-analyze after ~10% + 50 rows change) refreshes stats asynchronously.
- *"If a table is bulk-loaded, the planner immediately knows its distribution."* — False! Right after a huge `COPY` / bulk load (or `TRUNCATE` + reload), run `ANALYZE` manually so the planner doesn't use stale zero-row stats.
- *"Histograms capture correlations between two columns."* — False; standard histograms are 1-dimensional per column.

## 11. Quick Revision
- **Cardinality** = $N \times \text{Selectivity}$; bad cardinality estimates are the #1 cause of bad query plans.
- Engines store **NDV**, **MCVs** (skewed categoricals), and **Equi-Depth Histograms** (skewed ranges).
- The **Independence Assumption** ($s_1 \times s_2$) underestimates correlated `AND` predicates (`make='Honda' AND model='Civic'`).
- Fix correlation errors with **Extended Statistics** (`CREATE STATISTICS`); fix stale stats with **`ANALYZE`**.
- **Parameter sniffing** occurs when a cached plan is compiled for a rare value and reused for a common value (or vice versa).
- **1-Minute Spoken Interview Answer:** "Cardinality estimation predicts how many rows survive each filter and join so the cost-based optimiser can pick the right scan and join algorithm. Databases collect table statistics asynchronously via `ANALYZE`—tracking total rows, distinct values (NDV), Most Common Values for skewed categoricals, and equi-depth histograms for ranges. The biggest pitfalls are stale statistics after bulk loads and the independence assumption, which multiplies single-column selectivities and severely underestimates correlated `AND` predicates—solved using multi-column extended statistics."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why are cardinality estimates more important than exact cost constants (`cpu_tuple_cost`)?</summary>

- **Concise Answer (2–5 sentences):** Cost constants only vary by 2x–4x, whereas a bad cardinality estimate can be off by 1,000x or 10,000x. If the planner thinks a filter returns 5 rows when it actually returns 500,000, it will pick a Nested Loop Join instead of a Hash Join—making the query thousands of times slower regardless of cost constants.
- **Go Deeper:** Errors compound exponentially across multi-way joins.
- **Likely Follow-Up:** How do you check for cardinality misestimates? *Answer:* Run `EXPLAIN ANALYZE` and compare `rows=...` (estimated) with `actual ... rows=...`.
- **Common Trap:** Tweaking `random_page_cost` before checking if `ANALYZE` stats are even up to date.
</details>

<details>
<summary>2. [Basic] Why do databases prefer Equi-Depth histograms over Equi-Width histograms?</summary>

- **Concise Answer (2–5 sentences):** An **Equi-Width** histogram divides the min-to-max value range into equal intervals; on skewed data (e.g., most prices between $10–$50 and one outlier at $100,000), almost all rows land in one bucket, giving poor resolution. An **Equi-Depth** (height-balanced) histogram places an equal number of rows in each bucket, concentrating bucket boundaries where the data is densest.
- **Go Deeper:** Equi-depth histograms bound the maximum estimation error within any single bucket to $\le 1/k$ of the table.
- **Likely Follow-Up:** What about extreme spikes on a single value? *Answer:* Engines pair the equi-depth histogram with an **MCV (Most Common Values)** list so exact frequencies of heavy hitters are tracked separately.
- **Common Trap:** Confusing equi-width (equal key range) with equi-depth (equal row count).
</details>

<details>
<summary>3. [Intermediate] How does the Independence Assumption break on correlated columns, and how do you fix it?</summary>

- **Concise Answer (2–5 sentences):** When a query filters `WHERE city = 'Austin' AND state = 'TX'`, a single-column planner multiplies the two selectivities ($s_{\text{city}} \times s_{\text{state}}$), severely underestimating the true row count because `'Austin'` already implies `'TX'`. In PostgreSQL, you fix this by creating **extended statistics** (`CREATE STATISTICS ... ON city, state FROM ...`) and running `ANALYZE`.
- **Go Deeper:** Extended statistics support functional dependencies (`dependencies`), multi-column distinct counts (`ndistinct`—great for `GROUP BY a, b`), and joint MCV lists (`mcv`).
- **Likely Follow-Up:** What if the correlation is in an expression like `WHERE price * qty > 1000`? *Answer:* Create an expression index (which also gets its own statistics collected during `ANALYZE`!).
- **Common Trap:** Thinking increasing `default_statistics_target` on single columns fixes cross-column correlation—it doesn't!
</details>

<details>
<summary>4. [Intermediate] Why is it critical to run `ANALYZE` immediately after a bulk load (`COPY` / `INSERT INTO ... SELECT`)?</summary>

- **Concise Answer (2–5 sentences):** `ANALYZE` runs asynchronously via autovacuum only after a threshold of row changes is crossed and the background worker wakes up. Right after a bulk load, the catalog may still show `0` rows (or old statistics), causing the planner to pick `Nested Loop` joins on millions of rows until autovacuum catches up.
- **Go Deeper:** Note that `TRUNCATE` + bulk `INSERT` or creating a brand-new partition also leaves zero/stale stats initially.
- **Likely Follow-Up:** Does `VACUUM` update planner statistics? *Answer:* Plain `VACUUM` only updates table row/page counts (`reltuples`/`relpages`) roughly; **`VACUUM ANALYZE`** (or `ANALYZE`) is needed to rebuild column histograms and MCVs.
- **Common Trap:** Assuming `VACUUM` alone updates column histograms.
</details>

<details>
<summary>5. [Intermediate] What is "parameter sniffing" (bind variable peeking), and how does it hurt performance?</summary>

- **Concise Answer (2–5 sentences):** When a parameterized query (`WHERE tenant_id = $1`) is prepared and cached, the optimiser may compile a plan based on the *first* parameter value (say, a tiny tenant with 5 rows → `Nested Loop`). If that cached plan is later reused for a huge tenant with 5,000,000 rows, the `Nested Loop` becomes disastrously slow.
- **Go Deeper:** PostgreSQL mitigates this by running custom plans for the first 5 executions and only switching to a generic plan if its estimated cost is no worse than the average custom plan (`plan_cache_mode` can also force `force_custom_plan` or `force_generic_plan`).
- **Likely Follow-Up:** How does `force_custom_plan` solve parameter sniffing? *Answer:* It re-plans with the actual bind value on every execution, trading a tiny planning CPU cost for optimal skew-aware plans.
- **Common Trap:** Thinking prepared statements are *always* faster than ad-hoc queries on heavily skewed columns.
</details>

<details>
<summary>6. [Intermediate] How does a DBMS estimate the size of an equijoin $R \bowtie_{R.a = S.b} S$?</summary>

- **Concise Answer (2–5 sentences):** Assuming containment of value sets and uniform distribution, each tuple in $R$ matches roughly $|S| / \text{NDV}(S.b)$ tuples in $S$ (if $\text{NDV}(R.a) \le \text{NDV}(S.b)$), yielding $\frac{|R| \times |S|}{\max(\text{NDV}(R.a), \text{NDV}(S.b))}$.
- **Go Deeper:** For a foreign-key join where $S.b$ is a primary key ($\text{NDV}(S.b) = |S|$), the formula simplifies cleanly to $|R|$ (each row in $R$ matches at most 1 row in $S$).
- **Likely Follow-Up:** What if both $R$ and $S$ have MCV lists? *Answer:* Modern planners compute exact matches across overlapping MCVs first, then apply the $\max(\text{NDV})$ formula to the remaining non-MCV portions.
- **Common Trap:** Using $\min(\text{NDV})$ instead of $\max(\text{NDV})$ in the denominator (which would overestimate matches).
</details>

<details>
<summary>7. [Advanced] Why do non-SARGable predicates like `WHERE YEAR(created_at) = 2026` hurt cardinality estimation as well as index usage?</summary>

- **Concise Answer (2–5 sentences):** The planner only maintains histograms and MCVs on raw columns (or indexed expressions), not arbitrary function calls like `YEAR(created_at)`. Without expression stats, the planner falls back to a hard-coded magic-number selectivity guess (e.g., `0.005` or `0.1`), which can be wildly wrong—in addition to preventing B+ tree range lookups.
- **Go Deeper:** Rewriting it as a SARGable range (`created_at >= '2026-01-01' AND created_at < '2027-01-01'`) lets the planner both use the B+ tree index *and* read exact bucket counts from `created_at`'s histogram!
- **Likely Follow-Up:** What if you *must* query `LOWER(email) = $1`? *Answer:* Create an expression index `CREATE INDEX ON users (LOWER(email))`; `ANALYZE` will automatically collect statistics on `LOWER(email)`.
- **Common Trap:** Thinking `YEAR(col)` only breaks indexes without affecting row-count estimates.
</details>

<details>
<summary>8. [Advanced] What is Adaptive Query Execution (AQE), and how does it address cardinality estimation limits?</summary>

- **Concise Answer (2–5 sentences):** Because static compile-time estimates inevitably fail on complex multi-way joins or skewed intermediates, **Adaptive Query Execution** collects actual row counts *at runtime* between pipeline stages (e.g., after a `Hash` build or `Shuffle`) and dynamically switches join algorithms (e.g., Broadcast/Hash ↔ Sort-Merge) or adjusts partition counts mid-query.
- **Go Deeper:** SQL Server (2019+ Intelligent Query Processing), Oracle (Adaptive Plans), and Apache Spark 3.x+ all use AQE to recover from bad compile-time cardinality estimates.
- **Likely Follow-Up:** Does PostgreSQL have full runtime AQE today? *Answer:* Standard PostgreSQL uses static compile-time planning (relying on `ANALYZE` and extended stats), though research and extensions continue to explore adaptive feedback.
- **Common Trap:** Assuming all RDBMSs can change a join algorithm mid-execution.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Table `orders` has $N = 200,000$ rows, `null_frac = 0.05` on `status`, and MCVs: `'DELIVERED'` (`0.70`), `'PENDING'` (`0.15`). `NDV(status) = 5` total. Estimate the rows returned by `WHERE status = 'RETURNED'` (not in MCV list).
   - **Solution:** Remaining non-null, non-MCV fraction = $1 - 0.05 - (0.70 + 0.15) = 0.10$. Remaining distinct non-MCV values = $5 - 2 = 3$. Selectivity = $0.10 / 3 \approx 0.0333$. Estimated rows = $200,000 \times 0.0333 \approx \mathbf{6,667}$ rows.
2. **Problem:** Join `events` ($10,000,000$ rows, $\text{NDV}(\text{org\_id}) = 1,000$) with `orgs` ($1,000$ rows, $\text{NDV}(\text{id}) = 1,000$) on `events.org_id = orgs.id`. Estimate the join cardinality.
   - **Solution:** $\frac{10,000,000 \times 1,000}{\max(1,000, 1,000)} = \mathbf{10,000,000}$ rows.

## 14. Further Reading
- [PostgreSQL Documentation: Row Estimation Examples & Statistics](https://www.postgresql.org/docs/current/row-estimation-examples.html)
- [PostgreSQL Documentation: Multivariate Statistics (`CREATE STATISTICS`)](https://www.postgresql.org/docs/current/planner-stats.html)
- [Leis et al. (2015): How Good Are Query Optimizers, Really? (VLDB)](https://dl.acm.org/doi/10.14778/2850583.2850594)

---
**Navigation:** [Previous: Reading EXPLAIN Plans](./03-reading-explain-plans-concept.md) | [Module Index](./README.md) | Next: —
