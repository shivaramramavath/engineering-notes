# Decision Guide: Cache vs No Cache

- **No Cache:** Low-QPS queries already fast (< 5 ms) on indexed SQL tables, or data requiring strict real-time consistency (balances).
- **Cache (Redis / CDN):** Hot read-heavy data with > 10:1 read/write ratio, expensive aggregations, or rate-limit/session state.
