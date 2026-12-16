# System Design Caching Update — Blockers (`SDC_BLOCKERS.md`)

> **Environment Checked:** 2026-12-16 · Node.js `v24.11.1` available; `redis-server` not installed locally; Docker CLI `29.8.0` installed but Docker daemon not running (`docker info` returned empty).

| Blocker | Impact | Mitigation Applied |
| :--- | :--- | :--- |
| No live Redis or Valkey daemon available locally | Live server execution of `maxmemory-policy` (`noeviction`, `allkeys-lru`, `allkeys-lfu`, `volatile-ttl`), `CLIENT TRACKING`, `HOTKEYS`, and real Redis TCP round-trips cannot be executed against a live server. | All Node.js algorithms, simulations (1,000-request stampede, penetration/Bloom filter, token-owned breakdown lock + Lua CAD simulation, avalanche jitter, write-behind durable queue crash recovery, LRU/LFU/W-TinyLFU Zipf/scan benchmarks, and hit-ratio/working-set math) are executed on **Node.js `v24.11.1`** in `E:\Learning\sdc-scratch\`. Live Redis server commands/behaviors are cited from official Redis 8 / Valkey 9.2 documentation and clearly marked where not executed against a live Redis server. |
| `mermaid-cli` (`mmdc`) not installed | Mermaid diagrams cannot be rendered to SVG in CLI. | All Mermaid diagrams are checked structurally (`<= 15` nodes, valid syntax) via `lint_sdc.js`. |
