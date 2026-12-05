# End-to-End Flow 13: Comments and Threads

1. Client submits `POST /posts/:id/comments` with `Idempotency-Key` and optional `parentCommentId`.
2. API runs **1-hit parent-existence & lock check**: `INSERT INTO comments ... SELECT ... FROM posts WHERE id = :pid AND locked_at IS NULL RETURNING *`.
3. Replies load via **keyset pagination** (`WHERE post_id = :pid AND (created_at, id) > (:ts, :id)`) + batched author lookup (`WHERE id IN (...)`).
