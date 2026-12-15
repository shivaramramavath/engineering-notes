# TCP, TLS, HTTP/1.1, HTTP/2, HTTP/3 & QUIC

> Transport and application protocols dictate how fast connections warm up, how many concurrent requests share a wire, and whether a single dropped packet stalls an entire page or just one stream.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Intermediate |
| **Prerequisites** | [The Request Lifecycle End-to-End](./00-the-request-lifecycle-end-to-end.md) |
| **Time to Read** | 25–30 minutes |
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

Modern web and API traffic relies on a layered protocol stack:
- **TCP:** Reliable, ordered byte-stream over IP with congestion control (CUBIC, BBR) and flow control.
- **TLS 1.3:** Cryptographic authentication and encryption in **1 RTT** (or **0 RTT** resumed).
- **HTTP/1.1:** Text-based, 1 request per connection at a time (pipelining failed in practice due to head-of-line blocking), forcing browsers to open 6–8 parallel TCP connections per origin.
- **HTTP/2:** Binary framing with **stream multiplexing** over a *single* TCP connection + HPACK header compression.
- **HTTP/3 (RFC 9114) over QUIC (RFC 9000):** Replaces TCP+TLS with an encrypted, multiplexed **UDP-based** transport, eliminating **TCP head-of-line (HoL) blocking** and enabling **connection migration**.

---

## 2. Intuition & Mental Model

- **HTTP/1.1** is a **single-lane toll bridge**: 6 cars (requests) require 6 separate bridges (TCP connections), each paying the handshake toll.
- **HTTP/2** is a **multi-lane highway on a single drawbridge (TCP)**: 100 cars share one bridge, **but** if one car drops a tire (1 lost TCP packet), the *entire drawbridge* freezes until that packet is retransmitted (TCP HoL blocking).
- **HTTP/3 over QUIC** is **independent speedboats on an open river (UDP)**: each stream has its own ordered lane. If Boat #3 hits a wave (packet loss), Boats #1, #2, and #4 keep cruising uninterrupted.

**Core Invariant:** Higher protocol multiplexing cuts connection count and handshake CPU, **but** shifts failure blast radius onto shared connection state unless transport HoL blocking is removed (QUIC).

---

## 3. How It Works Inside

```mermaid
flowchart TB
    subgraph H2["HTTP/2 Stack (TCP)"]
        A2[Streams 1..N] --> B2[HTTP/2 Framing]
        B2 --> C2[TLS 1.3]
        C2 --> D2["TCP (Single Ordered Stream)"]
    end
    subgraph H3["HTTP/3 Stack (QUIC / UDP)"]
        A3[Streams 1..N] --> B3[HTTP/3 Framing]
        B3 --> C3["QUIC (Independent Stream Buffers + TLS 1.3)"]
        C3 --> D3[UDP]
    end
```

**Legend:**
- **HTTP/2:** All streams share one OS kernel TCP receive buffer; any packet gap stalls delivery of *all* subsequent streams in kernel space.
- **HTTP/3 (RFC 9114 / RFC 9000):** QUIC runs in user space over UDP, integrating TLS 1.3 into the initial 1-RTT handshake and isolating packet loss per stream.

### Key Protocol Mechanics
1. **TCP Slow Start & BDP:** A new TCP connection starts with an initial congestion window (`IW10` = ~14.6 KB) and doubles per RTT. Over high-latency links, it takes multiple RTTs to fill the **Bandwidth-Delay Product (BDP)** unless connections are kept warm.
2. **TLS 1.3:** Drops legacy ciphers, requires forward secrecy (ECDHE), and completes in **1 RTT** (client sends `ClientHello` + `key_share` immediately) or **0 RTT** with PSK resumption (note: 0-RTT early data is replayable, so only allow idempotent `GET` requests).
3. **QUIC Connection Migration:** Uses a 64-bit **Connection ID (CID)** rather than `(src_ip, src_port, dst_ip, dst_port)`. When a mobile user switches from Wi-Fi to 5G, the session continues without a new handshake.

---

## 4. Worked Math / Estimation / Simulation

### Bandwidth-Delay Product (BDP)
For a `10 Gbps` link across a `150 ms` transatlantic path (`E:\Learning\SD-scratch\networking_part1_sim.py`):
$$\text{BDP} = \frac{10 \times 10^9\text{ bps}}{8} \times 0.150\text{ s} = 187,500,000\text{ bytes} = \mathbf{178.81\text{ MiB}}$$
If OS TCP `rmem`/`wmem` buffers are capped at the default 4–16 MiB, a single TCP stream can never saturate the 10 Gbps pipe!

### Head-of-Line Blocking Simulation (10 Concurrent Streams x 10 Packets, 2% Packet Loss)
From `E:\Learning\SD-scratch\networking_part1_sim.py` (**simulation, illustrative**, 10,000 trials):
- **HTTP/2 (single TCP connection):** **8.68 / 10 streams** stalled per burst (whenever *any* of the 100 packets is lost, all 10 streams stall for 1 RTT).
- **HTTP/3 (QUIC independent streams):** **1.83 / 10 streams** stalled per burst (**4.7x fewer** stalled streams under 2% loss).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Bottleneck That Appears | Architectural Adaptation |
| :--- | :--- | :--- |
| **1x (Baseline)** | Cold TCP+TLS RTTs on mobile/distant users | Enable TLS 1.3 + HTTP/2 + keep-alive pools |
| **10x** | TLS handshake CPU (RSA/ECDSA) & kernel `TIME_WAIT` ports | TLS session tickets/resumption, hardware/AES-GCM offload, Envoy/Nginx HTTP/2+HTTP/3 termination |
| **100x** | UDP user-space CPU for QUIC, `SYN` floods, bufferbloat | Kernel-bypass/eBPF XDP (`SO_REUSEPORT`), QUIC GSO/GRO offloading, BBR congestion control to prevent bufferbloat |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **TLS Handshake Storm** | Edge CPU hits 100%, new connections time out | Millions of clients reconnect simultaneously (e.g., after brief outage) | TLS 1.3 session resumption, jittered client reconnects, Anycast spread |
| **UDP Blocked / Throttled** | HTTP/3 fails on corporate/hotel Wi-Fi | Middleboxes drop UDP/443 or rate-limit QUIC | Happy Eyeballs v2 / `Alt-Svc` fallback to HTTP/2 over TCP |
| **0-RTT Replay Attack** | Duplicate non-idempotent mutations | Attacker replays TLS 1.3 / QUIC 0-RTT `POST` packet | Restrict 0-RTT strictly to idempotent `GET`/`HEAD` or use anti-replay tokens |
| **HTTP/2 Rapid Reset (CVE-2023-44487)** | Edge proxy CPU/memory exhaustion | Attacker opens & immediately `RST_STREAM`s millions of streams | Enforce `MAX_CONCURRENT_STREAMS` + reset rate limits at edge proxies |

