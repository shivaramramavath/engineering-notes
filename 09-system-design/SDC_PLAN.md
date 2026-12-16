# System Design Caching Update — Plan (`SDC_PLAN.md`)

## 1. Target `03-caching/` Structure (`00`–`18` + `README.md`)
1. `00-why-where-and-what-to-cache.md`
2. `01-read-patterns.md` `[code]`
3. `02-write-patterns.md` `[code]`
4. `03-ttl-expiry-and-jitter.md` `[code]`
5. `04-invalidation-strategies.md` `[code]`
6. `05-eviction-policies.md`
7. `06-lru-lfu-and-modern-admission-policies.md` `[code]`
8. `07-cache-failure-modes-taxonomy.md`
9. `08-stampede-and-breakdown-protection.md` `[code]`
10. `09-penetration-and-avalanche-defences.md` `[code]`
11. `10-hot-keys-and-big-keys.md`
12. `11-local-distributed-and-multi-level-caches.md` `[code]`
13. `12-distributed-cache-architecture.md`
14. `13-consistency-and-correctness.md`
15. `14-http-and-cdn-caching-essentials.md`
16. `15-operations-and-observability.md`
17. `16-caching-pitfalls-and-anti-patterns.md`
18. `17-reference-design-multi-level-cache-module.md` `[code]`
19. `18-interview-and-practice.md`

## 2. Batch Order (By Priority)
- **Batch 1 (Failure Modes & Stampede):** `07`, `08`, `09`, `10`
- **Batch 2 (Read/Write/TTL/Invalidation):** `00`, `01`, `02`, `03`, `04`
- **Batch 3 (Eviction, LRU/LFU, Multi-Level, Distributed):** `05`, `06`, `11`, `12`
- **Batch 4 (Consistency, HTTP/CDN, Ops, Pitfalls, Reference Design, Interview + `README.md`):** `13`, `14`, `15`, `16`, `17`, `18`, `03-caching/README.md`
- **Batch 5 (Dependents, Link Repair, Root Docs, Phase 4 Lint, `tree.txt`, `SDC_FINAL_REPORT.md`):**
  - `14-cheatsheets/03-caching-and-invalidation-cheatsheet.md`
  - `07-reliability-and-unexpected-traffic/02-layers-that-absorb-traffic.md`, `03-request-coalescing-and-single-flight.md`, `16-protecting-databases-under-load.md`
  - `11-technology-deep-dives/02-redis-and-valkey.md`, `03-memcached.md`
  - `10-classic-design-problems/28-distributed-cache-service.md`
  - `13-interview/04-common-follow-up-curveballs-bank.md` (add caching curveballs)
  - `01-networking-and-edge/03-cdn-in-depth.md` (cross-link `03-caching/14`)
  - Repair all old `03-caching/*` links across `09-system-design/`, update `README.md`, `INDEX.md`, `GLOSSARY.md`, `ROADMAP.md`, re-run `lint_sd.js` & `sdc-scratch` suite, regenerate `tree.txt`.
