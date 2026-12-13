# HTTP Evolution (HTTP/0.9 to HTTP/3)

> **Summary:** HTTP evolved from a stateless plain-text request-response protocol over single TCP connections (HTTP/1.x) into a multiplexed binary protocol (HTTP/2, RFC 9113) and finally an encrypted QUIC-based protocol (HTTP/3, RFC 9114) that eliminates transport-layer head-of-line blocking.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Transport Layer Module](../03-transport-layer/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
Hypertext Transfer Protocol (**HTTP**) is the foundational application-layer protocol of the World Wide Web. While its core semantics—methods, status codes, and headers—are unified under **RFC 9110 (HTTP Semantics)**, the **wire format** and **transport mapping** have undergone four major generations:
- **HTTP/0.9 (1991):** Single-line `GET /path` returning raw HTML over a new TCP connection per request.
- **HTTP/1.0 (1996, RFC 1945) & HTTP/1.1 (1997/2014, RFC 9112):** Text-based headers, persistent `Keep-Alive` connections, chunked transfer encoding, and `Host` header for virtual hosting.
- **HTTP/2 (2015/2022, RFC 9113):** Binary framing layer over a **single TCP connection** supporting multiplexed streams, HPACK header compression, and stream prioritization.
- **HTTP/3 (2022, RFC 9114):** Maps HTTP semantics onto **QUIC (RFC 9000)** over UDP, using **QPACK** header compression and independent streams to eliminate TCP head-of-line (HoL) blocking.

---

## 2. Why It Exists
Modern web pages require dozens to hundreds of assets (HTML, CSS, JS, images, API JSON). Each HTTP generation solved the performance bottleneck of its predecessor:
1. **HTTP/1.0 -> HTTP/1.1:** Opening a new TCP connection (3-way handshake + slow start) for every asset wasted RTTs. HTTP/1.1 introduced persistent connections (`Connection: keep-alive` by default) and pipelining.
2. **HTTP/1.1 -> HTTP/2:** HTTP/1.1 pipelining suffered from **application-layer head-of-line blocking** (responses had to arrive strictly in order), forcing browsers to open 6–8 parallel TCP connections per origin and use hacks like domain sharding and CSS sprites. HTTP/2 introduced **multiplexing** over one TCP connection.
3. **HTTP/2 -> HTTP/3:** Because HTTP/2 shares one TCP byte stream, a single lost TCP packet stalls *all* multiplexed HTTP/2 streams at the OS kernel (**transport-layer HoL blocking**). HTTP/3 runs over QUIC/UDP so packet loss in one stream only pauses that specific stream.

---

## 3. Intuition & Analogy
- **HTTP/1.0:** Calling a restaurant on the phone, ordering one dish, hanging up, and calling back for each next dish.
- **HTTP/1.1:** Staying on the same phone call (`Keep-Alive`), but the waiter can only bring out dish #2 after dish #1 is served in full (no out-of-order delivery).
- **HTTP/2:** A single multi-lane conveyor belt inside one tunnel (TCP). Dishes (streams) are sliced into labeled trays (frames) and interleaved. However, if a rock blocks the tunnel (one lost TCP packet), *all* lanes stop until the rock is cleared.
- **HTTP/3:** Separate independent drones (QUIC streams) flying over open air (UDP). If one drone hits turbulence (packet loss), only that drone retries while the others land on time.

---

## 4. How It Works

### Connection & Multiplexing Architecture
```mermaid
flowchart TB
    subgraph H1["HTTP/1.1 (6 TCP Connections)"]
        direction LR
        T1["TCP Conn 1: Req A -> Resp A"]
        T2["TCP Conn 2: Req B -> Resp B"]
    end

    subgraph H2["HTTP/2 (1 TCP Connection, Binary Framing)"]
        direction TB
        S1["Stream 1 (HTML) + Stream 3 (CSS) + Stream 5 (JS)"]
        FR["Binary Frames + HPACK"]
        TCP["Single TCP Byte Stream (Loss stalls ALL streams)"]
        S1 --> FR --> TCP
    end

    subgraph H3["HTTP/3 (QUIC over UDP)"]
        direction TB
        Q1["Stream 1 (Independent)"]
        Q2["Stream 3 (Independent)"]
        QP["QPACK + QUIC Encryption (RFC 9000)"]
        UDP["UDP Datagrams (Loss stalls ONLY affected stream)"]
        Q1 --> QP
        Q2 --> QP
        QP --> UDP
    end
```

### Key Mechanics per Version
1. **HTTP/1.1 (RFC 9112):**
   - Plain-text ASCII lines (`GET /index.html HTTP/1.1\r\nHost: example.com\r\n\r\n`).
   - **Persistent Connections:** Reuses TCP sockets across requests; requires `Content-Length` or `Transfer-Encoding: chunked` to delimit message boundaries.
   - **Pipelining (largely unused/disabled):** Sending multiple requests without waiting, but responses must return in FIFO order.
2. **HTTP/2 (RFC 9113):**
   - **Binary Framing:** Messages are split into `HEADERS` and `DATA` frames tagged with a 31-bit **Stream ID**.
   - **Multiplexing:** Frames from multiple streams interleave on one TCP connection; responses arrive as soon as ready.
   - **HPACK:** Compresses repetitive headers using a static table, a dynamic table (per connection), and Huffman coding.
   - **Server Push:** Originally allowed servers to push resources proactively; deprecated/removed in major browsers (e.g., Chrome) due to cache-state mismatches in favor of `103 Early Hints`.
3. **HTTP/3 (RFC 9114):**
   - **QUIC Transport (RFC 9000):** Integrates TLS 1.3 directly into the transport handshake (1-RTT for new connections, 0-RTT for resumed connections).
   - **Independent Streams:** QUIC handles packet loss and retransmission per stream in user space, eliminating TCP HoL blocking.
   - **QPACK:** Header compression adapted for out-of-order stream delivery (avoids HPACK's strict ordering dependency across streams).
   - **Connection Migration:** Uses a 64-bit Connection ID (CID) instead of the 4-tuple `(src IP, src port, dst IP, dst port)`, keeping sessions alive when switching from Wi-Fi to 5G.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Persistent Connection** | Reusing an established TCP connection for multiple sequential HTTP requests (`Keep-Alive`). |
| **Head-of-Line (HoL) Blocking** | A performance bottleneck where a stalled item at the front of a queue delays all subsequent items behind it. |
| **Multiplexing** | Interleaving frames from multiple concurrent logical streams over a single underlying connection. |
| **Stream (HTTP/2 & HTTP/3)** | A bidirectional sequence of frames within a connection representing a single request-response exchange. |
| **HPACK** | Header compression format for HTTP/2 using static/dynamic tables and Huffman encoding. |
| **QPACK** | Header compression format for HTTP/3 designed to tolerate out-of-order QUIC stream delivery. |
| **QUIC (RFC 9000)** | Encrypted, multiplexed, UDP-based transport protocol used by HTTP/3. |
| **Connection Migration** | QUIC's ability to survive client IP/port changes (e.g., Wi-Fi to cellular) via Connection IDs. |

---

## 6. Worked Example / Numerical

**Scenario:** A client loads a page with **1 HTML** file (10 KB) and **12 independent assets** (each 10 KB). Network RTT = `50 ms`, bandwidth is high enough that serialization delay is negligible (`< 1 ms`), and **1 packet loss** occurs during the transfer of Asset #2.

1. **HTTP/1.0 (non-persistent):**
   - Each of the 13 objects needs TCP handshake (1 RTT) + HTTP request/response (1 RTT) = `2 RTT` per object.
   - If browser opens max 6 connections concurrently: 3 batches $\times$ 2 RTT = `6 RTT` = `300 ms` (ignoring packet loss).
2. **HTTP/1.1 (persistent, 6 connections):**
   - Initial TCP handshake: `1 RTT` (`50 ms`).
   - Batch 1 (HTML): `1 RTT` (`50 ms`).
   - 12 assets over 6 connections = 2 batches $\times$ `1 RTT` = `100 ms`.
   - Lost packet on Asset #2 stalls only Connection #2 for `1 RTT` (`50 ms`) recovery, while Connections #1, #3–6 finish. Total ≈ `250 ms`.
3. **HTTP/2 (1 TCP connection):**
   - TCP handshake (`1 RTT`) + TLS 1.3 (`1 RTT`) + HTML (`1 RTT`) = `3 RTT` (`150 ms`).
   - All 12 assets requested simultaneously (`1 RTT` = `50 ms`).
   - **Packet loss on Asset #2:** Because TCP enforces strict in-order byte delivery, *all* 12 streams stall in the OS receive buffer for `1 RTT` (`50 ms`) until Asset #2's lost packet is retransmitted. Total = `150 + 50 + 50 = 250 ms` (and worse at high loss rates).
4. **HTTP/3 (QUIC over UDP):**
   - Combined QUIC + TLS 1.3 handshake (`1 RTT`) + HTML (`1 RTT`) = `2 RTT` (`100 ms`).
   - All 12 assets requested in parallel (`1 RTT` = `50 ms`).
   - **Packet loss on Asset #2:** Streams for Assets #1 and #3–12 complete at `150 ms`; only Asset #2 waits `1 RTT` (`50 ms`) for retransmission to `200 ms`.

---

## 7. Advantages, Disadvantages & Trade-Offs

| Protocol | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **HTTP/1.1** | Universally supported; human-readable debugging; simple proxies. | Application-layer HoL blocking; uncompressed repetitive headers; requires 6+ TCP connections per origin. |
| **HTTP/2** | Single TCP connection; multiplexing; HPACK reduces header overhead by 80%+; better TCP congestion window utilization. | Transport-layer TCP HoL blocking under packet loss; stateful HPACK requires ordered delivery. |
| **HTTP/3** | Eliminates TCP HoL blocking; faster 1-RTT/0-RTT handshake; seamless Wi-Fi/cellular migration. | Higher CPU usage (user-space crypto per packet); some corporate firewalls block/throttle UDP port 443 (requires HTTP/2 fallback). |

---

## 8. Comparison Table

| Feature | HTTP/1.1 (RFC 9112) | HTTP/2 (RFC 9113) | HTTP/3 (RFC 9114) |
| :--- | :--- | :--- | :--- |
| **Transport** | TCP | TCP | QUIC (over UDP) |
| **Wire Format** | Plain text | Binary frames | Binary frames |
| **Multiplexing** | No (sequential per conn) | Yes (over 1 TCP conn) | Yes (independent streams) |
| **App-Layer HoL Blocking** | Yes | No | No |
| **Transport HoL Blocking** | Per connection | Yes (all streams) | No (per stream only) |
| **Header Compression** | None | HPACK | QPACK |
| **Encryption** | Optional (TLS) | Effectively required (TLS) | Mandatory (TLS 1.3 in QUIC) |
| **Handshake RTT (encrypted)** | 2–3 RTT (TCP + TLS) | 2 RTT (TCP + TLS 1.3) | 1 RTT (0-RTT resumed) |
| **Connection Migration** | No | No | Yes (Connection ID) |

---

## 9. Real-World Usage
- **HTTP/3 Discovery (`Alt-Svc`):** Because UDP/443 may be blocked, browsers often connect via HTTP/2 over TCP first. The server returns an `Alt-Svc: h3=":443"; ma=86400` header (or uses DNS `HTTPS` SVCB records), prompting the client to race/upgrade to HTTP/3.
- **Mobile & Lossy Networks:** Video streaming, mobile apps, and global CDNs (Cloudflare, Google, Meta) rely heavily on HTTP/3 to reduce tail latency on cellular networks where packet loss is 1–3%.
- **Internal Microservices:** Data centers with ultra-low packet loss often stick to HTTP/2 (e.g., gRPC) because kernel TCP offloading (TSO/GRO) has lower CPU overhead than user-space QUIC.

---

## 10. Common Misconceptions
- **"HTTP/2 eliminates all head-of-line blocking."** False. HTTP/2 eliminates *application-layer* HoL blocking, but introduces *transport-layer* HoL blocking across all streams when a TCP packet is lost.
- **"HTTP/3 uses unreliable UDP, so data can be lost."** False. QUIC runs on top of UDP, but implements its own reliable, ordered-per-stream delivery, congestion control, and loss recovery.
- **"HTTP/2 Server Push is widely used to speed up sites."** False. Server Push was deprecated in Chrome and many CDNs because pushing already-cached assets wasted bandwidth; `103 Early Hints` replaced it.
- **"HTTP/1.1 cannot send multiple requests at once."** Technically HTTP/1.1 supports pipelining, but browsers disabled it because proxy bugs and FIFO response ordering made it unreliable.

---

## 11. Quick Revision
- **RFC 9110** defines unified HTTP semantics; **RFC 9112** (HTTP/1.1), **RFC 9113** (HTTP/2), **RFC 9114** (HTTP/3) define wire protocols.
- **HTTP/1.1** uses plain text and persistent TCP connections, but suffers from app-layer HoL blocking.
- **HTTP/2** uses binary framing, multiplexing, and HPACK over a single TCP connection, but suffers from TCP HoL blocking on packet loss.
- **HTTP/3** replaces TCP with **QUIC (RFC 9000)** over UDP, using **QPACK** and independent streams to eliminate transport HoL blocking.
- **QUIC** combines transport and TLS 1.3 into a **1-RTT** handshake (0-RTT on resumption) and supports **Connection Migration** via Connection IDs.
- **1-Minute Spoken Interview Answer:** "HTTP evolved primarily to reduce latency and head-of-line blocking. HTTP/1.1 introduced persistent connections, but still processed one response at a time per TCP socket, forcing browsers to open up to six parallel connections. HTTP/2 solved application-layer blocking by introducing binary framing, HPACK header compression, and multiplexed streams over a single TCP connection. However, because TCP delivers a single ordered byte stream, one lost packet stalls every HTTP/2 stream—known as transport-layer head-of-line blocking. HTTP/3 fixes this by running over QUIC on top of UDP, giving each stream independent loss recovery, integrating TLS 1.3 for a 1-RTT handshake, using QPACK for headers, and enabling seamless connection migration across networks."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between HTTP/1.0 and HTTP/1.1?</summary>

- **Concise Answer (2–5 sentences):** HTTP/1.0 opens a new TCP connection for every request-response pair by default, incurring repeated 3-way handshake and slow-start overhead. HTTP/1.1 makes persistent connections (`Keep-Alive`) the default, adds the mandatory `Host` header for virtual hosting, and introduces `Transfer-Encoding: chunked` for streaming responses of unknown length.
- **Go Deeper:** The `Host` header allowed multiple domain names to share a single IPv4 address, which was critical for web scaling before SNI existed. HTTP/1.1 also added stronger caching headers (`Cache-Control`, `ETag`).
- **Likely Follow-Up:** Why do we need `Content-Length` or `chunked` encoding in HTTP/1.1? (To know where one message ends and the next begins on a reused TCP connection.)
- **Common Trap:** Saying HTTP/1.1 introduced encryption. Encryption is provided by TLS (HTTPS), not HTTP/1.1 itself.
</details>

<details>
<summary>2. [Basic] Why did browsers open 6 TCP connections per domain in HTTP/1.1, and why is that bad?</summary>

- **Concise Answer (2–5 sentences):** Because HTTP/1.1 cannot interleave responses on a single TCP connection, browsers opened ~6 parallel TCP connections per origin to fetch CSS, JS, and images concurrently. This wastes memory and socket descriptors, multiplies TLS handshakes, and prevents TCP congestion control from sharing bandwidth efficiently.
- **Go Deeper:** Developers even used "domain sharding" (e.g., `static1.example.com`, `static2.example.com`) to bypass the 6-connection-per-origin browser limit, which is now an anti-pattern under HTTP/2 and HTTP/3.
- **Likely Follow-Up:** Should you still do domain sharding with HTTP/2? (No, it fragments the single multiplexed connection and hurts HPACK/congestion control.)
- **Common Trap:** Claiming HTTP/1.1 *never* supported sending multiple requests at once—it had pipelining, but browsers disabled it due to proxy bugs and FIFO HoL blocking.
</details>

<details>
<summary>3. [Intermediate] Explain how HTTP/2 multiplexing works and what problem it still has.</summary>

- **Concise Answer (2–5 sentences):** HTTP/2 splits every request and response into binary frames tagged with a 31-bit Stream ID, allowing multiple logical streams to be interleaved over a single TCP connection. While this eliminates application-layer head-of-line blocking, it still suffers from TCP transport-layer HoL blocking: if one TCP packet is lost, the OS kernel stalls delivery of all streams until that packet is retransmitted.
- **Go Deeper:** Even if Stream 3's data arrived intact in subsequent packets, TCP's in-order byte-stream abstraction refuses to pass those bytes up to the HTTP/2 parser until the missing bytes from Stream 1 arrive.
- **Likely Follow-Up:** How does HTTP/2 flow control prevent one big stream from starving others? (Per-stream and connection-level `WINDOW_UPDATE` frames.)
- **Common Trap:** Stating that HTTP/2 completely solved head-of-line blocking.
</details>

<details>
<summary>4. [Intermediate] How does HTTP/3 eliminate TCP head-of-line blocking?</summary>

- **Concise Answer (2–5 sentences):** HTTP/3 runs over QUIC (RFC 9000), a transport protocol built on UDP rather than TCP. QUIC manages stream framing, reliability, and loss recovery independently per stream in user space, so a lost UDP datagram only pauses the specific stream(s) carried in that datagram while other streams continue delivering data immediately.
- **Go Deeper:** Because QUIC is implemented in user space (inside the browser/server library), it can also evolve faster than OS kernel TCP stacks.
- **Likely Follow-Up:** Does HTTP/3 still have any head-of-line blocking? (Within a *single* stream, frames must still be delivered in order, just not *across* different streams.)
- **Common Trap:** Saying UDP makes HTTP/3 unreliable. QUIC provides reliability on top of UDP.
</details>

<details>
<summary>5. [Intermediate] Why does HTTP/3 use QPACK instead of HPACK?</summary>

- **Concise Answer (2–5 sentences):** HTTP/2's HPACK updates a shared dynamic header table that relies on strictly ordered frame delivery across the single TCP stream. Because HTTP/3 streams can arrive out of order over QUIC, using HPACK would reintroduce head-of-line blocking; QPACK decouples dynamic table updates using dedicated unidirectional control streams and explicit references.
- **Go Deeper:** QPACK allows a stream to either wait for dynamic table updates or encode headers using only already-acknowledged table entries/static table entries to avoid blocking.
- **Likely Follow-Up:** What is the purpose of header compression in HTTP/2 and HTTP/3? (HTTP/1.1 sends verbose headers like `Cookie` and `User-Agent` in plain text on every request, often exceeding the MTU.)
- **Common Trap:** Assuming HPACK and QPACK are identical algorithms with different names.
</details>

<details>
<summary>6. [Intermediate] How does a browser know a server supports HTTP/3 if the URL just says `https://`?</summary>

- **Concise Answer (2–5 sentences):** Typically, the client first connects via HTTP/2 (TCP/443) and the server advertises HTTP/3 support via an `Alt-Svc: h3=":443"` response header. Modern clients also query DNS `HTTPS` (SVCB) records to discover `h3` support before connecting, and race QUIC against TCP.
- **Go Deeper:** If a corporate firewall blocks UDP port 443, the client seamlessly falls back to HTTP/2 over TCP without breaking the user experience.
- **Likely Follow-Up:** What happens if UDP is throttled mid-connection? (The client falls back to TCP/HTTP/2.)
- **Common Trap:** Thinking there is an `http3://` URL scheme in browsers.
</details>

<details>
<summary>7. [Advanced] Explain QUIC Connection Migration and why it matters for mobile users.</summary>

- **Concise Answer (2–5 sentences):** TCP identifies a connection by the 4-tuple `(source IP, source port, destination IP, destination port)`, so switching from Wi-Fi to 5G changes the client IP and breaks the TCP connection. QUIC identifies connections using a 64-bit Connection ID (CID) in the packet header, allowing a client to seamlessly continue an active HTTP/3 session after an IP or NAT-port change.
- **Go Deeper:** The server validates the new path using `PATH_CHALLENGE` and `PATH_RESPONSE` frames to prevent spoofing/amplification attacks, without redoing the TLS handshake.
- **Likely Follow-Up:** Can TCP do this? (Standard TCP cannot; Multipath TCP / MPTCP attempts to solve it but has limited middlebox/deployment support.)
- **Common Trap:** Forgetting that NAT rebinding (port change even on the same Wi-Fi) also triggers connection migration.
</details>

<details>
<summary>8. [Advanced] Why might an organization choose HTTP/2 over HTTP/3 for internal backend-to-backend traffic?</summary>

- **Concise Answer (2–5 sentences):** Inside a low-loss data center, TCP head-of-line blocking is rare, whereas TCP benefits from decades of hardware/kernel optimizations like NIC checksum offloading, TSO (TCP Segmentation Offload), and GRO (Generic Receive Offload). QUIC performs encryption and framing in user space per packet, which can consume significantly more CPU at high throughput.
- **Go Deeper:** Additionally, gRPC has mature, battle-tested HTTP/2 support across load balancers and service meshes, while HTTP/3 support in internal proxies is newer.
- **Likely Follow-Up:** When does HTTP/3 clearly win over HTTP/2? (On high-latency, lossy, or mobile last-mile networks.)
- **Common Trap:** Assuming HTTP/3 is strictly faster than HTTP/2 in every environment.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A web page has 1 HTML file and 8 small JS/CSS files. Each HTTP request/response fits in 1 RTT. Assuming `RTT = 40 ms`, compare the minimum page-load time (excluding DNS) for:
   - (a) HTTP/1.1 over TLS 1.3 (1 connection, sequential)
   - (b) HTTP/2 over TLS 1.3 (1 connection, multiplexed)
   - (c) HTTP/3 (QUIC + TLS 1.3, 1-RTT handshake)
   - **Solution:**
     - **(a) HTTP/1.1:** TCP (`1 RTT`) + TLS 1.3 (`1 RTT`) + HTML (`1 RTT`) + 8 sequential assets (`8 RTT`) = `11 RTT` = `440 ms`.
     - **(b) HTTP/2:** TCP (`1 RTT`) + TLS 1.3 (`1 RTT`) + HTML (`1 RTT`) + all 8 assets in parallel (`1 RTT`) = `4 RTT` = `160 ms`.
     - **(c) HTTP/3:** QUIC+TLS 1.3 (`1 RTT`) + HTML (`1 RTT`) + all 8 assets in parallel (`1 RTT`) = `3 RTT` = `120 ms`.

2. **Problem:** During an HTTP/2 transfer of 5 concurrent streams, a single TCP packet belonging to Stream 1 is dropped at `t = 100 ms`. Packets for Streams 3, 5, 7, and 9 arrive cleanly at `t = 105 ms`. When can the browser's JavaScript engine read the data for Stream 9 under HTTP/2 vs HTTP/3 (given `RTT = 60 ms`)?
   - **Solution:**
     - **HTTP/2:** The OS TCP stack buffers Streams 3, 5, 7, and 9 until Stream 1's lost packet is retransmitted and received at `t = 100 + 60 = 160 ms`. Stream 9 is delivered at `160 ms`.
     - **HTTP/3:** QUIC delivers Stream 9 independently as soon as it arrives at `t = 105 ms`, without waiting for Stream 1.

---

## 14. Further Reading
- [RFC 9110: HTTP Semantics (IETF)](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112: HTTP/1.1 (IETF)](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 9113: HTTP/2 (IETF)](https://www.rfc-editor.org/rfc/rfc9113)
- [RFC 9114: HTTP/3 (IETF)](https://www.rfc-editor.org/rfc/rfc9114)
- [RFC 9000: QUIC Transport Protocol (IETF)](https://www.rfc-editor.org/rfc/rfc9000)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: HTTP Methods, Status Codes, Headers, Cookies & Caching](./01-http-methods-status-codes-headers-cookies-caching.md)
