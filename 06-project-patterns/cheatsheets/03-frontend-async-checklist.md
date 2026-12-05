# Frontend Async Checklist

- [ ] UI modeled as explicit state machine (`IDLE | LOADING | SUCCESS | ERROR`), not boolean soup.
- [ ] Search/tab fetches use **debounce + cancellation token** (latest-wins).
- [ ] Concurrent `401`s share **1 single-flight `/auth/refresh`**.
- [ ] Optimistic mutations snapshot previous state & roll back on `4xx`/`5xx`.
- [ ] `409`/`412` conflicts offer Reload vs Overwrite UX; polling pauses when tab hidden.
