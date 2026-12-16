# 02 — Database Selection Decision Tree

> Rapid storage-engine selection guide across Relational, NoSQL, NewSQL, Time-Series, Search, Graph, Vector, and Object stores.

---

## 1. Selection Decision Tree

```mermaid
flowchart TD
    S["Start: Primary Data Access Pattern?"] --> Q1{"Binary / Media > 100 KB?"}
    Q1 -->|Yes| OBJ["Object Store (S3 / GCS) + CDN"]
    Q1 -->|No| Q2{"Strict ACID + Complex Joins?"}
    Q2 -->|Yes| Q3{"Write Scale > 1-2 nodes?"}
    Q3 -->|No| PG["PostgreSQL 18 / MySQL"]
    Q3 -->|Yes| NEW["NewSQL / Sharded SQL<br/>(Spanner, CockroachDB, Vitess)"]
    Q2 -->|No| Q4{"Time-ordered Metrics / Logs?"}
    Q4 -->|Yes| TS["TSDB / Columnar<br/>(Timescale, ClickHouse)"]
    Q4 -->|No| Q5{"Full-text / Vector Search?"}
    Q5 -->|Yes| SRCH["OpenSearch / pgvector / Qdrant"]
    Q5 -->|No| Q6{"Key-Value / Wide-Column<br/>Massive Write Scale?"}
    Q6 -->|Yes| KV["DynamoDB / ScyllaDB / Cassandra"]
    Q6 -->|No| DOC["Document / Graph<br/>(MongoDB / Neo4j)"]
```
*Legend: Match the primary access pattern first; use CDC/outbox to sync secondary indexes (search, analytics, vector) asynchronously.*

---

## 2. Database Comparison Matrix (2026 Baseline)

| Category | Examples | Consistency | Scaling Model | Sweet Spot | Avoid When |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Relational (OLTP)** | **PostgreSQL 18** (`io_uring` AIO, native `uuidv7()`, skip scan), MySQL | Strong (ACID) | Vertical + read replicas; manual/Vitess sharding | Financial ledgers, SaaS metadata, complex joins | `> 50K` sustained write TPS on a single primary |
| **Sharded / NewSQL** | Vitess (MySQL), CockroachDB, Google Spanner | Strong / Serializable | Horizontal auto-sharding (Raft / Paxos) | Global multi-region ACID, high write TPS | Ultra-low-latency (`< 2 ms`) cross-region writes |
| **Wide-Column / KV** | **ScyllaDB 2026.x** (C++, Alternator DynamoDB API), Cassandra, DynamoDB | Tunable (`QUORUM` / `ONE`) | Masterless ring / consistent hashing | Write-heavy logs, IoT, time-bucketed feeds, user profiles | Ad-hoc joins, multi-row ACID transactions |
| **Document** | MongoDB, Firestore | Tunable (per-op / multi-doc ACID) | Replica sets + range/hash sharding | Evolving schemas, product catalogs, CMS | Deep relational normalization / heavy joins |
| **Time-Series / OLAP** | TimescaleDB, InfluxDB, ClickHouse | Eventual / Batch | Time-partitioned chunks + columnar compression | Metrics, telemetry, clickstreams, rollups | Point updates/deletes on arbitrary historical rows |
| **Search & Vector** | OpenSearch, Elasticsearch, Qdrant, `pgvector` | Near-real-time (`~1 s` refresh) | Sharded inverted index + HNSW graphs | Full-text, fuzzy, geo, RAG semantic retrieval | Primary source of truth (no durable ACID) |
| **Graph** | Neo4j, Amazon Neptune | ACID (single) / Eventual | Index-free adjacency | 3+ hop traversals, fraud rings, social graphs | Flat tabular aggregations |
| **Object / Blob** | AWS S3, GCS, MinIO | Strong read-after-write | Virtually infinite | Images, video segments, backups, Parquet lakes | Small frequent mutations (`< 10 KB` rows) |

---

## 3. Storage Engine Internals Cheat Table

| Engine Type | Examples | Read Path | Write Path | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **B+ Tree** | PostgreSQL, MySQL InnoDB | `O(log N)` predictable (`3–4` page hops) | In-place page update + WAL (random I/O) | Read-heavy OLTP, point & range queries |
| **LSM Tree** | RocksDB, Cassandra, ScyllaDB | Check MemTable -> Bloom filter -> SSTables (higher read amp) | Append-only WAL + MemTable -> sequential flush (fast writes) | Write-heavy ingestion, time-ordered keys |

---

## 4. Behavior Under 10x and 100x Unexpected Traffic

| Load Multiplier | Failure Mode by DB Type | Mitigation |
| :--- | :--- | :--- |
| **10x Read Spike** | PostgreSQL/MySQL CPU & connection pool exhaustion (`max_connections`) | PgBouncer / Vitess connection pooling, read replicas, Redis cache-aside |
| **10x Write Spike** | LSM-tree compaction debt causes write stalls & p99 spikes; B+ Tree WAL fsync saturation | Batch writes, asynchronous buffering via Kafka/SQS, tune compaction I/O |
| **100x Hot-Partition Spike** | Viral celebrity key saturates a single shard in DynamoDB/ScyllaDB/Vitess | Write-sharding (`key#0..N` suffix), read caching, adaptive hot-key splitting |
| **100x Connection Storm** | Thundering herd reconnects exhaust DB memory/FDs before queries even run | Proxy/pooler in front of DB + jittered exponential backoff on clients |

---

## 5. Quick Failure-Mode Checklist
- **Using UUIDv4 as PK in PostgreSQL/MySQL?** Random B-tree page splits destroy write throughput; use **PostgreSQL 18 native `uuidv7()`** or ULID/Snowflake IDs.
- **Unbounded partitions in Cassandra/ScyllaDB?** Keep partitions `< 100 MB` (bucket by time, e.g., `(user_id, YYYY-MM)`).
- **Using Search (OpenSearch) as primary DB?** Always keep PostgreSQL/DynamoDB as source of truth and sync via CDC/Outbox.

---

**Navigation:** [Previous: 01 Capacity Estimation Formulas](./01-capacity-estimation-formulas.md) | [Module Index](./README.md) | [Next: 03 Caching & Invalidation Cheatsheet](./03-caching-and-invalidation-cheatsheet.md)
