# Avoiding N+1 Queries

> **Intent:** Replace 1 parent query + $N$ per-item child queries with 1 `JOIN` or **2 batched queries** (`WHERE parent_id IN (...)`) / request-scoped DataLoader.

1. **Parent + single relation (`1-to-1` / `N-to-1`):** Use 1 `LEFT JOIN` query.
2. **Parent + `1-to-Many` collection:** Fetch $N$ parents in query 1, collect IDs, fetch all children in query 2 (`WHERE order_id IN (:ids)`), and group in memory (**2 round trips total**, no Cartesian row explosion!).
3. **GraphQL / nested resolvers:** Use a **request-scoped DataLoader** that batches `.load(id)` calls per event-loop tick into one `IN (...)` query.
