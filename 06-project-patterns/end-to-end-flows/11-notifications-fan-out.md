# End-to-End Flow 11: Notifications Fan-Out

1. Domain action commits business state + `outbox('post.published')` in 1 transaction.
2. Fan-out worker reads follower IDs in batches (cursor-paginated), checks preferences, inserts into `notifications` in bulk, increments unread badge counter in Redis (`HINCRBY`), and pushes live toast via WebSocket/SSE.
3. Trade-off: async fan-out keeps `POST /posts` fast (< 10 ms) with 100ms–2s notification delay.
