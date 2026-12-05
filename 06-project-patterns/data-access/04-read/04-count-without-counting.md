# Count Without Counting

> **Intent:** Avoid expensive `SELECT COUNT(*)` full-index/table scans on every paginated list endpoint.

1. **"Has More?" Check (`limit + 1`):** Fetch `LIMIT :page_size + 1`. If `page_size + 1` rows return, set `hasMore = true` and slice to `page_size` (**0 extra queries!**).
2. **Approximate Counts:** Read `pg_class.reltuples` or `EXPLAIN` estimates for "about 1.2M results".
3. **Maintained Counters:** Keep exact counts in Redis (write-behind) or a summary table updated on write when exact totals are required.
