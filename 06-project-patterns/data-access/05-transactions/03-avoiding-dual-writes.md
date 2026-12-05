# Avoiding Dual Writes

> **Intent:** Eliminate the **Dual-Write Bug** where updating a primary DB and publishing to a message broker/cache/search index in two separate calls leaves them permanently out of sync on crash.

- **Fix 1 (Primary + Queue/Search):** Write to `outbox` inside the DB TX; let async worker update Search/Broker.
- **Fix 2 (Primary + Redis Cache):** Write DB, then **`DEL` cache key** (Cache-Aside) with short TTL fallback—never treat Redis as co-transactional with SQL.
