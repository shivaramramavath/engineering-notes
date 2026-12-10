# SQL vs. NoSQL Decision Framework

> **Summary:** Choosing between SQL (relational / distributed SQL) and NoSQL is an engineering trade-off driven by data relationships, consistency requirements, query flexibility, and write/storage scaling—not hype.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [ACID vs BASE](./03-acid-vs-base.md), [NoSQL Database Types](./06-nosql-types.md) |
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

The **SQL vs. NoSQL Decision Framework** is a structured rubric for selecting the right operational database paradigm for a system or microservice:
- **SQL (Relational / NewSQL):** Fixed/enforced schema, normalized tables, arbitrary `JOIN`s, strong ACID transactions, and declarative ad-hoc querying (PostgreSQL, MySQL, CockroachDB, Spanner).
- **NoSQL (Key-Value, Document, Wide-Column, Graph):** Specialized data models, schema-on-read flexibility, query-driven denormalization, and effortless horizontal sharding/write scale (Redis, DynamoDB, MongoDB, Cassandra, Neo4j).

---

## 2. Why It Exists

In system design interviews and real-world architecture reviews, picking a database without justifying *why* is a red flag. Over-engineering with Cassandra for a 50 GB relational app creates unnecessary operational pain, while forcing 1M writes/sec of IoT telemetry into a single-node PostgreSQL instance hits vertical scaling walls. A crisp decision framework aligns data shape, consistency, and scale with the right engine.

---

## 3. Intuition & Analogy

- **SQL is a Swiss Army Knife / Precision Machine Shop:** Structured, reliable, enforces strict tolerances (schemas & foreign keys), and handles almost any unexpected query you throw at it later—until the workload grows so massive you need specialized assembly-line robots.
- **NoSQL is a Specialized Power Tool:** A nail gun (Cassandra) drives 1,000 nails a minute effortlessly, and a laser cutter (Neo4j) traces complex paths in seconds—but you wouldn't use a nail gun to saw a board (ad-hoc `JOIN`s).

---

## 4. How It Works

### Decision Flowchart

```mermaid
flowchart TD
    Start[New Workload / Service] --> Q1{"Need multi-row ACID, complex JOINs, or ad-hoc queries?"}
    Q1 -->|Yes| Q2{"Exceeds single-node write/storage limits?"}
    Q2 -->|No| PG["Relational SQL (PostgreSQL / MySQL)"]
    Q2 -->|Yes| NSQL["Distributed SQL / Sharded SQL (CockroachDB, Spanner, Vitess)"]
    Q1 -->|No| Q3{"Primary Access Pattern?"}
    Q3 -->|O(1) Key Lookup / Cache| KV["Key-Value (Redis, DynamoDB)"]
    Q3 -->|Nested Docs / Evolving Schema| DOC["Document (MongoDB, Postgres JSONB)"]
    Q3 -->|Massive Write Stream / Time-Series| WC["Wide-Column (Cassandra, ScyllaDB)"]
    Q3 -->|3+ Hop Traversals| GR["Graph (Neo4j, Neptune)"]
```

### The 5 Core Decision Axes
1. **Data Structure & Relationships:** Highly interconnected many-to-many entities with strict referential integrity $\to$ **SQL**. Hierarchical self-contained aggregates $\to$ **Document**. Deep graph edges $\to$ **Graph**.
2. **Consistency & Transaction Scope:** Financial ledgers, inventory, bookings requiring multi-row ACID $\to$ **SQL / Distributed SQL**. View counts, caches, telemetry $\to$ **NoSQL**.
3. **Query Flexibility vs. Known Access Patterns:** Unpredictable BI/reporting/ad-hoc filters $\to$ **SQL**. Fixed, high-throughput access paths known upfront $\to$ **NoSQL**.
4. **Write & Storage Scale:** Fits on 1 primary + read replicas (< 10 TB, < 20k writes/sec) $\to$ **PostgreSQL/MySQL** is usually simplest and fastest. Exceeds single-node write/storage ceiling $\to$ **Wide-Column / Key-Value / Distributed SQL**.
5. **Operational & Team Maturity:** Polyglot persistence adds deployment, backup, monitoring, and hiring overhead—default to **PostgreSQL** unless a specific bottleneck justifies adding a second store.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Polyglot Persistence** | Using multiple specialized databases in one system (e.g., PostgreSQL for orders + Redis for sessions + Elasticsearch for search). |
| **Distributed SQL (NewSQL)** | Horizontally sharded SQL databases that preserve ACID and SQL semantics via Raft/Paxos + 2PC (Spanner, CockroachDB, TiDB). |
| **Schema-on-Write** | Enforcing types, constraints, and structure before data is stored (SQL). |
| **Schema-on-Read** | Interpreting structure dynamically in application code when reading (NoSQL). |
| **Vertical vs. Horizontal Scaling** | Scaling up (bigger CPU/RAM/NVMe on one box) vs. scaling out (sharding across many commodity nodes). |

