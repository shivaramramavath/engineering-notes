# Cache-Aside, Write-Through and Invalidation

- **Cache-Aside (Default):** Read checks Redis → on miss, queries DB & `SETEX` with TTL + jitter; on DB write, **`DEL` cache key** after commit (safer than `SET` under concurrent writes).
- **Write-Through:** Writes cache and DB synchronously (rarely atomic across Redis + SQL; prefer Cache-Aside + `DEL`).
