# Join Algorithms (Nested Loop, Sort-Merge, Hash Join)

> **Summary:** Relational engines execute joins using three physical algorithms—Nested Loop Join, Sort-Merge Join, and Hash Join—each trading off memory, index availability, input size, and sort-order preservation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Cost-Based Optimisation](./01-cost-based-optimisation.md), [B-Tree and B+ Tree](../06-storage-and-indexing/03-b-tree-and-b-plus-tree.md) |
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
When joining two relations $R$ (outer, $|R|$ tuples, $P_R$ pages) and $S$ (inner, $|S|$ tuples, $P_S$ pages) on $R.\text{key} = S.\text{key}$, a DBMS chooses among three physical **Join Algorithms**:
1. **Nested Loop Join (NLJ):** Scans $R$ and, for each tuple (or block/page of $R$), searches $S$—either by scanning $S$ (**Simple / Block NLJ**) or probing an index on $S$ (**Index NLJ**).
2. **Sort-Merge Join (SMJ):** Sorts both $R$ and $S$ on the join key (if not already sorted), then scans both once in lockstep to emit matches.
3. **Hash Join (HJ):** Builds an in-memory hash table on the smaller relation (build side), then streams the larger relation (probe side) and probes the hash table (spilling to disk partitions in **Grace Hash Join** if memory is exceeded).

## 2. Why It Exists
- **No Single Algorithm Dominates All Workloads:**
  - Joining 5 filtered rows against a 10M-row indexed table? **Index NLJ** takes 5 index lookups (~1 ms).
  - Joining two unindexed 5M-row tables on equality? **Hash Join** runs in $O(|R| + |S|)$ instead of $O(|R| \times |S|)$.
  - Joining two pre-sorted B+ tree outputs or following with `ORDER BY`? **Sort-Merge Join** avoids hashing and preserves sort order.
- **Handling Non-Equijoins:** Hash Join only works for equality predicates (`=`). Range joins (`a.ts BETWEEN b.start AND b.end`) require **Nested Loop Join** (or interval/band merge).

## 3. Intuition & Analogy
Imagine matching 1,000 guest names (`R`) against 10,000 invitees (`S`):
- **Simple Nested Loop:** For each guest, walk through the entire 10,000-name binder from page 1. (Slow!)
- **Index Nested Loop:** Look up each guest directly in an alphabetical index tab (great when you only have 5 guests!).
- **Sort-Merge:** Sort both lists alphabetically, then slide one finger down each list together in a single pass.
- **Hash Join:** Put all 1,000 guests into 26 alphabetical buckets on your desk (hash table), then read the 10,000-name list once and check each name's bucket immediately.

## 4. How It Works
```mermaid
flowchart TD
    J["Join R and S"] --> Q1{"Equality Join (=)?"}
    Q1 -->|"No (e.g. <, BETWEEN)"| NLJ["Nested Loop / Block NLJ"]
    Q1 -->|"Yes"| Q2{"Tiny Outer + Index on Inner?"}
    Q2 -->|"Yes"| INLJ["Index Nested Loop Join"]
    Q2 -->|"No"| Q3{"Inputs Pre-Sorted or ORDER BY Needed?"}
    Q3 -->|"Yes"| SMJ["Sort-Merge Join"]
    Q3 -->|"No"| HJ["Hash Join (Grace Hash if > RAM)"]
```

### Algorithm Mechanics & I/O Costs (with $B$ buffer pages)
1. **Block Nested Loop Join (BNLJ):**
   - Loads chunks of $B - 2$ pages of $R$ into RAM, scans $S$ once per chunk, and matches in memory.
   - **I/O Cost:** $P_R + \lceil \frac{P_R}{B - 2} \rceil \times P_S$. (Always put the **smaller** relation on the outer side $R$!)
2. **Index Nested Loop Join (INLJ):**
   - Scans $R$ ($P_R$ pages); for each tuple $r \in R$, probes $S$'s B+ tree index (cost $C_{\text{probe}} \approx 2\text{–}4$ I/Os).
   - **I/O Cost:** $P_R + |R| \times C_{\text{probe}}$.
