# Anti-Pattern: Cache as Source of Truth

- **Symptom:** Storing authoritative balances or permissions only in Redis without durable backing.
- **Fix:** Primary SQL DB owns truth (except ephemeral presence/rate-limit/write-behind counters with explicit acceptable loss).
