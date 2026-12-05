# Keyset (Cursor) Pagination

> **Intent:** Paginate large feeds in constant $O(\log N)$ index time without `OFFSET` drift (duplicate/skipped items when rows are inserted).

```sql
-- Page 1
SELECT id, created_at, title FROM feed
ORDER BY created_at DESC, id DESC LIMIT 21;

-- Next Page (using last item's (created_at, id) cursor)
SELECT id, created_at, title FROM feed
WHERE (created_at, id) < (:last_created_at, :last_id)
ORDER BY created_at DESC, id DESC LIMIT 21;
```
- **Observed SQLite 3.50.4:** `SELECT id, created_at FROM feed WHERE (created_at, id) > ('2026-01-01', 1) ORDER BY created_at, id LIMIT 2` returned `[(2, '2026-01-01'), (3, '2026-01-02')]` cleanly using row-value comparison.
- **Requires:** Composite index `ON feed (created_at DESC, id DESC)` and unique tie-breaker `id`.