3. **Sort-Merge Join (SMJ):**
   - If unsorted, run external merge sort on $R$ and $S$, then merge in 1 pass.
   - **I/O Cost (2-pass external sort):** $2 P_R (1 + \text{passes}) + 2 P_S (1 + \text{passes}) + (P_R + P_S)$ — typically $3(P_R + P_S)$ when both sort in 2 passes, or just **$P_R + P_S$** if both inputs are already sorted!
4. **Grace Hash Join (when smaller table exceeds $B$):**
   - **Phase 1 (Partition):** Stream $R$ and $S$ through a hash function $h_1$ into $k$ disk partitions so each $R_i$ fits in RAM ($P_{R_i} \le B - 2$). Cost: $2(P_R + P_S)$ (read + write partitions).
   - **Phase 2 (Build & Probe):** For each partition $i = 1..k$, load $R_i$ into an in-memory hash table using $h_2$, then stream $S_i$ to probe. Cost: $P_R + P_S$.
   - **Total Grace Hash I/O Cost:** **$3(P_R + P_S)$** (or just **$P_R + P_S$** if $R$ fits in RAM!).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Outer vs. Inner Relation** | In NLJ, outer is scanned once and drives lookups into inner. In Hash Join, **build** side is hashed into RAM and **probe** side streams against it. |
| **Block Nested Loop (BNLJ)** | Optimization that reads a buffer-sized block of outer pages per scan of the inner table, cutting I/O by factor $B-2$. |
| **Grace Hash Join** | Two-phase disk-partitioned hash join used when the build relation exceeds available memory (`work_mem`). |
| **Hash Skew** | Performance degradation when many tuples share the same join key, causing a single hash partition to overflow memory. |
| **Pipeline Breaker** | Hash Join (build phase) and Sort-Merge Join (if sorting is needed) must consume the full input before emitting matches. |

## 6. Worked Example / Numerical
**Scenario:** Join `R` ($P_R = 1,000$ pages, $|R| = 100,000$ rows) and `S` ($P_S = 5,000$ pages, $|S| = 500,000$ rows), with $B = 102$ buffer pages available for the join.
1. **Simple Tuple-at-a-Time NLJ (bad):**
   - $P_R + |R| \times P_S = 1,000 + 100,000 \times 5,000 = \mathbf{500,001,000\text{ page I/Os}}$.
2. **Block Nested Loop Join (using $B - 2 = 100$ pages for outer $R$):**
   - $P_R + \lceil 1,000 / 100 \rceil \times P_S = 1,000 + 10 \times 5,000 = \mathbf{51,000\text{ page I/Os}}$.
3. **Grace Hash Join (since $P_R = 1,000 > B = 102$):**
   - Partitioning ($h_1$ into ~12 partitions of ~84 pages each, fitting in $B-2=100$): $2(1,000 + 5,000) = 12,000$ I/Os.
   - Build & Probe: $1,000 + 5,000 = 6,000$ I/Os.
   - Total = $3(1,000 + 5,000) = \mathbf{18,000\text{ page I/Os}}$ (nearly 3x faster than BNLJ!).
4. **In-Memory Hash Join (if $B = 1,100$ pages):**
   - $R$ fits completely in RAM → $P_R + P_S = 1,000 + 5,000 = \mathbf{6,000\text{ page I/Os}}$.

## 7. Advantages, Disadvantages & Trade-Offs
- **Nested Loop / Index NLJ:**
  - *Pro:* Supports any join predicate (`<`, `>`, `BETWEEN`, `!=`); near-zero memory; instant first-row latency (`LIMIT 10`); unbeatable when outer is tiny and inner is indexed.
  - *Con:* Catastrophic $O(|R| \times |S|)$ scaling on large unindexed tables.
- **Sort-Merge Join:**
  - *Pro:* $O(P_R + P_S)$ if already sorted; produces sorted output (great for `ORDER BY` / `GROUP BY`); handles skew gracefully without hash collisions.
  - *Con:* Expensive external sort if inputs are unsorted; blocks until sort finishes.
- **Hash Join:**
  - *Pro:* Fastest $O(P_R + P_S)$ general-purpose equijoin for large unsorted tables.
  - *Con:* Equality (`=`) predicates only; destroys sort order; sensitive to memory (`work_mem`) spills and key skew.

