# OLTP vs. OLAP & Data Warehousing (Row vs. Columnar, Star/Snowflake, ETL/ELT)

> **Summary:** OLTP databases optimize for high-concurrency, low-latency row-level transactions, whereas OLAP data warehouses optimize for scanning and aggregating billions of historical records using columnar storage, compression, and Star/Snowflake schemas.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [SQL vs NoSQL Decision](./07-sql-vs-nosql-decision.md), [Module 03: Normalisation & Denormalisation](../03-normalisation/README.md) |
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

Database workloads split into two fundamentally different categories:
- **OLTP (Online Transaction Processing):** Powers live user-facing applications (checkout, banking, user profiles). Runs thousands of short, indexed, single-row or few-row reads/writes (`INSERT`, `UPDATE`, `SELECT ... WHERE id = ?`) per second with strict ACID guarantees.
- **OLAP (Online Analytical Processing) & Data Warehousing:** Powers business intelligence, dashboards, and ML feature pipelines. Runs complex, read-heavy aggregations (`SUM`, `COUNT`, `GROUP BY`) over billions of historical rows across a few columns.

---

## 2. Why It Exists

Running heavy analytical queries (`SELECT region, SUM(revenue) FROM orders GROUP BY region` over 5 years of data) directly on a production OLTP database causes two disasters:
1. **Resource Contention (Buffer Pool Thrashing):** Full-table analytical scans evict hot OLTP index/row pages from RAM and saturate disk I/O and CPU, spiking checkout latency for live users.
2. **Wrong Physical Storage Layout:** OLTP stores data **row-by-row** (great for fetching a whole user record, terrible for summing 2 columns out of 50), whereas OLAP stores data **column-by-column** (skipping the other 48 columns completely).

---

## 3. Intuition & Analogy

- **OLTP (Row-Oriented) is a Restaurant Order Ticket:** Each ticket (row) keeps Customer Name, Table #, Dish, Price, and Time together so the chef and cashier can read or update *one entire order* instantly.
- **OLAP (Columnar) is an Accountant's Columnar Ledger:** To calculate total daily revenue, the accountant doesn't want to flip through 10,000 paper tickets reading customer names and allergies—they want a single sheet listing *only* the Price column from top to bottom.

---

## 4. How It Works

### 4.1 Row-Oriented vs. Columnar Storage
Suppose a table has 4 columns (`id, date, country, amount`):
- **Row Store (PostgreSQL, MySQL):** Disk blocks store `[1, 2026-01-01, US, 50] [2, 2026-01-01, IN, 30] ...`. Reading `SUM(amount)` must load all 4 columns from disk into memory.
- **Columnar Store (Snowflake, ClickHouse, Parquet, BigQuery):** Disk blocks store each column separately: `amount: [50, 30, ...]`, `country: [US, IN, ...]`.
  - **Column Pruning:** `SELECT SUM(amount) WHERE country = 'US'` reads *only* `country` and `amount` blocks—skipping 90%+ of columns!
  - **Compression & Vectorization:** Identical/low-cardinality values in a column (`US, US, US, IN, IN`) compress dramatically via **Run-Length Encoding (RLE)** and **Dictionary Encoding**, and CPUs process contiguous arrays using **SIMD** vectorized instructions.

### 4.2 Data Warehouse Schemas: Star vs. Snowflake
OLAP warehouses organize data around **Fact Tables** (immutable measurements/events like `sales_amount`, `quantity`, with foreign keys to dimensions) and **Dimension Tables** (descriptive attributes like `dim_customer`, `dim_product`, `dim_date`):
- **Star Schema:** Central Fact table joined directly to **denormalized** Dimension tables (1 join hop). Fast, simple SQL, slightly more storage for repeated dimension attributes (e.g., `city` and `country` repeated in `dim_store`).
- **Snowflake Schema:** Dimension tables are **normalized** into sub-dimensions (e.g., `dim_product` $\to$ `dim_category` $\to$ `dim_department`). Saves minor dimension storage at the cost of extra joins.

