# End-to-End Flow 01: Logout and Refresh Rotation

> **Intent:** Rotate refresh tokens via server-side CAS while coalescing concurrent `401`s on the client via single-flight refresh.

```mermaid
sequenceDiagram
    participant B as Browser (2 tabs)
    participant A as API
    participant R as Redis (Session/CAS)

    B->>A: 2 concurrent requests -> 401
    Note over B: Single-flight coalesces into 1 POST /auth/refresh
    B->>A: POST /auth/refresh (R1)
    A->>R: CAS(S1, H(R1) -> H(R2))
    R-->>A: 1 (Rotated)
    A-->>B: 200 OK (Set-Cookie R2)
    B->>A: POST /logout
    A->>R: DEL session:S1 + SREM user:sessions:u1 S1
    Note over B: BroadcastChannel notifies all tabs -> redirect /login
```
