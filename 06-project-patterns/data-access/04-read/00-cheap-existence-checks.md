# Cheap Existence Checks

> **Intent:** Check whether at least one matching row exists in $O(1)$ index lookup time using `EXISTS` / `LIMIT 1` instead of `COUNT(*)`.

```sql
-- ❌ SLOW: Scans ALL matching rows to count them
SELECT COUNT(*) FROM orders WHERE user_id = :uid AND status = 'OPEN';

-- ✅ FAST: Stops at the very first index hit
SELECT EXISTS (SELECT 1 FROM orders WHERE user_id = :uid AND status = 'OPEN');
```
