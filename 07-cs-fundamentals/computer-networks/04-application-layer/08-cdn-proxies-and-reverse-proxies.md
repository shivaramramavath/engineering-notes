# CDN, Forward Proxies & Reverse Proxies

> **Summary:** A forward proxy acts on behalf of clients (privacy, filtering, outbound caching), a reverse proxy sits in front of origin servers (TLS termination, caching, routing), and a CDN is a globally distributed network of reverse-proxy edge nodes that serve cached content close to users.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [HTTP Methods & Caching](./01-http-methods-status-codes-headers-cookies-caching.md), [DNS in Depth](./03-dns-in-depth.md) |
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
- **Forward Proxy:** An intermediary sitting in front of **clients**. Outbound client requests go to the forward proxy, which forwards them to the internet—hiding client identity or enforcing corporate outbound policies.
- **Reverse Proxy:** An intermediary sitting in front of **origin servers** (e.g., **Nginx**, Envoy, HAProxy). Clients believe they are talking to the origin, while the reverse proxy terminates TLS, caches responses, compresses payloads, and routes traffic to internal backends.
- **CDN (Content Delivery Network):** A geographically distributed fleet of **edge reverse-proxy Points of Presence (PoPs)** (e.g., Cloudflare, CloudFront, Fastly) that cache static/dynamic content near users and absorb DDoS traffic.

> **Hands-On Practice:** For practical Nginx reverse-proxy configuration (`proxy_pass`, TLS, caching headers), see [Nginx Notes](../../../04-devops/nginx/README.md).

---

## 2. Why It Exists
1. **Latency & Speed of Light:** Fetching a 5 MB image from Tokyo to London takes ~200 ms RTT per round trip; serving it from a London CDN edge PoP takes ~10 ms RTT.
2. **Origin Protection & Offload:** Terminating TLS, gzip/Brotli compression, and serving static assets on reverse proxies/CDNs shields application servers from CPU exhaustion and DDoS floods.
3. **Security & Governance:** Forward proxies let enterprises inspect/filter outbound traffic and hide internal client IPs; reverse proxies hide internal server topology and IP addresses.

---

## 3. Intuition & Analogy
- **Forward Proxy:** A **personal shopper**—you give them your shopping list, they walk into stores on your behalf, and the store only sees the personal shopper, never you.
- **Reverse Proxy:** A **corporate receptionist**—visitors call the company's main number, and the receptionist checks their badge, answers FAQs from a binder (cache), or forwards them to the right internal department (`api`, `auth`, `static`).
- **CDN:** **Regional franchises / warehouses**—instead of shipping every book from one central factory in Seattle, bestsellers are stocked in local warehouses in every major city for same-hour delivery.

---

## 4. How It Works

### Forward Proxy vs Reverse Proxy & CDN Edge Flow
```mermaid
flowchart LR
    subgraph FP["Forward Proxy (Protects/Controls Clients)"]
        C1["Client A"] --> F["Forward Proxy"]
        C2["Client B"] --> F
        F --> Internet["Public Internet"]
    end

    subgraph RP["CDN & Reverse Proxy (Protects/Accelerates Origins)"]
        U["User (Mumbai)"] -- "Anycast / Geo-DNS" --> Edge["CDN Edge PoP (Mumbai)"]
        Edge -- "Cache Miss (Origin Pull)" --> Rev["Origin Reverse Proxy (Nginx)"]
        Rev --> App1["App Server 1"]
        Rev --> App2["App Server 2"]
    end
```

### Key Mechanics
1. **CDN Routing (Anycast vs Geo-DNS):**
   - **Geo-DNS:** Authoritative DNS resolves `cdn.example.com` to the IP of the nearest PoP based on the user's location.
   - **BGP Anycast:** Every CDN PoP announces the *same* IP prefix via BGP; internet routers automatically route packets to the topologically nearest healthy PoP.
2. **Pull CDN vs Push CDN:**
   - **Pull CDN (Most Common):** On first request (`Cache Miss`), the edge fetches from the origin, caches for `Cache-Control: max-age` (or `s-maxage`), and serves subsequent users (`Cache Hit`).
   - **Push CDN:** Origin proactively uploads assets (e.g., large video files) to CDN storage before users request them.
