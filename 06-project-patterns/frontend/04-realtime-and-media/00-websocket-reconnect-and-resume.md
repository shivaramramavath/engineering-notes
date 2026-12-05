# WebSocket Reconnect and Resume

- Reconnect with **exponential backoff + jitter** (`1s -> 2s -> 4s -> max 30s`), pausing/throttling when offline (`navigator.onLine == false`).
- Send `lastSeenSeq` / `cursor` on reconnect so the server replays missed events; fall back to a full REST `GET` sync if the gap exceeds the server's replay window.
