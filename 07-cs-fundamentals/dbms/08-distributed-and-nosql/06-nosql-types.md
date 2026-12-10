# NoSQL Database Types (Key-Value, Document, Wide-Column & Graph)

> **Summary:** NoSQL ("Not Only SQL") databases trade rigid relational schemas and arbitrary cross-table joins for specialized data models—Key-Value, Document, Wide-Column, and Graph—optimized for scale, flexibility, or traversal speed.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [Partitioning & Sharding](./01-partitioning-and-sharding.md), [Module 00: Data Models Overview](../00-foundations/03-data-models-overview.md) |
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

**NoSQL** encompasses four major non-relational database families, each designed around a specific access pattern:

1. **Key-Value Stores:** Store opaque values (blobs, JSON, strings) indexed by a single unique key (`GET(k)`, `PUT(k, v)`, `DELETE(k)`). *Examples:* Redis, Amazon DynamoDB (core model), RocksDB, Memcached.
2. **Document Stores:** Store semi-structured documents (JSON / BSON) grouped into collections, supporting nested objects, arrays, and secondary indexes on fields inside documents. *Examples:* MongoDB, Couchbase, Firestore.
3. **Wide-Column (Column-Family) Stores:** Store sparse, multi-dimensional sorted maps indexed by `(row_key, column_family:column_qualifier, timestamp)`. Optimized for massive write throughput using LSM-trees. *Examples:* Apache Cassandra, ScyllaDB, HBase, Google Bigtable.
4. **Graph Databases:** Store entities as **nodes (vertices)** and relationships as **edges** with properties, optimized for multi-hop traversals (`index-free adjacency`). *Examples:* Neo4j, Amazon Neptune, JanusGraph.

---

## 2. Why It Exists

Relational databases excel at normalized tabular data with ad-hoc joins, but struggle with:
- **Object-Relational Impedance Mismatch:** Splitting a single hierarchical entity (like an Order with nested items, tags, and shipping metadata) across 6 normalized tables forces expensive multi-way joins on every read.
- **Schema Evolution Velocity:** Rapidly changing product attributes (e.g., an e-commerce catalog where shirts have `size/color` and laptops have `CPU/RAM`) create sparse `NULL`-filled SQL tables or painful `ALTER TABLE` migrations.
- **Massive Write Ingestion & Multi-Hop Graphs:** Time-series/IoT ingestion overwhelms B+ tree random I/O, and recursive `JOIN`s (e.g., 4-hop friend-of-a-friend queries) degrade exponentially in RDBMSs.

---

## 3. Intuition & Analogy

- **Key-Value:** A **coat check**—you hand over your coat and get ticket `#42`. Retrieval by ticket is $O(1)$, but you can't ask *"give me all blue coats"* without checking every rack.
- **Document:** A **filing cabinet of folders**—each folder (document) holds a complete customer file with nested invoices and notes, and folders don't all need the exact same forms inside.
- **Wide-Column:** A **giant sparse spreadsheet** where every row can have completely different columns, and rows are physically sorted on disk by row key + column name for blazing-fast appends and range scans.
- **Graph:** A **corkboard with pins and red string**—to find friends-of-friends, you just follow the strings directly from pin to pin instead of scanning a global directory index every hop.

---

## 4. How It Works

```mermaid
flowchart TD
    Q[Access Pattern] --> KV["Key-Value: O(1) Lookup by Key (Redis, DynamoDB)"]
    Q --> DOC["Document: Nested Entities & Secondary Indexes (MongoDB)"]
    Q --> WC["Wide-Column: High-Write Partition + Sort Key (Cassandra, HBase)"]
    Q --> GR["Graph: Multi-Hop Relationship Traversal (Neo4j)"]
```

