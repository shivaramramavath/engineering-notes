# Anti-Pattern: N+1 Queries

- **Symptom:** 1 query for 100 parents + 100 per-parent queries inside a loop.
- **Fix:** `JOIN` for 1-to-1, or 2 batched queries (`WHERE parent_id IN (:ids)`) / DataLoader.
