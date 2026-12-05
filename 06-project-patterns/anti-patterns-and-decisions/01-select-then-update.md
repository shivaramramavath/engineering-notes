# Anti-Pattern: Select-Then-Update

- **Symptom:** `SELECT balance` → compute in app → `UPDATE balance = new_val`.
- **Failure:** Concurrent updates overwrite each other (verified on SQLite 3.50.4: `-30` and `-40` from `100` yielded `60` instead of `30`).
- **Fix:** Expression update `SET balance = balance - :amt WHERE balance >= :amt RETURNING balance` or `WHERE version = :v`.
