# Polling, SSE, or WebSocket Decision

| Transport | Direction | Best For |
| :--- | :--- | :--- |
| **Polling (with backoff/ETag)** | Client → Server | Infrequent job status (`202` exports) |
| **SSE (Server-Sent Events)** | Server → Client | Live feeds, notifications, AI token streams (built-in `Last-Event-ID`!) |
| **WebSocket** | Bidirectional | Chat, collaborative cursors, multiplayer state |
