# System Design Caching Update — Cross-Track Terminology Notes (`SDC_CROSSTRACK_NOTES.md`)

> Per `09-system-design/` update rules, sibling tracks (`03-backend/*`, `06-project-patterns/*`, `02-frontend/*`) were **not modified**. Terminology differences observed during Phase 1 audit are recorded here for future alignment.

| File | Current Wording | Recommended Canonical Wording (`09-system-design/03-caching/07`) |
| :--- | :--- | :--- |
| `03-backend/nodejs/07-databases/redis/07_caching/04_cache-problems.md` (lines 9–10, 141, 288–291) | Treats **Breakdown** as single hot-key expiry and groups **Stampede** with **Avalanche** (many keys expiring together / Redis down). | **Stampede** = many concurrent requests missing on the same key(s); **Breakdown** = single ultra-hot key expiry triggering a stampede; **Avalanche** = massive simultaneous misses across many keys (synchronized TTLs, cold restart, or cache outage). |
| `06-project-patterns/async-and-caching/03-caching/01-stampede-protection-with-single-flight-and-jitter.md` (lines 42–44) | Uses **Cache Stampede** to cover both single hot-key expiry and batch synchronized `TTL = 3600s` expiry. | Keep **Stampede** for concurrent single-key rebuild contention, and distinguish **Avalanche** for synchronized batch TTL expiry (solved by TTL jitter). |