---

## 6. Worked Example / Numerical

### Problem: Sizing & Selecting a Database for a Ride-Hailing App
A ride-hailing platform has two distinct workloads:
1. **Workload A — Trip Billing & Driver Payouts:**
   - 500 rides/sec peak ($\approx 43\text{M}$ rides/day, $\sim 50\text{ GB/year}$).
   - Must atomically debit rider, credit driver, record platform fee, and support ad-hoc finance audits (`JOIN`s across `users`, `rides`, `invoices`).
   - **Choice:** **PostgreSQL (SQL)**. 500 writes/sec and 50 GB/year fit effortlessly on a single primary + read replicas, and strict ACID + foreign keys prevent money leaks.
2. **Workload B — Live Driver GPS Locations:**
   - 1,000,000 active drivers sending GPS pings every 4 seconds = **$250,000\text{ writes/sec}$**!
   - Each ping only overwrites `(driver_id -> lat, lon, updated_at)` with a 5-minute TTL; losing 1 ping for 4 seconds is harmless.
   - **Choice:** **Redis Geospatial / Key-Value** (for current live location in RAM) + **Cassandra / Time-Series** (if historical GPS breadcrumbs are archived). Putting 250k updates/sec into a single PostgreSQL primary would saturate WAL I/O and vacuuming.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Defaulting to SQL (PostgreSQL/MySQL):**
  - *Pros:* Enforces data integrity at the DB layer, supports unpredictable future queries, mature tooling, and modern hardware scales vertically surprisingly far (64+ cores, 512 GB RAM, NVMe).
  - *Cons:* Harder to scale *writes* horizontally once a single primary saturates; schema migrations on multi-terabyte tables require care (`CONCURRENTLY`, gh-ost).
- **Choosing NoSQL:**
  - *Pros:* Built-in horizontal sharding, high write throughput (LSM-trees), flexible document schemas.
  - *Cons:* Application must handle denormalization sync, lack of ad-hoc joins, and eventual consistency edge cases.

---

## 8. Comparison Table

| Criterion | Relational SQL (PostgreSQL/MySQL) | Distributed SQL (CockroachDB/Spanner) | NoSQL (DynamoDB/Cassandra/MongoDB) |
| :--- | :--- | :--- | :--- |
| **Schema** | Strict (Schema-on-Write) | Strict (Schema-on-Write) | Flexible / Query-driven (Schema-on-Read) |
| **Joins & Ad-Hoc Queries** | Native, full optimizer | Native (cross-shard shuffle) | Limited / Unsupported (denormalize) |
| **ACID Transactions** | Full, low-latency (single node) | Full across shards (higher RTT) | Scoped (single-key/doc or limited multi-item) |
| **Write Scaling** | Vertical (or manual sharding) | Horizontal (auto-sharded) | Horizontal (native auto-sharding) |
| **Operational Complexity** | Low | Medium–High | Low (managed DynamoDB) to High (self-hosted Cassandra) |

---

## 9. Real-World Usage

- **The "Boring Technology" Default:** Most startups and mid-size systems start on **PostgreSQL** (using `JSONB` for semi-structured attributes and read replicas for read scaling) and only introduce Redis (caching/rate limits) or Cassandra/DynamoDB when a concrete write or latency bottleneck appears.
- **Polyglot Production Stack:** A typical large-scale e-commerce backend uses **PostgreSQL** (orders, payments, inventory), **Redis** (cart/session cache), **Elasticsearch** (product search), and **ClickHouse/Snowflake** (analytics).

---

## 10. Common Misconceptions

1. **"SQL databases don't scale."**
   - *Reality:* A well-indexed single PostgreSQL/MySQL primary handles tens of thousands of QPS and terabytes of data; read replicas scale reads further, and **Vitess** (YouTube/Slack), **Citus**, **CockroachDB**, and **Spanner** scale SQL horizontally to millions of QPS.
