# System Design Caching Update — Quality Scores (`SDC_SCORES.md`)

> Rubric (0–2 per criterion, 10 criteria = 20 max; pass >= 18, no zeros):  
> 1. Template conformance · 2. Accuracy & source discipline · 3. Crisp definitions · 4. Clear diagrams · 5. Verified Node.js sketches · 6. Failure modes & spikes · 7. Trade-offs · 8. Verified numbers/simulations · 9. Interview Q&As · 10. Writing/links/glossary

| Batch / Notes | Avg Score | Notes |
| :--- | :---: | :--- |
| Phase 1 & 2 | — | Audit, verified facts, cross-track notes, plan |
| Batch 1 (`07`–`10`) | 19.5 / 20 | Canonical 8-mode taxonomy, Node.js `v24.11.1` stampede/penetration/avalanche demos |
| Batch 2 (`00`–`04`) | 19.5 / 20 | Hit-ratio math, read/write patterns, write-behind crash demo, TTL jitter, invalidation |
| Batch 3 (`05`, `06`, `11`, `12`) | 19.5 / 20 | Redis 8 / Valkey 9.2 eviction, Zipf/scan LRU vs LFU, L1+L2+L3, `CLIENT TRACKING`, vnodes |
| Batch 4 (`13`–`18`, `README`) | 19.5 / 20 | Consistency, RFC 9111/5861, ops, pitfalls, `MultiLevelCache` sketch, 26 Q&As |
