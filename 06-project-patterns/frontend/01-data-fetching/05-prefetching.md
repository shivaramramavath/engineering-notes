# Prefetching

- Warm the query cache on **high-probability intent** (e.g., hovering a link for 100 ms, or prefetching `page + 1` while the user reads page `N`).
- **Guardrails:** Never prefetch on `Save-Data` / slow connections, never prefetch mutating endpoints, and respect `staleTime` so you don't re-fetch already fresh data.
