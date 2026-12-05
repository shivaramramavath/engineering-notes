# Optimistic Locking with a Version Column

> **Intent:** Detect lost updates across multi-step edits or HTTP `GET -> edit -> PUT` flows using a monotonic `version` column (`409`/`412` on mismatch).

```sql
UPDATE documents
SET title = :title, body = :body, version = version + 1
WHERE id = :id AND version = :expected_version
RETURNING id, version;
```
- **Observed SQLite 3.50.4:** Updating `w1` with `version = 1` returned `(2,)`; a second stale update with `version = 1` returned `None` (0 rows) → API returns **`409 Conflict`** or **`412 Precondition Failed`** (when using `ETag`/`If-Match`).
- **Round trips:** 1 on write.