### 4.1 Internal Mechanics by Type
- **Key-Value:** Hash index or distributed consistent-hashing ring pointing directly to RAM (Redis) or an LSM-tree / B-tree on disk (RocksDB).
- **Document:** Parses BSON/JSON, extracts indexed fields into B+ tree secondary indexes, and stores the full nested document contiguously on disk—eliminating joins for aggregate reads.
- **Wide-Column (LSM-Tree Engine):** Writes append sequentially to an in-memory **MemTable** + **Commit Log**, then flush asynchronously as immutable sorted **SSTables** (Sorted String Tables) merged via **compaction**. Zero random disk seeks on writes!
- **Graph (Index-Free Adjacency):** Each node stores direct physical pointers (memory/disk offsets) to its adjacent edges and neighbor nodes. Traversing $k$ hops costs $O(\text{edges visited})$, independent of total graph size ($O(1)$ per hop, vs. $O(\log N)$ index lookups per hop in SQL joins).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Aggregate-Oriented Model** | Modeling a root entity and its nested children together as one unit (Key-Value, Document, Wide-Column). |
| **BSON** | Binary JSON used by MongoDB; supports richer types (dates, binary, int64) and faster traversal than text JSON. |
| **LSM-Tree (Log-Structured Merge-Tree)** | Write-optimized storage structure (MemTable + WAL $\to$ immutable SSTables + background compaction) used by Cassandra, RocksDB, HBase. |
| **Column Family** | A logical grouping of columns stored together on disk in wide-column stores (not to be confused with OLAP columnar storage!). |
| **Tombstone** | A deletion marker written in LSM-tree stores (like Cassandra) because immutable SSTables cannot be modified in place. |
| **Index-Free Adjacency** | Graph storage property where each node directly points to its neighbors, avoiding global index lookups during traversals. |

---

## 6. Worked Example / Numerical

### Problem: Modelling an E-Commerce Product & Social Graph
1. **Scenario A — Product Catalog with Varying Attributes:**
   - A `Laptop` has `{ram_gb, cpu, screen_in}`, while a `T-Shirt` has `{size, color, fabric}`.
   - **Document Store (MongoDB):** One `products` collection stores both cleanly with a **multikey/partial index** on common fields (`category`, `price`). Zero `NULL` columns, zero `JOIN`s.
2. **Scenario B — Fraud Ring Detection (4-Hop Traversal):**
   - A user shares a `credit_card`, which shares an `ip_address`, which links to 50 other `accounts`.
   - Assume 10,000,000 users with average degree $d = 20$ edges per node.
   - **RDBMS:** A 4-hop self-join scans/probes an index ($O(\log N)$ per edge) across intermediate join tables: $20^4 = 160,000$ index probes $\times \log_2(10^7) \approx 3.7\text{M}$ B-tree comparisons, plus massive join buffers.
   - **Graph DB (Neo4j):** Follows direct pointers (**index-free adjacency**) in $O(1)$ per edge: $160,000$ pointer hops in RAM, executing in single-digit milliseconds regardless of whether the total graph has 10M or 1B nodes.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Key-Value:** Fastest $O(1)$ reads/writes and simplest horizontal sharding; *useless* for complex ad-hoc filtering or multi-attribute queries without secondary indexes.
- **Document:** Natural fit for JSON APIs and polymorphic schemas; *poor* for many-to-many relationships (embedding duplicates data; referencing forces application-side joins).
- **Wide-Column:** Unmatched sustained write throughput (LSM-trees) and linear horizontal scale; *rigid query-first modeling*—you must design one table per query pattern, and `DELETE`s create tombstones that hurt read latency.
- **Graph:** Blazingly fast multi-hop traversals; *hard to shard horizontally* because arbitrary graph edges cross partition boundaries (**minimum-cut partitioning** is NP-hard).

---

## 8. Comparison Table

