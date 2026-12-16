# Module 03: Caching (`03-caching`)

> A complete, spike-resilient guide to caching—from why caches exist and read/write patterns to stampede/penetration defences, distributed architectures, HTTP/CDN caching, operations, and a verified multi-level reference module.

| Metadata | Value |
| :--- | :--- |
| **Module** | `03-caching` (19 Notes: `00`–`18`) |
| **Level** | Beginner -> Principal |
| **Prerequisites** | [Networking & Edge](../01-networking-and-edge/README.md), [Storage & Databases](../02-data-storage/README.md) |
| **Status** | Complete |

---

## Module Reading Map

```mermaid
flowchart LR
    F[00-04 Foundations & Patterns] --> E[05-06 Eviction & LRU/LFU]
    E --> S[07-10 Failure Modes & Spikes]
    S --> D[11-13 Multi-Level, Distributed & Consistency]
    D --> O[14-16 HTTP/CDN, Ops & Pitfalls]
    O --> R[17-18 Reference Module & Interview]
```

*Legend: Read sequentially from foundations (`00–06`), master 10x–100x failure defences (`07–10`), scale across nodes/tiers (`11–13`), harden production (`14–16`), and synthesize (`17–18`).*

---

## Complete Note Index (`00`–`18`)

### Part I: Foundations, Patterns & Policies
| # | Note | Focus |
| :--- | :--- | :--- |
| `00` | [Why, Where, and What to Cache](./00-why-where-and-what-to-cache.md) | Latency math, cache hierarchy, Zipf distributions, what not to cache |
| `01` | [Read Patterns](./01-read-patterns.md) `[code]` | Cache-Aside, Read-Through, Refresh-Ahead, single-flight read path |
| `02` | [Write Patterns](./02-write-patterns.md) `[code]` | Write-Through, Write-Behind (durable vs volatile), Write-Around |
| `03` | [TTL, Expiry, and Jitter](./03-ttl-expiry-and-jitter.md) `[code]` | Active vs lazy expiry, sliding vs absolute TTL, jitter against avalanches |
| `04` | [Invalidation Strategies](./04-invalidation-strategies.md) `[code]` | Delete vs update, delayed double-delete, CDC outbox, tag/generation invalidation |
| `05` | [Eviction Policies](./05-eviction-policies.md) | Redis `maxmemory-policy` (`allkeys-*`, `volatile-*`), FIFO/LIFO/LRU/LFU/ARC |
| `06` | [LRU, LFU, and Modern Admission Policies](./06-lru-lfu-and-modern-admission-policies.md) `[code]` | Exact vs approximated LRU, 8-bit LFU, W-TinyLFU (Caffeine) |

### Part II: Failure Modes & 10x–100x Traffic Spikes
| # | Note | Focus |
| :--- | :--- | :--- |
| `07` | [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md) | Canonical separation: Stampede, Breakdown, Penetration, Avalanche |
| `08` | [Stampede and Breakdown Protection](./08-stampede-and-breakdown-protection.md) `[code]` | Single-flight coalescing, distributed mutex/leases, XFetch, SWR |
| `09` | [Penetration and Avalanche Defences](./09-penetration-and-avalanche-defences.md) `[code]` | Bloom/Cuckoo filters, negative caching, jitter, circuit breakers, warm-up |
| `10` | [Hot Keys and Big Keys](./10-hot-keys-and-big-keys.md) | Hot-key detection, L1 promotion, key replication, big-key chunking & `UNLINK` |

### Part III: Multi-Level, Distributed & Consistency
| # | Note | Focus |
| :--- | :--- | :--- |
| `11` | [Local, Distributed, and Multi-Level Caches](./11-local-distributed-and-multi-level-caches.md) `[code]` | L1 + L2 topology, serialization, Redis `CLIENT TRACKING` / Pub/Sub |
| `12` | [Distributed Cache Architecture](./12-distributed-cache-architecture.md) | Consistent hashing + vnodes, Redis Cluster hash slots, Memcached + Mcrouter |
| `13` | [Consistency and Correctness](./13-consistency-and-correctness.md) | Read-your-writes, versioned Lua CAS, Facebook Memcache leases, derived-view invariants |

### Part IV: Edge, Operations, Pitfalls & Synthesis
| # | Note | Focus |
| :--- | :--- | :--- |
| `14` | [HTTP and CDN Caching Essentials](./14-http-and-cdn-caching-essentials.md) | RFC 9111 (`Cache-Control`, `ETag`, `Vary`), RFC 5861 (`SWR`, `stale-if-error`), `immutable` |
| `15` | [Operations and Observability](./15-operations-and-observability.md) | Miss-rate math, `HOTKEYS`, capacity planning, fail-open + CB, cold-cache game days |
| `16` | [Caching Pitfalls and Anti-Patterns](./16-caching-pitfalls-and-anti-patterns.md) | 10 production anti-patterns (SoT, no TTL, unbounded L1, shared keys, schema breaks) |
| `17` | [Reference Design: Multi-Level Cache Module](./17-reference-design-multi-level-cache-module.md) `[code]` | `CacheStore`, `L1MemoryStore`, `L2RedisStore`, single-flight, tags, metrics, Node.js sketch |
| `18` | [Caching Interview and Practice](./18-interview-and-practice.md) | Pattern comparison tables, 26 interview Q&As, scenario drills, practice exercises |

---

## Cross-Links Across the Repository
- **Project Patterns (Async & Caching):** [06-project-patterns/async-and-caching/03-caching](../../06-project-patterns/async-and-caching/03-caching/README.md)
- **Node.js + Redis Caching:** [03-backend/nodejs/07-databases/redis/07_caching](../../03-backend/nodejs/07-databases/redis/07_caching/README.md)
- **NestJS Caching Module:** [03-backend/nestjs/05-advanced/01-caching](../../03-backend/nestjs/05-advanced/01-caching/README.md)
- **FastAPI Caching Strategies:** [03-backend/fastapi/14-performance/06-caching-strategies.md](../../03-backend/fastapi/14-performance/06-caching-strategies.md)
- **Next.js Frontend Caching:** [02-frontend/nextjs/06-caching](../../02-frontend/nextjs/06-caching/README.md)

---

**Navigation:** [Prev: Storage & Databases](../02-data-storage/README.md) | [Track Root](../README.md) | [Next: Distributed Systems Theory](../04-distributed-systems-theory/README.md)
