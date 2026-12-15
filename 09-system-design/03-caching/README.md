# Module 03: Caching

> Multi-layer caching architectures, read/write patterns, eviction and invalidation mechanics, stampede protection, hot-key mitigation, consistency leases, consistent hashing, and production caching pitfalls under 10x–100x spikes.

---

## Learning Outcomes
By completing this module, you will be able to:
- Place caches deliberately across the **Browser, CDN/Edge, L1 In-Process, L2 Distributed (Redis/Valkey/Memcached), and Database Buffer Pool** layers based on latency budgets and blast radius.
- Choose and combine **Cache-Aside, Read-Through, Write-Through, Write-Behind, and Refresh-Ahead** patterns without introducing silent data loss or stale reads.
- Reason quantitatively about **eviction policies (LRU, LFU, TTL, ARC, W-TinyLFU)**, **Zipfian hit rates**, and **Bloom filter sizing** for negative caching.
- Prevent **cache stampedes (thundering herds)** using single-flight coalescing, probabilistic early expiration (XFetch), and leases.
- Mitigate **hot keys and hot partitions** using L1 in-process caches, key salting/sharding, and read replicas, and scale distributed caches cleanly with **consistent hashing and virtual nodes**.
- Design **invalidation and consistency** pipelines (TTL, explicit purge, CDC-driven invalidation, versioned keys, and Facebook-style leases) that survive 10x–100x traffic spikes.

---

## Prerequisites & Cross-References
- **System Design Foundations:** [`../00-foundations/README.md`](../00-foundations/README.md)
- **Networking & Edge (CDNs, HTTP Caching):** [`../01-networking-and-edge/README.md`](../01-networking-and-edge/README.md)
- **Data Storage & Buffer Pools:** [`../02-data-storage/README.md`](../02-data-storage/README.md)
- **CS Fundamentals — Caching Summary:** [`../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../07-cs-fundamentals/system-design-fundamentals/README.md)
- **Implementation Patterns (Redis & Caching Recipes):** [`../../06-project-patterns/README.md`](../../06-project-patterns/README.md)

---

## Module Contents

| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `00` | [Why & Where to Cache](./00-why-and-where-to-cache.md) | Beginner | Browser, CDN, edge, app L1, distributed L2, DB buffer pool; Zipf hit-rate simulation | Complete |
| `01` | [Cache Patterns](./01-cache-patterns.md) | Beginner | Cache-aside, read-through, write-through, write-behind, refresh-ahead | Complete |
| `02` | [Eviction Policies](./02-eviction-policies.md) | Intermediate | LRU, LFU, TTL, ARC, W-TinyLFU; scan resistance and memory overhead | Complete |
| `03` | [Invalidation Strategies](./03-invalidation-strategies.md) | Intermediate | TTL, explicit purge, CDC-driven invalidation, event-bus race conditions | Complete |
| `04` | [Cache Stampede & Thundering Herd](./04-cache-stampede-and-thundering-herd.md) | Intermediate | Single-flight coalescing, XFetch probabilistic early expiration, leases | Complete |
| `05` | [Hot Keys & Hot Partitions](./05-hot-keys-and-hot-partitions.md) | Advanced | L1 in-process cache, key salting/sharding, read replicas under viral spikes | Complete |
| `06` | [Cache Consistency & Versioned Keys](./06-cache-consistency-and-versioned-keys.md) | Advanced | Versioned keys, "Scaling Memcache at Facebook" lease pattern, read-your-writes | Complete |
| `07` | [Distributed Caches & Consistent Hashing](./07-distributed-caches-and-consistent-hashing.md) | Intermediate | Hash rings, virtual nodes, 1/N remapping, topology changes & resharding | Complete |
| `08` | [Caching Pitfalls](./08-caching-pitfalls.md) | Intermediate | Unbounded keys, cache penetration (Bloom filters), cross-tenant leaks, thundering eviction | Complete |

---

**Navigation:** [Prev Module: 02 Data Storage](../02-data-storage/README.md) | [Next: 00 Why & Where to Cache](./00-why-and-where-to-cache.md)
