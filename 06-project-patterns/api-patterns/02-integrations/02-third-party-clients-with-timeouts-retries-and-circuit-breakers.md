# Third-Party Clients with Timeouts, Retries & Circuit Breakers

- Wrap every external SDK/HTTP client behind a narrow **Gateway interface** (Ports & Adapters).
- Set explicit **connect + read timeouts**, retry **only idempotent/keyed transient errors** (`429`, `502`, `503`, `504`) with backoff + jitter, and wrap with a per-vendor **Circuit Breaker** + **Bulkhead**.
