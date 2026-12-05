# Idempotency Checklist

- [ ] Client generates 1 `Idempotency-Key` UUID per user action and reuses it across retries.
- [ ] Server stores `(tenant_id, idempotency_key)` with `PRIMARY KEY` / `UNIQUE` constraint.
- [ ] `request_hash` checked: mismatch returns `422 Unprocessable Content`; in-flight returns `409 Conflict`.
- [ ] Saved response committed in the **same ACID transaction** as the business mutation.
- [ ] Webhooks & queue consumers deduplicate via `inbox_messages (message_id PK)`.
