# Soft Delete and Restore

- `DELETE /items/:id` sets `deleted_at = NOW()` (`WHERE id = :id AND deleted_at IS NULL`) and returns `204 No Content`.
- `POST /items/:id/restore` clears `deleted_at = NULL` (`WHERE id = :id AND deleted_at IS NOT NULL RETURNING *`), catching unique-index conflicts (`409 Conflict`) if another active item reused the slug/email in the meantime.
