# Distributed Lock with Token and TTL

```redis
-- Acquire with random owner token + millisecond TTL
SET lock:resource:42 <random_owner_token> NX PX 5000

-- Release ONLY if still owned (atomic Lua/script check)
-- IF GET(KEYS[1]) == ARGV[1] THEN DEL(KEYS[1]) ELSE RETURN 0
```
- **Rule:** Never `DEL` a lock unconditionally—if your TTL expired during a GC pause, you would delete *another* worker's lock!
