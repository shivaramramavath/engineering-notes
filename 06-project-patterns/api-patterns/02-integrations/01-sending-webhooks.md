# Sending Webhooks (Signing, Retries, Ordering)

- Sign every outbound payload with `X-Webhook-Signature: t=<ts>,v1=HMAC(secret, ts + "." + rawBody)` so receivers can verify authenticity and reject stale replays.
- Dispatch from an Outbox queue with **strict outbound timeouts** (e.g., 5s), exponential backoff + jitter, `event_seq` for ordering, and auto-disable endpoints after repeated multi-day failures.
