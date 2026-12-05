# Stale-While-Revalidate (SWR)

> **Intent:** Render cached server data immediately for instant UI responsiveness while silently re-fetching fresh data in the background.

- **Fresh (`age < staleTime`):** Return cached data with 0 network requests.
- **Stale (`staleTime <= age < gcTime`):** Return cached data immediately + trigger background `GET` (and swap UI if `ETag` / payload changed).
- **Backend Pair:** [ETags & Conditional Requests](../../api-patterns/01-resources/08-etags-and-conditional-requests.md) (`304 Not Modified` saves bandwidth!).
