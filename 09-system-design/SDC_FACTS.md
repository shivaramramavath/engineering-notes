# System Design Caching Update — Verified Facts (`SDC_FACTS.md`)

> Verified via web search and local CLI on 2026-12-16.

| Subject | Verified Fact | Source |
| :--- | :--- | :--- |
| **Node.js Runtime** | Local runtime is **Node.js `v24.11.1`** (Node 24 Maintenance LTS); **Node.js 26 (*Lithium*)** entered Active LTS in October 2026 (annual major release cycle starting with Node 27). | [nodejs.org](https://nodejs.org/en/about/previous-releases) |
| **Redis 8 Licensing & Features** | Redis 8 uses tri-license (**AGPLv3 / SSPLv1 / RSALv2**). Supports `maxmemory-policy` (`noeviction`, `allkeys-lru`, `allkeys-lfu`, `allkeys-random`, `volatile-lru`, `volatile-lfu`, `volatile-random`, `volatile-ttl`). | [redis.io](https://redis.io/docs/latest/operate/oss_and_stack/reference/eviction/) |
| **Redis Approximated LRU & LFU** | Approximated LRU samples `maxmemory-samples` (default `5`). LFU uses an 8-bit logarithmic counter (`0`–`255`) tuned by `lfu-log-factor` (default `10`) and `lfu-decay-time` (default `1` minute; `0` = no decay). | [redis.io](https://redis.io/docs/latest/operate/oss_and_stack/reference/eviction/) |
| **Redis `CLIENT TRACKING`** | Introduced in Redis 6.0: `CLIENT TRACKING ON [REDIRECT client-id] [BCAST] [PREFIX prefix] [NOLOOP]` pushes invalidation messages for server-assisted client-side caching. | [redis.io](https://redis.io/docs/latest/commands/client-tracking/) |
| **Valkey** | **Valkey 9.2** (`9.2.2`), **BSD-3-Clause** license (Linux Foundation). Added native hot-key detection (`HOTKEYS` / `HOTKEYS GET`) starting in `9.2.0`. | [valkey.io](https://valkey.io/) |
| **HTTP Caching (RFC 9111 & RFC 5861)** | **RFC 9111** (June 2022) obsoletes RFC 7234 for HTTP caching (`Cache-Control`, `ETag`, `Vary`, `Expires`). **RFC 5861** defines `stale-while-revalidate` and `stale-if-error`. | [rfc-editor.org RFC 9111](https://www.rfc-editor.org/rfc/rfc9111), [RFC 5861](https://www.rfc-editor.org/rfc/rfc5861) |
| **XFetch Stampede Prevention** | Vattani, Chierichetti, Lowenstein (*"Optimal Probabilistic Cache Stampede Prevention"*): probabilistic early refresh triggers when `remaining_ttl < -delta * beta * ln(rand())`. | [UCSD Paper](https://cseweb.ucsd.edu/~avattani/papers/cache_stampede.pdf) |
| **Scaling Memcache at Facebook** | Nishtala et al. (NSDI 2013): introduced **leases** (64-bit token on miss) to prevent thundering herds and stale sets, plus gutter pools for failover. | [USENIX NSDI 2013](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala) |
| **W-TinyLFU (Caffeine)** | Einziger, Friedman, Manes: Window-TinyLFU combines a small admission window LRU + Count-Min Sketch frequency filter + Segmented LRU main space for near-optimal hit ratios under Zipf & scan workloads. | [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki/Efficiency) |
