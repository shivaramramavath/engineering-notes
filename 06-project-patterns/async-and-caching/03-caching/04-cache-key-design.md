# Cache Key Design

- Use deterministic, collision-free, tenant-scoped keys: `<version>:<tenantId>:<entity>:<normalizedId>` (e.g., `v2:t12:perms:u99`).
- Always bound key cardinality (never put raw unbounded user search queries into infinite Redis keys without LRU eviction).
