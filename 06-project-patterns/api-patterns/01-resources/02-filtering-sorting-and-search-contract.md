# Filtering, Sorting, and Search Contract

- **Allow-list sortable columns** (`sort IN ["created_at", "price_cents"]`)—never interpolate user `sort` strings directly into SQL `ORDER BY`!
- Pair dynamic filters with indexed predicates and cap max `IN (...)` filter list lengths.
