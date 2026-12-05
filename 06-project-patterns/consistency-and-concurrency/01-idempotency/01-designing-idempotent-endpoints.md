# Designing Idempotent Endpoints

- **`PUT` / `DELETE` (RFC 9110):** Naturally idempotent when replacing full resource state or deleting by ID (`DELETE /items/123` returns `204` or `404` without extra side effects).
- **`POST` / `PATCH`:** Not naturally idempotent — require `Idempotency-Key` (or natural unique key like `(order_id, step)`).
- **Never** generate the `Idempotency-Key` on the server; the **client** must generate one UUID per user intent and reuse it across retries!