2. **"NoSQL is always faster than SQL."**
   - *Reality:* On a dataset that fits in RAM/buffer pool, a single-node PostgreSQL point lookup is often *faster* than a distributed NoSQL query that has to hop through a coordinator/router across the network.
3. **"We should use MongoDB because our requirements might change."**
   - *Reality:* Changing relationships (e.g., turning a 1-to-1 embedded object into a many-to-many entity) is actually *harder* in a denormalized NoSQL database than adding a join table in SQL!

---

## 11. Quick Revision

- **Start with SQL (PostgreSQL)** when you need multi-row ACID, relational integrity, `JOIN`s, or ad-hoc queries and fit on a single primary + replicas.
- **Move to Distributed SQL** when you need SQL + ACID *and* exceed single-node write/storage capacity.
- **Choose NoSQL** when your workload has **known, fixed access patterns** plus one of: $O(1)$ key-value/cache speed (Redis), massive write ingestion (Cassandra), nested polymorphic documents (MongoDB), or 3+ hop graph traversals (Neo4j).
- **Polyglot persistence** is powerful, but every extra database adds operational and consistency-sync overhead.
- **1-Minute Spoken Interview Answer:** "The SQL versus NoSQL decision comes down to data relationships, consistency needs, query flexibility, and write scale. I default to relational SQL like PostgreSQL when data is relational, requires multi-row ACID transactions, or needs ad-hoc joins and reporting—modern vertical hardware plus read replicas handles far more traffic than people assume. I choose NoSQL when access patterns are well-known and a specific bottleneck demands it: Redis for sub-millisecond key-value caching, Cassandra for massive append-heavy write streams, MongoDB for evolving nested documents, or Neo4j for multi-hop graph traversals. And if you need both horizontal write scale and full SQL ACID, distributed SQL like CockroachDB or Spanner bridges the gap."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] When should you choose a Relational (SQL) database over NoSQL?</summary>

- **Concise Answer (2–5 sentences):** Choose SQL when your data has clear relational structure (many-to-many relationships, foreign keys), requires multi-row ACID transactions (payments, inventory, bookings), or needs flexible ad-hoc queries and joins that you cannot fully predict upfront. Unless your write throughput or storage exceeds a single modern primary node (tens of thousands of writes/sec or 10+ TB), a relational database is simpler and safer.
- **Go Deeper:** Even if you have some semi-structured fields, PostgreSQL's `JSONB` lets you keep ACID and joins for core tables while storing flexible metadata.
- **Likely Follow-Up:** *What if you have 95% reads and 5% writes?* — SQL with read replicas handles read-heavy workloads easily; high read QPS alone is rarely a reason to abandon SQL.
- **Common Trap:** Saying "choose SQL only for small apps"—SQL powers massive financial and SaaS systems via read replicas and sharding (e.g., Vitess).
</details>

<details>
<summary>2. [Basic] When is NoSQL genuinely a better fit than SQL?</summary>

- **Concise Answer (2–5 sentences):** NoSQL wins when your access patterns are fixed and you hit a dimension where traditional RDBMS struggles: extreme horizontal write throughput (e.g., 100k+ IoT events/sec in Cassandra), ultra-low-latency in-memory structures (Redis), deeply nested evolving documents read/written as a single unit (MongoDB), or multi-hop graph traversals (Neo4j).
- **Go Deeper:** Managed serverless NoSQL like DynamoDB also shines when you want predictable single-digit-millisecond latency at any scale without managing shard rebalancing.
- **Likely Follow-Up:** *Why not use NoSQL for everything if it scales horizontally?* — You lose ad-hoc joins, foreign-key integrity, and simple multi-table transactions, pushing significant complexity into application code.
- **Common Trap:** Answering "because we don't want to write migrations"—schema-on-read still requires handling old document versions in application code.
</details>

<details>
<summary>3. [Intermediate] How do you decide between PostgreSQL, MongoDB, and Cassandra for a new microservice?</summary>

