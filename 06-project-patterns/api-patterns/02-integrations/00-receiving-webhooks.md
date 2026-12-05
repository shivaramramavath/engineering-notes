# Receiving Webhooks (Verify, Dedupe, Acknowledge Fast, Queue)

1. **Verify Signature First:** Compute HMAC-SHA256 over the **raw request bytes** + timestamp tolerance (`<= 5 min` replay window) using constant-time comparison.
2. **Deduplicate & Persist (`1 hit`):** `INSERT INTO inbox_messages (event_id, payload) ON CONFLICT DO NOTHING RETURNING` + enqueue to worker.
3. **Return `200 OK` Fast (< 500 ms):** Never process heavy business logic synchronously while the sender waits!
