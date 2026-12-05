# Retries, Backoff, Jitter and Dead Letters

- Retry transient failures with `delay = RANDOM(0, MIN(cap, base * 2^attempt))`.
- Cap retries (e.g., `max_attempts = 5`); after exhaustion, move to a **Dead-Letter Queue (DLQ)** + emit alert so healthy jobs aren't blocked.
