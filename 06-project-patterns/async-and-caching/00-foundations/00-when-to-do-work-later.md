# When to Do Work Later

Defer work off the synchronous HTTP request path whenever:
1. It is slow or calls unreliable external APIs (email, SMS, webhooks, PDF/video processing).
2. It fans out to many records (follower notifications, search reindexing).
3. It is non-urgent metadata (view counts, `last_seen_at`, analytics).
Keep **only** core invariant checks + primary DB write (+ Outbox row) synchronous.
