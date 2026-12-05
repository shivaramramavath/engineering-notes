# Batching and Coalescing Writes

- If 1 user triggers 500 `last_seen` or cursor updates in 10 seconds, storing them in a Redis Hash (`HSET last_seen <userId> <ts>`) **coalesces** 500 writes into **1 latest timestamp** before the worker flushes 1 batched SQL `UPDATE`.
- Always cap batch size (e.g., 500 rows per SQL statement) to avoid long locks.
