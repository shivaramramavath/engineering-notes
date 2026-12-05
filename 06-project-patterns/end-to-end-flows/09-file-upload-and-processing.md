# End-to-End Flow 09: File Upload and Processing

1. Client requests `POST /uploads/init` (filename, size, mimeType) → API inserts `uploads(id, status='PENDING')` and returns a short-lived **presigned PUT URL**.
2. Browser uploads bytes directly to Object Storage (showing progress / resumable chunks).
3. Browser calls `POST /uploads/:id/complete` → API transitions `WHERE id = :id AND status = 'PENDING'` → `'PROCESSING'` + writes Outbox `'media.uploaded'` → returns `202 Accepted`.
4. Worker validates magic bytes, generates thumbnails, and marks `'READY'`.
