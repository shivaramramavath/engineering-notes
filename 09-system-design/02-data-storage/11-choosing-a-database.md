# Choosing a Database

> A first-principles framework, Mermaid decision flowchart, and trade-off matrix for selecting between Relational, Key-Value, Wide-Column, Document, Time-Series, Graph, Vector, OLAP, and Object stores.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [OLAP & Columnar Stores](./08-olap-and-columnar-stores.md), [Object Storage & Blobs](./09-object-storage-and-blobs.md), [File & Block Storage](./10-file-and-block-storage.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Plain-English Definition:** A systematic way to match your workload's **access patterns**, **consistency needs**, **read/write ratio**, and **scale** to the right storage engine—without falling into hype-driven architecture or premature polyglot persistence.
- **Why It Exists:** Every database engine makes hard physical trade-offs (B-Tree vs. LSM-Tree, row vs. columnar, single-leader ACID vs. leaderless AP). Picking the wrong store forces painful migrations later; picking *five* stores on day one creates operational chaos.

---

## 2. Intuition & Mental Model
Think of choosing a database like choosing a vehicle:
- **PostgreSQL (Relational):** A modern SUV—handles 90% of roads (ACID, joins, JSONB, full-text, even moderate vectors via `pgvector`) reliably until you need a freight train or a Formula 1 car.
- **Redis / Valkey (In-Memory KV):** A Formula 1 car—sub-millisecond speed, limited trunk space (RAM).
- **Cassandra / ScyllaDB / DynamoDB (Wide-Column / KV):** A fleet of cargo trucks—built for massive predictable write throughput and horizontal scale along a single partition key.
- **ClickHouse / Parquet (Columnar OLAP):** A warehouse sorting machine—terrible at moving 1 box, unbeatable at counting 1 billion boxes.
- **S3 / GCS (Object Store):** An infinite shipping port—cheap, durable, great for bulk blobs.

> **Core Invariant:** Start with the **simplest** database that meets your **write throughput, latency SLO, and consistency** requirements. Default to PostgreSQL unless a specific axis forces you out.

---

## 3. How It Works Inside

```mermaid
flowchart TD
    S["Start: Classify Payload & Access Pattern"] --> B{"Unstructured Blobs > 100 KB?"}
    B -->|Yes| S3["Object Storage (S3 / GCS) + CDN"]
    B -->|No| A{"Analytical Scans (GROUP BY / Billions of Rows)?"}
    A -->|Yes| OLAP["OLAP / Columnar (ClickHouse / Parquet+Trino)"]
    A -->|No| V{"Semantic Vector k-NN / Full-Text Search?"}
    V -->|Yes| VEC["Vector / Search (OpenSearch / Qdrant / pgvector)"]
    V -->|No| AC{"Strict Multi-Row ACID / Complex Joins?"}
    AC -->|Yes| RDB{"Write Scale > Single Primary?"}
    RDB -->|No| PG["PostgreSQL / MySQL (+ Read Replicas)"]
    RDB -->|Yes| NSQL["Sharded SQL (Vitess / Citus) or NewSQL (Spanner / CockroachDB)"]
    AC -->|No| K{"Massive Write / KV / Time-Series Scale?"}
    K -->|Yes| WC["Wide-Column / KV (DynamoDB / ScyllaDB / Cassandra) or TSDB"]
    K -->|No| DOC["Document / KV (MongoDB / Redis)"]
```
*Legend: Database selection decision tree starting from blob vs. structured data, analytical vs. transactional workload, and consistency/scale boundaries.*

### Five-Axis Evaluation Checklist
Before finalizing a choice in an interview or design doc, score the workload on five axes:
1. **Data Shape & Size:** Structured rows, nested JSON, time-series, graph edges, embeddings, or large blobs?
2. **Access Patterns:** Point lookup by ID, range scan by `(tenant_id, timestamp)`, full-text/k-NN search, or billion-row aggregations?
3. **Read:Write Ratio & Throughput:** `100:1` read-heavy (cache + read replicas) vs. `1:10` write-heavy (LSM-tree / wide-column / partitioned).
4. **Consistency & Transactions:** Strong serializability (payments/inventory) vs. eventual consistency (likes/telemetry/views).
5. **Latency SLO & Working Set:** `< 1 ms` (Redis/Valkey in RAM), `< 10 ms` (NVMe OLTP/KV), `100–500 ms` (OLAP/Search).

---

## 4. Worked Math / Estimation / Simulation

### Comparing Cost & Capacity for a 100 TB, 50,000 RPS Workload
Suppose a system stores `100 TB` of event/item data at `50,000` ops/sec (`80%` writes, `20%` reads):
1. **Single-Primary PostgreSQL (without sharding):**
   - `40,000` random writes/sec with 3 secondary B+Tree indexes = `160,000` index/page updates/sec + WAL sync.
   - **Bottleneck:** Single primary CPU, lock contention, and EBS IOPS saturate around `10k–30k` sustained writes/s; `100 TB` vacuum/backup times become unmanageable on one node.
2. **Sharded Wide-Column (Cassandra / ScyllaDB / DynamoDB):**
   - LSM-Tree converts random writes into sequential memtable + WAL appends.
   - Across `10` nodes (`10 TB/node`), each node handles only `4,000` writes/s + `1,000` reads/s—well within local NVMe capacity (`100k+` IOPS/node).
3. **If workload is `100 TB` of immutable analytics logs (`99%` append, `1%` dashboard scans):**
   - **ClickHouse** or **Parquet on S3** compresses `100 TB` raw $\rightarrow$ `~15–20 TB` on disk (`5x–6x`), cutting storage cost by ~80% and scanning 10x–100x faster than OLTP.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Early Stage / Normal):** One primary PostgreSQL + 1 read replica + Redis cache handles `95%` of startups cleanly (`< 5k` QPS, `< 2 TB`).
