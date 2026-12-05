# Versioned Keys and TTL

- Embed schema/deployment version in cache keys (`v3:user:u1:profile`) instead of running `FLUSHALL` or `KEYS *` on deploy—old keys expire naturally via TTL while new code reads `v3:` cleanly.
