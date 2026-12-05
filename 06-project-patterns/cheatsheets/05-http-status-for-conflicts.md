# HTTP Status Codes for Conflicts & Concurrency

| Code | Name | Use When |
| :---: | :--- | :--- |
| **`409`** | Conflict | Stale `version`, invalid state transition, or in-flight `Idempotency-Key` |
| **`412`** | Precondition Failed | `If-Match` ETag mismatch (RFC 9110) |
| **`422`** | Unprocessable Content | `Idempotency-Key` reused with different payload / semantic error |
| **`428`** | Precondition Required | Required `If-Match` header omitted (RFC 6585) |
| **`429`** | Too Many Requests | Rate limit exceeded (+ `Retry-After`) |