| Dimension | Key-Value | Document | Wide-Column | Graph |
| :--- | :--- | :--- | :--- | :--- |
| **Data Model** | `Key -> Blob/Value` | Nested JSON/BSON documents | Sparse `(RowKey, ColKey) -> Val` | Nodes + Directed Edges + Properties |
| **Primary Strength** | Ultra-low latency $O(1)$ | Flexible schema, rich nested queries | Massive write scale, time-series | Deep multi-hop traversals |
| **Primary Weakness** | No value-based querying | Weak many-to-many joins | Query-driven schema, tombstone bloat | Hard to shard across nodes |
| **Typical Storage Engine** | Hash table (RAM) / LSM | B-tree (WiredTiger) | LSM-tree (MemTable + SSTables) | Native pointer / adjacency list |
| **Examples** | Redis, DynamoDB, RocksDB | MongoDB, Couchbase, Firestore | Cassandra, ScyllaDB, HBase | Neo4j, Amazon Neptune |

---

## 9. Real-World Usage

- **Redis (Key-Value / Data-Structure Store):** Session caches, rate limiters (`INCR` + `EXPIRE`), leaderboards (Sorted Sets), distributed locks.
- **MongoDB (Document):** Content management systems (CMS), product catalogs, user profiles, mobile/IoT backends where schemas evolve rapidly.
- **Apache Cassandra / ScyllaDB (Wide-Column):** Messaging histories (Discord/Slack-scale chat logs), IoT sensor streams, audit logs, high-write activity feeds.
- **Neo4j (Graph):** Fraud detection rings, recommendation engines ("people who bought X also bought Y"), identity/access permission graphs (ReBAC).

---

## 10. Common Misconceptions

1. **"Wide-column stores (Cassandra/HBase) are the same as OLAP columnar databases (Snowflake/ClickHouse/Parquet)."**
   - *Reality:* **Completely different!** OLAP columnar stores group *entire columns* across millions of rows together for fast `SUM`/`AVG` aggregations. Wide-column NoSQL stores (row-key + column-family) still store data **row-key first** (partitioned by row key) for fast OLTP point/range lookups, not full-table analytical scans.
2. **"Document databases have 'no schema'."**
   - *Reality:* They are **schema-on-read** (the application enforces structure when reading), not schema-free. If developers write inconsistent field names (`userId` vs `user_id`), queries silently miss data—which is why MongoDB supports optional **JSON Schema validation**.
3. **"Graph databases are only for social networks."**
   - *Reality:* Fraud detection, supply-chain dependency tracking, knowledge graphs, and authorization graphs (Google Zanzibar-style RBAC/ReBAC) are far more common enterprise use cases.

---

## 11. Quick Revision

- **4 NoSQL families:** Key-Value ($O(1)$ lookup), Document (nested JSON + secondary indexes), Wide-Column (LSM-tree write scale + partition/sort keys), Graph (index-free adjacency for multi-hop traversals).
- **Wide-column $\ne$ OLAP columnar:** Cassandra is partition-key-first OLTP; ClickHouse/Parquet is column-first OLAP.
- **LSM-Trees** power Cassandra/RocksDB for sequential append-only writes; deletes write **tombstones** cleared during compaction.
- **Graph DBs** shine at 3+ hop traversals where SQL self-joins explode, but are hardest to shard.
- **1-Minute Spoken Interview Answer:** "NoSQL databases fall into four main families, each optimized for a specific access pattern. Key-value stores like Redis and DynamoDB give $O(1)$ lookups by key for caching, sessions, and high-scale point reads. Document stores like MongoDB store nested JSON/BSON with secondary indexes, eliminating joins for hierarchical entities like product catalogs. Wide-column stores like Cassandra use LSM-trees and partition-plus-clustering keys to sustain massive write throughput for time-series and messaging logs—note that they're distinct from OLAP columnar warehouses. Finally, graph databases like Neo4j use index-free adjacency to make multi-hop traversals like fraud rings or permission graphs fast, though they are the hardest to shard horizontally."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the four main types of NoSQL databases, and give a canonical use case for each?</summary>

