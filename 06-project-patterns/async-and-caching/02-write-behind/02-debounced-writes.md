# Debounced Writes

- For bursty edits (e.g., typing status, draft previews, presence heartbeats), overwrite a single Redis key with a short TTL or delayed-queue job so the primary DB only writes once activity settles.
