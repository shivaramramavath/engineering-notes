# End-to-End Flow 06: Create Order with Idempotency

1. Client generates 1 `Idempotency-Key` UUID per checkout click and sends `POST /orders`.
2. In **1 ACID transaction**: `INSERT INTO idempotency_keys ... ON CONFLICT DO NOTHING RETURNING` → if conflict, replay (`201`) or return `409`/`422`; if acquired, run `UPDATE inventory SET available = available - :qty WHERE sku = :sku AND available >= :qty RETURNING` → `INSERT INTO orders` → `INSERT INTO outbox` → update `idempotency_keys` to `COMPLETED`.
3. Worker reads `outbox` and sends confirmation email/analytics asynchronously.
