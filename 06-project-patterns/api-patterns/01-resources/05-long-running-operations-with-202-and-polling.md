# Long-Running Operations with `202` and Polling

- For work > 2–5 seconds (exports, imports, transcoding), return **`202 Accepted`** with `Location: /jobs/:id`, `Retry-After: 3`, and `{ jobId, status: "PENDING" }`.
- Client polls `GET /jobs/:id` with backoff until `COMPLETED` (returns result/download URL) or `FAILED` (returns Problem Details).
