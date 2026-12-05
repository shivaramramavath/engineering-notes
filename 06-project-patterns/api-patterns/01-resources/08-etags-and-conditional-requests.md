# ETags and Conditional Requests

- **Read Caching:** Server returns `ETag: "v12"`; client sends `If-None-Match: "v12"` → server returns `304 Not Modified` (0 body bytes).
- **Optimistic Writes:** Client sends `If-Match: "v12"` on `PUT`/`PATCH` → server checks `WHERE id = :id AND version = 12`; mismatch returns `412 Precondition Failed`.
