# Stampede Protection with Single-Flight and Jitter

1. **In-Process Single-Flight:** Coalesce concurrent misses for the same key into 1 DB query.
2. **Distributed Lease (`SET lock:<key> <tok> NX PX 3000`):** Only 1 app server rebuilds a hot expired key; others briefly wait/retry or serve stale value.
3. **TTL Jitter:** `ttl = baseTtl + RANDOM(0, 60s)` so bulk-warmed keys never expire simultaneously.