## 8. Comparison Table
| Feature | Index Nested Loop | Block Nested Loop | Sort-Merge Join | Hash Join |
| :--- | :---: | :---: | :---: | :---: |
| **Predicate Support** | Equi & Range (`<`, `>`) | Any predicate | Equi (`=`) | Equi (`=`) only |
| **I/O Cost (Unsorted, Disk)** | $P_R + |R| \cdot C_{\text{probe}}$ | $P_R + \lceil\frac{P_R}{B-2}\rceil P_S$ | $\sim 3(P_R + P_S)$ (2-pass) | $\sim 3(P_R + P_S)$ (Grace) |
| **I/O Cost (Best Case)** | $P_R + |R| \cdot C_{\text{probe}}$ | $P_R + P_S$ (if $R$ fits in $B-2$) | $P_R + P_S$ (pre-sorted) | $P_R + P_S$ ($R$ fits in RAM) |
| **Preserves Sort Order?** | Outer's order | Outer's order | **Yes** (join key) | No |
| **Memory Sensitivity** | Very Low | Medium | High (sort buffers) | High (hash table) |
| **Best Use Case** | Small outer + indexed inner | Non-equijoin or tiny tables | Pre-sorted inputs / `ORDER BY` | Large unsorted equijoins |

## 9. Real-World Usage
- **PostgreSQL:** Implements all three (`Nested Loop`, `Merge Join`, `Hash Join`). `Hash Join` spills to temporary batch files in `pgsql_tmp` if it exceeds `work_mem` (default 4 MB).
- **MySQL (InnoDB):** Historically relied on Nested Loop (and Block Nested-Loop) for decades; **MySQL 8.0.18+** added **Hash Join** (replacing BNLJ in 8.0.20+) for unindexed equijoins, dramatically speeding up analytical queries.
- **SQLite:** Primarily uses Nested Loop Join (and Automatic Index creation) because it targets embedded/OLTP workloads.

## 10. Common Misconceptions
- *"Hash Join is always faster than Nested Loop."* — **False!** If the outer side has 5 rows and the inner side has 10M rows with an index, Index NLJ takes 5 probes (~0.5 ms), whereas Hash Join would have to scan and hash at least one full side.
- *"In Block Nested Loop, the larger table should be the outer table."* — **False!** You want the **smaller** table on the outer side so fewer chunks are needed ($\lceil P_R / (B-2) \rceil$ scans of $S$).
- *"Sort-Merge Join always sorts both tables."* — False; if one or both inputs already arrive sorted (from an `Index Scan` or prior `Sort`), it skips sorting that side.

## 11. Quick Revision
- **Index NLJ:** Best for small outer + indexed inner, or `LIMIT` queries, or range predicates (`<`, `BETWEEN`).
- **Hash Join:** Best for large, unsorted **equality** joins; build hash table on smaller side, probe with larger side; spills via **Grace Hash Join** if $> \text{RAM}$.
- **Sort-Merge Join:** Best when inputs are **already sorted** or downstream `ORDER BY`/`GROUP BY` needs sorted output; handles skew better than Hash Join.
- Hash Join **only** works for `=` predicates and **destroys** sort order.
- **1-Minute Spoken Interview Answer:** "Databases use three core join algorithms. Nested Loop—especially Index Nested Loop—excels when the outer input is small and the inner table has an index, or for non-equality predicates like `BETWEEN`. Hash Join is the fastest general-purpose choice for large unsorted equality joins: it builds an in-memory hash table on the smaller table and probes it with the larger one, spilling to partitioned temp files via Grace Hash Join if memory runs out. Sort-Merge Join sorts both inputs on the join key and merges them in one pass, making it ideal when inputs are already sorted or when a parent `ORDER BY` wants sorted output."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] When does the query optimiser pick Nested Loop Join over Hash Join?</summary>

- **Concise Answer (2–5 sentences):** The optimiser picks Nested Loop Join when (1) the outer input is very small and the inner table has an index on the join key, (2) the join predicate is a non-equality condition (`<`, `>`, `BETWEEN`, `!=`) where hashing cannot work, or (3) a `LIMIT` clause needs only the first few matching rows immediately without building a full hash table.
- **Go Deeper:** In OLTP queries joining a single user (`id = 42`) to their 10 orders via `idx_orders_user_id`, Index NLJ is orders of magnitude faster than Hash Join.
- **Likely Follow-Up:** What happens if the optimiser *mistakenly* picks Nested Loop for 100,000 outer rows? *Answer:* It performs 100,000 index probes (or full scans if unindexed), causing severe latency spikes—usually caused by an underestimated outer row count.
- **Common Trap:** Saying Nested Loop is always bad.
</details>

