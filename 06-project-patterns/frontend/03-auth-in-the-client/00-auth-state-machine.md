# Auth State Machine in the Client

```mermaid
stateDiagram-v2
    [*] --> BOOTSTRAPPING
    BOOTSTRAPPING --> AUTHENTICATED: /me -> 200
    BOOTSTRAPPING --> UNAUTHENTICATED: /me -> 401
    AUTHENTICATED --> REFRESHING: Access token 401
    REFRESHING --> AUTHENTICATED: Refresh 200
    REFRESHING --> UNAUTHENTICATED: Refresh 401
```
- Never render protected routes while in `BOOTSTRAPPING`—show a neutral shell/spinner until `/me` settles.
