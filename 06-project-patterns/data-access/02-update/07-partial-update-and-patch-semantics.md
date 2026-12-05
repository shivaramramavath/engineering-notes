# Partial Update and PATCH Semantics

> **Intent:** Safely distinguish *"field omitted (keep existing)"* from *"field explicitly set to `NULL` (clear it)"* in `PATCH` endpoints.

## The `COALESCE` Trap
Using `SET bio = COALESCE(:bio, bio)` makes it **impossible** for a client to clear `bio` back to `NULL`!

## Fix
Track explicit field presence (`hasBio: Boolean`, `bio: String OR NULL`, e.g., JSON Merge Patch / explicit flags):
```sql
UPDATE users
SET bio = CASE WHEN :has_bio THEN :bio ELSE bio END,
    display_name = CASE WHEN :has_name THEN :name ELSE display_name END,
    version = version + 1
WHERE id = :id AND version = :expected_version
RETURNING *;
```
