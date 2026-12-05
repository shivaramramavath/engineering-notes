# Anti-Pattern: Chatty APIs

- **Symptom:** Frontend makes 10 sequential round trips to render one screen.
- **Fix:** Aggregate screen data in a BFF/endpoint or fetch in parallel with in-flight deduplication.