- **Concise Answer (2–5 sentences):** The four types are **Key-Value** (e.g., Redis—caching, sessions, rate limiting), **Document** (e.g., MongoDB—product catalogs, CMS, user profiles), **Wide-Column** (e.g., Cassandra—IoT telemetry, chat history, high-volume event logs), and **Graph** (e.g., Neo4j—fraud detection, social/permission graphs). Each optimizes for a specific data shape and access pattern rather than general-purpose relational joins.
- **Go Deeper:** Some modern systems are **multi-model** (e.g., DynamoDB is Key-Value + Wide-Column-like sort keys + JSON document attributes; PostgreSQL has `JSONB` for document workloads).
- **Likely Follow-Up:** *Which NoSQL type is best for a leaderboard?* — Redis (Key-Value with Sorted Sets `ZADD`/`ZRANGE`), which maintains sorted scores in $O(\log N)$.
- **Common Trap:** Lumping Elasticsearch (a search engine / inverted index) or Snowflake (an OLAP warehouse) into the 4 core NoSQL operational types without distinction.
</details>

<details>
<summary>2. [Basic] Why do document databases like MongoDB often encourage embedding instead of referencing?</summary>

- **Concise Answer (2–5 sentences):** Embedding related child data (e.g., order line items or address objects) inside a single parent document lets the database fetch the entire entity in **one disk seek and one network call**, with single-document atomic updates. Referencing (like foreign keys) requires either multiple round-trip queries from the application or `$lookup` joins, which are slower and don't scale well across sharded collections.
- **Go Deeper:** The rule of thumb is: **embed** for 1-to-1 or bounded 1-to-few relationships read together; **reference** for unbounded 1-to-many (e.g., millions of comments on a post) or many-to-many relationships where documents would exceed the 16 MB BSON limit or suffer constant rewrite amplification.
- **Likely Follow-Up:** *What happens if you embed user profile info inside 10,000 order documents and the user changes their name?* — You face **update amplification** (updating 10,000 documents) or stale denormalized snapshots (which is actually desirable for historical order invoices!).
- **Common Trap:** Embedding unbounded arrays (like `comments[]` on a viral post) inside one document, hitting document size limits and causing massive document relocation on disk.
</details>

<details>
<summary>3. [Intermediate] Explain the difference between a Wide-Column NoSQL store (Cassandra) and an OLAP Columnar database (ClickHouse/Snowflake).</summary>

- **Concise Answer (2–5 sentences):** In an OLAP columnar database, a single column across *millions of rows* is stored contiguously on disk so analytical queries (`SELECT SUM(price)`) read only that column with high compression. In a wide-column NoSQL store like Cassandra, data is still partitioned by **row/partition key** and sorted by **clustering key**—all columns of a row live together inside the same partition's SSTable for fast point/range lookups, just allowing different rows to have sparse, dynamic columns.
- **Go Deeper:** Calling Cassandra "columnar" is a common terminology trap; the accurate term is **column-family** or **wide-column** (inspired by Google Bigtable).
- **Likely Follow-Up:** *If you run `SELECT COUNT(*) FROM big_table` in Cassandra, why is it slow?* — Because Cassandra must scan every partition across all nodes (scatter-gather), whereas an OLAP columnar DB scans a single compressed column or metadata header.
- **Common Trap:** Recommending Cassandra for ad-hoc BI `GROUP BY` analytics.
</details>

<details>
<summary>4. [Intermediate] Why are Wide-Column stores (using LSM-trees) so fast at writes, and what is the hidden read/delete cost?</summary>

- **Concise Answer (2–5 sentences):** LSM-tree engines (Cassandra, RocksDB, HBase) never update pages in place on disk; every write simply appends to a sequential commit log and inserts into an in-memory **MemTable**, turning random disk I/O into fast sequential I/O. The hidden cost is on reads and deletes: a read may have to check the MemTable plus multiple immutable **SSTables** on disk (mitigated by **Bloom filters**), and deletes write **tombstone** markers that must still be scanned until background **compaction** purges them.
- **Go Deeper:** Heavy delete workloads in Cassandra (e.g., using a table as a queue) cause **tombstone accumulation**, slowing reads dramatically and triggering GC pauses.
- **Likely Follow-Up:** *How do Bloom filters help LSM-tree reads?* — Each SSTable has an in-memory Bloom filter that answers "definitely not in this SSTable" in $O(1)$ without touching disk.
- **Common Trap:** Using Cassandra as a FIFO job queue where items are inserted and immediately deleted.
</details>

