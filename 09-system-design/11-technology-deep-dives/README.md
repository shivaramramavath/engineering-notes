# Module 11: Technology Deep Dives

> Twenty production-grade deep dives into the core proxies, caches, databases, brokers, consensus stores, stream processors, orchestrators, and AI serving engines used in modern distributed systems—covering **internal mechanics**, **tuning & sizing math**, **failure modes**, and **10x / 100x unexpected-traffic behaviour**.

---

## How to Use This Module

1. **Know the internals, not just the brand name:** In senior/staff interviews, saying *"put Redis in front of Postgres"* is table stakes; explaining Redis's single-threaded `epoll` loop, fork copy-on-write risk, and cluster hash-slot migration under a 100x hot-key spike is what differentiates a strong design.
2. **Use the sizing math:** Each note includes concrete memory, IOPS, partition, or shard calculations so you can justify cluster counts and node SKUs in capacity planning.
3. **Stress-test every component:** Pay close attention to Section 5 (Failure Modes) and Section 6 (Behaviour Under Traffic Spikes) for thundering herds, retry storms, split-brain, and tail-latency amplification.

---

## Technology Deep Dives Index (`00`–`19`)

### Part 1: Proxies, Caches, Databases & Brokers (`00`–`09`)

| # | Technology | Category | Primary Focus |
| :-: | :--- | :--- | :--- |
| `00` | [NGINX & Envoy](./00-nginx-and-envoy.md) | Networking | L7 event-loop vs worker-thread proxies, xDS dynamic config, HTTP/2 & HTTP/3 |
| `01` | [HAProxy & L4 Load Balancing](./01-haproxy-and-l4-load-balancing.md) | Networking | L4/L7 proxying, DSR, Maglev consistent hashing, SYN floods & health-check storms |
| `02` | [Redis & Valkey](./02-redis-and-valkey.md) | Caching | Single-threaded event loop, RDB/AOF CoW forks, Cluster 16,384 slots, Redis 8 & Valkey |
| `03` | [Memcached](./03-memcached.md) | Caching | Multi-threaded slab allocator, LRU segmented eviction, `cas`, Facebook mcrouter patterns |
| `04` | [PostgreSQL Internals & Scaling](./04-postgresql-internals-and-scaling.md) | Storage | MVCC tuples, WAL & checkpoints, PgBouncer, PG 18 AIO / `uuidv7()` / B-tree skip scan |
| `05` | [MySQL InnoDB & Vitess](./05-mysql-innodb-and-vitess.md) | Storage | Clustered B+Tree index, buffer pool & redo/undo logs, Vitess VTGate/VTTablet sharding |
| `06` | [Apache Kafka](./06-apache-kafka.md) | Messaging | Append-only segmented log, zero-copy `sendfile`, ISR, Kafka 4.0 KRaft & KIP-848 |
| `07` | [RabbitMQ & NATS](./07-rabbitmq-and-nats.md) | Messaging | AMQP exchanges/Quorum Queues vs NATS Core subject routing & JetStream Raft |
| `08` | [Apache Cassandra & ScyllaDB](./08-apache-cassandra-and-scylladb.md) | Storage | LSM-tree + Memtable/SSTable, consistent hashing, STCS/LCS, ScyllaDB shard-per-core |
| `09` | [Elasticsearch & OpenSearch](./09-elasticsearch-and-opensearch.md) | Search | Lucene inverted index & FST, segment merges, shard sizing, JVM heap & circuit breakers |

### Part 2: Analytics, Object Storage, Consensus, Streaming & AI (`10`–`19`)

| # | Technology | Category | Primary Focus |
| :-: | :--- | :--- | :--- |
| `10` | [ClickHouse](./10-clickhouse.md) | Analytics | Columnar MergeTree engine, vectorized execution, sparse primary index, part explosion |
| `11` | [S3 & MinIO Object Storage](./11-s3-and-minio-object-storage.md) | Storage | Erasure coding, multipart upload, prefix partitioning, metadata bottlenecks & 503 SlowDown |
| `12` | [etcd & ZooKeeper](./12-etcd-and-zookeeper.md) | Consensus | Raft vs ZAB, linearizable reads (`ReadIndex`), MVCC/BoltDB, watch storms & quota limits |
| `13` | [Apache Flink](./13-apache-flink.md) | Streaming | Chandy-Lamport checkpoints, watermarks, RocksDB state backend, backpressure & skew |
| `14` | [Temporal Workflow Engine](./14-temporal-workflow-engine.md) | Compute | Durable execution event history, task queues, sticky workers, replay & shard scaling |
| `15` | [Prometheus & OpenTelemetry](./15-prometheus-and-opentelemetry.md) | Observability | Pull scraping vs OTLP push, TSDB Gorilla/XOR compression, cardinality explosions |
| `16` | [Kubernetes Scheduling & Autoscaling](./16-kubernetes-scheduling-and-autoscaling.md) | Compute | Scheduler filter/score, HPA, VPA (`Off` mode), KEDA scale-from-zero, cold starts |
| `17` | [Cloudflare Workers & Edge KV](./17-cloudflare-workers-and-edge-kv.md) | Edge Compute | V8 isolates vs containers, Anycast routing, Durable Objects vs eventually consistent KV |
| `18` | [pgvector, Qdrant & Milvus](./18-pgvector-qdrant-and-milvus.md) | AI / Vector | HNSW vs IVF-PQ, scalar/binary quantization, metadata pre/post-filtering, recall vs latency |
| `19` | [vLLM & Triton Inference Serving](./19-vllm-and-triton-inference-serving.md) | AI / Inference | PagedAttention & KV-cache, continuous batching, TTFT vs ITL, GPU memory & queueing |

---

**Navigation:** [Prev: Module 10 — Classic Design Problems](../10-classic-design-problems/README.md) | [Track Home](../README.md) | [First Deep Dive: 00 NGINX & Envoy](./00-nginx-and-envoy.md)
