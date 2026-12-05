# Poison Messages

- A **poison message** crashes the worker (OOM, malformed JSON, unhandled `400` validation) before it can be NACKed—causing an infinite crash-restart loop!
- **Fix:** Validate schema upfront, distinguish permanent errors (send straight to DLQ without retrying), and increment `attempts` **before** executing the handler (inside the `claimNext` lease step).