- **10x (Growth / Regional Spike):**
  - Read traffic saturates primary $\rightarrow$ add read replicas + Redis cache-aside.
  - Analytical dashboards slow down OLTP primary $\rightarrow$ offload via CDC (Debezium/Kafka) into ClickHouse or BigQuery/Snowflake.
  - Media/blobs bloat DB backups $\rightarrow$ move blobs to S3/GCS, store only URLs/keys in DB.
- **100x (Hyper-Scale / Global Spike):**
  - Write throughput exceeds single primary $\rightarrow$ shard horizontally (Vitess/Citus) or migrate high-write/KV tables to DynamoDB/ScyllaDB.
  - Cross-region latency violates SLOs $\rightarrow$ deploy multi-region read replicas, geo-partitioned shards, or globally distributed SQL (Spanner/CockroachDB).

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Premature polyglot sprawl** | Engineers debug 5 DBs; partial failures leave inconsistent state | Added Mongo + Neo4j + Elastic + Kafka on day 1 for simple CRUD | Consolidate on PostgreSQL (`JSONB`, `pg_trgm`, `pgvector`) until a single axis breaks |
| **Running OLAP on OLTP primary** | Checkout/login APIs time out every morning at 9 AM | BI team runs `GROUP BY` full-table scans on production OLTP | Route BI to a dedicated **read replica** or **CDC $\rightarrow$ OLAP store** |
| **Hot partition in NoSQL** | One shard hits 100% CPU while 19 shards sit at 5% during viral event | Partition key has low cardinality (e.g., `country` or `celebrity_id`) | Add write-sharding suffix (`celebrity_id#0..9`) or cache hot reads in Redis |
| **Connection pool exhaustion on spike** | App pods scale 10x $\rightarrow$ DB crashes with `too many connections` | Each pod opens 20 direct DB connections (`500 * 20 = 10,000`) | Put **PgBouncer / RDS Proxy / Vitess** connection pooler in front of DB |

---

## 7. Trade-Offs & Alternatives

| Category | Representative Engines | Strengths | Weaknesses |
| :--- | :--- | :--- | :--- |
| **Relational (OLTP)** | PostgreSQL 18, MySQL, Vitess | ACID, joins, rich indexing, mature tooling | Harder to shard writes horizontally |
| **Distributed SQL** | Google Spanner, CockroachDB, TiDB | Horizontal write scale + ACID + serializability | Higher write latency (`2–10 ms+` cross-AZ Raft/Paxos) |
| **Wide-Column / KV** | DynamoDB, ScyllaDB, Cassandra | Linear write scale, predictable `< 5 ms` p99 on PK | No joins, rigid query-first modeling, eventual consistency by default |
| **Document** | MongoDB, Firestore | Flexible nested schemas, developer velocity | Multi-doc ACID slower; large docs hurt cache/write amp |
| **In-Memory KV** | Redis 8, Valkey | Sub-millisecond latency, rich data structures | RAM cost, volatile unless AOF/RDB configured |
| **Columnar / OLAP** | ClickHouse, Snowflake, BigQuery | 10x–100x faster aggregations + high compression | Poor single-row updates/deletes |
| **Vector / Search** | OpenSearch, Qdrant, Milvus, `pgvector` | Full-text BM25, fuzzy match, HNSW semantic search | Not a primary source of truth; high RAM for HNSW |
| **Object Storage** | AWS S3, GCS | 11-nines durability, infinite capacity, cheapest $/TB | High TTFB (`20–100 ms`), immutable objects |

---

