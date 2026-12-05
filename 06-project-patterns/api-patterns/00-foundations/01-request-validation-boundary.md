# Request Validation Boundary

- Validate types, lengths, bounds (`limit <= 100`), enums, and unknown fields at the HTTP/controller edge before touching the DB.
- Never spread raw request bodies into DB inserts/updates (prevents **mass-assignment** of `role` or `is_admin`).
