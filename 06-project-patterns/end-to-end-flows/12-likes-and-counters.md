# End-to-End Flow 12: Likes and Counters

1. Client optimistically toggles heart icon and sends `PUT /posts/:id/like` (naturally idempotent!).
2. API executes `INSERT INTO likes (post_id, user_id) ON CONFLICT DO NOTHING RETURNING post_id`.
3. Only if **1 row** was inserted, API increments **`HINCRBY post_likes_delta <post_id> 1`** in Redis (**never** `UPDATE posts SET likes_count = likes_count + 1` synchronously on hot posts!).
4. Background worker flushes Redis deltas to SQL every 5–10 seconds in batches (trade-off: up to a few seconds of counter lag/loss on un-persisted Redis crash, zero DB row-lock contention).