```mermaid
flowchart LR
    subgraph ETL["ETL / ELT Pipeline"]
        OLTP[(OLTP DBs: Postgres / MySQL)] -->|CDC / Extract| STG[Data Lake / Staging]
        STG -->|Load + Transform - ELT| DW[(OLAP Warehouse: Snowflake / BigQuery)]
    end
    DW --> BI[BI Dashboards & Analytics]
```

### 4.3 ETL vs. ELT
- **ETL (Extract, Transform, Load):** Extract from OLTP $\to$ transform/clean on a separate Spark/compute cluster $\to$ load into warehouse. Historically used when warehouse storage/compute was expensive.
- **ELT (Extract, Load, Transform):** Extract raw data $\to$ load directly into cloud warehouse / lakehouse (Snowflake, BigQuery, Databricks) $\to$ transform in-place using SQL/dbt. Standard today because cloud warehouses separate storage from elastic compute.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **OLTP** | Online Transaction Processing: high-concurrency, low-latency, short row-level transactions. |
| **OLAP** | Online Analytical Processing: low-concurrency, high-throughput aggregations over massive historical datasets. |
| **Columnar Storage** | Physical layout storing each column's values contiguously on disk (e.g., Parquet, ORC, ClickHouse). |
| **Fact Table** | Central OLAP table storing quantitative metrics/events (e.g., `order_amount`) and dimension keys. |
| **Dimension Table** | Descriptive context table (e.g., `dim_customer`, `dim_date`) used for filtering and grouping facts. |
| **Star Schema** | Fact table surrounded by denormalized dimension tables (preferred for BI query speed). |
| **Snowflake Schema** | Star schema variant where dimension tables are normalized into hierarchical sub-tables. |
| **Data Lake vs. Lakehouse** | Raw object-store files (S3 + Parquet) vs. Data Lake + ACID metadata layer (Delta Lake, Apache Iceberg). |

---

## 6. Worked Example / Numerical

### Problem: I/O Savings of Columnar Storage vs. Row Storage
An `orders` table has **$100\text{ million}$ rows** and **50 columns**, averaging **$400\text{ bytes/row}$** uncompressed. You run:
```sql
SELECT country, SUM(amount)
FROM orders
GROUP BY country;
```
Assume `country` (dictionary-encoded: 1 byte/row) and `amount` (8 bytes/row) are the only 2 columns needed.

1. **Row Store (e.g., PostgreSQL without covering index):**
   - Must read all 50 columns for all 100M rows:
   - $\text{Data read} = 100,000,000 \times 400\text{ B} = \mathbf{40\text{ GB}}$.
2. **Columnar Store (e.g., ClickHouse / Parquet):**
   - Reads only `country` (1 B/row, compressed ~3× via RLE $\approx 0.33\text{ B/row}$) + `amount` (8 B/row, compressed ~2× $\approx 4\text{ B/row}$) = $\approx 4.33\text{ B/row}$.
   - $\text{Data read} = 100,000,000 \times 4.33\text{ B} \approx \mathbf{0.433\text{ GB}}$.
3. **Result:** Columnar storage reads **~92× less data from disk**, turning a multi-minute disk scan into a sub-second vectorized query!

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Row-Oriented OLTP:**
  - *Pros:* Fast single-row `INSERT`/`UPDATE`/`DELETE` (only 1 page modified); strict ACID & foreign keys.
  - *Cons:* Slow full-table analytical scans; poor compression across heterogeneous column types in a row.
- **Columnar OLAP:**
  - *Pros:* Orders-of-magnitude faster aggregations via column pruning, high compression (RLE/dictionary), and SIMD vectorization.
  - *Cons:* **Terrible at single-row `UPDATE`/`DELETE`** (updating 1 row requires touching 50 separate column files/blocks), so OLAP warehouses batch-append immutable partitions rather than handling OLTP point updates.

