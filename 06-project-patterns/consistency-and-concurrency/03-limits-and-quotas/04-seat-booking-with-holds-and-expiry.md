# Seat Booking with Holds and Expiry

- Model each seat with `status` (`AVAILABLE | HELD | BOOKED`), `held_by`, `hold_expires_at`, and `version`.
- **Acquire Hold (1 hit):**
```sql
UPDATE seats
SET status = 'HELD', held_by = :user_id, hold_expires_at = :exp, version = version + 1
WHERE event_id = :eid AND seat_no = :seat
  AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < CURRENT_TIMESTAMP))
RETURNING *;
```
- **Confirm Booking:** `WHERE ... AND status = 'HELD' AND held_by = :user_id AND hold_expires_at >= CURRENT_TIMESTAMP`.
