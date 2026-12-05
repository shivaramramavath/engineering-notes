# Anti-Pattern: Polling Storms

- **Symptom:** 10,000 tabs polling `/status` every 500 ms with no backoff or visibility pause.
- **Fix:** Exponential backoff (`2s -> 4s -> 8s`), pause when tab hidden, or switch to SSE/WebSockets.
