# `src/infrastructure/cache/` — Caching Policies, Strategies & Redis Client

> Implements reusable caching infrastructure, Redis connection management, stampede/invalidation primitives, and pluggable caching strategies.

```text
cache/
├── cache.module.ts
├── interfaces/                 # CachePort, CacheStrategy interface, CacheMetricsPort
├── strategies/
│   ├── cache-aside.strategy.ts   # Check cache -> on miss load from DB -> set with jittered TTL
│   ├── read-through.strategy.ts  # Cache abstraction owns loader invocation + single-flight
│   ├── write-through.strategy.ts # Synchronous DB write + cache update/invalidate
│   └── write-behind.strategy.ts  # Fast cache write + durable BullMQ queue for async DB persistence
├── services/
│   ├── cache.service.ts          # High-level facade delegating to selected Strategy
│   └── cache-invalidation.service.ts # Key/tag/prefix invalidation & Pub/Sub L1 sync
└── redis/
    ├── redis.client.ts           # Dedicated ioredis client (separate from BullMQ/session Redis if needed)
    └── redis.health.ts           # Redis readiness indicator
```

## Key Production Rules
1. **Treat Redis as a cache, not source of truth** (keep BullMQ queues and critical sessions on separate `noeviction` instances).
2. **Always add TTL jitter** to prevent synchronized cache avalanches, and use **per-process single-flight / token-owned locks** for hot keys.
3. **Deep Dive:** See [System Design: Caching (`09-system-design/03-caching/`)](../../../../../../../../09-system-design/03-caching/README.md) and [NestJS Caching](../../../../../../05-advanced/01-caching/README.md).

---

**Navigation:** [database/](../database/README.md) | [messaging/](../messaging/README.md)
