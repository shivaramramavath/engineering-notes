# System Design Verified Facts (`SD_FACTS.md`)

> Baseline facts, primary sources, and URLs verified 2026-12-15.

## 1. Technologies & Protocols (Verified 2026)
- **Redis 8:** Tri-licensed under **AGPLv3** (OSI-approved), **SSPLv1**, and **RSALv2**; bundles JSON, Time Series, and vector sets into core (https://redis.io/). Valkey is the Linux Foundation BSD-3 fork.
- **Apache Kafka 4.0:** Completely removes Apache ZooKeeper; runs **KRaft** (Kafka Raft metadata mode) by default + KIP-848 next-gen consumer group protocol (https://kafka.apache.org/).
- **PostgreSQL 18:** Asynchronous I/O (AIO / `io_uring`-style) up to 3x faster cold sequential/bitmap scans, native `uuidv7()`, B-tree skip scan, virtual generated columns, temporal constraints, native OAuth 2.0 (https://www.postgresql.org/).
- **ScyllaDB (2026.x):** C++ Cassandra/DynamoDB-compatible (`Alternator` + `Alternator Streams`) (https://www.scylladb.com/).
- **Kubernetes Autoscaling:** HPA (custom/Prometheus metrics), VPA (`Off` mode recommended for stateful/real-time), KEDA (event-driven scale-from-zero on queue/topic lag) (https://kubernetes.io/docs/, https://keda.sh/).
- **HTTP/3 & QUIC:** RFC 9114 (HTTP/3) over RFC 9000 (QUIC/UDP), eliminating TCP head-of-line blocking; Envoy supports HTTP/1.1, HTTP/2, HTTP/3 (https://www.envoyproxy.io/).
- **Media Streaming:** HLS / LL-HLS & DASH for 1-to-many CDN broadcast; AV1 for bandwidth efficiency (high encode CPU/GPU); WebRTC (SFU) for sub-second interactive video; Media over QUIC (MoQ) emerging for ~1s cacheable delivery.

## 2. Primary Engineering Sources & Papers
- **Google SRE Book — Handling Overload (Ch. 21) & Cascading Failures (Ch. 22):** https://sre.google/sre-book/handling-overload/ , https://sre.google/sre-book/addressing-cascading-failures/
- **Latency Numbers Every Programmer Should Know (Modern Hardware 2020–2026):** L1 `0.5–0.7 ns`, L2 `2.5–4 ns`, L3 `8–15 ns`, Branch mispredict `3–8 ns`, Mutex `17–25 ns`, DDR5 RAM `70–100 ns`, NVMe 4KB random read `20–150 us`, NVMe 1MB seq `1 ms`, Same-DC RTT `500 us`, AWS cross-AZ RTT `~2 ms`, Transatlantic RTT `~150 ms`; LLM TTFT `250–1000 ms` hosted / `~75 ms` local, per-token `15–20 ms` (https://sre.google/).
- **Netflix Tech Blog (Open Connect, Prioritized Load Shedding, Zuul/Hystrix):** https://netflixtechblog.com/
- **Vitess (YouTube MySQL horizontal scaling, connection pooling, query limits):** https://vitess.io/docs/
- **Foundational Papers:** Dynamo (DeCandia et al., SOSP 2007), Bigtable (Chang et al., OSDI 2006), Spanner (Corbett et al., OSDI 2012), MapReduce (Dean & Ghemawat, OSDI 2004), Raft (Ongaro & Ousterhout, USENIX ATC 2014), Maglev (Eisenbud et al., NSDI 2016), Borg (Verma et al., EuroSys 2015), TAO (Bronson et al., USENIX ATC 2013), Scaling Memcache at Facebook (Nishtala et al., NSDI 2013), Chord (Stoica et al., SIGCOMM 2001).