<details>
<summary>5. [Intermediate] What is "index-free adjacency" in a Graph database, and why does it beat SQL on deep traversals?</summary>

- **Concise Answer (2–5 sentences):** Index-free adjacency means each node physically stores direct pointers to its connected edges and neighbor nodes, rather than looking up neighbors in a global B+ tree index. Traversing from a node to its friends takes $O(1)$ pointer dereferences per edge regardless of total database size, whereas a SQL `JOIN` incurs $O(\log N)$ index lookups per edge—making 4+ hop traversals orders of magnitude faster in a native graph database.
- **Go Deeper:** For 1-hop or 2-hop lookups (e.g., "get user's orders"), an indexed RDBMS is just as fast and simpler; graph DBs win when traversal depth is $\ge 3$ or unbounded (shortest path, cycle detection).
- **Likely Follow-Up:** *Why are graph databases hard to shard horizontally?* — A 4-hop traversal across randomly sharded nodes turns fast local RAM pointer hops into slow network round-trips; partitioning a graph to minimize cross-shard edges is NP-hard.
- **Common Trap:** Using a graph database for simple 1-to-many lookups or aggregations (`SUM` over all orders) where an RDBMS or OLAP store is far better.
</details>

<details>
<summary>6. [Intermediate] What does "query-driven data modeling" mean in Cassandra / DynamoDB?</summary>

- **Concise Answer (2–5 sentences):** Unlike relational modeling—where you normalize entities first and write arbitrary `JOIN`s later—wide-column and key-value modeling starts by listing every exact query the application will run, then designing a dedicated table (and denormalized partition/sort key) for each query. Because cross-table joins are unsupported, the same data (e.g., user name) is intentionally duplicated across multiple query tables (`users_by_id`, `orders_by_user`, `orders_by_date`).
- **Go Deeper:** DynamoDB calls this **Single-Table Design** when overloading one table with generic `PK`/`SK` keys to fetch heterogeneous related items in a single `Query` call.
- **Likely Follow-Up:** *What is the biggest risk of query-driven modeling?* — When a product manager asks for a brand-new ad-hoc filter months later, you often have to build and backfill a whole new table or secondary index.
- **Common Trap:** Designing Cassandra tables like 3NF SQL tables and trying to join them in application code.
</details>

<details>
<summary>7. [Advanced] How does PostgreSQL `JSONB` blur the line between Relational and Document databases?</summary>

