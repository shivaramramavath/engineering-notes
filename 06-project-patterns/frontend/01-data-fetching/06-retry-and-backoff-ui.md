# Retry and Backoff UI

- **Retry ONLY transient failures** (`502`, `503`, `504`, `429` honoring `Retry-After`, or network timeout) with exponential backoff + jitter (max 2–3 attempts).
- **Never auto-retry `400`, `401`, `403`, `404`, `409`, `422`** (except a single retry after `401` single-flight refresh).
- **Loading, Empty & Error States:** Render skeleton placeholders during initial `LOADING`, helpful empty-state CTAs when `items.length == 0`, and a clear "Retry" button on terminal `ERROR`.