---

## 8. Comparison Table

| Dimension | OLTP | OLAP / Data Warehouse |
| :--- | :--- | :--- |
| **Primary Users** | End users, checkout/API services | Data analysts, BI dashboards, data scientists |
| **Workload Pattern** | Many short reads/writes (`WHERE id = ?`) | Few complex scans & aggregations (`GROUP BY`) |
| **Data Scope** | Current operational state (hot working set) | Historical multi-year archives (terabytes–petabytes) |
| **Storage Layout** | Row-oriented (B+ tree / heap) | Columnar (Parquet, Snowflake, ClickHouse) |
| **Schema Design** | 3NF / BCNF (reduce redundancy & write anomalies) | Star / Snowflake Schema (optimize read/join speed) |
| **Latency Target** | Milliseconds (1–20 ms) | Seconds to minutes |
| **Examples** | PostgreSQL, MySQL, Oracle, CockroachDB | Snowflake, BigQuery, Redshift, ClickHouse, DuckDB |

---

## 9. Real-World Usage

- **Classic Pipeline:** Application writes to **PostgreSQL (OLTP)** $\to$ **Debezium CDC / Fivetran** extracts changes to **S3 / Snowflake (OLAP)** $\to$ **dbt** runs SQL ELT transforms into **Star Schema** marts $\to$ **Looker / Tableau** queries the marts.
- **Modern Lakehouse (Apache Iceberg / Delta Lake):** Combines cheap S3 Parquet storage with an ACID transaction log so engines like Spark, Trino, and Snowflake can query the same open files without vendor lock-in.
- **HTAP (Hybrid Transactional/Analytical Processing):** Engines like TiDB (TiKV row + TiFlash columnar) or AlloyDB maintain real-time columnar replicas alongside row-based OLTP to run fresh analytics without an ETL lag.

---

## 10. Common Misconceptions

1. **"You can just add indexes to PostgreSQL and use it as your Data Warehouse forever."**
   - *Reality:* Indexes speed up selective point/range queries (`WHERE user_id = 42`), not full-table aggregations (`GROUP BY country` over 500M rows). Also, analytical scans thrash the OLTP buffer pool and hurt live user latency.
2. **"Normalization (3NF) is always best for Data Warehouses too."**
   - *Reality:* OLTP normalizes to 3NF to prevent update anomalies; OLAP warehouses are append-only/batch-loaded, so **Star Schemas** intentionally denormalize dimensions to minimize join depth and maximize BI query speed.
3. **"Columnar databases are fast at `SELECT *` single-row lookups."**
   - *Reality:* Fetching all 50 columns for 1 row in a columnar store requires stitching together 50 separate column blocks—row stores are much faster for `SELECT * WHERE id = 123`.

---

## 11. Quick Revision

- **OLTP:** Row-oriented, 3NF, high concurrency, millisecond point reads/writes, strict ACID.
- **OLAP:** Columnar, Star/Snowflake schema, low concurrency, billion-row aggregations, batch/streaming append.
- **Why columnar wins at analytics:** Column pruning + RLE/dictionary compression + SIMD vectorized execution.
- **Star vs. Snowflake:** Star = denormalized dimensions (1 hop, faster); Snowflake = normalized dimensions (more joins, slightly less dimension space).
- **ETL vs. ELT:** Transform *before* load (ETL) vs. load raw and transform *inside* the cloud warehouse with SQL/dbt (ELT).
- **1-Minute Spoken Interview Answer:** "OLTP and OLAP solve opposite database workloads. OLTP systems like PostgreSQL use row-oriented storage and 3NF normalization to handle thousands of concurrent, millisecond-latency point reads and writes with strict ACID guarantees. OLAP data warehouses like Snowflake, BigQuery, and ClickHouse use columnar storage and Star schemas to scan and aggregate billions of historical rows across just a few columns—achieving massive speedups via column pruning, run-length compression, and vectorized execution. Because analytical scans thrash OLTP caches and columnar stores are bad at single-row updates, teams separate them using CDC or ELT pipelines."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the key differences between OLTP and OLAP databases?</summary>

