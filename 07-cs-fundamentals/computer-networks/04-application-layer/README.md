# Module 04: Application Layer (`04-application-layer/`)

> **Scope:** HTTP/1.1, HTTP/2 (RFC 9113), HTTP/3 (RFC 9114), HTTP semantics & caching (RFC 9110/9111), HTTPS & TLS 1.3 (RFC 8446), DNS (RFC 1034/1035), email protocols (SMTP/IMAP/POP3), SSH/FTP/Telnet, WebSockets & SSE, REST vs gRPC vs GraphQL, CDNs/proxies, and L4/L7 load balancers.

## Contents

| # | Topic | Level | Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | [HTTP Evolution (HTTP/0.9 to HTTP/3)](./00-http-evolution.md) | Intermediate | Editorial judgement: Core | Complete |
| 01 | [HTTP Methods, Status Codes, Headers, Cookies & Caching (RFC 9110)](./01-http-methods-status-codes-headers-cookies-caching.md) | Beginner / Intermediate | Editorial judgement: Core | Complete |
| 02 | [HTTPS and the TLS Handshake (TLS 1.3, RFC 8446)](./02-https-and-tls-handshake.md) | Intermediate | Editorial judgement: Core | Complete |
| 03 | [DNS in Depth (RFC 1034 / RFC 1035)](./03-dns-in-depth.md) | Beginner / Intermediate | Editorial judgement: Core | Complete |
| 04 | [Email Protocols (SMTP, IMAP, POP3)](./04-email-protocols.md) | Beginner / Intermediate | Editorial judgement: Common | Complete |
| 05 | [SSH, FTP & Telnet](./05-ssh-ftp-telnet.md) | Beginner | Editorial judgement: Common | Complete |
| 06 | [WebSockets & Server-Sent Events (SSE)](./06-websockets-and-sse.md) | Intermediate | Editorial judgement: Core | Complete |
| 07 | [REST vs gRPC vs GraphQL Overview](./07-rest-vs-grpc-vs-graphql-overview.md) | Intermediate | Editorial judgement: Core | Complete |
| 08 | [CDN, Forward Proxies & Reverse Proxies](./08-cdn-proxies-and-reverse-proxies.md) | Intermediate | Editorial judgement: Core | Complete |
| 09 | [Load Balancers (L4 vs L7 & Algorithms)](./09-load-balancers.md) | Intermediate | Editorial judgement: Core | Complete |

## Learning Outcomes
- Explain how HTTP/2 (RFC 9113) and HTTP/3 over QUIC (RFC 9114) eliminate application-layer and transport-layer head-of-line blocking.
- Apply RFC 9110 HTTP semantics (safety, idempotency, status codes, cookies, `Cache-Control` / `ETag` revalidation) in API and web design.
- Trace the TLS 1.3 (RFC 8446) 1-RTT and 0-RTT handshakes and explain why HTTPS alone does not hide destination domains (DNS/SNI vs DoH+ECH).
- Trace recursive and iterative DNS resolution (RFC 1034/1035) and distinguish `A`, `AAAA`, `CNAME`, `MX`, `NS`, `TXT`, and `PTR` records.
- Contrast real-time patterns (WebSockets vs SSE), API paradigms (REST vs gRPC vs GraphQL), and infrastructure tiers (forward/reverse proxies, CDNs, L4/L7 load balancers).

## Prerequisites
- [Module 02: Network Layer](../02-network-layer/README.md)
- [Module 03: Transport Layer](../03-transport-layer/README.md)

## Cross-Links
- Hands-on Nginx reverse-proxy & load-balancing configuration: [Nginx Notes](../../../04-devops/nginx/README.md)

---
**Next Module:** [Module 05: Network Security](../05-network-security/README.md)