3. **Origin Shield & Cache Invalidation:**
   - **Origin Shield:** An intermediate caching tier between edge PoPs and the origin so 100 edge PoPs expiring simultaneously don't stampede the origin.
   - **Invalidation:** Instant purge via API (`Purge /styles.css`), surrogate keys/cache tags, or versioned filenames (`app.9f2c.js`).
4. **Client IP Preservation (`X-Forwarded-For`):** Since the origin sees the reverse proxy's IP as the TCP source, proxies add `X-Forwarded-For: <client-ip>` (or standard `Forwarded` header) so backends know the real client IP.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **PoP (Point of Presence)** | A physical CDN edge data center located near end-users/ISPs. |
| **Origin Server** | The authoritative backend server hosting the source-of-truth application/files. |
| **Cache Hit Ratio (CHR)** | Percentage of requests served by the CDN/proxy without hitting the origin ($\text{Hits} / \text{Total}$). |
| **`s-maxage`** | `Cache-Control` directive overriding `max-age` specifically for *shared* caches (CDNs/proxies). |
| **TLS Termination** | Decrypting HTTPS at the reverse proxy/CDN before forwarding (or re-encrypting) to backends. |
| **`X-Forwarded-For` (XFF)** | De facto HTTP header carrying the original client IP through proxies. |
| **Cache Stampede (Thundering Herd)** | Sudden spike of origin requests when a popular cached key expires simultaneously across many clients/PoPs. |

---

## 6. Worked Example / Numerical

**Scenario:** An origin server handles `10,000 req/s`, average response size = `50 KB`. Without a CDN:
- Origin egress bandwidth = $10,000 \times 50\text{ KB} = 500,000\text{ KB/s} = \mathbf{500\text{ MB/s}}$ (`4 Gbps`).
- Suppose a CDN achieves a **95% Cache Hit Ratio** (`CHR = 0.95`):
  - Requests hitting origin = $10,000 \times (1 - 0.95) = \mathbf{500\text{ req/s}}$.
  - Origin egress bandwidth drops to $500 \times 50\text{ KB} = \mathbf{25\text{ MB/s}}$ (`200 Mbps`)—a **20x reduction** in origin load and egress cost!

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Reverse Proxy + CDN:** Cuts user latency, offloads TLS/compression, and absorbs DDoS, *but* introduces cache-invalidation complexity, an extra network hop on cache misses, and header spoofing risks if `X-Forwarded-For` isn't sanitized.
- **Pull vs Push CDN:** Pull CDNs require zero upload pipeline and auto-evict cold content, *but* the very first user after expiry pays a cache-miss penalty. Push CDNs guarantee 100% cache hit on first read, *but* waste storage/cost on rarely accessed files.

---

## 8. Comparison Table

| Feature | Forward Proxy | Reverse Proxy (e.g., Nginx) | CDN (e.g., Cloudflare / CloudFront) |
| :--- | :--- | :--- | :--- |
| **Sits In Front Of** | **Clients** | **Origin Servers** | **Global Users -> Origin** |
| **Hides Identity Of** | Clients from servers | Servers from clients | Origin from clients |
| **Primary Use Cases** | Corporate filtering, privacy, outbound cache | TLS termination, routing, local caching | Global edge caching, DDoS mitigation, WAF |
| **Deployment Scope** | Local LAN / client config | Data center / VPC | Hundreds of global PoPs |

---

## 9. Real-World Usage
- **Nginx as Reverse Proxy:** Terminates HTTPS, serves `/static/` directly from disk, proxies `/api/` to Node/Go/Python workers, and enforces rate limits. See [Nginx Notes](../../../04-devops/nginx/README.md).
- **Dynamic Acceleration:** Even for uncacheable API calls, CDNs keep **warm persistent TLS/HTTP2 connections** from edge PoPs to the origin over optimized private backbones, eliminating the 2–3 RTT handshake penalty for distant users.
- **Stale-While-Revalidate (`stale-while-revalidate=60`):** Serves a slightly stale cached copy instantly while refreshing asynchronously in the background.

