# `06-project-patterns/` — Glossary (`GLOSSARY.md`)

| Term | Definition |
| :--- | :--- |
| **At-Least-Once Delivery** | Guarantee that a message/webhook will be delivered 1 or more times; requires idempotent consumers. |
| **Backpressure** | Signaling or bounding queue/buffer capacity so fast producers do not overwhelm slow consumers. |
| **Check-Then-Act Race** | Two concurrent requests both read the same pre-condition (`SELECT`) before either writes (`INSERT`/`UPDATE`). |
| **Compare-and-Set (CAS)** | Atomic conditional update (`UPDATE ... WHERE version = :expected`) succeeding only if state has not changed. |
| **Dead-Letter Queue (DLQ)** | Queue holding messages that repeatedly failed processing after max retries. |
| **Dual-Write Bug** | Writing to two systems (e.g., DB + Broker) without atomicity; a crash between writes loses or corrupts state. |
| **Fencing Token** | Monotonically increasing number issued with a lock/lease and checked by storage to reject stale lock holders. |
| **Idempotency Key** | Client-generated unique key (`Idempotency-Key` header) ensuring retried mutations apply at most once. |
| **Keyset (Cursor) Pagination** | Pagination using `WHERE (col, id) > (:last_col, :last_id)` instead of `OFFSET`, avoiding drift and $O(N)$ scans. |
| **One-Database-Hit Pattern** | Performing validation/check + mutation + returning result in a single SQL statement or Redis script. |
| **Optimistic Locking** | Conflict detection via a `version` or `ETag` checked at write time (`409`/`412` on mismatch). |
| **PKCE** | Proof Key for Code Exchange; binds OAuth 2.1 authorization codes to the client via a cryptographic verifier/challenge. |
| **Problem Details (RFC 9457)** | Standard `application/problem+json` error payload (`type`, `title`, `status`, `detail`, `instance`). |
| **Single-Flight** | Coalescing concurrent identical operations (cache rebuild, token refresh) so only one executes while others await its result. |
| **`SKIP LOCKED`** | SQL clause letting concurrent workers claim unlocked queue rows without blocking each other. |
| **Transactional Outbox** | Writing domain events to an `outbox` table inside the same ACID transaction as business state. |
| **Write-Behind** | Buffering non-urgent writes (views, last-seen) in Redis/queue and flushing to the primary DB asynchronously. |
