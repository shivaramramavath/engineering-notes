# Idempotency Key Table

> **Intent:** Store `(idempotency_key, request_hash, response_status, response_body)` inside the same ACID transaction as a mutation so retried `POST`/`PATCH` requests replay safely without repeating side effects.

```sql
CREATE TABLE idempotency_keys (
    idempotency_key TEXT PRIMARY KEY,
    request_hash TEXT NOT NULL,
    status TEXT NOT NULL,           -- 'IN_PROGRESS' | 'COMPLETED'
    response_code INTEGER,
    response_body TEXT,
    expires_at TIMESTAMP NOT NULL
);
```
1. `INSERT INTO idempotency_keys (idempotency_key, request_hash, status, expires_at) VALUES (:k, :h, 'IN_PROGRESS', :exp) ON CONFLICT DO NOTHING RETURNING idempotency_key;`
2. If **0 rows** returned: `SELECT` existing row — if `request_hash != :h` → **`422 Unprocessable Content`**; if `status == 'IN_PROGRESS'` → **`409 Conflict`**; if `'COMPLETED'` → replay saved `response_code` + `response_body`.
3. See [Idempotency Keys End-to-End](../../consistency-and-concurrency/01-idempotency/00-idempotency-keys-end-to-end.md).
