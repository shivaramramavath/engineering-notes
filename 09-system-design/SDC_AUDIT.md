# System Design Caching Update — Phase 1 Audit (`SDC_AUDIT.md`)

## 1. Existing `09-system-design/03-caching/` Inventory & Rename Map

| Old File | Coverage | Gaps / Issues Found | Target Note(s) |
| :--- | :--- | :--- | :--- |
| `00-why-and-where-to-cache.md` | Cache layers & Zipf simulation | Missing worked hit-ratio/effective-latency math, cacheability checklist, working-set sizing. | `00-why-where-and-what-to-cache.md` |
| `01-cache-patterns.md` | Cache-Aside, Read/Write-Through, Write-Behind, Refresh-Ahead | Read-Through lacks loader abstraction; Write-Through non-atomicity & Write-Behind durability/ordering/coalescing under-explained; no Node.js sketches. | `01-read-patterns.md`, `02-write-patterns.md` |
| `02-eviction-policies.md` | LRU, LFU, TTL, ARC, W-TinyLFU | Missing Redis `lfu-log-factor`/`lfu-decay-time`, separating queues/sessions from cache instances, Memcached slabs, and O(1) LFU frequency-bucket implementation sketch. | `05-eviction-policies.md`, `06-lru-lfu-and-modern-admission-policies.md` |
| `03-invalidation-strategies.md` | TTL, explicit purge, CDC, event-bus race | Missing absolute vs sliding TTL, TTL jitter, soft vs hard TTL, double-delete, tag/prefix invalidation, and CDN purge details. | `03-ttl-expiry-and-jitter.md`, `04-invalidation-strategies.md` |
| `04-cache-stampede-and-thundering-herd.md` | Single-flight, XFetch, leases | Stampede vs breakdown vs penetration vs avalanche definitions not centralized; missing token-owned lock + Lua compare-and-delete, bounded wait, and 1,000-request comparison simulation. | `07-cache-failure-modes-taxonomy.md`, `08-stampede-and-breakdown-protection.md` |
| `05-hot-keys-and-hot-partitions.md` | L1 cache, key salting, read replicas | Missing `HOTKEYS` / `OBJECT FREQ` detection, big-key splitting/compression, per-key rate limits. | `10-hot-keys-and-big-keys.md` |
| `06-cache-consistency-and-versioned-keys.md` | Versioned keys, Redis Lua CAS, FB leases | Needs explicit read-your-writes bounds, derived-view mental model, idempotent fills, correctness checklist. | `13-consistency-and-correctness.md` |
| `07-distributed-caches-and-consistent-hashing.md` | Consistent hash ring, vnodes, Redis Cluster slots | Needs rebuild storms, rolling restarts, cold-start warming, multi-region caches. | `12-distributed-cache-architecture.md` |
| `08-caching-pitfalls.md` | Unbounded keys, penetration, tenant leaks, thundering eviction | Penetration/avalanche defenses need dedicated deep dive + Bloom sizing demo; pitfalls need cache-as-SoT, errors, secrets, serialisation versioning, clock skew. | `09-penetration-and-avalanche-defences.md`, `16-caching-pitfalls-and-anti-patterns.md` |
| *(New)* | Multi-level L1+L2+L3, `CLIENT TRACKING`, HTTP/CDN caching, Ops/Observability, Reference Module, Interview Bank | Previously missing from `03-caching/`. | `11`, `14`, `15`, `17`, `18` |

## 2. Draft Concepts Mapping (15 Concepts + Known Gaps)
- Concepts 1–2 (Cache-Aside, Read-Through) -> `01-read-patterns.md`
- Concepts 3–5 (Write-Through, Write-Behind, Write-Around) -> `02-write-patterns.md`
- Concept 6 (TTL) + Jitter + Soft/Hard TTL -> `03-ttl-expiry-and-jitter.md`
- Concept 7 (Invalidation + cross-instance bus) -> `04-invalidation-strategies.md`
- Concept 8 (Eviction + separate queues/sessions) -> `05-eviction-policies.md`
- Concepts 9–10 (Map LRU + O(1) LFU + W-TinyLFU) -> `06-lru-lfu-and-modern-admission-policies.md`
- Concepts 11–13 (Stampede, Penetration, Breakdown + Avalanche) -> `07`, `08`, `09`
- Concepts 14–15 (Distributed vs Local Cache + L1/L2/L3 + Client-Side Tracking) -> `11`, `12`
- Production Architecture & NestJS-agnostic Module -> `17-reference-design-multi-level-cache-module.md`
- Comparison Tables & Interview Bank -> `18-interview-and-practice.md`
