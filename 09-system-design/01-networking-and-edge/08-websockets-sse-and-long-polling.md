# WebSockets, SSE & Long Polling

> Real-time push architectures trade stateless request-response simplicity for stateful, long-lived connections—shifting the primary bottleneck from CPU/DB throughput to kernel socket memory, file descriptors, and reconnect storms.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Intermediate |
| **Prerequisites** | [Reverse Proxies & API Gateways](./06-reverse-proxies-and-api-gateways.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **HTTP Long Polling:** The client sends a normal HTTP request; the server holds it open until new data arrives (or a timeout, e.g., 30s), responds, and the client immediately opens a new request.
- **Server-Sent Events (SSE):** A standard HTTP/1.1 or HTTP/2 response with `Content-Type: text/event-stream` that stays open indefinitely, allowing the **server to push** UTF-8 text events (`data: ...\n\n`) over a unidirectional stream with built-in browser `EventSource` auto-reconnect and `Last-Event-ID` resume.
- **WebSockets (RFC 6455):** Starts as an HTTP/1.1 `Upgrade: websocket` handshake, then switches the underlying TCP socket to a **full-duplex**, bidirectional binary/text framing protocol (low 2–14 byte frame overhead, no HTTP headers per message).

## 2. Intuition & Mental Model
- **Analogy:**
  - *Short Polling:* Asking "Are we there yet?" every 5 seconds.
  - *Long Polling:* Asking "Tell me when we arrive," hanging up as soon as you hear "yes," and immediately calling back for the next update.
  - *SSE:* Listening to a live radio broadcast—one-way from tower to car, auto-tunes back in if you drive through a tunnel (`Last-Event-ID`).
  - *WebSockets:* A continuous phone call—both sides can talk and listen simultaneously with zero per-sentence overhead.
- **Core Invariants:**
  - **Stateful Edge Tier:** Unlike stateless REST, a WebSocket/SSE gateway server holds an open TCP socket per connected user. You cannot trivially "just round-robin" messages—you need a pub/sub backplane (e.g., Redis Pub/Sub, NATS, Kafka) to route an event to the exact gateway server holding `user_123`'s socket.
  - **Memory & File Descriptors Dominate:** Idle connections burn almost zero CPU, but every socket consumes kernel buffers (`rmem`/`wmem`), TLS session state, and a file descriptor (`ulimit -n`).

## 3. How It Works Inside

```mermaid
flowchart LR
    C1["Client 1 (WS / SSE)"] --> GW1["Gateway Node 1 (epoll)"]
    C2["Client 2 (WS / SSE)"] --> GW2["Gateway Node 2 (epoll)"]
    GW1 <--> PS["Pub/Sub Backplane (Redis / NATS)"]
    GW2 <--> PS
    API["App / Event Producer"] --> PS
```

*Legend: Stateful edge gateways hold client sockets via `epoll` and subscribe to user/room channels on a stateless pub/sub backplane so any producer can push to any connected client.*

1. **WebSocket Upgrade:** Client sends `GET /ws` with `Connection: Upgrade`, `Upgrade: websocket`, and `Sec-WebSocket-Key`. The server replies `101 Switching Protocols`. After `101`, HTTP is gone—frames are raw WebSocket binary/text frames.
2. **SSE Over HTTP/2:** Over HTTP/1.1, browsers limit origins to ~6 concurrent connections (dangerous if a user opens 6 tabs of SSE!). Over **HTTP/2**, multiple SSE streams multiplex over **a single TCP connection**, removing the 6-tab browser limit.
3. **Heartbeats & Half-Open Detection:** NATs and mobile carrier gateways silently drop idle TCP mappings after 30–120 seconds. Servers/clients send lightweight `PING`/`PONG` frames (WebSocket) or `: keepalive\n\n` comments (SSE) every ~25–30s to keep NAT tables warm and detect dead peers.
4. **Slow-Consumer Backpressure:** If a mobile client enters an elevator and stops `ACK`ing TCP packets, the server's kernel send buffer (`wmem`) and user-space outbound queue fill up. Gateways must bound per-connection outbound queues (e.g., max 64 messages or 256 KB) and drop/disconnect slow consumers before they OOM the node.

## 4. Worked Math / Estimation / Simulation

**1. Connection Memory & Heartbeat Bandwidth (Verified in `E:\Learning\SD-scratch\networking_part2_math.py`):**
Assume **48 KB total RAM per connection** (16 KB kernel `rmem` + 16 KB kernel `wmem` + 16 KB TLS/app state) and **64-byte heartbeat** every 30 seconds:

| Concurrent Connections | Total Socket + App RAM | Heartbeat Rate | Heartbeat Bandwidth | Ephemeral Port / Node Sizing Note |
| :--- | :--- | :--- | :--- | :--- |
| **100,000** | **4.6 GB** | 3,333 msg/s | 1.7 Mbps | Fits on 1–2 tuned nodes (`ulimit -n 200000`) |
| **1,000,000** | **45.8 GB** | 33,333 msg/s | 17.1 Mbps | ~10–20 gateway nodes (50k–100k conns/node) |
| **10,000,000** | **457.8 GB** | 333,333 msg/s | 170.7 Mbps | ~100–200 gateway nodes; shard pub/sub backplane |

*(Note: Ephemeral port limit of `65,535` applies to **outbound** connections per `(src_ip, dst_ip, dst_port)` tuple—e.g., gateway -> upstream. Inbound client connections to port `:443` are distinguished by `(client_ip, client_port)`, so one server IP can accept millions of inbound sockets if `fs.file-max` and RAM allow.)*

**2. Reconnect Storm Simulation (`100,000` Clients Disconnected Simultaneously — Simulation, Illustrative):**
When an edge POP or gateway node restarts, 100,000 clients lose their socket at `t = 0`:
- **No Jitter (fixed 5s retry):** All 100,000 clients reconnect in the exact same 1-second bucket -> **100,000 TLS handshakes/sec** peak (instant CPU meltdown).
- **Exponential Backoff + Full Jitter (`base = 2s`, attempt 1 in `[0, 2s)`):** Peak on attempt 1 is still **65,570 req/s** because a 2s initial window is too narrow for 100k simultaneous clients! If the server sheds excess load on attempt 1, 80% back off to `[0, 4s)` and `[0, 8s)`, spreading recovery.
- **Uniform / Wide Initial Jitter (`random(0, 30s)` before retry, or `base = 15s`):** Peak drops to **3,440 req/s**—a **29x reduction** in peak handshake load.

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (100k concurrent):** A pair of event-loop gateway nodes (Go, Netty, Envoy, Rust/Tokio) + a single Redis Pub/Sub instance handles everything easily.
- **10x (1M concurrent):**
  - *What saturates first:* Single Redis Pub/Sub instance CPU/network fan-out (especially for "broadcast to 100k room members" events) and **deploy/restart reconnect storms** when rolling 1M sockets.
  - *Adaptation:* Shard Pub/Sub across Redis Cluster or NATS/Kafka; perform **rolling connection draining** (stop accepting new connections, shed `N%` of existing connections per second with `Close 1001 Going Away` + jittered `Retry-After`) so deployments never drop 1M sockets at once.
- **100x (10M concurrent):**
  - *What saturates first:* Cross-AZ Pub/Sub fan-out bandwidth, TLS handshake CPU during regional failovers, and presence-tracking state ("who is online?").
  - *Adaptation:* Use **hierarchical fan-out** (regional Pub/Sub brokers -> edge POPs -> client sockets), store presence in partitioned in-memory stores with TTL leases, and push **SSE/WebSocket termination to CDN edge workers** where possible.

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Reconnect / Thundering Herd Storm** | Gateway CPU 100% on TLS handshakes; clients loop disconnect/reconnect | Node crash or deploy drops 100k+ clients that retry immediately without jitter | Exponential backoff + **wide full jitter** (`[0, 30s)`), TLS session tickets, rate-limit `Upgrade` handshakes |
| **Slow-Consumer OOM** | Gateway node crashes with Out-Of-Memory | Clients on dead/congested networks stop reading; outbound frame buffers grow unbounded | Bounded per-socket send queue (e.g., 256 KB max) + immediate disconnect on overflow |
| **Celebrity Room Fan-Out Spike** | Pub/Sub broker & gateway NICs saturate | 1 message in a 500k-user livestream room triggers 500k frame writes simultaneously | Coalesce/batch high-frequency events (e.g., 100 ms ticks), shard hot rooms, offload 1-to-many broadcasts to **SSE over CDN** |
| **Zombie Half-Open Connections** | Server holds millions of dead sockets consuming RAM | Mobile clients switch Wi-Fi -> 5G without sending TCP `FIN` | Application-level `PING/PONG` heartbeat every 25–30s; close socket after 2 missed pongs |
| **6-Connection Browser Limit (SSE/LP)** | User's 7th browser tab hangs indefinitely | HTTP/1.1 limits browsers to 6 TCP connections per origin | Serve SSE over **HTTP/2** (multiplexed streams) or use a shared `BroadcastChannel` / `SharedWorker` |

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **WebSockets** | Full-duplex, binary/text, lowest per-message overhead (2–14B) | Stateful, harder to cache/CDN-proxy, custom auth/reconnect logic | Chat, multiplayer gaming, collaborative editing, bidirectional trading |
| **SSE (Server-Sent Events)** | Standard HTTP, built-in `EventSource` reconnect + `Last-Event-ID`, works great with HTTP/2 & CDNs | Server-to-client only (unidirectional), UTF-8 text only | LLM token streaming, live scores/tickers, notifications, dashboards |
| **Long Polling** | Works through *every* legacy corporate proxy/firewall, simple stateless-ish fallback | High HTTP header overhead per message, reconnect latency gap | Legacy environments blocking WebSockets, rare low-frequency updates |
| **HTTP/3 WebTransport** | Multiplexed streams over QUIC/UDP, zero TCP head-of-line blocking, unreliable datagrams | Newer ecosystem, UDP sometimes blocked on strict enterprise networks | Real-time cloud gaming, low-latency telemetry |

## 8. When to Use (and When NOT to Use)
- **Use WebSockets when:** You need low-latency **bidirectional** communication (client sends frequent messages *and* receives frequent pushes), such as chat, collaborative docs, or live auctions.
- **Use SSE when:** Data flows **server -> client** (e.g., AI/LLM streaming responses, live feeds, progress bars) and client actions go over standard `POST` endpoints.
- **Do NOT use WebSockets/SSE when:**
  - Updates happen every few minutes or on user navigation—**standard polling** or push notifications (APNs/FCM) are far cheaper and stateless.
  - You only need 1-to-many video/audio broadcast—use **HLS/LL-HLS** over CDN, or **WebRTC** for sub-second interactive media.

## 9. Interview Questions

<details>
<summary>1. [Basic] When would you choose Server-Sent Events (SSE) over WebSockets?</summary>

- **Concise Answer:** Choose SSE whenever communication is **unidirectional (server-to-client)**—such as LLM token streaming, live sports scores, or notification feeds. SSE runs over standard HTTP/2, supports automatic reconnection with `Last-Event-ID` out of the box, and plays nicely with standard L7 proxies and CDNs.
- **Go Deeper:** Client-to-server actions still work cleanly via normal `fetch()`/`POST` requests, keeping auth, rate limiting, and tracing on standard HTTP middleware.
- **Common Trap:** Claiming SSE hits the 6-connection browser limit—that was only true under HTTP/1.1; HTTP/2 multiplexes 100+ SSE streams over one TCP connection.
</details>

<details>
<summary>2. [Intermediate] How do you scale WebSockets horizontally across 50 servers if User A (on Server 1) messages User B (on Server 2)?</summary>

- **Concise Answer:** Introduce a **Pub/Sub backplane** (Redis Pub/Sub, NATS, or Kafka). Server 2 subscribes to `user:B` when User B connects. Server 1 publishes the message for `user:B` to the backplane, which delivers it to Server 2 to push down User B's socket.
- **Go Deeper:** Avoid storing socket objects in sticky-session load balancers as your routing mechanism—an L4/L7 LB only routes *inbound* client requests, not server-initiated pushes between peers.
- **Common Trap:** Forgetting that Redis Pub/Sub is *at-most-once* (fire-and-forget)—if User B is offline or mid-reconnect, you must also persist messages to a DB/inbox and reconcile via sequence IDs on reconnect.
</details>

<details>
<summary>3. [Intermediate] How do you deploy a new version of your WebSocket gateway without triggering a reconnect storm?</summary>

- **Concise Answer:** Perform **draining with jittered disconnects**: remove the old pod from load-balancer target rotation, wait for new traffic to stop, and then close existing sockets gradually (e.g., 1,000–2,000 sockets/sec) while clients use **exponential backoff + wide jitter** to reconnect.
- **Go Deeper:** You can also send an application-level `RECONNECT_SOON` control frame with a randomized delay `[0, 60s)` before closing, so clients reconnect cleanly before the old pod terminates.
- **Common Trap:** Doing a rolling Kubernetes deploy with `terminationGracePeriodSeconds: 30` and killing 50,000 connections per pod all at once.
</details>

<details>
<summary>4. [Advanced] Why does `1,000,000` concurrent WebSocket connections not exhaust the server's `65,535` ports?</summary>

- **Concise Answer:** The `65,535` port limit applies to **source ports** on *outbound* connections to a single `(dst_ip, dst_port)`. For *inbound* connections to `:443`, the kernel identifies each socket by the 4-tuple `(src_ip, src_port, dst_ip, 443)`. Because every client has a different `(src_ip, src_port)`, one server IP can hold millions of inbound connections (limited only by RAM and `fs.file-max` / `ulimit -n`).
- **Go Deeper:** You *do* hit the 65,535 limit if your gateway opens 1-to-1 *outbound* TCP connections to a single backend IP—fix that by multiplexing over HTTP/2 or a small connection pool.
- **Common Trap:** Confusing inbound 4-tuple uniqueness with outbound ephemeral port exhaustion.
</details>

<details>
<summary>5. [Advanced] A single slow client on a congested 3G network is subscribed to a busy stock-ticker WebSocket. How can that one client crash your gateway?</summary>

- **Concise Answer:** If the server pushes 1,000 messages/sec and the client's TCP window shrinks to zero, the kernel `wmem` buffer fills up and the application's outbound send queue grows unbounded until the gateway **OOMs**.
- **Go Deeper:** Mitigate with **non-blocking writes + bounded per-connection send buffers**: if a client's queue exceeds `N` messages or `M` KB, either **coalesce** (drop older ticker prices and keep only the latest) or **disconnect** the slow consumer.
- **Common Trap:** Using blocking `socket.write()` in a shared event loop or goroutine—one slow client stalls broadcasts for everyone else.
</details>

## 10. Further Reading
- [RFC 6455 — The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [WHATWG HTML Standard — Server-Sent Events (`EventSource`)](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [AWS Architecture Blog — Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- Cross-link: [Async & Caching Patterns (SSE/WebSockets)](../../06-project-patterns/async-and-caching/README.md)

---

**Navigation:** [Prev: Service Mesh & Sidecars](./07-service-mesh-and-sidecars.md) | [Module Index](./README.md) | [Next: RPC, REST, GraphQL & gRPC](./09-rpc-rest-graphql-and-grpc.md)
