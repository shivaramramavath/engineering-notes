# QUIC Overview (RFC 9000)

> **Summary:** QUIC (RFC 9000) is a modern, encrypted, multiplexed transport protocol built on UDP that integrates TLS 1.3 (RFC 8446) for 1-RTT/0-RTT handshakes, eliminates transport-level Head-of-Line blocking via independent streams, and supports seamless connection migration.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Advanced |
| **Prerequisites** | [TCP Congestion Control](./05-tcp-congestion-control.md), [TCP vs. UDP](./07-tcp-vs-udp.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 25–30 min |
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
**QUIC** (standardized in **RFC 9000**, with TLS integration in **RFC 9001**) is a general-purpose, connection-oriented, reliable, **always-encrypted** transport protocol layered on top of **UDP** (`UDP/443` for HTTP/3). It combines transport-layer reliability and congestion control with **TLS 1.3 (RFC 8446)** into a single handshake, multiplexes independent streams without transport-level Head-of-Line (HoL) blocking, and identifies connections by a **Connection ID (CID)** rather than the IP/port 4-tuple.

## 2. Why It Exists
TCP + TLS + HTTP/2 hit three structural walls on the modern internet:
1. **Handshake Latency:** TCP (1 RTT) + TLS 1.3 (1 RTT) requires **2 RTTs** before sending the first HTTP request.
2. **Transport Head-of-Line (HoL) Blocking:** HTTP/2 multiplexes dozens of streams over *one* TCP connection. If a single packet drops, TCP freezes *all* streams until that packet is retransmitted.
3. **Protocol Ossification & Mobile Handoffs:** Middleboxes drop unfamiliar IP protocols and TCP options, and switching from Wi-Fi to 5G changes the client's IP address—breaking TCP's 4-tuple and forcing a full reconnect.

## 3. Intuition & Analogy
- **HTTP/2 over TCP** is a **single-lane bridge** carrying 10 delivery trucks (streams) bumper-to-bumper: if Truck #1 gets a flat tire (1 lost packet), Trucks #2–#10 are stuck behind it even though they have nothing to do with Truck #1.
- **QUIC (HTTP/3)** is a **10-lane highway** inside an armored tunnel (encrypted headers): if Truck #1 gets a flat tire in Lane 1, Lanes 2–10 keep cruising uninterrupted. Plus, each car has a permanent license plate (**Connection ID**), so if you switch roads (Wi-Fi -> 5G), the tollbooth still recognizes your trip without restarting.

## 4. How It Works
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TCP + TLS 1.3 (2 RTTs)
    C->>S: TCP SYN
    S-->>C: TCP SYN-ACK
    C->>S: TCP ACK + TLS ClientHello
    S-->>C: TLS ServerHello + Cert + Finished
    C->>S: TLS Finished + HTTP Request
    Note over C,S: QUIC 1-RTT (Combined Transport + TLS 1.3)
    C->>S: QUIC Initial (TLS ClientHello, padded >= 1200 B)
    S-->>C: QUIC Initial + Handshake (ServerHello + Cert + Finished)
    C->>S: QUIC Handshake Finished + 1-RTT HTTP/3 Request
```

1. **Combined 1-RTT (and 0-RTT) Handshake:**
   - QUIC embeds **TLS 1.3** directly inside QUIC `CRYPTO` frames. A fresh connection completes transport + crypto setup in **1 RTT**.
   - On repeat connections, **0-RTT** lets the client send encrypted early data (idempotent requests) in the very first packet—zero round trips!
2. **Independent Multiplexed Streams:**
   - Each QUIC packet can carry frames from multiple independent streams (`Stream 0`, `Stream 4`, etc.). Loss of a packet only stalls the specific stream(s) whose frames were inside that packet.
3. **Encrypted Transport Headers & Monotonic Packet Numbers:**
   - Almost the entire QUIC header (except flags, Connection ID, and version) is encrypted, preventing middlebox ossification and passive snooping.
   - Packet numbers strictly increase (never reused on retransmission), eliminating TCP's retransmission-RTT ambiguity (no Karn's Algorithm workaround needed).
4. **Connection Migration:**
   - Connections are identified by a **64-bit+ Connection ID (CID)**, not the IP/port 4-tuple. When a phone switches from Wi-Fi (`192.168.1.5`) to 5G (`172.20.10.2`), the client simply keeps sending with the same CID (after brief path validation).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **QUIC (RFC 9000)** | UDP-based, encrypted, multiplexed transport protocol; the foundation for HTTP/3 (RFC 9114). |
| **Connection ID (CID)** | Variable-length identifier (up to 20 bytes) decoupling connection identity from `(src_ip, src_port)`. |
| **Stream** | Independent, ordered, reliable byte flow multiplexed inside a QUIC connection without HoL blocking across streams. |
| **0-RTT Early Data** | Sending encrypted application data in the first packet using cached PSK/session tickets (replay caveats apply). |
| **Amplification Limit (3x)** | Anti-DDoS rule: a QUIC server cannot send >3x the bytes received before validating the client's source address. |
| **Packet Number** | Strictly monotonic per-packet number (distinct from stream byte offsets), enabling unambiguous RTT measurement. |
| **QPACK** | Header compression for HTTP/3 (RFC 9204), redesigned from HPACK to avoid cross-stream HoL blocking. |
| **Loss Detection (RFC 9002)** | Uses packet-threshold (`3` packets) or time-threshold (`9/8 * max(latest_RTT, SRTT)`) + PTO (Probe Timeout). |

## 6. Worked Example / Numerical
**Problem:** A mobile user (`RTT = 60 ms`) loads a web page with 3 independent assets (HTML, CSS, JS) over:
1. **HTTP/2 over TCP + TLS 1.3**
2. **HTTP/3 over QUIC (1-RTT)** and **QUIC (0-RTT)**

Compare: (a) Handshake time before the HTTP request can be sent, and (b) What happens if 1 packet carrying part of `CSS` is lost while `JS` packets arrive cleanly.

**Step-by-step Solution:**
1. **Handshake Time Before First Request:**
   - **TCP + TLS 1.3:** `1 RTT (TCP) + 1 RTT (TLS 1.3) = 2 * 60 ms = 120 ms`.
   - **QUIC 1-RTT:** `1 RTT (Combined) = 60 ms` (**50% faster setup**, saving 60 ms).
   - **QUIC 0-RTT (repeat visit):** `0 ms` (request sent inside the first `Initial` packet!).

2. **Impact of Losing 1 `CSS` Packet:**
   - **HTTP/2 (TCP):** Even though `JS` packets arrived at `t = 30 ms`, TCP buffers them and stalls **both `CSS` and `JS`** for at least `1 RTT` (`60 ms`) until the lost `CSS` packet is retransmitted and arrives.
   - **HTTP/3 (QUIC):** Only the `CSS` stream waits `60 ms` for retransmission; the `JS` and `HTML` streams are delivered to the browser **immediately** with zero extra stall.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Faster connection setup (`1-RTT` cold, `0-RTT` warm).
  - Eliminates transport-level Head-of-Line blocking across streams.
  - Built-in encryption (TLS 1.3 mandatory) stops middlebox tampering.
  - Seamless Wi-Fi <-> cellular connection migration via Connection IDs.
  - User-space implementation enables rapid iteration (new congestion control, extensions) without OS kernel updates.
- **Disadvantages / Trade-Offs:**
  - **Higher CPU usage:** Per-packet encryption and user-space context switches initially cost more CPU than kernel TCP (which benefits from NIC TSO/GSO/TLS-offload—though kernel/GSO optimizations for QUIC are closing the gap).
  - **UDP blocking/throttling:** ~3–7% of strict enterprise networks block or rate-limit `UDP/443`, requiring browsers to race HTTP/3 against HTTP/2 over TCP ("Happy Eyeballs").
  - **0-RTT Replay Risk:** Early data in 0-RTT is vulnerable to replay attacks, so servers must restrict 0-RTT to strictly idempotent requests.

## 8. Comparison Table
| Feature | TCP + TLS 1.3 | QUIC (RFC 9000) |
| :--- | :--- | :--- |
| **Underlying Substrate** | IP (Protocol 6) | UDP (IP Protocol 17) |
| **Handshake Latency** | 2 RTTs (TCP 1 + TLS 1.3 1) | 1 RTT (0 RTT on resumption) |
| **Encryption** | Optional (TLS layered on top) | Mandatory (TLS 1.3 integrated) |
| **Header Visibility** | Plaintext TCP header | Encrypted transport headers |
| **Multiplexed Streams** | Single byte stream (HoL blocking) | Independent streams (no transport HoL blocking) |
| **Connection Identity** | 4-tuple `(src_ip, src_port, dst_ip, dst_port)` | Connection ID (supports IP migration) |
| **Implementation Space** | OS Kernel | User Space (usually) |
| **HTTP Version** | HTTP/1.1, HTTP/2 (RFC 9113) | HTTP/3 (RFC 9114) |

## 9. Real-World Usage
- **HTTP/3 (RFC 9114):** Widely deployed by Google, Cloudflare, Meta, and supported by all major browsers (Chrome, Firefox, Safari, Edge) and proxies (Nginx, Envoy, Caddy).
- **DNS over QUIC (DoQ, RFC 9250):** Provides encrypted, low-latency DNS without TCP HoL blocking.
- **Media & RPC:** Emerging protocols like **Media over QUIC (MoQ)** and **gRPC over HTTP/3** leverage QUIC streams and unreliable datagram extensions (RFC 9221) for real-time media and microservices.

## 10. Common Misconceptions
- **Misconception 1: "QUIC is unreliable because it runs over UDP."**
  - *Correction:* False. QUIC uses UDP only as a substrate to traverse middleboxes; QUIC itself implements full reliability, ACKs, loss recovery (RFC 9002), flow control, and congestion control (CUBIC/BBR).
- **Misconception 2: "QUIC completely eliminates all Head-of-Line blocking."**
  - *Correction:* QUIC eliminates **cross-stream** (transport-level) HoL blocking. *Within* a single reliable stream, bytes are still delivered in strict order—so losing packet 1 of Stream A still blocks packet 2 of Stream A.
- **Misconception 3: "QUIC and HTTP/3 are the same thing."**
  - *Correction:* **QUIC (RFC 9000)** is the general-purpose transport protocol (analogous to TCP+TLS); **HTTP/3 (RFC 9114)** is the application-layer HTTP mapping on top of QUIC.

## 11. Quick Revision
- QUIC (RFC 9000) is an encrypted, multiplexed, reliable transport over **UDP** with **TLS 1.3** built in.
- Cuts setup latency from `2 RTTs` (TCP + TLS 1.3) to **`1 RTT`** (or **`0 RTT`** on resumption).
- Independent streams eliminate **cross-stream Head-of-Line blocking** on packet loss.
- **Connection IDs (CIDs)** enable seamless **connection migration** across Wi-Fi/5G IP changes.
- Client `Initial` packets are padded to `>= 1,200` bytes and servers enforce a **3x amplification limit** before address validation.
- **1-Minute Spoken Interview Answer:** "QUIC, standardized in RFC 9000, is a reliable, always-encrypted transport protocol built on top of UDP that powers HTTP/3. It solves three major limitations of TCP plus TLS: first, it merges the transport and TLS 1.3 handshakes into 1 RTT—or 0 RTT for repeat visits. Second, it supports independent multiplexed streams, so losing one packet only stalls that specific stream instead of blocking every stream on the connection. Third, it identifies connections by a Connection ID rather than the IP/port 4-tuple, allowing seamless mobile handoffs between Wi-Fi and cellular networks."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why was QUIC built on top of UDP instead of replacing TCP directly in the OS kernel?</summary>

- **Concise Answer (2–5 sentences):** Middleboxes (NATs, firewalls, routers) on the internet are ossified around TCP and UDP, often dropping unfamiliar IP protocol numbers or unknown TCP options. Running QUIC over UDP ensures universal traversal across existing networks while allowing browsers and servers to ship transport upgrades in user space without waiting years for OS kernel updates.
- **Go Deeper:** Even though QUIC runs over UDP, it implements its own reliability, stream multiplexing, flow control, and congestion control (CUBIC/BBR) inside the QUIC layer.
- **Likely Follow-Up:** What happens if a corporate firewall blocks `UDP/443`? *Answer:* Clients use Happy Eyeballs to fall back seamlessly to HTTP/2 over `TCP/443`.
- **Common Trap:** Saying QUIC uses UDP because it doesn't need reliability.
</details>

<details>
<summary>2. [Basic] How does QUIC reduce connection-setup latency compared to TCP + TLS 1.3?</summary>

- **Concise Answer (2–5 sentences):** TCP + TLS 1.3 requires two sequential handshakes: 1 RTT for TCP (`SYN/SYN-ACK/ACK`) followed by 1 RTT for TLS 1.3 (`ClientHello/ServerHello`), totaling **2 RTTs** before sending HTTP data. QUIC embeds TLS 1.3 handshake messages inside its own transport packets, completing both key exchange and transport setup in **1 RTT** (or **0 RTT** using cached session tickets).
- **Go Deeper:** In 0-RTT, the client sends encrypted early data in its very first packet alongside the handshake—though servers must restrict 0-RTT to idempotent requests to prevent replay attacks.
- **Likely Follow-Up:** Does TCP + TLS 1.3 with TCP Fast Open match QUIC's 1-RTT? *Answer:* Only on *repeat* connections (after obtaining a TFO cookie), and TFO is frequently blocked by middleboxes.
- **Common Trap:** Claiming QUIC 1-RTT skips TLS authentication—it runs full TLS 1.3 certificate verification.
</details>

<details>
<summary>3. [Basic] How does QUIC solve HTTP/2's Head-of-Line blocking problem?</summary>

- **Concise Answer (2–5 sentences):** HTTP/2 multiplexes all streams over a single TCP connection, so if one TCP segment is lost, the kernel stalls *every* HTTP/2 stream until that segment is retransmitted. QUIC implements stream multiplexing natively at the transport layer: each stream is independent, so losing a packet only pauses the stream(s) carried in that packet while all other streams continue delivering data.
- **Go Deeper:** Even header compression had to be redesigned for this: HTTP/2's HPACK required strict ordering across streams, so HTTP/3 introduced **QPACK** (RFC 9204) to avoid cross-stream header blocking.
- **Likely Follow-Up:** Does QUIC eliminate HoL blocking *within* a single stream? *Answer:* No—bytes within a single reliable QUIC stream are still delivered in order.
- **Common Trap:** Saying QUIC eliminates HoL blocking by opening multiple UDP sockets (it uses a *single* UDP socket/flow with multiple internal QUIC streams).
</details>

<details>
<summary>4. [Intermediate] How does QUIC Connection Migration work when a phone switches from Wi-Fi to 5G?</summary>

- **Concise Answer (2–5 sentences):** TCP identifies connections by the 4-tuple `(src_ip, src_port, dst_ip, dst_port)`, so changing IP addresses breaks the connection. QUIC identifies connections using a **Connection ID (CID)** in the unencrypted portion of the header; when the client's IP changes, it continues sending packets with the same CID, and the server validates the new path (`PATH_CHALLENGE` / `PATH_RESPONSE`) and migrates seamlessly.
- **Go Deeper:** To prevent off-path observers from correlating a user across networks by tracking a static CID, QUIC endpoints pre-exchange a pool of unlinkable CIDs and switch to a fresh CID upon migration.
- **Likely Follow-Up:** Can a server behind a load balancer handle connection migration? *Answer:* Yes, if the L4 load balancer encodes a backend server ID inside the CID (as specified in the QUIC-LB draft) so migrated packets still route to the same backend.
- **Common Trap:** Thinking Connection Migration works if the *server* changes IP without prior negotiation (standard migration is client-initiated).
</details>

<details>
<summary>5. [Intermediate] How does QUIC prevent UDP reflection/amplification DDoS attacks?</summary>

- **Concise Answer (2–5 sentences):** Because QUIC runs over connectionless UDP, RFC 9000 enforces two anti-amplification rules: (1) clients must pad their `Initial` packet to at least **1,200 bytes**, and (2) before the server validates the client's IP address, the server is strictly forbidden from sending more than **3x** the number of bytes it has received from that client.
- **Go Deeper:** If a server needs to send a large certificate chain (>3,600 bytes) before address validation, it pauses until the client sends more data or completes a `Retry` packet with an address-validation token.
- **Likely Follow-Up:** Why 1,200 bytes minimum for `Initial`? *Answer:* It simultaneously prevents tiny-packet amplification *and* verifies that the path supports QUIC's minimum 1,200-byte MTU.
- **Common Trap:** Thinking UDP amplification is impossible in QUIC because it's encrypted—the initial handshake happens before the client IP is verified, which is why the 3x rule is mandatory.
</details>

<details>
<summary>6. [Intermediate] Why does QUIC use strictly monotonic Packet Numbers instead of TCP-style sequence numbers on packets?</summary>

- **Concise Answer (2–5 sentences):** In TCP, a retransmitted segment carries the exact same sequence number as the original, creating **retransmission ambiguity** (you don't know if an incoming ACK is for the original or the retry, requiring Karn's Algorithm). QUIC gives every packet a brand-new, strictly increasing **Packet Number**, while stream data carries separate `(Stream ID, Offset)` coordinates—so ACKs unambiguously identify *which* transmission arrived, yielding exact RTT samples.
- **Go Deeper:** Separate Packet Numbers also make loss detection cleaner: QUIC doesn't need to guess whether a gap is from a retransmission or a fresh packet.
- **Likely Follow-Up:** How are retransmissions represented in QUIC if Packet Numbers never repeat? *Answer:* A new packet with a new Packet Number carries a `STREAM` frame with the same `(Stream ID, Offset, Length)` as the lost data.
- **Common Trap:** Confusing QUIC's *Packet Number* (per-packet transmission ID) with *Stream Offset* (byte position within a stream).
</details>

<details>
<summary>7. [Advanced] Why is QUIC's 0-RTT early data dangerous for non-idempotent requests, and how do servers handle it?</summary>

- **Concise Answer (2–5 sentences):** QUIC 0-RTT early data is encrypted using a cached session key before any fresh server randomness (`ServerHello`) is mixed in. An on-path attacker can capture that first UDP packet and **replay** it multiple times, causing the server to execute the request repeatedly—so 0-RTT must be restricted strictly to **idempotent** operations (like `GET`) and protected by single-use anti-replay caches or `Early-Data: 1` HTTP headers.
- **Go Deeper:** Even with a server-side replay cache, multi-server anycast deployments (like CDNs) cannot synchronize anti-replay state globally in sub-millisecond time, so HTTP/3 servers return `425 Too Early` for unsafe methods or when replay protection cannot be guaranteed.
- **Likely Follow-Up:** Does 0-RTT have forward secrecy? *Answer:* The 0-RTT key itself lacks full forward secrecy relative to the session ticket key until the 1-RTT handshake completes and rotates keys.
- **Common Trap:** Assuming TLS 1.3 encryption automatically prevents packet replay.
</details>

<details>
<summary>8. [Advanced] Why does QUIC typically consume more CPU than kernel TCP, and how is that being optimized?</summary>

- **Concise Answer (2–5 sentences):** TCP has decades of OS kernel optimizations (zero-copy `sendfile`, NIC checksum/TSO/GSO/GRO hardware offloads, and kTLS), whereas QUIC encrypts every packet individually in user space and historically incurred a `sendto()`/`recvfrom()` syscall per packet. Modern QUIC stacks close this gap using **UDP GSO/GRO** (batching dozens of QUIC packets into one kernel syscall) and `io_uring` / eBPF XDP.
- **Go Deeper:** Even with GSO/GRO, QUIC's per-packet AEAD encryption and user-space timer management still use slightly more CPU per gigabit than hardware-offloaded TCP, which is why some intra-datacenter RPCs still prefer TCP while internet-facing edges prefer QUIC.
- **Likely Follow-Up:** Why can't QUIC use TCP's `sendfile()` zero-copy directly? *Answer:* Every QUIC packet must be AEAD-encrypted in user space (unless kernel QUIC/offload is used) before hitting the UDP socket.
- **Common Trap:** Claiming QUIC is slower than TCP on the network because of CPU overhead—on lossy/mobile WANs, QUIC's RTT and HoL gains far outweigh its CPU cost.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A client on a `100 ms` RTT link sends a `1,200`-byte QUIC `Initial` packet. Before the server validates the client's IP address, what is the maximum number of bytes the server may send back in response?
   - **Solution:** By QUIC's 3x anti-amplification limit: `3 * 1,200 = 3,600 bytes`.

2. **Problem:** On a `50 ms` RTT path, how much handshake time is saved by switching from TCP + TLS 1.3 to (a) QUIC 1-RTT, and (b) QUIC 0-RTT?
   - **Solution:**
     - TCP + TLS 1.3 = `2 RTTs = 100 ms`.
     - (a) QUIC 1-RTT = `1 RTT = 50 ms` (**50 ms saved**).
     - (b) QUIC 0-RTT = `0 ms` (**100 ms saved**).

## 14. Further Reading
- [RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport](https://datatracker.ietf.org/doc/html/rfc9000)
- [RFC 9001: Using TLS to Secure QUIC](https://datatracker.ietf.org/doc/html/rfc9001)
- [RFC 9002: QUIC Loss Detection and Congestion Control](https://datatracker.ietf.org/doc/html/rfc9002)
- [RFC 9114: HTTP/3](https://datatracker.ietf.org/doc/html/rfc9114)

---
**Navigation:** [Previous: TCP vs. UDP](./07-tcp-vs-udp.md) | [Module Index](./README.md) | [Next: Module 04 (Application Layer)](../04-application-layer/README.md)
