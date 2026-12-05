# End-to-End Flow 14: Search and Autocomplete

1. **Write path:** Product/doc mutations write to SQL + `outbox` in 1 TX; background indexer updates Search Engine asynchronously (never dual-write synchronously!).
2. **Read path:** Client debounces 300 ms, cancels previous in-flight search request, and hits `GET /search?q=...&cursor=...`.
