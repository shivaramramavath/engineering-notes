# Non-Urgent Database Updates via Redis (Write-Behind)

> **Intent:** Offload high-frequency, non-urgent writes (`last_seen_at`, post view counts, analytics, activity feeds, notification fan-out) to **Redis** or a **Redis-backed queue**, flushing to the primary database asynchronously in batches.

## Pattern
1. **Request Path:** `HINCRBY view_deltas <post_id> 1` or `HSET last_seen_buf <user_id> <ts>` (1 sub-ms Redis hit, zero SQL row locks!).
2. **Worker Loop (every 5–30s):** Atomically rename/pop the buffer key (`RENAME view_deltas view_deltas:flushing`), then run **1 batched SQL `UPDATE`** (`UPDATE posts SET views = views + v.delta FROM (VALUES ...) AS v(id, delta) WHERE posts.id = v.id`) and delete `:flushing`.

## Loss / Delay Trade-Off
- **Delay:** Primary DB lags behind Redis by the flush interval (5–30s).
- **Acceptable Loss:** If Redis crashes without AOF persistence before flushing, the last few seconds of buffered deltas may be lost—completely acceptable for view counts and `last_seen_at`, **never** for money or inventory!