- **Concise Answer (2–5 sentences):** OLTP databases serve live application traffic with high-concurrency, millisecond-latency, single-row reads and writes using row-oriented storage and normalized (3NF) schemas. OLAP databases serve BI and analytics with low-concurrency, multi-second aggregations over billions of historical rows using columnar storage and denormalized Star/Snowflake schemas. Separating them prevents heavy analytical scans from degrading live user latency.
- **Go Deeper:** OLTP optimizes for **write/update correctness and point-lookup speed**; OLAP optimizes for **sequential scan bandwidth and compression**.
- **Likely Follow-Up:** *What happens if you run heavy BI dashboards directly on your production OLTP primary?* — Buffer pool eviction, CPU/I/O saturation, and lock contention that slow down or time out live user requests.
- **Common Trap:** Thinking a read replica alone turns PostgreSQL into a true OLAP engine—a replica still uses row-oriented storage, so 50-column wide-table aggregations remain I/O-bound.
</details>

<details>
<summary>2. [Basic] Why is columnar storage faster than row storage for analytical queries?</summary>

- **Concise Answer (2–5 sentences):** Analytical queries typically read only 2–5 columns out of dozens across millions of rows. Columnar storage stores each column contiguously on disk, so the engine reads *only* the requested columns (**column pruning**), compresses homogeneous values aggressively (using RLE and dictionary encoding), and processes tight arrays in CPU cache using **SIMD** vectorized instructions.
- **Go Deeper:** Because values in one column share the same data type and often repeat (e.g., `country`, `status`, `date`), compression ratios of 5×–10× are common, directly cutting disk and memory bandwidth.
- **Likely Follow-Up:** *When is row storage faster than columnar storage?* — For OLTP point lookups (`SELECT * FROM users WHERE id = 42`) and single-row `INSERT`/`UPDATE`s, where all columns of one row sit in a single disk page.
- **Common Trap:** Confusing OLAP columnar storage (e.g., Parquet/ClickHouse) with Cassandra's "wide-column" row-key-partitioned model.
</details>

<details>
<summary>3. [Basic] Compare Star Schema vs. Snowflake Schema in data warehousing.</summary>

- **Concise Answer (2–5 sentences):** In a **Star Schema**, a central Fact table connects directly to denormalized Dimension tables (1 join hop), making BI queries simpler and faster. In a **Snowflake Schema**, dimension tables are normalized into sub-dimensions (e.g., `product` $\to$ `subcategory` $\to$ `category`), reducing dimension redundancy at the cost of deeper multi-hop joins.
- **Go Deeper:** Modern columnar warehouses heavily favor **Star Schemas** (or even One Big Table / OBT) because storage is cheap and fewer joins mean faster BI dashboards.
- **Likely Follow-Up:** *Why isn't denormalization in a Star Schema dangerous like in OLTP?* — Dimension tables are small and updated via controlled batch/ELT jobs, not concurrent user transactions, so update anomalies don't arise.
- **Common Trap:** Calling Fact tables "denormalized" and Dimension tables "normalized" without mentioning that *both* Star and Snowflake separate Facts from Dimensions.
</details>

<details>
<summary>4. [Intermediate] Explain ETL vs. ELT and why ELT dominates modern cloud data stacks.</summary>