- **Concise Answer (2–5 sentences):** PostgreSQL's `JSONB` stores binary JSON inside a relational column and supports **GIN (Generalized Inverted) indexes** on nested keys and arrays, giving document-style schema flexibility alongside full ACID transactions, foreign keys, and SQL joins for core relational tables. For many teams with moderate scale (fitting on a primary + read replicas), `JSONB` eliminates the need to operate a separate MongoDB cluster.
- **Go Deeper:** Limitations appear when documents are updated frequently at massive write scale (PostgreSQL's MVCC rewrites the whole row tuple on `JSONB` updates, causing write amplification) or when horizontal auto-sharding is required out of the box.
- **Likely Follow-Up:** *Difference between `JSON` and `JSONB` in PostgreSQL?* — `JSON` stores raw text (fast insert, slow re-parsing on read), while `JSONB` stores decomposed binary (slightly slower insert, fast indexing and querying).
- **Common Trap:** Thinking `JSONB` means you should put *every* column in one giant JSON blob—core relational columns (`id`, `user_id`, `status`, `created_at`) belong in typed SQL columns for smaller storage, better planner statistics, and foreign keys.
</details>

<details>
<summary>8. [Advanced] Why do LSM-tree NoSQL databases suffer from "space amplification" or "write amplification" during compaction?</summary>

- **Concise Answer (2–5 sentences):** Because SSTables are immutable, updates and deletes append new versions rather than overwriting old bytes, causing temporary **space amplification** (multiple stale copies of a key exist across SSTable levels). Background **compaction** merges SSTables to reclaim space and purge tombstones, which re-reads and re-writes existing data multiple times (**write amplification**), competing with live queries for disk I/O and CPU.
- **Go Deeper:** Size-Tiered Compaction (STCS) minimizes write amplification for write-heavy workloads but needs up to 50% free disk space; Leveled Compaction (LCS) keeps space amplification low (~10%) and speeds up reads at higher write amplification.
- **Likely Follow-Up:** *What happens if a Cassandra node's disk reaches 90% full under Size-Tiered Compaction?* — Compaction fails for lack of temporary disk space, tombstones pile up, and read latency spikes.
- **Common Trap:** Assuming LSM-trees have zero write amplification—they avoid *random* I/O, but compaction still incurs sequential write amplification.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Matching Workloads to NoSQL Types
Pick the best NoSQL type for each requirement and explain why:
1. Storing user session tokens with a 30-minute TTL at 200,000 req/sec.
2. Detecting circular money-laundering rings up to 5 hops deep across bank accounts.
3. Ingesting 500,000 IoT temperature readings/sec partitioned by `device_id` and sorted by `timestamp`.
4. Storing heterogeneous CMS articles (text, embedded galleries, polls, author metadata) fetched by `slug`.

<details>
<summary>Solution</summary>

1. **Key-Value (e.g., Redis):** $O(1)$ lookup by session ID, native TTL expiration, in-memory speed for 200k req/sec.
2. **Graph (e.g., Neo4j):** 5-hop cycle detection uses index-free adjacency without exponential SQL self-joins.
3. **Wide-Column (e.g., Cassandra / ScyllaDB):** LSM-tree handles 500k writes/sec with linear horizontal scaling; `(device_id, timestamp)` partition + clustering key makes time-range scans per device fast.
4. **Document (e.g., MongoDB):** Nested heterogeneous article blocks fit naturally in one JSON/BSON document indexed by `slug`.

</details>

### Problem 2: Document Schema Design (Embed vs. Reference)
You are building a blogging platform in MongoDB with `Users`, `Posts`, and `Comments` (viral posts can have 200,000+ comments).
1. Should `Comments` be embedded inside `Posts`? Why or why not?
2. Should the author's `username` and `avatar_url` be embedded inside each `Post`?

<details>
<summary>Solution</summary>

1. **No — Reference `Comments` in a separate collection** (with `post_id` indexed). Embedding 200,000 comments inside one `Post` risks exceeding MongoDB's 16 MB BSON limit and forces rewriting/fetching huge arrays on every comment or post load.
2. **Yes (Extended Reference Pattern) — Embed `author: { id, username, avatar_url }`** inside `Post` for fast feed rendering without joins, while keeping the full `Users` collection as the source of truth. If a user updates their avatar, update `Posts` asynchronously (or accept eventual consistency).

</details>

---

## 14. Further Reading
- [Martin Kleppmann — Designing Data-Intensive Applications, Chapter 2 & 3 (Data Models & LSM-Trees)](https://dataintensive.net/)
- [MongoDB Documentation — Data Modeling Introduction](https://www.mongodb.com/docs/manual/core/data-modeling-introduction/)
- [Apache Cassandra Documentation — Storage Engine](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage_engine.html)
- [Neo4j Documentation — Graph Database Concepts](https://neo4j.com/docs/getting-started/appendix/graphdb-concepts/)

---
**Navigation:** [Previous: Consistency Models](./05-consistency-models.md) | [Module Index](./README.md) | [Next: SQL vs NoSQL Decision Framework](./07-sql-vs-nosql-decision.md)
