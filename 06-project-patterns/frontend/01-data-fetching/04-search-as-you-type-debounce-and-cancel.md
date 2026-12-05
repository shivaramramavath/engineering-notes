# Search-as-You-Type (Debounce and Cancel)

1. **Debounce (250–350 ms):** Wait for typing to pause before issuing `GET /search?q=...`.
2. **Minimum Query Length (`>= 2` chars):** Avoid flooding backend with 1-letter wildcard queries.
3. **Cancel Previous Request + Cache Recent Queries:** Pair with [Latest-Wins & Cancellation](./02-latest-wins-and-cancellation.md) so slow earlier searches never overwrite newer results.
