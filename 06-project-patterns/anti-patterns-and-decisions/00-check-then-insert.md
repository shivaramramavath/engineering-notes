# Anti-Pattern: Check-Then-Insert

- **Symptom:** `SELECT` to check if email/slug exists, then `INSERT`.
- **Failure:** Concurrent requests both pass `SELECT` (verified on SQLite 3.50.4: 2 duplicate rows inserted!).
- **Fix:** `UNIQUE` index + `INSERT ... ON CONFLICT DO NOTHING RETURNING *`.
