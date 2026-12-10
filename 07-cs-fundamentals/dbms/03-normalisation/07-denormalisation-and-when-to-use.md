# Denormalisation and When to Use It

> **Summary:** Denormalisation is the intentional introduction of controlled redundancy into a normalised schema—via pre-joined columns, summary aggregates, or materialised views—to eliminate expensive joins and improve read performance at the cost of extra write complexity.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [03: 1NF, 2NF, 3NF, and BCNF](./03-1nf-2nf-3nf-bcnf.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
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
**Denormalisation** is the deliberate relaxation of 3NF/BCNF rules by duplicating or pre-computing data across tables *after* a schema has been properly normalised. Unlike an accidentally unnormalised schema, denormalisation is a measured performance optimisation with explicit synchronisation mechanisms.

---

## 2. Why It Exists
- **Join overhead at scale:** In read-heavy workloads (e.g., 95% reads, 5% writes), joining 5–8 normalised tables on every request causes random disk I/O, CPU overhead, and tail-latency spikes.
- **Aggregation cost:** Computing `COUNT(*)` or `SUM(amount)` across millions of child rows on every page load is prohibitively slow without pre-computed summary columns.
- **Analytical / OLAP workloads:** Data warehouses intentionally use denormalised **Star** and **Snowflake** schemas so analytical scans read fewer tables.

---

## 3. Intuition & Analogy
Think of **normalisation** like storing every ingredient in separate labelled jars in a pantry (zero waste, easy to update one label), and **denormalisation** like keeping a pre-mixed spice blend on the stove:
- Cooking (reading) is **instant**—no opening 6 jars every time.
- Updating the recipe (writing) takes **extra care**—if you change the salt ratio, you must update both the master jar and the pre-mixed blend.

---

## 4. How It Works
Common denormalisation patterns:
1. **Pre-joined / Redundant Columns:** Copying `customer_name` or `unit_price` into `Orders` / `OrderItems` (note: copying `unit_price` at purchase time is actually *historically required* so past invoices don't change when catalog prices change!).
2. **Pre-computed Aggregates (Rollups):** Storing `comment_count` or `like_count` directly on the `Posts` table instead of running `COUNT(*)` on `Comments`.
3. **Materialised Views:** Database-managed cached query results refreshed periodically or incrementally.
4. **Wide Fact / Dimension Tables (OLAP):** Flattening `Product -> Subcategory -> Category` into a single `DimProduct` table.

```mermaid
flowchart LR
    N["Normalised 3NF Schema"] --> Q{"Read latency bottleneck measured?"}
    Q -- No --> K["Keep 3NF/BCNF"]
    Q -- Yes --> D["Apply targeted denormalisation"]
    D --> M1["Pre-computed counters / rollups"]
    D --> M2["Duplicated lookup attributes"]
    D --> M3["Materialised views"]
    M1 --> S["Sync via triggers, app transactions, or CDC"]
    M2 --> S
    M3 --> S
```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Denormalisation** | Intentional addition of redundant data to improve read performance. |
| **Materialised View** | A physically stored query result that is refreshed on schedule or on demand. |
| **Star Schema** | Analytical schema with one central Fact table joined to denormalised Dimension tables. |
| **Write Amplification** | Extra writes/updates required to keep redundant copies consistent. |
| **Eventual Consistency** | Allowing a short delay before denormalised read copies reflect the latest write. |

---

## 6. Worked Example / Numerical

**Scenario:** A social platform has `Posts(post_id, author_id, body)` and `Likes(post_id, user_id)`.
- A popular post has **500,000 likes**, and the feed endpoint serves **10,000 reads/sec** vs. **200 likes/sec**.
- **Normalised cost:** Each feed read runs `SELECT COUNT(*) FROM Likes WHERE post_id = ?`. Even with an index-only scan, scanning 500,000 index entries $\times$ 10,000/sec saturates CPU and buffer pool.
- **Denormalised solution:** Add `like_count INT NOT NULL DEFAULT 0` to `Posts`, updated atomically inside the `INSERT INTO Likes` transaction (or batched asynchronously).
- **Result:**
  - Read cost drops from $O(N_{\text{likes}})$ to **$O(1)$** (1 row lookup on `Posts`).
  - Write cost increases from 1 `INSERT` to 1 `INSERT` + 1 `UPDATE` on `Posts` (with potential row-lock contention on viral posts, which can be mitigated by sharded counters or async batching).

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Dramatically faster reads (fewer joins, $O(1)$ pre-computed aggregates).
  - Simpler `SELECT` queries and predictable latency.
- **Disadvantages:**
  - **Write amplification & lock contention:** Writes must update multiple places.
  - **Anomaly risk:** If sync logic has a bug, duplicated values drift out of sync.
  - **Increased storage:** Repeated data consumes more disk and buffer-pool RAM.

---

## 8. Comparison Table

| Dimension | Normalised (3NF / BCNF) | Denormalised |
| :--- | :--- | :--- |
| **Primary Goal** | Data integrity, zero redundancy | Read speed, fewer joins |
| **Best Workload** | Write-heavy OLTP | Read-heavy OLTP, OLAP / reporting |
| **Read Performance** | Slower (requires joins/aggregations) | Fast (single-table / pre-computed) |
| **Write Performance** | Fast (single-row update) | Slower (must sync copies) |
| **Consistency** | Guaranteed by schema | Requires triggers, transactions, or CDC |

---

## 9. Real-World Usage
- **OLTP Read Replicas & Materialised Views:** PostgreSQL `MATERIALIZED VIEW` (`REFRESH MATERIALIZED VIEW CONCURRENTLY`) caches complex reporting joins without polluting base 3NF tables.
- **NoSQL / Document Stores (MongoDB, DynamoDB):** Intentionally embed child items (e.g., `order_items` inside `order` document) because cross-document joins are absent or expensive.
- **Data Warehouses (Snowflake, BigQuery):** Use denormalised Star schemas for columnar scan efficiency.

---

## 10. Common Misconceptions
- **Misconception 1:** *"Denormalisation means skipping normalisation completely."*  
  **Correction:** **"Normalise until it hurts, denormalise until it works."** Always design the 3NF/BCNF model first so you understand the true source of truth, then denormalise only measured bottlenecks.
- **Misconception 2:** *"Storing `price_paid` on `OrderItems` is denormalisation."*  
  **Correction:** Actually, `OrderItems.price_paid` is **not** functionally determined by `product_id` (the catalog price changes over time, whereas historical order price must stay fixed). It is a distinct attribute, completely valid in 3NF/BCNF!
- **Misconception 3:** *"Denormalisation is always faster."*  
  **Correction:** Wide denormalised rows reduce how many rows fit per 8 KB/16 KB page, hurting sequential scan throughput and buffer-pool cache efficiency if overused.

---

## 11. Quick Revision
- **Rule of thumb:** Normalise first (3NF/BCNF), measure bottlenecks, then denormalise selectively.
- **Common techniques:** Pre-computed counters, copied lookup columns, materialised views, Star schemas.
- **Trade-off:** Faster reads vs. slower writes, more storage, and sync complexity.
- **Sync mechanisms:** Database triggers, multi-statement ACID transactions, or async CDC/event queues.
- **1-Minute Spoken Interview Answer:** "Denormalisation is the intentional addition of redundant or pre-computed data to a normalised schema to speed up read-heavy queries by avoiding expensive joins or aggregations. Common techniques include storing pre-computed counters like `like_count`, duplicating frequently read columns, or using materialised views. The trade-off is higher storage usage, slower writes, and the need to keep redundant copies in sync via transactions, triggers, or async pipelines—so you should always normalise to 3NF/BCNF first and denormalise only where profiling proves it's needed."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is denormalisation, and how is it different from an unnormalised schema?</summary>

- **Concise Answer (2–5 sentences):** Denormalisation is the deliberate, controlled introduction of redundancy into an already normalised schema to optimise read performance. An unnormalised schema is simply poorly designed without following 1NF–3NF rules, leading to accidental anomalies. With denormalisation, you know where the single source of truth lives and explicitly maintain the redundant copies.
- **Go Deeper:** For example, keeping `Users` and `Orders` normalised while adding a `MATERIALIZED VIEW` for dashboard analytics is controlled denormalisation.
- **Likely Follow-Up:** Which should you do first when designing a new database? Always normalise first, then denormalise selectively based on query profiles.
- **Common Trap:** Using "denormalisation" as an excuse for sloppy table design.
</details>

<details>
<summary>2. [Basic] When should you consider denormalising a table?</summary>

- **Concise Answer (2–5 sentences):** Consider denormalisation when read-to-write ratio is very high and profiling shows that multi-table joins or large `COUNT`/`SUM` aggregations are causing unacceptable latency. It is also standard in OLAP/reporting systems (Star schemas) and read-optimised caches.
- **Go Deeper:** Before denormalising, first check simpler fixes: missing indexes, covering indexes, query rewriting, or application-level caching (Redis).
- **Likely Follow-Up:** When should you *avoid* denormalising? In write-heavy transactional systems (e.g., financial ledgers) where consistency and fast single-row writes are paramount.
- **Common Trap:** Denormalising prematurely before measuring actual query performance.
</details>

<details>
<summary>3. [Intermediate] How do you keep denormalised data consistent with the source of truth?</summary>

- **Concise Answer (2–5 sentences):** There are three main approaches: (1) updating both the base table and the redundant column inside the same ACID database transaction, (2) using database triggers on `INSERT`/`UPDATE`/`DELETE`, or (3) using asynchronous Change Data Capture (CDC) or event queues for eventual consistency.
- **Go Deeper:** Synchronous transactions/triggers guarantee strong consistency but increase write lock duration; async CDC keeps writes fast but introduces brief staleness.
- **Likely Follow-Up:** What happens if a viral post's `like_count` is updated synchronously by 10,000 users/sec? The single `Posts` row becomes a hot lock bottleneck—solvable via async batching or sharded counters.
- **Common Trap:** Updating denormalised columns in application code without a transaction or retry mechanism, causing permanent drift.
</details>

<details>
<summary>4. [Intermediate] What is a Materialised View, and how does it compare to manual column duplication?</summary>

- **Concise Answer (2–5 sentences):** A materialised view physically stores the result of a `SELECT` query (often involving joins and aggregations) on disk, whereas manual column duplication embeds redundant columns directly into base tables. Materialised views keep the base schema clean in 3NF/BCNF and let the DBMS handle refreshes, at the cost of snapshot staleness between refreshes.
- **Go Deeper:** In PostgreSQL, `REFRESH MATERIALIZED VIEW CONCURRENTLY` updates the view without blocking concurrent `SELECT`s (requires a unique index on the view).
- **Likely Follow-Up:** How does a standard `VIEW` differ from a `MATERIALIZED VIEW`? A standard view is just a saved SQL query (virtual, re-executed on every read), while a materialised view caches the physical rows.
- **Common Trap:** Thinking a regular SQL `VIEW` improves read performance by itself.
</details>

<details>
<summary>5. [Intermediate] Is copying `product_price` into `OrderItems` at checkout time an example of denormalisation?</summary>

- **Concise Answer (2–5 sentences):** No—it is actually required for correctness even in BCNF! The catalog price (`Products.current_price`) changes over time, whereas `OrderItems.price_at_purchase` is a historical fact about that specific order. `product_id -> price_at_purchase` does *not* hold, so storing it in `OrderItems` violates no normal form.
- **Go Deeper:** In contrast, copying `Products.sku_description` (if immutable or meant to always reflect the current catalog) *would* be denormalisation.
- **Likely Follow-Up:** What if a customer updates their shipping address in `Users`—should `Orders` reference `user_id` or copy the shipping address? Copy the shipping address onto `Orders`, because past orders must retain where they were actually shipped!
- **Common Trap:** Calling historical snapshots "denormalisation."
</details>

<details>
<summary>6. [Advanced] Can denormalisation ever make read performance WORSE?</summary>

- **Concise Answer (2–5 sentences):** Yes. Duplicating large text/blob columns into a frequently scanned table inflates row width, meaning fewer rows fit in each 8 KB/16 KB disk page and in the buffer pool. This increases I/O for range scans and can cause more cache misses, hurting queries that didn't even need the duplicated columns.
- **Go Deeper:** That is why vertical partitioning (splitting rarely used wide columns out) is sometimes used as the *opposite* optimisation!
- **Likely Follow-Up:** How can you get fast joins without widening the base table? Use covering indexes (`INCLUDE`), Redis caching, or a separate read-optimised projection/materialised view.
- **Common Trap:** Assuming fewer joins always equals faster queries regardless of row size and cache footprint.
</details>

<details>
<summary>7. [Advanced] Compare Star Schema vs. Snowflake Schema in data warehousing.</summary>

- **Concise Answer (2–5 sentences):** A Star schema has a central Fact table surrounded by **denormalised** Dimension tables (one level of joins), optimising for query simplicity and scan speed. A Snowflake schema **normalises** the Dimension tables into hierarchies (e.g., `Product -> Category -> Department`), reducing dimension storage at the cost of extra joins.
- **Go Deeper:** Most modern analytical engines (BigQuery, Snowflake, Redshift) favour Star schemas (or even fully flat One-Big-Table) because columnar storage compresses repeated dimension strings heavily anyway.
- **Likely Follow-Up:** Why do columnar databases tolerate denormalisation better than row-oriented OLTP databases? Because run-length encoding and dictionary compression compress repeated values in a column down to near-zero overhead.
- **Common Trap:** Confusing which one is normalised (Snowflake = normalised dimensions; Star = denormalised dimensions).
</details>

<details>
<summary>8. [Advanced] How would you handle a hot-row contention problem caused by a denormalised counter?</summary>

- **Concise Answer (2–5 sentences):** If thousands of concurrent writes increment a single `like_count` row, row-level locking serialises those transactions. You can fix this by buffering increments in Redis/Kafka and flushing periodically, or by using **sharded counters** (splitting `like_count` into $K$ sub-rows and summing those $K$ rows on read).
- **Go Deeper:** Summing 10 sharded counter rows on read is still $O(1)$ (10 rows instead of 500,000), while reducing write lock contention by 10x.
- **Likely Follow-Up:** What is the trade-off of async buffering? Brief eventual consistency and potential loss of recent increments if the buffer crashes before flushing (unless backed by a durable log).
- **Common Trap:** Leaving a single synchronous `UPDATE Posts SET like_count = like_count + 1` on a viral row and wondering why transactions time out.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** An e-commerce site has `Orders(order_id, user_id, created_at)` and `OrderItems(order_id, product_id, qty, unit_price)`. The order history page needs to show `order_id, created_at, total_amount, item_count` for a user's last 20 orders. Should you denormalise, and how?

<details>
<summary>Solution</summary>

- **Diagnosis:** Computing `SUM(qty * unit_price)` and `COUNT(*)` on `OrderItems` for every page load requires joining and aggregating across `OrderItems` repeatedly, even though completed orders rarely change.
- **Solution:** Store `total_amount` and `item_count` directly on `Orders`, updated inside the checkout/order-modification ACID transaction. Since orders are mostly immutable after checkout, write amplification is minimal and read latency becomes a single index lookup on `Orders(user_id, created_at DESC)`.

</details>

---

## 14. Further Reading
- [PostgreSQL Documentation: Materialized Views](https://www.postgresql.org/docs/current/rules-materializedviews.html)
- Martin Kleppmann — *Designing Data-Intensive Applications*, Chapter 2 & Chapter 3 (OLTP vs OLAP, Star Schemas)

---
**Navigation:** [Previous: Canonical Cover & Minimal Cover](./06-canonical-cover-and-minimal-cover.md) | [Module Index](./README.md) | Next: —
