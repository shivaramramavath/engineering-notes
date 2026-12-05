# Idempotent Consumers

- Queue workers process messages at-least-once. Make effects idempotent via:
  1. **Inbox Table** (`INSERT INTO inbox (message_id) ON CONFLICT DO NOTHING`) in the same TX as the DB update.
  2. **Natural Conditional Writes** (`UPDATE orders SET status = 'SHIPPED' WHERE id = :id AND status = 'PAID'`).
