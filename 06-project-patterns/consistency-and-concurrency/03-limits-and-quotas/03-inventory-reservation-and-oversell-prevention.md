# Inventory Reservation and Oversell Prevention

> **Intent:** Guarantee zero overselling under flash-sale concurrency in **1 atomic SQL statement** + time-bounded reservation holds.

```sql
UPDATE inventory
SET available = available - :qty, reserved = reserved + :qty
WHERE sku = :sku AND available >= :qty
RETURNING available, reserved;
```
- **Round trips:** 1 (vs `SELECT` + `UPDATE` race).
- **Expired reservations:** A background reaper releases `status = 'HELD' AND expires_at < NOW()` back to `available = available + qty` atomically in 1 transaction.