- **Concise Answer (2–5 sentences):** Pick **PostgreSQL** if the service needs relational integrity, multi-table transactions, or flexible querying. Pick **MongoDB** if the service owns self-contained, deeply nested JSON aggregates whose attributes vary wildly by item type and rarely need cross-collection joins. Pick **Cassandra** only if write throughput or data volume will outgrow a single node (e.g., massive time-series or messaging logs) and every read query can be served by a pre-designed partition + clustering key.
- **Go Deeper:** Notice how Cassandra's lack of ad-hoc secondary indexes makes it a poor general-purpose CRUD store compared to PostgreSQL or MongoDB.
- **Likely Follow-Up:** *What if the service needs horizontal write scaling AND relational ACID?* — Consider **Distributed SQL** (CockroachDB, TiDB, Spanner) or **sharded PostgreSQL/MySQL** (Citus, Vitess).
- **Common Trap:** Picking Cassandra "just in case we get huge"—its query-driven modeling slows down early product iteration drastically.
</details>

<details>
<summary>4. [Intermediate] What is the trade-off of "Polyglot Persistence" (using 3–4 different databases in one product)?</summary>

- **Concise Answer (2–5 sentences):** Polyglot persistence lets each workload use the optimal engine (e.g., Postgres for billing, Redis for sessions, Elasticsearch for search), maximizing performance per component. However, it introduces **data synchronization complexity** (dual-writes or CDC pipelines that lag and can drift), **operational overhead** (backups, upgrades, security patching for 4 engines), and **cognitive load** on engineers.
- **Go Deeper:** You should only add a new database technology when an existing one demonstrably cannot meet latency, throughput, or modeling requirements.
- **Likely Follow-Up:** *How do you keep PostgreSQL and Elasticsearch in sync reliably?* — Use **CDC (Change Data Capture)** via Debezium reading PostgreSQL's WAL into Kafka, rather than error-prone dual-writes in application code.
- **Common Trap:** Updating Postgres and Redis/Elasticsearch in two separate app calls without handling partial failure (classic dual-write inconsistency).
</details>

<details>
<summary>5. [Intermediate] Why is "rapidly changing requirements" actually a risky reason to pick NoSQL?</summary>

- **Concise Answer (2–5 sentences):** Adding an optional column in SQL (`ALTER TABLE ... ADD COLUMN`) is fast and safe, whereas changing *how you query* data in a denormalized NoSQL store (like Cassandra or DynamoDB) often requires creating a new table, dual-writing, and backfilling terabytes of existing records. Because NoSQL optimizes for *known* access patterns, shifting product queries hurts NoSQL far more than SQL.
- **Go Deeper:** Schema flexibility in MongoDB helps when adding *new fields* inside an existing document, not when adding *new cross-entity query paths*.
- **Likely Follow-Up:** *In PostgreSQL, when is `ALTER TABLE` dangerous?* — Adding a column with a volatile default (pre-PG11) or rewriting a table/adding a `NOT NULL` check without `NOT VALID` acquires an `ACCESS EXCLUSIVE` lock that blocks traffic.
- **Common Trap:** Confusing "flexible document fields" with "flexible query patterns."
</details>

<details>
<summary>6. [Advanced] Compare Sharded MySQL/PostgreSQL (Vitess/Citus) vs. NewSQL (CockroachDB/Spanner) vs. NoSQL (DynamoDB) at massive scale.</summary>

- **Concise Answer (2–5 sentences):** **Vitess/Citus** scale familiar MySQL/Postgres engines horizontally, keeping single-shard queries fast while making cross-shard transactions/joins limited or manual. **CockroachDB/Spanner** provide transparent, automatic sharding with full cross-shard ACID via Raft/Paxos + 2PC, at the cost of higher cross-node commit latency and operational complexity. **DynamoDB** trades arbitrary joins and cross-partition SQL for predictable $O(1)$ latency, serverless scaling, and low operational burden.
- **Go Deeper:** Many hyper-scale companies (like Slack with Vitess) prefer sharded MySQL/Postgres because single-shard queries remain pure local B+ tree lookups with predictable performance.
- **Likely Follow-Up:** *When does CockroachDB's cross-shard 2PC latency become a bottleneck?* — When transactions frequently touch keys across multiple shards in different geographic regions.
- **Common Trap:** Thinking Distributed SQL has zero latency overhead compared to single-node SQL.
</details>

<details>
<summary>7. [Advanced] Design the storage layer for an Instagram-like app: what goes in SQL vs. NoSQL?</summary>

