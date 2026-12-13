# WebSockets & Server-Sent Events (SSE)

> **Summary:** WebSockets (RFC 6455) upgrade an HTTP connection into a persistent, full-duplex binary/text TCP channel, while Server-Sent Events (SSE) stream unidirectional server-to-client updates over standard HTTP.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [HTTP Evolution](./00-http-evolution.md), [HTTP Methods & Headers](./01-http-methods-status-codes-headers-cookies-caching.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
Standard HTTP is **client-initiated** request-response. Two major web standards enable real-time push communication:
1. **WebSockets (RFC 6455):** A protocol that starts with an HTTP `Upgrade` handshake (`101 Switching Protocols`) and transitions the underlying TCP socket into a **full-duplex, bidirectional** framed messaging channel (`ws://` or `wss://`).
2. **Server-Sent Events / SSE (`EventSource`):** A **unidirectional** (server-to-client) streaming standard over plain HTTP (`Content-Type: text/event-stream`), featuring built-in automatic reconnection and `Last-Event-ID` resumption.

---

## 2. Why It Exists
Before WebSockets and SSE, real-time web apps used workarounds over HTTP:
- **Short Polling:** Client sends `GET /updates` every 1–2 seconds—wastes bandwidth, headers, and server CPU when nothing changed.
- **Long Polling:** Client sends `GET /updates` and the server holds the request open until new data arrives (or times out), then the client immediately reconnects—creates reconnection gaps and header overhead.

SSE solves server-to-client push cleanly over HTTP; WebSockets solve true low-latency bidirectional messaging (chat, gaming, collaborative editing).

---

## 3. Intuition & Analogy
- **Short Polling:** Asking "Are we there yet?" every 5 seconds.
- **Long Polling:** Asking "Tell me when we arrive," waiting in silence, and as soon as you hear an update, hanging up and calling back to ask again.
- **SSE (Server-Sent Events):** Tuning into a **live radio broadcast**—the server continuously pushes updates (`data: ...`) down one open HTTP stream, and if signal drops, your radio auto-reconnects and asks for anything missed since `Last-Event-ID`.
- **WebSockets:** A **two-way phone call**—once connected (`101 Switching Protocols`), both client and server can speak simultaneously at any time with tiny 2–14 byte frame headers.

---

## 4. How It Works

### WebSocket Upgrade vs SSE Streaming
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C,S: 1. WebSocket (Full-Duplex)
    C->>S: GET /chat | Upgrade: websocket | Sec-WebSocket-Key: ...
    S-->>C: 101 Switching Protocols | Sec-WebSocket-Accept: ...
    par Bidirectional Frames (No HTTP Headers)
        C->>S: WS Frame: "Hello!"
        S-->>C: WS Frame: "Alice joined"
    end

    Note over C,S: 2. Server-Sent Events (Unidirectional over HTTP)
    C->>S: GET /stream | Accept: text/event-stream
    S-->>C: 200 OK | Content-Type: text/event-stream
    S-->>C: id: 42\ndata: {"price": 105.2}\n\n
    S-->>C: id: 43\ndata: {"price": 105.8}\n\n
```

### Key Mechanics
1. **WebSocket Handshake & Framing:**
   - Client sends HTTP/1.1 `GET` with `Connection: Upgrade`, `Upgrade: websocket`, and a random `Sec-WebSocket-Key`.
   - Server hashes the key with a magic GUID and replies `101 Switching Protocols`.
   - After `101`, HTTP is gone—both sides exchange lightweight binary/UTF-8 **WebSocket frames** (2–14 bytes overhead, plus 4-byte masking key on client-to-server frames).
   - **Heartbeats:** Uses `Ping` / `Pong` control frames to detect dead NAT/TCP connections.
2. **Server-Sent Events (SSE):**
   - Standard HTTP `GET` returning `200 OK` with `Content-Type: text/event-stream`.
   - Messages are UTF-8 text blocks separated by `\n\n` (`id:`, `event:`, `data:`, `retry:`).
   - Browser `EventSource` automatically reconnects on drop and sends `Last-Event-ID` header so the server can replay missed events.
   - Works natively over **HTTP/2** and **HTTP/3** multiplexing (one TCP/QUIC connection can carry multiple SSE streams alongside normal API calls!).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Full-Duplex** | Both client and server can send messages simultaneously and independently. |
| **`101 Switching Protocols`** | HTTP status code confirming the TCP socket has upgraded to WebSocket. |
| **WS Frame Masking** | 4-byte XOR mask applied to client->server WebSocket frames to prevent proxy cache poisoning. |
| **`text/event-stream`** | MIME type for SSE responses. |
| **`Last-Event-ID`** | HTTP header automatically sent by `EventSource` on reconnect to resume from the last received event. |
| **Stateful Connection** | Connection tied to a specific backend process/memory, complicating horizontal scaling without a pub/sub broker (e.g., Redis). |

---

## 6. Worked Example / Numerical

**Scenario:** A live stock ticker pushes **10 updates/second** (each payload = `40 bytes`) to **10,000 concurrent clients** for 1 hour:
1. **Short Polling (every 1s):**
   - Even if each HTTP request + response headers = `600 bytes`, `10,000 req/s` $\times$ `640 B` = **`6.4 MB/s`** (mostly wasted HTTP headers + TLS/TCP overhead).
2. **WebSockets:**
   - Server-to-client frame header = `2 bytes` (no mask needed from server).
   - Per update = `42 bytes`. At 10 updates/s = `420 B/s` per client $\times 10,000$ = **`4.2 MB/s`** total with zero request overhead and instant sub-RTT delivery.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **WebSockets:** Lowest per-message overhead and supports binary + bidirectional data, *but* requires stateful connection management, custom reconnect logic, and careful proxy/load-balancer timeouts (`proxy_read_timeout` in Nginx).
- **SSE:** Uses plain HTTP (works through strict corporate proxies, auto-reconnects with `Last-Event-ID`, multiplexes over HTTP/2), *but* is unidirectional (client->server still uses normal `POST`) and UTF-8 text-only (no raw binary without Base64).

---

## 8. Comparison Table

| Feature | Short Polling | Long Polling | SSE (`EventSource`) | WebSockets (`wss://`) |
| :--- | :--- | :--- | :--- | :--- |
| **Direction** | Client -> Server | Client -> Server | **Server -> Client** | **Bidirectional (Full-Duplex)** |
| **Protocol** | HTTP | HTTP | HTTP (1.1 / 2 / 3) | WS over TCP (HTTP upgrade) |
| **Data Format** | Any | Any | UTF-8 text only | **Text & Binary** |
| **Auto-Reconnect** | N/A | Manual | **Built-in (`Last-Event-ID`)** | Manual |
| **HTTP/2 Multiplexing** | Yes | Yes | **Yes** | Not standard (RFC 8441 rare) |
| **Per-Message Overhead** | High (full HTTP) | High (full HTTP) | Low (few bytes) | **Minimal (2–14 bytes)** |

---

## 9. Real-World Usage
- **AI / LLM Streaming (ChatGPT, Claude):** Almost universally uses **SSE** (`text/event-stream`) over HTTP to stream tokens from server to client—because the prompt is one `POST` and the response is unidirectional.
- **Multiplayer Games, Collaborative Docs (Figma), Trading Terminals:** Use **WebSockets** (often binary Protobuf/MessagePack frames) for high-frequency bidirectional updates.
- **Horizontal Scaling:** Because WebSocket/SSE connections stay pinned to one backend server, backends subscribe to a central pub/sub broker (Redis Pub/Sub, Kafka, NATS) to broadcast messages across instances.

---

## 10. Common Misconceptions
- **"WebSockets are faster than SSE for server-to-client streaming."** Not meaningfully; both stream over an open TCP/TLS socket. SSE is often *simpler* and better over HTTP/2.
- **"WebSockets bypass HTTP completely."** Partially true *after* the handshake, but WebSockets *must* start with an HTTP `Upgrade` request.
- **"SSE hits a 6-connection browser limit."** Only over **HTTP/1.1** (6 connections per origin across tabs). Over **HTTP/2** or **HTTP/3**, multiple SSE streams multiplex over a single connection (up to ~100 concurrent streams).

---

## 11. Quick Revision
- **Short/Long Polling** repeatedly open/complete HTTP requests; **SSE** and **WebSockets** keep a persistent stream open.
- **WebSockets (`ws://`/`wss://`, RFC 6455):** Full-duplex, text + binary, starts with HTTP `101 Switching Protocols`, 2–14 B framing overhead.
- **SSE (`text/event-stream`):** Unidirectional (server->client) over standard HTTP, auto-reconnects with `Last-Event-ID`, works seamlessly with HTTP/2.
- **Use SSE** for LLM token streaming, live feeds, notifications; **use WebSockets** for chat, gaming, real-time collaboration.
- **1-Minute Spoken Interview Answer:** "Standard HTTP is client-initiated request-response, which forces real-time apps into inefficient polling. Server-Sent Events (SSE) and WebSockets both solve this by keeping a connection open. SSE uses plain HTTP with `Content-Type: text/event-stream` for unidirectional server-to-client push; it's ideal for live feeds and LLM token streaming because it includes built-in auto-reconnection with `Last-Event-ID` and multiplexes cleanly over HTTP/2. WebSockets start with an HTTP `101 Switching Protocols` upgrade and transition the TCP socket into a full-duplex binary and text channel with minimal 2-to-14-byte framing overhead, making them the right choice for bidirectional apps like chat, multiplayer gaming, and collaborative editing."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Short Polling, Long Polling, SSE, and WebSockets.</summary>

- **Concise Answer (2–5 sentences):** Short polling repeatedly sends HTTP requests on a timer, wasting bandwidth when idle. Long polling holds an HTTP request open until data is ready, then reconnects. SSE keeps a single HTTP response open for unidirectional server-to-client text streaming with auto-reconnect, while WebSockets upgrade the socket to a full-duplex binary/text channel.
- **Go Deeper:** For client-to-server messages alongside SSE, the client simply sends standard `fetch()` `POST` requests.
- **Likely Follow-Up:** Which one should you pick for an AI chatbot streaming tokens? (SSE—unidirectional stream, works over HTTP/2, auto-reconnects.)
- **Common Trap:** Jumping straight to WebSockets when SSE is simpler and sufficient.
</details>

<details>
<summary>2. [Basic] How does a WebSocket connection start?</summary>

- **Concise Answer (2–5 sentences):** A WebSocket connection begins as a standard HTTP/1.1 `GET` request containing `Connection: Upgrade`, `Upgrade: websocket`, and `Sec-WebSocket-Key`. If the server supports WebSockets, it responds with `101 Switching Protocols`, after which HTTP is replaced by the binary WebSocket framing protocol on the same TCP socket.
- **Go Deeper:** Using an HTTP upgrade allows WebSockets to share ports 80 and 443 and pass through existing web proxies.
- **Likely Follow-Up:** Does WebSocket use `http://` or its own scheme? (`ws://` for plaintext and `wss://` for TLS-encrypted.)
- **Common Trap:** Thinking WebSockets open a raw TCP socket directly from browser JavaScript without an HTTP handshake.
</details>

<details>
<summary>3. [Intermediate] Why are WebSockets harder to scale horizontally than stateless REST APIs?</summary>

- **Concise Answer (2–5 sentences):** Each WebSocket client holds a long-lived, stateful TCP connection pinned to a specific backend server instance. If User A is connected to Server 1 and sends a message to User B on Server 2, Server 1 cannot deliver it directly—you must introduce a shared pub/sub backplane (like Redis Pub/Sub or Kafka) and manage connection draining during deploys.
- **Go Deeper:** Reverse proxies and load balancers also hit file-descriptor limits (`ulimit -n`), ephemeral port limits, and idle timeout disconnects if `Ping`/`Pong` heartbeats aren't configured.
- **Likely Follow-Up:** Do you need sticky sessions for WebSockets? (If connecting directly via WS, the TCP connection is inherently sticky; if using Socket.IO's HTTP long-polling fallback, sticky sessions are required.)
- **Common Trap:** Forgetting that keeping 1 million idle WebSockets open consumes significant kernel/process RAM even with zero traffic.
</details>

<details>
<summary>4. [Intermediate] What advantage does SSE have over WebSockets when running on HTTP/2?</summary>

- **Concise Answer (2–5 sentences):** Because SSE is standard HTTP, multiple SSE streams and normal API `GET`/`POST` requests can multiplex over a single HTTP/2 TCP connection without hitting HTTP/1.1's 6-connection-per-origin browser limit. Standard WebSockets require a dedicated HTTP/1.1-style TCP connection per tab unless RFC 8441 (WebSockets over HTTP/2) is supported end-to-end.
- **Go Deeper:** SSE also avoids custom firewall/proxy issues because middleboxes just see a long-lived `200 OK` HTTP response.
- **Likely Follow-Up:** What is SSE's built-in recovery mechanism? (`Last-Event-ID` header sent automatically by `EventSource` on reconnect.)
- **Common Trap:** Assuming SSE is limited to 6 connections on HTTP/2.
</details>

<details>
<summary>5. [Intermediate] Why do client-to-server WebSocket frames use a 4-byte XOR mask?</summary>

- **Concise Answer (2–5 sentences):** RFC 6455 requires clients to XOR-mask all outgoing WebSocket frames with a random 32-bit key to prevent **proxy cache poisoning**. Without masking, a malicious script could craft WebSocket payload bytes that look like a valid HTTP `GET` request to a buggy transparent proxy, poisoning its cache for other users.
- **Go Deeper:** Server-to-client frames are *not* masked because the threat is a malicious browser script fooling an intermediary proxy.
- **Likely Follow-Up:** How much overhead does a WebSocket frame header add? (2 to 14 bytes depending on payload length and whether masking is enabled.)
- **Common Trap:** Thinking WebSocket masking is for encryption/confidentiality (it's only XOR obfuscation; you still need `wss://` TLS for security).
</details>

<details>
<summary>6. [Intermediate] How do you detect a silently dropped WebSocket connection?</summary>

- **Concise Answer (2–5 sentences):** TCP does not automatically send keepalive probes quickly when a mobile client loses signal or a NAT table expires. WebSockets solve this with application-level **`Ping` (`0x9`) and `Pong` (`0xA`)** control frames sent periodically; if a `Pong` is not received within a timeout, the server closes the socket and frees resources.
- **Go Deeper:** Proxies like Nginx also close idle WebSocket connections after `proxy_read_timeout` (default 60s) unless `Ping`/`Pong` traffic resets the timer.
- **Likely Follow-Up:** Why can't we just rely on TCP `FIN`? (If a client's battery dies or Wi-Fi drops, no `FIN` packet is ever sent—a "half-open" connection.)
- **Common Trap:** Leaving idle WebSocket connections without heartbeats and leaking server memory.
</details>

<details>
<summary>7. [Advanced] Why doesn't WebSocket `101` work with browser `Authorization` headers in the standard `WebSocket()` JS API?</summary>

- **Concise Answer (2–5 sentences):** The browser's native `new WebSocket(url)` API does not allow setting custom HTTP headers like `Authorization: Bearer ...` during the upgrade request. Teams authenticate via `HttpOnly` cookies (sent automatically on same-origin/CORS), short-lived one-time tokens in the query string, or sending an auth frame immediately after the connection opens.
- **Go Deeper:** Passing long-lived JWTs in the URL query string (`?token=...`) is risky because URLs get logged in proxy/server access logs; exchanging a short-lived, single-use ticket (`?ticket=xyz`) is safer.
- **Likely Follow-Up:** Do browsers enforce CORS on WebSockets? (No—WebSockets ignore CORS, so servers **must** validate the `Origin` header during the HTTP upgrade to prevent Cross-Site WebSocket Hijacking.)
- **Common Trap:** Assuming CORS protects a WebSocket endpoint that relies on cookies.
</details>

<details>
<summary>8. [Advanced] When would you choose WebSockets over gRPC streaming, and vice versa?</summary>

- **Concise Answer (2–5 sentences):** Choose **WebSockets** for browser-to-server real-time apps because browsers natively support `WebSocket` without needing a gRPC-Web proxy. Choose **gRPC bidirectional streaming** for backend-to-backend microservices where HTTP/2 multiplexing, strict Protobuf schemas, and built-in flow control/deadlines matter.
- **Go Deeper:** gRPC also runs over HTTP/2, allowing multiple RPC streams to share one TCP connection, whereas each WebSocket opens its own connection.
- **Likely Follow-Up:** Can WebSockets carry Protobuf? (Yes—WebSockets support binary frames, so you can send Protobuf over WS.)
- **Common Trap:** Trying to use native gRPC directly from a browser without `grpc-web`.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** You are building a collaborative whiteboard app (like Miro/Figma) where 50 users draw strokes simultaneously at 30 updates/second, and a live notification bell that alerts users when someone invites them to a board. Which real-time mechanism should you choose for each feature, and why?
   - **Solution:**
     - **Collaborative whiteboard:** **WebSockets (`wss://`)** with binary frames (e.g., Protobuf/Yjs), because updates are high-frequency, bidirectional, and latency-sensitive.
     - **Notification bell:** **SSE (`EventSource`)**, because notifications are low-frequency, strictly server-to-client, and benefit from automatic `Last-Event-ID` reconnection and HTTP/2 multiplexing.

2. **Problem:** A WebSocket server behind Nginx drops idle users every 60 seconds with code `1006` (abnormal closure). What two things should you check/configure?
   - **Solution:** (1) Configure periodic WebSocket `Ping`/`Pong` frames (e.g., every 25–30s) from client or server; (2) Increase Nginx's `proxy_read_timeout` if longer idle periods are expected.

---

## 14. Further Reading
- [RFC 6455: The WebSocket Protocol (IETF)](https://www.rfc-editor.org/rfc/rfc6455)
- [MDN Web Docs: Server-Sent Events (`EventSource`)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [MDN Web Docs: The WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

---
**Navigation:** [Previous: SSH, FTP & Telnet](./05-ssh-ftp-telnet.md) | [Module Index](./README.md) | [Next: REST vs gRPC vs GraphQL](./07-rest-vs-grpc-vs-graphql-overview.md)
