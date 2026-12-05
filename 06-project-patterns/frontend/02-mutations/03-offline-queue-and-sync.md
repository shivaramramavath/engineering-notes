# Offline Queue and Sync

- Persist pending mutations in local durable storage (`IndexedDB` concept) with `{ id, idempotencyKey, endpoint, payload, createdAt, attempt }`.
- When connectivity returns (`online` event), drain the queue **FIFO** one by one, relying on `Idempotency-Key` on the server to prevent duplicates, and surface permanent `4xx` conflicts (`409`/`422`) to the user for resolution.