---

## 10. Common Misconceptions
- **"A reverse proxy and a load balancer are completely different things."** In practice, modern reverse proxies (Nginx, HAProxy, Envoy) *are* also L7 load balancers; "reverse proxy" emphasizes the topological role (sitting in front of origins), while "load balancer" emphasizes traffic distribution across a pool.
- **"CDNs only cache static images and CSS."** False. CDNs also accelerate dynamic APIs (via warm origin connections, TLS termination, WAF) and run edge compute (Cloudflare Workers, Lambda@Edge).
- **"You can always trust `X-Forwarded-For`."** False. A malicious client can send a forged `X-Forwarded-For: 127.0.0.1` header; the reverse proxy must **overwrite or append** the true TCP peer IP and backends must only trust XFF from known proxy IPs.

---

## 11. Quick Revision
- **Forward Proxy** = client-side intermediary (hides clients, filters outbound traffic); **Reverse Proxy** = server-side intermediary (TLS termination, routing, caching, hides origins).
- **CDN** = globally distributed reverse proxies at edge PoPs routed via **Anycast** or **Geo-DNS**.
- **Pull CDN** caches on demand (`Cache-Control: public, s-maxage=...`); **Push CDN** pre-loads assets.
- **Cache Stampede** is mitigated via **request coalescing** (collapsed forwarding), **Origin Shield**, and **`stale-while-revalidate`**.
- Always sanitize **`X-Forwarded-For`** at the edge proxy.
- **1-Minute Spoken Interview Answer:** "A forward proxy sits in front of clients to filter outbound traffic or hide client IPs, while a reverse proxy—like Nginx—sits in front of origin servers to terminate TLS, cache responses, compress payloads, and route requests to internal backends. A CDN extends the reverse-proxy model globally across hundreds of edge Points of Presence using BGP Anycast or Geo-DNS so users hit a nearby server in milliseconds instead of crossing oceans to the origin. Most CDNs use a pull model driven by `Cache-Control` headers, paired with Origin Shield and request coalescing to prevent cache stampedes when popular keys expire."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a forward proxy and a reverse proxy?</summary>

- **Concise Answer (2–5 sentences):** A **forward proxy** sits in front of clients and acts on their behalf—hiding client identities from internet servers or enforcing corporate outbound access rules. A **reverse proxy** sits in front of backend servers and acts on their behalf—terminating TLS, caching content, load balancing, and hiding internal server IPs from clients.
- **Go Deeper:** Clients explicitly configure (or are transparently routed through) a forward proxy, whereas clients are usually unaware a reverse proxy is sitting in front of the origin.
- **Likely Follow-Up:** Give an example of each. (Forward: corporate Squid proxy or VPN-like web proxy; Reverse: Nginx, Envoy, Cloudflare.)
- **Common Trap:** Mixing up which side of the network each proxy protects.
</details>

<details>
<summary>2. [Basic] How does a CDN reduce latency for users far from the origin server?</summary>

- **Concise Answer (2–5 sentences):** A CDN caches content at edge PoPs physically close to users, routing requests via BGP Anycast or Geo-DNS to the nearest PoP. On a cache hit, the user's TCP/TLS handshake and data transfer happen over a short 5–15 ms local path rather than a 150+ ms transoceanic path to the origin.
- **Go Deeper:** Even on a cache miss or dynamic request, the CDN terminates TLS near the user and reuses warm, persistent connections back to the origin.
- **Likely Follow-Up:** What is `s-maxage` in `Cache-Control`? (A directive that sets the TTL specifically for shared caches like CDNs, overriding `max-age`.)
- **Common Trap:** Thinking a CDN makes the speed of light faster—it shortens the *physical distance* the packets travel.
</details>

<details>
<summary>3. [Intermediate] What is a Cache Stampede (Thundering Herd), and how do CDNs prevent it?</summary>

