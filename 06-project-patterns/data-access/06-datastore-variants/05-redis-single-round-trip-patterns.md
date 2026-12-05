# Redis Single-Round-Trip Patterns

- **Lock / Dedup:** `SET lock:<key> <token> NX PX 5000` (atomic set-if-absent + millisecond TTL).
- **Atomic Consume:** `GETDEL <key>` (Redis 6.2+).
- **Atomic Multi-Command Logic:** Use **Lua / Redis Functions** or `MULTI/EXEC` so `INCR` + `EXPIRE` or CAS compare-and-swap run without interleaving:
```redis
-- Example: Atomic fixed-window rate limit check + increment
-- 1. current = INCR ratelimit:<id>:<window>
-- 2. IF current == 1 THEN EXPIRE ratelimit:<id>:<window> 60
-- 3. RETURN current <= limit
```
- **Caveat:** Redis is in-memory; never use `SET NX PX` without **fencing tokens** for strict storage correctness.
