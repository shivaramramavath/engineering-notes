# Backpressure and Concurrency Limits

- Bound worker concurrency (`maxInFlight = 10` per worker) and bound per-tenant/per-vendor semaphores so a slow external API doesn't exhaust DB connections or memory.
