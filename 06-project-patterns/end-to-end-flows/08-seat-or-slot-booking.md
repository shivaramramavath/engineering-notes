# End-to-End Flow 08: Seat or Slot Booking

1. User clicks seat `A12` → `POST /events/:id/seats/A12/hold` runs 1-hit `UPDATE seats SET status = 'HELD', held_by = :uid, hold_expires_at = :now_plus_10m, version = version + 1 WHERE ... AND (status = 'AVAILABLE' OR hold_expires_at < NOW()) RETURNING *`.
2. If 0 rows → **`409 Conflict`** (UI refreshes seat map).
3. On payment completion, `UPDATE seats SET status = 'BOOKED' WHERE ... AND status = 'HELD' AND held_by = :uid AND hold_expires_at >= NOW() RETURNING *`.