<details>
<summary>2. [Basic] Why can't Hash Join be used for range joins like `a.ts BETWEEN b.start AND b.end`?</summary>

- **Concise Answer (2–5 sentences):** A hash function maps equal keys to the same bucket, destroying ordering and proximity. Two values that are close (`100` and `101`) hash to completely unrelated buckets, so a hash table cannot efficiently find values within a range.
- **Go Deeper:** Range joins fall back to Nested Loop Join (possibly with an index on one bound) or specialized interval-tree / sort-based algorithms.
- **Likely Follow-Up:** Can Sort-Merge Join handle `a.x < b.y`? *Answer:* Standard SMJ is for equijoins, though a band/inequality merge can scan ranges on sorted inputs.
- **Common Trap:** Claiming Hash Join works for any `WHERE` join condition.
</details>

<details>
<summary>3. [Intermediate] In a Hash Join, which table should be the "build" side and why?</summary>

- **Concise Answer (2–5 sentences):** The **smaller** relation (in bytes, not just row count) should be the **build** side. Building the hash table on the smaller input minimizes memory consumption (`work_mem`), reduces the chance of spilling batches to disk, and keeps the hash table in CPU cache.
- **Go Deeper:** Because the build phase is a pipeline breaker, building on the smaller table also minimizes startup latency before probing begins.
- **Likely Follow-Up:** What if the smaller relation *still* doesn't fit in `work_mem`? *Answer:* The engine falls back to **Grace Hash Join** (or recursive batching), partitioning both sides on disk by hash so each partition fits in RAM.
- **Common Trap:** Saying "build on the larger table so probing is faster"—that wastes memory and risks disk spills.
</details>

<details>
<summary>4. [Intermediate] Explain how Grace Hash Join handles tables larger than available RAM.</summary>

- **Concise Answer (2–5 sentences):** Grace Hash Join works in two phases. In the **Partition** phase, it streams both $R$ and $S$ through a hash function $h_1$ and writes them into $k$ matching disk partitions so each $R_i$ fits in memory. In the **Build & Probe** phase, it loads one partition $R_i$ at a time into an in-memory hash table (with a second hash function $h_2$) and streams $S_i$ to find matches.
- **Go Deeper:** Total I/O is $3(P_R + P_S)$: 1 read + 1 partition write + 1 partition read for each table.
- **Likely Follow-Up:** Why must Phase 2 use a *different* hash function $h_2$ than Phase 1's $h_1$? *Answer:* Because every tuple in partition $i$ already produced the same $h_1$ bucket—reusing $h_1$ would put the entire partition into a single hash bucket!
- **Common Trap:** Thinking Grace Hash Join sorts the partitions.
</details>

<details>
<summary>5. [Intermediate] When is Sort-Merge Join preferred over Hash Join?</summary>

- **Concise Answer (2–5 sentences):** Sort-Merge Join is preferred when (1) one or both inputs are **already sorted** (e.g., from a B+ tree index scan), (2) a parent operator (`ORDER BY`, `GROUP BY`, `MERGE JOIN`) requires sorted output on the join key, or (3) the join key has heavy **data skew** where a hash table partition would overflow memory.
- **Go Deeper:** If both inputs are already sorted, SMJ takes just $P_R + P_S$ sequential I/O with tiny memory overhead.
- **Likely Follow-Up:** Does SMJ work well if there are many duplicate keys on both sides (many-to-many join)? *Answer:* SMJ handles duplicates by rewinding the inner pointer for each matching group, which stays fast unless a single key has huge duplicates spilling to disk.
- **Common Trap:** Claiming Hash Join is always faster than Sort-Merge Join.
</details>

<details>
<summary>6. [Intermediate] How does Block Nested Loop Join improve upon simple tuple-at-a-time Nested Loop Join?</summary>

