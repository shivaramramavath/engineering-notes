# Undo and Soft-Delete UX

1. **Delayed Commit (Toast Undo):** Hide the item optimistically, show `"Item deleted — Undo (5s)"`, and send `DELETE` only after the 5-second timer expires (or immediately on page unload).
2. **Server-Side Soft Delete:** If `DELETE` already executed (`deleted_at = NOW()`), clicking **Undo** calls `POST /items/:id/restore`.
