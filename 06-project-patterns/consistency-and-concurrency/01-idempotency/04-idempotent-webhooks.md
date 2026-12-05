# Idempotent Webhooks

- Verify HMAC signature first (constant-time), then insert `event_id` into `inbox_messages` (`ON CONFLICT DO NOTHING RETURNING`) inside the transaction, and return `200 OK` immediately after persisting/enqueuing.
- Handle **out-of-order** webhook events (`payment.succeeded` arriving before `payment.created`) using monotonic timestamps/versions or state-machine guards.
