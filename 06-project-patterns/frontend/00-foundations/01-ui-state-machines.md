# UI State Machines (Idle, Loading, Success, Error)

> **Intent:** Replace boolean flag soup (`isLoading && !isError && data != null`) with an explicit finite state machine so impossible states cannot render.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> LOADING: SUBMIT / FETCH
    LOADING --> SUCCESS: 2xx Response
    LOADING --> ERROR: 4xx / 5xx / Timeout
    ERROR --> LOADING: RETRY
    SUCCESS --> LOADING: REVALIDATE
```

```pseudo
// Tagged union state
STATE = { kind: "IDLE" }
      | { kind: "LOADING" }
      | { kind: "SUCCESS", data: Payload }
      | { kind: "ERROR", status: Integer, message: String }
```
