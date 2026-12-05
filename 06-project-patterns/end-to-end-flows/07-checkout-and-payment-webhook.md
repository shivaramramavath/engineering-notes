# End-to-End Flow 07: Checkout and Payment Webhook

1. Client creates order (`PENDING`) and initiates payment with `Idempotency-Key: orderId`.
2. Payment provider calls `POST /webhooks/payments` (may arrive twice or out of order!).
3. API verifies HMAC signature (constant-time), then in **1 transaction**: `INSERT INTO inbox_messages (message_id) ON CONFLICT DO NOTHING RETURNING` → `UPDATE orders SET status = 'PAID' WHERE id = :oid AND status = 'PENDING' RETURNING` → `INSERT INTO outbox ('order.paid')`.
4. Returns `200 OK` immediately; reconciliation job sweeps stuck `PENDING` orders after 10 minutes.