- **Concise Answer (2–5 sentences):** **ETL** (Extract, Transform, Load) transforms and cleans data on an external compute cluster *before* loading it into the warehouse. **ELT** (Extract, Load, Transform) loads raw data directly into the cloud warehouse or lakehouse first, then transforms it in-place using SQL tools like dbt. ELT dominates today because cloud warehouses (Snowflake, BigQuery) offer cheap object storage and elastic SQL compute, letting teams keep raw history and re-run transformations whenever business logic changes.
- **Go Deeper:** Keeping raw data in the staging/bronze layer means if a transformation bug is discovered months later, you can fix the SQL and backfill without re-extracting from source OLTP systems.
- **Likely Follow-Up:** *When do you still need ETL (pre-load transformation)?* — For **PII redaction / compliance** (masking SSNs or credit cards *before* raw data ever lands in an analytics warehouse) or filtering out massive noisy payloads at the edge.
- **Common Trap:** Thinking ELT means "no data modeling"—ELT still builds clean Star schemas, just *inside* the warehouse.
</details>

<details>
<summary>5. [Intermediate] Why are single-row `UPDATE` and `DELETE` operations slow in OLAP columnar databases?</summary>

- **Concise Answer (2–5 sentences):** In a columnar store, a single logical row's columns are scattered across dozens of separate compressed column files/blocks. Updating one row requires finding and rewriting compressed blocks across multiple column files (often immutable Parquet/column segments), which destroys sequential write performance. Therefore, OLAP systems batch writes into large micro-batches or append-only partitions and handle updates via periodic background merges or partition replacements.
- **Go Deeper:** ClickHouse uses `ReplacingMergeTree` or asynchronous `ALTER TABLE ... UPDATE` mutations; Snowflake uses copy-on-write micro-partitions.
- **Likely Follow-Up:** *How do you handle slowly changing attributes (e.g., a customer moves cities) in a data warehouse?* — Using **Slowly Changing Dimensions (SCD Type 2)**: append a new dimension row with `valid_from` and `valid_to` timestamps rather than mutating historical facts.
- **Common Trap:** Using Snowflake or BigQuery as a backing store for user-facing `UPDATE` APIs.
</details>

<details>
<summary>6. [Intermediate] What is a Data Lakehouse (e.g., Apache Iceberg / Delta Lake), and what problem does it solve?</summary>

- **Concise Answer (2–5 sentences):** A Data Lake (raw Parquet/JSON files on S3) is cheap and open but lacks ACID transactions, schema enforcement, and safe concurrent reads/writes; a traditional Data Warehouse has ACID and great SQL speed but locks data inside proprietary storage. A **Data Lakehouse** adds a transactional metadata log (Iceberg, Delta Lake, Hudi) on top of open Parquet files in S3, giving ACID transactions, time-travel queries, and schema evolution while letting multiple engines (Spark, Trino, DuckDB, Snowflake) read the same data.
- **Go Deeper:** Without a lakehouse table format, reading a Spark job's output directory mid-write in S3 exposes half-written files (dirty reads).
- **Likely Follow-Up:** *What does "time travel" mean in a Lakehouse?* — Querying a table `AS OF TIMESTAMP` or snapshot ID using the immutable metadata log and retained Parquet snapshots.
- **Common Trap:** Thinking a Data Lakehouse eliminates the need for Star/medallion modeling (Bronze $\to$ Silver $\to$ Gold layers).
</details>

<details>
<summary>7. [Advanced] How do Run-Length Encoding (RLE) and Dictionary Encoding accelerate OLAP queries beyond just saving disk space?</summary>

- **Concise Answer (2–5 sentences):** Dictionary encoding maps repeated strings (like `'United States'`) to compact integers (`1`), and RLE compresses consecutive identical values (`[1, 1, 1, 1]` $\to$ `(1, count=4)`). Crucially, modern vectorized OLAP engines execute filters (`WHERE country = 1`) and aggregations **directly on the compressed codes/RLE runs** without decompressing strings back into memory, multiplying CPU cache efficiency and SIMD throughput.
- **Go Deeper:** Sorting a columnar table by low-cardinality filter columns (like `date` or `country`) maximizes RLE run lengths, turning 100M values into a few thousand runs.
- **Likely Follow-Up:** *What are "zone maps" / min-max skipping indexes in Snowflake/Parquet?* — Each micro-partition or row-group stores `(min, max)` per column; a query `WHERE date = '2026-05-01'` skips every block whose `[min, max]` doesn't contain that date without reading the block at all.
- **Common Trap:** Assuming compression *always* adds CPU decompression overhead on reads—in columnar OLAP, operating on compressed data is actually *faster* in CPU and memory bandwidth.
</details>