- **Concise Answer (2–5 sentences):** Instead of scanning the entire inner table $S$ once for every single outer *tuple*, Block Nested Loop loads a full buffer chunk of $B - 2$ outer *pages* into memory and scans $S$ once for that entire chunk. This reduces I/O from $P_R + |R| \cdot P_S$ down to $P_R + \lceil P_R / (B - 2) \rceil \cdot P_S$.
- **Go Deeper:** Modern engines further optimize this by placing the outer chunk's keys in an in-memory hash table (often called **Block Hash** or MySQL's transition from BNLJ to Hash Join).
- **Likely Follow-Up:** What are the other 2 buffer pages ($B - 2$) reserved for? *Answer:* 1 page for scanning the inner table $S$ and 1 page for buffering output tuples.
- **Common Trap:** Forgetting to subtract 2 pages (input/output buffers) from $B$ in textbook I/O formulas.
</details>

<details>
<summary>7. [Advanced] What happens in Grace Hash Join when a single join key (e.g., `user_id = NULL` or a hot tenant ID) accounts for 50% of all rows?</summary>

- **Concise Answer (2–5 sentences):** That's **hash skew**: all rows with the hot key hash to the exact same partition $R_i$, so $R_i$ still exceeds memory even after partitioning! Recursive partitioning cannot split identical keys any further. Engines handle this either by falling back to a **Block Nested Loop** on that overflowing partition or (in distributed/hybrid hash joins) broadcasting/splitting skewed keys.
- **Go Deeper:** Notice also that for `INNER JOIN` on `a.k = b.k`, `NULL` keys never match (`NULL = NULL` is UNKNOWN), so filtering `IS NOT NULL` before hashing avoids skew from `NULL`s!
- **Likely Follow-Up:** Does `LEFT JOIN` filter out `NULL` keys on the left side? *Answer:* No—`LEFT JOIN` must preserve unmatched left rows with `NULL` keys, though it doesn't need to probe the right hash table for them.
- **Common Trap:** Assuming recursive hashing can split identical keys.
</details>

<details>
<summary>8. [Advanced] Why does PostgreSQL's Hash Join use `work_mem` differently from Sort-Merge Join?</summary>

- **Concise Answer (2–5 sentences):** Each `Hash` node and each `Sort` node in a query plan is allowed up to `work_mem` independently (not per-query globally). If a query has 3 Hash Joins and 2 Sorts, and runs across 50 concurrent connections, peak memory can reach $5 \times 50 \times \text{work\_mem}$. In PostgreSQL 13+, `hash_mem_multiplier` allows Hash nodes slightly more memory before spilling to disk batches.
- **Go Deeper:** Spilling a Hash Join creates temporary batch files (`Temp Read/Written` in `EXPLAIN (ANALYZE, BUFFERS)`), which sharply degrades latency.
- **Likely Follow-Up:** How can you see if a Hash Join spilled to disk in PostgreSQL? *Answer:* `EXPLAIN ANALYZE` shows `Batches: 8` (instead of `Batches: 1`) and `Disk Usage: ... kB`.
- **Common Trap:** Thinking `work_mem` is a global cap for the entire PostgreSQL server.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Relations $R$ ($P_R = 400$ pages) and $S$ ($P_S = 2,000$ pages) are joined with $B = 52$ buffer pages. Compute the I/O cost of **Block Nested Loop Join** with $R$ as outer vs. $S$ as outer.
   - **Solution:**
     - $R$ as outer: $400 + \lceil 400 / 50 \rceil \times 2,000 = 400 + 8 \times 2,000 = \mathbf{16,400}$ I/Os.
     - $S$ as outer: $2,000 + \lceil 2,000 / 50 \rceil \times 400 = 2,000 + 40 \times 400 = \mathbf{18,000}$ I/Os. ($R$ as outer is better!)
2. **Problem:** For the same $R$ (400 pages) and $S$ (2,000 pages) with $B = 52$, compute the I/O cost of **Grace Hash Join**.
   - **Solution:** $R$ doesn't fit in $B-2=50$ pages, so Grace Hash Join partitions both and builds/probes: $3 \times (400 + 2,000) = \mathbf{7,200}$ I/Os.

## 14. Further Reading
- [CMU 15-445 Database Systems: Join Algorithms](https://15445.courses.cs.cmu.edu/)
- [PostgreSQL Documentation: Planner Join Methods](https://www.postgresql.org/docs/current/runtime-config-query.html)

---
**Navigation:** [Previous: Cost-Based Optimisation](./01-cost-based-optimisation.md) | [Module Index](./README.md) | [Next: Reading EXPLAIN Plans](./03-reading-explain-plans-concept.md)
