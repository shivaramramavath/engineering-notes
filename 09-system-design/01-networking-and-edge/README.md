# Module 01: Networking & Edge

> Everything between the user's browser or mobile app and your origin application servers: DNS, transport protocols (TCP, TLS 1.3, HTTP/2, HTTP/3 over QUIC), CDNs, Anycast, load balancers, reverse proxies, and edge resilience under 10x–100x traffic spikes.

---

## Learning Outcomes
By completing this module, you will be able to:
- Trace a request **end-to-end** from client tap to origin response and pinpoint every RTT, handshake, and cache boundary.
- Design **DNS and geo-routing** topologies that balance low-latency locality against TTL thundering herds and failover propagation delays.
- Compare **TCP + TLS 1.3 + HTTP/2** against **HTTP/3 (RFC 9114) over QUIC (RFC 9000)** under packet loss, mobile handoffs, and connection floods.
- Architect **multi-tier CDNs** with edge caching, origin shields, normalized cache keys, request collapsing, and safe invalidation/purge workflows.
- Explain **BGP Anycast**, **GSLB**, and **L4/L7 load balancers** (including Maglev consistent hashing, health checks, and connection draining) under 10x–100x spikes and PoP failures.

---

## Prerequisites & Cross-References
- **Foundations & Latency Math:** [`../00-foundations/README.md`](../00-foundations/README.md)
- **CS Networking & System Design Summary:** [`../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../07-cs-fundamentals/system-design-fundamentals/README.md)
- **Nginx, Linux & Cloud Networking:** [`../../04-devops/README.md`](../../04-devops/README.md)
- **Reliability & Spike Patterns:** [`../07-reliability-and-unexpected-traffic/README.md`](../07-reliability-and-unexpected-traffic/README.md)

---

## Module Contents

| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `00` | [The Request Lifecycle End-to-End](./00-the-request-lifecycle-end-to-end.md) | Beginner | DNS -> Anycast -> TLS -> CDN -> LB -> Origin, RTT budget | Complete |
| `01` | [DNS & Geo-Routing](./01-dns-and-geo-routing.md) | Intermediate | Recursive/auth resolution, GeoDNS, EDNS0, TTL herds | Complete |
| `02` | [TCP, TLS, HTTP/1.1, HTTP/2, HTTP/3 & QUIC](./02-tcp-tls-http1-http2-http3-quic.md) | Intermediate | BDP, TLS 1.3, HoL blocking, RFC 9114 / RFC 9000 | Complete |
| `03` | [CDN In-Depth](./03-cdn-in-depth.md) | Intermediate | Edge caching, origin shield, cache keys, purge, collapsing | Complete |
| `04` | [Anycast & Global Load Balancing](./04-anycast-and-global-load-balancing.md) | Advanced | BGP Anycast, GSLB, PoP failover, DDoS absorption | Complete |
| `05` | [Load Balancers](./05-load-balancers.md) | Intermediate | L4 vs L7, algorithms, health checks, draining, Maglev | Complete |
| `06` | [Reverse Proxies & API Gateways](./06-reverse-proxies-and-api-gateways.md) | Intermediate | TLS termination, routing, auth, rate limiting, Envoy/Nginx | Complete |
| `07` | [Service Mesh & Sidecars](./07-service-mesh-and-sidecars.md) | Advanced | mTLS, xDS control plane, latency/CPU overhead | Complete |
| `08` | [WebSockets, SSE & Long Polling](./08-websockets-sse-and-long-polling.md) | Intermediate | Persistent connections, fan-out, reconnect storms | Complete |
| `09` | [RPC, REST, GraphQL & gRPC](./09-rpc-rest-graphql-and-grpc.md) | Intermediate | HTTP/2 multiplexing, contracts, payload & LB trade-offs | Complete |
| `10` | [API Design: Pagination, Versioning & Idempotency](./10-api-design-pagination-versioning-idempotency.md) | Intermediate | Cursor vs offset pagination, evolution, idempotency keys | Complete |

---

**Navigation:** [Foundations Module](../00-foundations/README.md) | [Next: 00 Request Lifecycle End-to-End](./00-the-request-lifecycle-end-to-end.md)
