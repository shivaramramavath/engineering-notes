# Delete Returning for One-Time Tokens

> **Intent:** Atomically verify expiry and consume a single-use token in **1 database hit** using `DELETE ... RETURNING`.

```sql
DELETE FROM one_time_tokens
WHERE token_hash = :hash AND expires_at > CURRENT_TIMESTAMP
RETURNING user_id, purpose;
```
- **Observed SQLite 3.50.4:** Two concurrent connections executing `DELETE FROM tokens WHERE token_hash = 'h1' AND used_at IS NULL RETURNING user_id` yielded `('u1',)` for connection 1 and `None` (0 rows) for connection 2.
- **Round trips:** 1 (vs 2 for `SELECT` + `DELETE`).
- **See full auth pattern:** [Atomic One-Time Token Consumption](../../auth/03-tokens/10-atomic-one-time-token-consumption.md).
