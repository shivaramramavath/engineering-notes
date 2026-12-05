# Server State vs Client State vs URL State

| State Kind | Owner | Examples | Storage |
| :--- | :--- | :--- | :--- |
| **Server State** | Backend DB (cached on client) | User profile, orders, feed | Query cache (TTL + invalidation) |
| **Client UI State** | Browser session | Modal open, sidebar collapsed, draft input | Component / store memory |
| **URL State** | Router / Shareable URL | `?page=2&sort=price&q=shoes` | Query params / path |

**Rule:** Never copy server state into local client state and let them drift; keep URL state in the URL so refresh & back-button work.
