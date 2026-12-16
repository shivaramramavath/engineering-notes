# 08 — Networking & Protocols Cheatsheet

> HTTP/1.1 vs HTTP/2 vs HTTP/3 (QUIC), gRPC, WebSockets, SSE (LLM streaming), WebRTC, and media streaming (HLS/DASH/MoQ).

---

## 1. Transport & API Protocols Matrix (2026 Baseline)

| Protocol | Transport | Multiplexing / HOL Blocking | Direction | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **HTTP/1.1** | TCP + TLS | 1 req/conn (6 conns/host); HTTP HOL blocking | Request-Response | Legacy clients, simple health checks |
| **HTTP/2** | TCP + TLS | Multiplexed streams; **TCP HOL blocking** on packet loss | Req-Resp / Server Push (deprecated) | Browser-to-CDN, gRPC internal services |
| **HTTP/3 (RFC 9114)** | **QUIC (UDP, RFC 9000)** | Independent streams; **zero TCP HOL blocking**, 0-RTT | Req-Resp / Streaming | Mobile/lossy networks, edge-to-client (Envoy, CDNs) |
| **gRPC** | HTTP/2 (Protobuf) | Multiplexed, binary, strongly typed | Unary & Bi-di Streaming | Internal microservice-to-microservice RPC |
| **SSE (Server-Sent Events)** | HTTP/1.1 or HTTP/2+ | Standard HTTP text stream | Server -> Client | **LLM token streaming**, live feeds, notifications |
| **WebSockets** | TCP (HTTP Upgrade) | Full-duplex persistent frame | Bi-directional | Chat, multiplayer state, collaborative editing |
| **WebRTC (SFU)** | UDP (ICE/STUN/DTLS/SRTP) | Sub-second (`< 300 ms`) media | Peer / SFU Bi-directional | Video calls, screen sharing, low-latency audio |

---

## 2. Media Streaming Protocols (2026)

| Protocol | Latency | CDN Cacheable? | Codec / Notes |
| :--- | :--- | :--- | :--- |
| **HLS / DASH** | `6–30 s` | Yes (HTTP segments) | Standard VOD & live broadcast; **AV1** cuts bandwidth (`~30–50%` vs H.264) at high encode cost |
| **LL-HLS / LL-DASH** | `2–4 s` | Yes (chunked transfer) | Live sports / interactive streams at CDN scale |
| **Media over QUIC (MoQ)** | `~1 s` | Yes (emerging IETF) | Combines QUIC stream independence with CDN-scale broadcast |
| **WebRTC (SFU)** | `< 300 ms` | No (stateful SFU) | Small-group interactive video; expensive at `100K+` viewers |

---

## 3. Protocol Selection Decision Tree

```mermaid
flowchart TD
    A["Client-Server Communication?"] --> B{"Internal Service-to-Service?"}
    B -->|Yes| GRPC["gRPC (HTTP/2 + Protobuf)"]
    B -->|No| C{"Real-time Audio / Video < 500 ms?"}
    C -->|Yes| WRTC["WebRTC (SFU)"]
    C -->|No| D{"1-to-Many Live Broadcast?"}
    D -->|Yes| HLS["LL-HLS / DASH / MoQ via CDN"]
    D -->|No| E{"Bi-directional Low-Latency?"}
    E -->|Yes| WS["WebSockets"]
    E -->|No| F{"Server -> Client Stream (LLM)?"}
    F -->|Yes| SSE["SSE over HTTP/2 or HTTP/3"]
    F -->|No| H3["REST / GraphQL over HTTP/3 + CDN"]
```
*Legend: Prefer HTTP/3 + CDN at the edge for lossy mobile clients, SSE for LLM token streams, and gRPC for internal East-West RPCs.*

---

## 4. Load Balancing & DNS Quick Reference

| Layer | Examples | Key Capability | Limitation |
| :--- | :--- | :--- | :--- |
| **L4 (Transport)** | AWS NLB, Maglev, IPVS | `Millions PPS`, preserves client IP, ultra-low latency | No HTTP path/header routing, no per-RPC load balancing |
| **L7 (Application)** | Envoy, Nginx, AWS ALB | Path/header routing, gRPC HTTP/2 multiplexing, TLS termination, rate limiting | Higher CPU/memory per connection |
| **Anycast + GeoDNS** | Cloudflare, Route53 | Routes users to nearest PoP (`< 20 ms` RTT) | BGP convergence takes seconds–minutes on PoP failure |

---

## 5. Behavior Under 10x and 100x Unexpected Traffic

| Load / Failure | Networking Bottleneck | Mitigation |
| :--- | :--- | :--- |
| **10x WebSocket / SSE Spike** | Ephemeral port / FD exhaustion (`65,535` ports per IP), LB memory | Increase `ulimit -n`, multiple LB VIPs, offload WS/SSE to dedicated gateway tier |
| **100x TLS Handshake Storm** | CPU saturates on RSA/ECDSA handshakes during mass reconnect | TLS session resumption (`0-RTT` QUIC / session tickets), edge TLS termination |
| **HTTP/2 Long-Lived Conn Imbalance** | gRPC pins 1 TCP conn to 1 pod -> new autoscaled pods get `0` traffic! | **L7 gRPC load balancing** (Envoy) or client-side round-robin + `max_connection_age` |

---

## 6. Quick Failure-Mode Checklist
- **Using L4 LB for gRPC?** New pods receive zero traffic until old HTTP/2 connections close; use Envoy L7 LB or `MAX_CONNECTION_AGE`.
- **Caching on `DNS TTL = 3600 s`?** Failed region takes 1 hour to drain; use `TTL = 30–60 s` + health-checked Anycast.
- **No `Keep-Alive` / connection pooling between services?** Every RPC pays TCP + TLS handshake (`3–5 ms` + CPU).

---

**Navigation:** [Previous: 07 Unexpected Traffic & Incident Cheatsheet](./07-unexpected-traffic-and-incident-cheatsheet.md) | [Module Index](./README.md) | [Next: 09 LLD Patterns & Concurrency Cheatsheet](./09-lld-patterns-and-concurrency-cheatsheet.md)
