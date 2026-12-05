# Anti-Pattern: Retries Without Idempotency

- **Symptom:** Retrying `POST /payments` on timeout without `Idempotency-Key`.
- **Fix:** Attach client `Idempotency-Key` + `UNIQUE` table on server.