## 8. When to Use (and When NOT to Use)
- **Default Rule:** Start with **PostgreSQL** (+ **S3** for blobs + **Redis/Valkey** for hot cache/rate-limiting).
- **Specialize only when:**
  - Sustained writes exceed ~20k–50k/s or storage exceeds ~5–10 TB on one node $\rightarrow$ **Shard** or move hot write tables to **DynamoDB / ScyllaDB**.
  - Analytical scans hurt OLTP latency $\rightarrow$ **CDC to ClickHouse / Parquet**.
  - Text/vector relevance is core $\rightarrow$ **OpenSearch / Qdrant**.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] In a system design interview, when should you choose SQL (PostgreSQL) vs. NoSQL (DynamoDB/Cassandra)?</summary>

- **Concise Answer:** Choose SQL when you need **ACID transactions, complex joins, or evolving ad-hoc queries** at moderate scale. Choose Wide-Column/KV NoSQL when you have **massive, predictable write throughput** (`50k+` RPS), **simple key-based access patterns**, and need linear horizontal scaling.
- **Go Deeper:** Modern PostgreSQL handles `JSONB`, `uuidv7()`, partitioning, and `10k+` QPS easily; you don't need NoSQL just because your data is JSON or "web-scale."
- **Common Trap:** Saying "NoSQL is faster than SQL." On a single-node point lookup with an index, PostgreSQL and DynamoDB both take `~1 ms`. NoSQL wins on **horizontal write scalability** without manual sharding.
</details>

<details>
<summary>2. [Intermediate] How would you design storage for an e-commerce platform (orders, product catalog, reviews, product images, and sales analytics)?</summary>

- **Concise Answer:** Use **PostgreSQL** for users, inventory, and orders (ACID); **S3 + CDN** for product images; **OpenSearch** for full-text/faceted product search; **Redis** for cart/session/hot product cache; and **CDC $\rightarrow$ ClickHouse/Snowflake** for sales analytics.
- **Go Deeper:** Notice each store has a clear, non-overlapping responsibility, with PostgreSQL as the single source of truth for transactional state.
- **Common Trap:** Putting product images in PostgreSQL `BYTEA` columns or running sales dashboards directly against the orders table.
</details>

<details>
<summary>3. [Intermediate] Why shouldn't you use a Graph Database (e.g., Neo4j) by default for a social network's "friends" or "followers" feature?</summary>

- **Concise Answer:** Most social queries are 1-hop (`GET followers WHERE user_id = ?`) or 2-hop precomputed feeds—which scale much better on **sharded SQL / KV stores + Redis** (like Facebook's TAO on MySQL + Memcache) than on a single-primary graph DB.
- **Go Deeper:** Graph DBs shine for **deep, variable-depth traversals** (3–6+ hops: fraud rings, dependency graphs, knowledge graphs) where SQL self-joins explode.
- **Common Trap:** Hearing the word "connections/friends" and reflexively picking Neo4j without checking hop depth or write QPS.
</details>

<details>
<summary>4. [Advanced] You need global multi-region active-active writes with strict serializability (e.g., global financial ledger). What are your options and the physical cost?</summary>

- **Concise Answer:** Use **Distributed SQL** like **Google Spanner** or **CockroachDB**, which use Raft/Paxos + synchronized clocks (TrueTime/HLC). The physical cost is **speed-of-light cross-region RTT** (`50–150 ms` per commit) on cross-region quorums.
- **Go Deeper:** You can reduce latency by **geo-partitioning** rows (pinning EU user rows to EU Raft groups, US rows to US Raft groups) so 95% of writes only pay cross-AZ latency (`~2 ms`) instead of cross-continent latency.
- **Common Trap:** Promising `< 5 ms` global strongly consistent writes across continents—violates physics (`~150 ms` transatlantic RTT).
</details>

<details>
<summary>5. [Advanced] Your PostgreSQL database is at 85% CPU during a 10x traffic spike. How do you decide between vertical scaling, read replicas, caching, or migrating to DynamoDB?</summary>

- **Concise Answer:** First inspect `pg_stat_statements` to see if CPU is from **reads** or **writes**. If read-heavy (`80%+`), add **Redis cache** + **read replicas** (takes minutes). If write-heavy or connection-bound, add **PgBouncer**, batch writes, or **shard/offload** the hottest append-only table. Never attempt a live DB engine migration (PG $\rightarrow$ DynamoDB) during an incident!
- **Go Deeper:** Often 80% of CPU comes from 2 missing indexes or an N+1 query loop—always check query plans before re-architecting.
- **Common Trap:** Proposing "migrate to NoSQL" as an immediate fix for a traffic spike.
</details>

---

## 10. Further Reading
- [Designing Data-Intensive Applications — Ch. 2 & 3 (Kleppmann)](https://dataintensive.net/)
- [PostgreSQL 18 Documentation](https://www.postgresql.org/docs/18/)
- [ScyllaDB Architecture](https://www.scylladb.com/product/technology/)

---

**Navigation:** [Prev: File & Block Storage](./10-file-and-block-storage.md) | [Module Index](./README.md) | [Next: Data Modeling for Scale](./12-data-modeling-for-scale.md)
