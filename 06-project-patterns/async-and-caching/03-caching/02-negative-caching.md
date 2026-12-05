# Negative Caching

- Cache missing lookups (`user:id:99999 -> "__NULL__"`) with a **short TTL** (30–60s) or front with a Bloom Filter so bots querying random non-existent IDs don't hammer the primary DB.
- Delete the negative sentinel when that ID is legitimately created.