---

## 7. Trade-Offs & Alternatives

| Protocol | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **HTTP/1.1** | Simple, universally supported, easy debugging | No multiplexing, header bloat, high connection count | Legacy clients, simple internal health checks |
| **HTTP/2 (TCP)** | Multiplexing, HPACK, ubiquitous firewall traversal | TCP HoL blocking on >1% packet loss | Stable DC/fiber networks, gRPC backbones |
| **HTTP/3 (QUIC/UDP)** | 0/1-RTT handshake, no cross-stream HoL, connection migration | Higher user-space CPU vs kernel TCP; ~3–5% networks block UDP | Mobile/lossy edge clients, global CDN ingress |

---

## 8. When to Use (and When NOT to Use)
- **Use HTTP/3 + HTTP/2 (with `Alt-Svc` fallback)** at your public CDN/Edge facing mobile and global users.
- **Do NOT force HTTP/3 inside the datacenter** between microservices unless you have a specific need—HTTP/2 over warm TCP pools on low-loss 0.5 ms DC networks has lower CPU overhead and mature kernel offload.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does HTTP/2 solve HTTP/1.1 head-of-line blocking, and what HoL blocking remains?</summary>

- **Concise Answer:** HTTP/2 multiplexes independent request/response streams over one TCP connection so slow app responses don't block other requests; however, *TCP* packet loss still blocks all HTTP/2 streams at the OS socket layer.
- **Go Deeper:** Because TCP guarantees a single ordered byte stream, a lost packet for Stream 1 prevents the kernel from delivering bytes for Streams 2–10 until Stream 1's packet is retransmitted.
- **Common Trap:** Claiming HTTP/2 completely eliminated head-of-line blocking.
</details>

<details>
<summary>2. [Intermediate] Why is HTTP/3 built on UDP instead of modifying TCP?</summary>

- **Concise Answer:** Operating system kernels and middleboxes (NATs, firewalls) ossified TCP options, making kernel-wide TCP changes take decades; UDP lets QUIC run in user space and encrypt transport headers.
- **Go Deeper:** Encrypting QUIC headers prevents middleboxes from inspecting or mangling sequence numbers and allows rapid iteration of congestion control and stream multiplexing in user-space libraries/proxies (like Envoy).
- **Common Trap:** Saying "because UDP is unreliable and HTTP/3 doesn't need reliability"—QUIC *re-implements* reliability, congestion control, and ordering per stream on top of UDP.
</details>

<details>
<summary>3. [Intermediate] Why must TLS 1.3 / QUIC 0-RTT early data never be used for `POST /pay`?</summary>

- **Concise Answer:** 0-RTT early data lacks forward secrecy against replay—an attacker on the wire can capture and replay the initial flight, causing duplicate payments.
- **Go Deeper:** In 0-RTT, the client encrypts data using a previously negotiated PSK without a fresh server nonce. Edge proxies should reject 0-RTT on non-idempotent methods with `425 Too Early`.
- **Common Trap:** Assuming TLS encryption automatically prevents packet replay attacks.
</details>

<details>
<summary>4. [Advanced] Why does BBR congestion control often outperform CUBIC on lossy, high-BDP WAN links?</summary>

- **Concise Answer:** CUBIC interprets any packet loss as congestion and halves its window, whereas BBR models bottleneck bandwidth and minimum RTT, ignoring shallow random loss and avoiding bufferbloat.
- **Go Deeper:** On a 150 ms link with 1% random loss, CUBIC collapses its throughput; BBR keeps the pipe near its BDP without overfilling router queues.
- **Common Trap:** Confusing TCP congestion control (sender-side rate) with TCP flow control (`rwnd`, receiver-side buffer).
</details>

<details>
<summary>5. [Advanced] Why do HTTP/2 gRPC services break naive L4 load balancing?</summary>

- **Concise Answer:** Because HTTP/2 multiplexes thousands of RPCs onto one long-lived TCP connection, an L4 load balancer pins all RPCs to a single backend pod until the connection closes.
- **Go Deeper:** Scaling out from 2 to 20 backend pods does nothing for existing L4-pinned HTTP/2 connections. You need L7 request-level load balancing (e.g., Envoy) or client-side LB with periodic connection rotation (`max_connection_age`).
- **Common Trap:** Assuming L4 round-robin balances individual HTTP/2 requests.
</details>

---

## 10. Further Reading
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
- [RFC 9000 — QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000)
- [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)

---

**Navigation:** [Prev: 01 DNS & Geo-Routing](./01-dns-and-geo-routing.md) | [Module Index](./README.md) | [Next: 03 CDN In-Depth](./03-cdn-in-depth.md)