<details>
<summary>8. [Advanced] What is HTAP (Hybrid Transactional/Analytical Processing), and when is it worth using?</summary>

- **Concise Answer (2–5 sentences):** HTAP databases (e.g., TiDB, SingleStore, Google AlloyDB) aim to run both OLTP transactions and real-time OLAP analytics on the same platform by maintaining synchronized **row-store** replicas for OLTP and **columnar** replicas for OLAP in real time. It is worth using when you need sub-second analytical freshness on live operational data (e.g., real-time fraud scoring or live merchant dashboards) without building and operating a separate CDC + warehouse pipeline.
- **Go Deeper:** The trade-off is higher hardware cost and resource isolation complexity compared to keeping a dedicated cloud warehouse for heavy historical multi-year BI.
- **Likely Follow-Up:** *Why isn't HTAP replacing Snowflake/BigQuery for company-wide BI?* — Company-wide BI joins data from *many* sources (CRM, Stripe, app DBs, ad platforms), which still requires a central data warehouse.
- **Common Trap:** Assuming HTAP means running analytical scans directly on the OLTP row-store without a separate columnar engine/replica.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Designing a Star Schema
You are building a retail analytics warehouse tracking every item sold at checkout.
1. Define the **Fact Table** (`fact_sales`) and its grain (what one row represents), plus 3 **Dimension Tables**.
2. Should `store_city` and `store_country` be in `dim_store` (Star) or split into `dim_city` and `dim_country` (Snowflake)? Why?

<details>
<summary>Solution</summary>

1. **Grain:** One row per line-item in a customer receipt.
   - `fact_sales(sale_id, date_key, product_key, store_key, customer_key, quantity, unit_price, total_amount)`
   - **Dimensions:** `dim_date(date_key, full_date, month, quarter, year)`, `dim_product(product_key, name, category, brand)`, `dim_store(store_key, store_name, city, country)`.
2. Keep `city` and `country` inside **`dim_store` (Star Schema)**. Dimension tables are tiny compared to `fact_sales`, and avoiding extra joins makes BI queries faster and simpler.

</details>

### Problem 2: Columnar vs. Row Scan Estimation
A table has 200M rows and 40 equal-sized columns of 10 bytes each (400 B/row). A dashboard query reads 3 columns (`date`, `region`, `revenue`). Ignoring compression, how much data does a **Row Store** read vs. a **Columnar Store**?

<details>
<summary>Solution</summary>

- **Row Store:** $200\text{M} \times 400\text{ B} = \mathbf{80\text{ GB}}$.
- **Columnar Store:** $200\text{M} \times (3 \times 10\text{ B}) = 200\text{M} \times 30\text{ B} = \mathbf{6\text{ GB}}$ (13.3× reduction even *before* columnar compression!).

</details>

---

## 14. Further Reading
- [Martin Kleppmann — Designing Data-Intensive Applications, Chapter 3: Storage and Retrieval (OLTP vs OLAP)](https://dataintensive.net/)
- [Ralph Kimball — The Data Warehouse Toolkit (Dimensional Modeling)](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/)
- [Apache Parquet Documentation — File Format & Columnar Layout](https://parquet.apache.org/docs/file-format/)
- [ClickHouse Documentation — Column-Oriented vs Row-Oriented Databases](https://clickhouse.com/docs/en/concepts/why-clickhouse-is-so-fast)

---
**Navigation:** [Previous: SQL vs NoSQL Decision Framework](./07-sql-vs-nosql-decision.md) | [Module Index](./README.md) | Next: —
