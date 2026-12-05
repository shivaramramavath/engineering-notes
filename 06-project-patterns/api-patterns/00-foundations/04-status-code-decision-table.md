# Status Code Decision Table

| Status | Meaning | When to Return |
| :---: | :--- | :--- |
| `200` / `201` / `204` | OK / Created / No Content | Sync read, resource created, delete/action with no body |
| `202 Accepted` | Queued for async work | Exports, video transcoding, uniform signup/reset |
| `400` / `422` | Malformed / Semantic invalid | Bad syntax (`400`); valid JSON but invalid business/idempotency-mismatch (`422`) |
| `401` / `403` | Unauthenticated / Forbidden | Missing/expired auth (`401`); insufficient permissions or step-up required (`403`) |
| `409 Conflict` | State/version/in-flight conflict | Stale `version`, duplicate state transition, in-flight `Idempotency-Key` |
| `412` / `428` | Precondition Failed / Required | `If-Match` ETag mismatch (`412`); missing required `If-Match` (`428`, RFC 6585) |
| `429` | Too Many Requests | Rate limit exceeded (+ `Retry-After`) |
