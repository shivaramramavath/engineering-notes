# File Upload with Presigned and Resumable Uploads

- Never stream 500 MB files through your API app servers!
- Issue a short-lived **presigned URL** (`POST /uploads/init`) with strict `Content-Length` & `Content-Type` conditions; client uploads directly to object storage and calls `POST /uploads/:id/complete` to trigger async virus/magic-byte verification.