- **Concise Answer (2–5 sentences):** A cache stampede occurs when a popular cached item expires and thousands of concurrent requests miss the cache at once, slamming the origin server simultaneously. CDNs prevent this using **request coalescing (collapsed forwarding)**—sending only *one* request to the origin while holding the other 999 until it returns—and **`stale-while-revalidate`**.
- **Go Deeper:** Adding an **Origin Shield** (a single regional cache layer in front of the origin) also prevents 100 global PoPs from independently hitting the origin on expiry.
- **Likely Follow-Up:** What is jittering TTLs? (Adding a small random offset to cache expiration times so unrelated keys don't expire simultaneously.)
- **Common Trap:** Thinking setting a short TTL (like `5s`) is harmless on high-traffic endpoints without coalescing.
</details>

<details>
<summary>4. [Intermediate] Compare Pull CDNs and Push CDNs.</summary>

- **Concise Answer (2–5 sentences):** In a **Pull CDN**, the origin does nothing upfront; the CDN fetches and caches a resource from the origin only when a user first requests it, evicting it after TTL expires. In a **Push CDN**, the origin actively uploads content to the CDN beforehand. Pull CDNs are far simpler for general web apps, while Push CDNs suit massive static libraries (like 4K video catalogs) where first-byte misses are unacceptable.
- **Go Deeper:** Pull CDNs also automatically adapt to traffic patterns (hot files stay cached, cold files expire).
- **Likely Follow-Up:** How do you update an asset immediately on a Pull CDN before its TTL expires? (Issue a Cache Purge API call, or better yet, use content-hashed filenames like `app.v2.js`.)
- **Common Trap:** Using non-versioned URLs (`/app.js`) with a 1-year `max-age` and forgetting to purge.
</details>

<details>
<summary>5. [Intermediate] Why is `X-Forwarded-For` a security risk if not configured properly?</summary>

- **Concise Answer (2–5 sentences):** When a reverse proxy forwards a request, the backend's TCP socket sees the proxy's IP, so it reads `X-Forwarded-For` to learn the real client IP for rate limiting or geo-blocking. If a backend trusts `X-Forwarded-For` blindly without stripping/overwriting untrusted client-supplied values at the edge, an attacker can spoof `X-Forwarded-For: 1.2.3.4` to bypass IP rate limits or IP allowlists.
- **Go Deeper:** Edge proxies should overwrite (or append and parse right-to-left) `X-Forwarded-For` and only trust headers arriving from known proxy CIDR ranges.
- **Likely Follow-Up:** What is the modern IETF standardized header replacing `X-Forwarded-For`? (`Forwarded`, defined in RFC 7239.)
- **Common Trap:** Reading the *first* IP in `X-Forwarded-For` blindly when an attacker prepended a fake IP before the proxy appended the real one.
</details>

<details>
<summary>6. [Intermediate] How does BGP Anycast help a CDN route users and survive PoP failures?</summary>

- **Concise Answer (2–5 sentences):** With BGP Anycast, dozens of CDN PoPs worldwide announce the exact same IP prefix to internet peers. Standard BGP routing automatically sends each user's packets to the topologically closest PoP; if a PoP goes offline or is withdrawn from BGP, routers automatically reconverge traffic to the next-nearest healthy PoP within seconds without waiting for DNS TTLs.
- **Go Deeper:** Anycast works smoothly for stateless HTTP/QUIC edge nodes because BGP routes rarely flap mid-connection, though CDNs monitor route stability carefully.
- **Likely Follow-Up:** Why can't you easily use Anycast for stateful long-lived TCP connections across unstable routes? (A mid-connection BGP route change would send TCP packets to a different PoP that lacks the TCP state, causing a `RST`.)
- **Common Trap:** Confusing Anycast (one-to-nearest) with Multicast (one-to-many).
</details>

<details>
<summary>7. [Advanced] Why do companies put a reverse proxy (like Nginx) in front of Node.js/Python/Go app servers even inside a private cluster?</summary>

- **Concise Answer (2–5 sentences):** Reverse proxies like Nginx are written in C with event-driven I/O, making them far more efficient at handling slow clients ("slowloris" buffering), terminating TLS, serving static files via `sendfile()`, compressing responses (`gzip`/`br`), and enforcing connection limits/timeouts before requests ever tie up expensive application worker threads.
- **Go Deeper:** In Python (Gunicorn/Uvicorn) or Ruby, worker processes are scarce; buffering a slow 3G client upload inside Nginx prevents a slow client from blocking an app worker.
- **Likely Follow-Up:** What is `X-Accel-Redirect` (or `X-Sendfile`)? (A pattern where the app authenticates a user and tells Nginx to stream the large file directly from disk/S3, freeing the app worker immediately.)
- **Common Trap:** Exposing raw `python manage.py runserver` or unbuffered app servers directly to the public internet.
</details>

<details>
<summary>8. [Advanced] What is Web Cache Poisoning, and how do reverse proxies prevent it?</summary>

- **Concise Answer (2–5 sentences):** Web cache poisoning occurs when an attacker tricks a CDN/reverse proxy into caching a malicious response (e.g., containing an XSS payload or redirect) under a normal URL cache key, serving it to all subsequent users. It typically exploits **unkeyed inputs** (like `X-Forwarded-Host` or `User-Agent`) that alter the response without being part of the cache key. Prevention requires ignoring untrusted headers, normalizing cache keys, or including varying headers in `Vary`.
- **Go Deeper:** For example, if an app uses `X-Forwarded-Host` to build `<script src="...">` links and the CDN doesn't key on `X-Forwarded-Host`, one poisoned request infects the cached page for everyone.
- **Likely Follow-Up:** What is Web Cache Deception? (Tricking a CDN into caching a private authenticated page—like `/account/profile.css`—under a public static cache rule.)
- **Common Trap:** Caching responses based solely on URL path extensions (`.css`, `.jpg`) without checking `Content-Type` or `Cache-Control: private`.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A global site serves `100,000` users/hour, each downloading a `2 MB` bundle. The origin is in Virginia, USA (`RTT = 180 ms` to Europe), and a CDN edge PoP in Frankfurt has `RTT = 15 ms` to European users with a `98%` cache hit ratio. Compare:
   - (a) Total origin bandwidth per hour without vs with the CDN.
   - (b) Time to complete a TLS 1.3 + 1-RTT HTTP fetch for a European user on a cache hit vs direct to origin.
   - **Solution:**
     - **(a) Origin Bandwidth:** Without CDN: $100,000 \times 2\text{ MB} = \mathbf{200\text{ GB/hr}}$. With CDN (2% miss rate): $200\text{ GB} \times 0.02 = \mathbf{4\text{ GB/hr}}$ (98% reduction).
     - **(b) Latency (3 RTT: TCP + TLS 1.3 + HTTP):** Direct to Virginia: $3 \times 180\text{ ms} = \mathbf{540\text{ ms}}$. CDN Frankfurt hit: $3 \times 15\text{ ms} = \mathbf{45\text{ ms}}$ (12x faster).

2. **Problem:** Your app behind Nginx reads `req.headers['x-forwarded-for']` for rate limiting, and an attacker sends `X-Forwarded-For: 10.0.0.1` from their IP `198.51.100.5`. Nginx appends the real IP, producing `X-Forwarded-For: 10.0.0.1, 198.51.100.5`. Which IP is the real client IP, and how should the app/Nginx handle it?
   - **Solution:** The real client IP seen by Nginx is the **rightmost** IP appended by the trusted proxy (`198.51.100.5`), *not* the leftmost spoofed IP (`10.0.0.1`). Better yet, configure Nginx at the edge to **set/overwrite** `X-Real-IP $remote_addr;` (or reset `X-Forwarded-For`) so untrusted client-supplied values are discarded.

---

## 14. Further Reading
- [RFC 9111: HTTP Caching (IETF)](https://www.rfc-editor.org/rfc/rfc9111)
- [Nginx Reverse Proxy Guide (Engineering Notes)](../../../04-devops/nginx/README.md)
- [Cloudflare Learning Center: What is a CDN?](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)

---
**Navigation:** [Previous: REST vs gRPC vs GraphQL](./07-rest-vs-grpc-vs-graphql-overview.md) | [Module Index](./README.md) | [Next: Load Balancers (L4 vs L7)](./09-load-balancers.md)