- **Concise Answer (2–5 sentences):** User accounts, authentication, and billing/creator payouts go in **PostgreSQL** (strict ACID, low write volume relative to views). Media files go in **Object Storage (S3) + CDN**. High-volume timelines/feeds, view/like counters, and active session caches go in **Redis / Cassandra / DynamoDB** where massive read/write throughput and fan-out matter more than multi-table joins.
- **Go Deeper:** Notice the separation between the **system of record** (relational/ACID) and **derived/high-velocity views** (caches/feeds).
- **Likely Follow-Up:** *How do you handle the "celebrity fan-out" problem in the feed store?* — Use a hybrid push/pull model: push post IDs to followers' Redis feeds for normal users, and pull/merge celebrity posts at read time.
- **Common Trap:** Putting actual image/video blobs inside either PostgreSQL or MongoDB instead of S3 + CDN.
</details>

<details>
<summary>8. [Advanced] What is the "Dual-Write Problem" when combining SQL and NoSQL, and how do you solve it?</summary>

- **Concise Answer (2–5 sentences):** If an application writes to PostgreSQL and then writes to Elasticsearch/Redis/Cassandra in two separate calls, a crash or network timeout between them leaves the two stores permanently out of sync—and reordering concurrent requests can leave Store A with Write 2 and Store B with Write 1. You solve it by making **one store the single source of truth** (PostgreSQL) and streaming changes asynchronously via **Transactional Outbox + CDC (Debezium/Kafka)** in log order.
- **Go Deeper:** Because WAL/binlog is totally ordered, CDC guarantees both stores converge in the exact commit order without distributed 2PC locks.
- **Likely Follow-Up:** *Does CDC give you immediate consistency in the second store?* — No, it is eventually consistent (typically 50–500 ms lag).
- **Common Trap:** Wrapping two separate DB writes in a `try/catch` block and assuming that makes them atomic.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Database Selection Scenarios
For each scenario, choose the best primary database (`PostgreSQL`, `CockroachDB`, `Redis`, `MongoDB`, `Cassandra`, or `Neo4j`) and state one key reason:
1. A B2B SaaS CRM with 50,000 companies, complex reporting filters, and strict billing/subscription invoices.
2. A global multi-region banking ledger requiring strict serializable ACID across continents.
3. A real-time fraud network analyzing shared devices, cards, and addresses across 4+ hops.
4. A telemetry pipeline ingesting 300,000 metrics/sec from smart meters, queried by `(meter_id, day)`.

<details>
<summary>Solution</summary>

1. **PostgreSQL:** Relational CRM entities, ad-hoc reporting filters, strict billing ACID, easily fits on 1 primary + read replicas.
2. **CockroachDB (or Google Spanner):** Global horizontal scale with full cross-shard ACID transactions.
3. **Neo4j:** 4+ hop relationship traversal uses index-free adjacency.
4. **Cassandra:** Sustained 300k writes/sec via LSM-trees with `(meter_id, timestamp)` partition + clustering key.

</details>

### Problem 2: Diagnosing a Bad Choice
A team built an e-commerce order system in **Cassandra** using `orders_by_id` and `orders_by_user`. Now Product wants a new admin dashboard: *"Filter orders by `status`, `created_at` range, and `payment_method`, sorted by `total_amount`."* Why is this painful in Cassandra, and what would you do?

<details>
<summary>Solution</summary>

Cassandra cannot efficiently filter or sort by arbitrary non-partition-key columns without full-cluster scatter-gather scans.
- **Short-term fix:** Stream `orders` via CDC into **Elasticsearch** or an **OLAP warehouse (ClickHouse/Snowflake)** for the admin dashboard.
- **Architectural lesson:** Order management systems (moderate write volume, rich admin/support queries, ACID inventory/payments) are usually much better served by **PostgreSQL** in the first place.

</details>

---

## 14. Further Reading
- [Martin Kleppmann — Designing Data-Intensive Applications, Chapter 1 & 2](https://dataintensive.net/)
- [AWS Architecture Blog — Choosing the Right Database for Your Workload](https://aws.amazon.com/products/databases/)
- [Dan McKinley — Choose Boring Technology](https://boringtechnology.club/)

---
**Navigation:** [Previous: NoSQL Database Types](./06-nosql-types.md) | [Module Index](./README.md) | [Next: OLTP vs OLAP & Data Warehousing](./08-oltp-vs-olap-and-warehousing.md)
