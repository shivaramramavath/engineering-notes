# Module 02: Data Storage

> Choosing, sizing, and scaling the persistence layer—from ACID relational engines and document/key-value/wide-column stores to graph, time-series, full-text search, vector databases, and distributed storage internals.

---

## Learning Outcomes
By completing this module, you will be able to:
- Select the right storage engine for a workload based on **access patterns**, **consistency guarantees**, **latency SLAs**, and **cost**.
- Reason about **B-trees vs LSM-trees**, **inverted indexes**, and **HNSW/IVF-PQ vector graphs** under 1x -> 10x -> 100x load.
- Size storage clusters quantitatively (RAM working set, NVMe IOPS, shard counts, replication overhead, and compression ratios).
- Prevent storage-layer meltdowns during **traffic spikes** (connection storms, hot partitions, compaction stalls, and cache miss cascades).

---

## Prerequisites & Cross-References
- **System Design Foundations:** [`../00-foundations/README.md`](../00-foundations/README.md)
- **CS & System Design Summary:** [`../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../07-cs-fundamentals/system-design-fundamentals/README.md)
- **SQL & Relational Indexing:** [`../../01-languages/sql/README.md`](../../01-languages/sql/README.md)
- **MongoDB & Redis Integration:** [`../../03-backend/nodejs/README.md`](../../03-backend/nodejs/README.md)
- **RAG & Vector Indexing (LlamaIndex):** [`../../05-ai/llamaindex/README.md`](../../05-ai/llamaindex/README.md)

---

## Module Contents

| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `00` | [Relational Databases & When They Win](./00-relational-databases-and-when-they-win.md) | Intermediate | ACID, MVCC, PostgreSQL 18 (AIO, `uuidv7()`, skip scan), MySQL/Vitess | Complete |
| `01` | [Document Databases](./01-document-databases.md) | Intermediate | BSON/JSON locality, WiredTiger, embedded vs referenced schemas | Complete |
| `02` | [Key-Value Stores](./02-key-value-stores.md) | Intermediate | Consistent hashing, Dynamo-style quorums, LSM-trees, Bloom filters | Complete |
| `03` | [Wide-Column Stores](./03-wide-column-stores.md) | Intermediate | Bigtable, Cassandra, ScyllaDB, partition keys, SSTables, compaction | Complete |
| `04` | [Graph Databases](./04-graph-databases.md) | Intermediate | Index-free adjacency, property graphs, multi-hop traversals, supernodes | Complete |
| `05` | [Time-Series Databases](./05-time-series-databases.md) | Intermediate | Append-only chunks, Gorilla/delta-of-delta compression, cardinality explosions | Complete |
| `06` | [Search Engines & Inverted Indexes](./06-search-engines-and-inverted-indexes.md) | Intermediate | Elasticsearch/OpenSearch, tokenization, postings lists, BM25, FSTs | Complete |
| `07` | [Vector Databases](./07-vector-databases.md) | Advanced | ANN search, HNSW, IVF-PQ, recall vs latency/RAM, hybrid filtering | Complete |
| `08` | [OLAP & Columnar Stores](./08-olap-and-columnar-stores.md) | Intermediate | ClickHouse, Snowflake, Parquet, vectorized execution, SIMD | Complete |
| `09` | [Object Storage & Blobs](./09-object-storage-and-blobs.md) | Intermediate | S3 internals, multipart upload, erasure coding, cold tiering | Complete |
| `10` | [File & Block Storage](./10-file-and-block-storage.md) | Intermediate | EBS/NVMe block vs EFS/NFS POSIX file storage, IOPS & throughput | Complete |
| `11` | [Choosing a Database](./11-choosing-a-database.md) | Intermediate | Decision matrix across OLTP, NoSQL, search, vector, and OLAP | Complete |
| `12` | [Data Modeling for Scale](./12-data-modeling-for-scale.md) | Intermediate | Denormalization, shard keys, bucketing, hot-partition avoidance | Complete |
| `13` | [Indexing Strategies](./13-indexing-strategies.md) | Advanced | B-trees, LSM-trees, GIN/GiST, covering & partial indexes | Complete |
| `14` | [Transactions & Isolation Levels](./14-transactions-and-isolation.md) | Advanced | MVCC, Read Committed to Serializable, SSI, 2PC, deadlocks | Complete |
| `15` | Backups, PITR & Schema Migrations | Intermediate | WAL archiving, expand-contract online DDL, RPO/RTO restore drills | Planned |

---

**Navigation:** [Track Home](../README.md) | [Next: 00 Relational Databases](./00-relational-databases-and-when-they-win.md)
