# State Transitions in One Statement

> **Intent:** Enforce valid state-machine transitions (`PENDING -> PAID`, `PAID -> REFUNDED`) inside a single SQL `UPDATE` so two concurrent webhooks/clicks can never double-transition an order.

```sql
UPDATE orders
SET status = 'PAID', paid_at = CURRENT_TIMESTAMP
WHERE id = :order_id AND status = 'PENDING'
RETURNING id, status;
```
- If `0 rows` return: either `order_id` does not exist (`404`) or it already left `'PENDING'` (`409 Conflict` / idempotent no-op for duplicate webhook).
- **Trace:** Req A acquires row lock, transitions `PENDING -> PAID`, returns 1 row; Req B waits, sees `status = 'PAID'`, matches 0 rows!
