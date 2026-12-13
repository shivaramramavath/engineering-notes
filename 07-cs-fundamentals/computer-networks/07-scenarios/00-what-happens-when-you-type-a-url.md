# What Happens When You Type a URL in a Browser

> **Summary:** Typing a URL and pressing Enter triggers a coordinated cross-layer pipeline—URL parsing and HSTS checks, DNS resolution, ARP/L2 framing, TCP/QUIC + TLS 1.3 handshake, HTTP request/response exchange, and browser HTML/CSS/JS rendering.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Data Link](../01-physical-and-data-link/README.md), [Network Layer](../02-network-layer/README.md), [Transport Layer](../03-transport-layer/README.md), [Application Layer](../04-application-layer/README.md) |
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
"What happens when you type `https://example.com` in a browser and press Enter?" is the classic end-to-end systems and networking interview question. It tests whether you can trace a user action cleanly across **Application** (HTTP/DNS), **Presentation/Security** (TLS 1.3), **Transport** (TCP or QUIC), **Network** (IP/BGP/NAT), **Data Link** (ARP/Ethernet/Wi-Fi), and **Browser Rendering** (DOM/CSSOM/JS) without skipping layers.

---

## 2. Why It Exists
As an interview and mental-model tool, this scenario exists because real-world web latency and failures span every layer of the stack:
- A "slow page load" could be a cold DNS cache, a TLS handshake without session resumption, TCP slow start, an unindexed database query at the origin, or render-blocking JavaScript.
- Understanding the full timeline lets engineers pinpoint *where* time is spent (e.g., via Chrome DevTools Waterfall or `curl -w`) and optimize the right bottleneck.

---

## 3. Intuition & Analogy
Think of ordering a custom book from an international publisher:
1. **Browser Cache & HSTS:** Check your own bookshelf first; if you have a rule saying "only buy certified hardcover," upgrade the order automatically.
2. **DNS:** Look up the publisher's street address in the phone book (local cache -> recursive resolver -> root -> TLD -> authoritative).
3. **ARP + Gateway:** Ask your apartment building's front desk (default gateway) which courier van goes to the highway.
4. **TCP + TLS 1.3:** Call the publisher, confirm they're open (TCP SYN/SYN-ACK/ACK), and agree on a secret cipher code + verify their ID badge (TLS 1.3).
5. **HTTP + Rendering:** Request the book (`GET /`), receive the chapters in numbered boxes, and assemble the pages on your desk (DOM + CSSOM + Paint).

---

## 4. How It Works

### Complete Timeline Diagram
```mermaid
sequenceDiagram
    participant B as "Browser"
    participant DNS as "DNS Resolver"
    participant GW as "Gateway / NAT"
    participant Srv as "Origin / CDN Server"
    B->>B: "1. Parse URL, HSTS & Cache check"
    B->>DNS: "2. DNS Query (A / AAAA / HTTPS)"
    DNS-->>B: "Server IP (e.g., 93.184.216.34)"
    B->>GW: "3. ARP for Gateway MAC (if not cached)"
    GW-->>B: "Gateway MAC"
    B->>Srv: "4. TCP SYN (or QUIC Initial + TLS ClientHello)"
    Srv-->>B: "TCP SYN-ACK"
    B->>Srv: "TCP ACK + TLS 1.3 ClientHello"
    Srv-->>B: "TLS ServerHello + Cert + Finished"
    B->>Srv: "5. TLS Finished + HTTP GET /"
    Srv-->>B: "6. HTTP 200 OK (HTML)"
    B->>B: "7. Parse HTML -> DOM, CSSOM, Fetch subresources, Paint"
```

### Answer at 3 Interview Depths

#### Depth 1: 30-Second Executive Summary
> "The browser parses the URL, checks its cache and HSTS list (upgrading HTTP to HTTPS if needed), and resolves the domain name to an IP address via DNS. Using the OS routing table and ARP to reach the default gateway, it opens a TCP connection via the 3-way handshake and negotiates a TLS 1.3 encrypted session (or combines both in QUIC for HTTP/3). Over that secure channel, it sends an HTTP `GET` request, receives the `200 OK` HTML response from the CDN or origin server, and parses HTML, CSS, and JavaScript to construct the DOM/CSSOM and render the page."

#### Depth 2: 2-Minute Structured Walkthrough
1. **URL Parsing & HSTS:** Separate scheme (`https`), host (`example.com`), port (`443`), and path (`/`). Check browser HSTS preload/cache to force HTTPS. Check HTTP cache (`Cache-Control` / `ETag`)—if fresh, return immediately without network I/O.
2. **DNS Resolution:** Check browser DNS cache -> OS cache / `/etc/hosts` -> UDP/53 (or DoH/DoT) to recursive resolver (ISP/8.8.8.8/1.1.1.1). If uncached, the resolver queries Root (`.`) -> TLD (`.com`) -> Authoritative nameserver for `A`/`AAAA` (and `HTTPS` SVCB) records.
3. **L2/L3 Routing & ARP:** OS compares destination IP against subnet mask. Since it's remote, OS sends packets to the **default gateway** IP. If the gateway's MAC isn't in the ARP cache, the host broadcasts an ARP Request (`Who has 192.168.1.1?`) and caches the ARP Reply. Home/office router performs **NAT** (rewriting private source IP/port to public IP/port).
4. **Transport & TLS 1.3:** Browser opens a socket (`connect()`), initiating TCP 3-way handshake (`SYN`, `SYN-ACK`, `ACK`). Immediately after, TLS 1.3 (RFC 8446) runs a 1-RTT handshake (`ClientHello` with key_share + SNI -> `ServerHello` + encrypted Certificate + `CertificateVerify` + `Finished`), verifying the server's X.509 cert chain against the OS/browser trust store. (If HTTP/3 over QUIC RFC 9000 is used, transport + TLS 1.3 complete together in 1 RTT over UDP 443.)
5. **HTTP Exchange:** Browser sends `GET / HTTP/2` (binary HEADERS frame compressed via HPACK). Server/CDN routes through load balancer -> app server -> DB/cache, returning `200 OK` with HTML.
6. **Browser Rendering:** HTML bytes -> tokens -> **DOM tree**; CSS -> **CSSOM**; combined into **Render Tree** -> Layout (geometry) -> Paint -> Composite onto GPU layers. `<script>` tags may pause parsing unless marked `defer`/`async`.

#### Depth 3: 10-Minute Deep-Dive Checkpoints
- **Preconnect & Happy Eyeballs (RFC 8305):** Browsers race IPv6 (`AAAA`) and IPv4 (`A`) connections simultaneously (with a ~250 ms head start for IPv6) and pick whichever completes TCP first.
- **Socket & Kernel Path:** `socket()` -> `connect()` allocates an ephemeral source port (e.g., 49152–65535), builds TCP/IP headers, checks local `iptables`/firewall, and queues the frame to the NIC ring buffer via DMA.
- **BGP & Anycast:** Across the Internet, ISP routers forward the packet using BGP-4 (RFC 4271) AS-path tables. If the site uses a CDN (Cloudflare, CloudFront), the destination IP is **Anycast**—BGP routes the user to the topologically nearest PoP, terminating TCP/TLS close to the user.
- **TLS 1.3 Session Resumption & ALPN:** During `ClientHello`, **ALPN** negotiates `h2` or `http/1.1` in the same handshake; PSK tickets allow **0-RTT** resumption on repeat visits (with replay caveats for non-idempotent requests).
- **TCP Slow Start & Congestion Control:** Initial Congestion Window (`initcwnd`, typically 10 MSS $\approx 14.6\text{ KB}$) governs how much HTML arrives in the first RTT. Critical CSS/HTML above-the-fold is often kept under 14 KB so the first render happens in 1 data RTT!

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **HSTS** | HTTP Strict Transport Security; forces browsers to use HTTPS automatically, preventing SSL-stripping downgrades. |
| **Recursive Resolver** | DNS server (ISP or public like `1.1.1.1`) that walks Root -> TLD -> Authoritative servers on the client's behalf. |
| **ARP (Address Resolution Protocol)** | Maps a local IPv4 address (like the default gateway) to a Layer-2 MAC address on the LAN. |
| **SNI (Server Name Indication)** | TLS extension sending the target hostname in `ClientHello` so multi-tenant servers select the right certificate. |
| **ALPN (Application-Layer Protocol Negotiation)** | TLS extension negotiating `h2` vs. `http/1.1` during the TLS handshake without an extra round trip. |
| **Anycast** | Routing technique where multiple PoPs advertise the same IP prefix via BGP, directing users to the nearest edge server. |
| **Critical Rendering Path** | Steps the browser takes (DOM + CSSOM -> Render Tree -> Layout -> Paint) to display pixels on screen. |

---

## 6. Worked Example / Numerical

**Problem:** Estimate the **Time to First Byte (TTFB)** of an uncached cold HTTPS page load over HTTP/2 + TLS 1.3, given:
- Local DNS cache miss; recursive resolver is 10 ms RTT away, and Root + TLD + Authoritative each take 30 ms RTT.
- Server (CDN edge) is 25 ms RTT away from the client.
- Server application processing time = 15 ms.

**Solution:**
1. **DNS Resolution:**
   - Client -> Recursive Resolver: $10\text{ ms}$ (part of the total wait)
   - Recursive -> Root (30 ms) + TLD (30 ms) + Authoritative (30 ms) = $90\text{ ms}$
   - Total DNS = $10 + 90 = \mathbf{100\text{ ms}}$ (or 10 ms if cached at resolver).
2. **TCP 3-Way Handshake:**
   - `SYN` -> `SYN-ACK` -> `ACK` (client can pipeline TLS `ClientHello` immediately with the final `ACK` — **TCP Fast Open** not assumed).
   - Time until `ClientHello` is sent = **1 RTT** = $25\text{ ms}$.
3. **TLS 1.3 Handshake (1-RTT):**
   - `ClientHello` -> `ServerHello + Cert + Finished` = **1 RTT** = $25\text{ ms}$.
   - Client sends `Finished` + `HTTP GET /` immediately (piggybacked).
4. **HTTP Request + Server Processing + First Byte:**
   - `GET /` travels to server + server thinks (15 ms) + first byte returns = **1 RTT + 15 ms** = $25 + 15 = \mathbf{40\text{ ms}}$.
5. **Total Cold TTFB:**
   $$\text{TTFB} = 100\text{ (DNS)} + 25\text{ (TCP)} + 25\text{ (TLS 1.3)} + 40\text{ (HTTP + Server)} = \mathbf{190\text{ ms}}$$
   *(With HTTP/3 QUIC 1-RTT + warm DNS cache, this drops to $10 + 25 + 40 = \mathbf{75\text{ ms}}$!)*

---

## 7. Advantages, Disadvantages & Trade-Offs

| Optimization | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **HTTP/3 (QUIC) vs. HTTP/2 (TCP)** | Combines transport + TLS 1.3 into 1 RTT (0-RTT on resume); eliminates TCP head-of-line blocking across multiplexed streams. | Some corporate firewalls block/throttle UDP 443, requiring browser fallback to HTTP/2 over TCP. |
| **TLS 1.3 0-RTT Early Data** | Saves 1 full RTT on repeat visits. | Vulnerable to **replay attacks**; must only be used for strictly idempotent `GET` requests, never state-changing `POST`s. |
| **CDN Edge Caching** | Reduces RTT from 100+ ms (origin) to 5–20 ms (local PoP). | Cache invalidation complexity and stale-content windows. |

---

## 8. Comparison Table

| Stage | HTTP/1.1 + TLS 1.2 | HTTP/2 + TLS 1.3 | HTTP/3 (QUIC) |
| :--- | :--- | :--- | :--- |
| **DNS** | UDP/53 (or DoH/DoT) | UDP/53 (or DoH/DoT) | UDP/53 + `HTTPS` DNS record (Alt-Svc) |
| **Transport Handshake** | 1 RTT (TCP) | 1 RTT (TCP) | Merged with TLS 1.3 |
| **TLS Handshake** | 2 RTT (TLS 1.2) | 1 RTT (TLS 1.3) | 1 RTT total (0-RTT resume) |
| **Total Handshake RTTs** | **3 RTT** | **2 RTT** | **1 RTT** |
| **Multiplexing** | No (6–8 TCP connections) | Yes (1 TCP connection; TCP HoL blocking) | Yes (independent QUIC streams; no HoL blocking) |

---

## 9. Real-World Usage
- **Chrome DevTools Network Waterfall:** Visualizes every exact phase from this note: `Queueing` -> `DNS Lookup` -> `Initial connection (TCP)` -> `SSL (TLS)` -> `Waiting for server response (TTFB)` -> `Content Download`.
- **`curl -w` Diagnostics:** Engineers measure DNS, TCP connect, TLS handshake, and TTFB from the CLI using `curl -o /dev/null -s -w "dns:%{time_namelookup} tcp:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer}\n" https://example.com`.

---

## 10. Common Misconceptions
1. **"ARP is used to find the destination web server's MAC address."** False. ARP only works within the local Layer-2 broadcast domain; the browser's host ARPs for the **default gateway's** MAC address, and each router along the path strips and rewrites L2 MAC headers hop-by-hop.
2. **"TCP's 3-way handshake takes 1.5 RTT before HTTP data is sent."** False for the client. After receiving `SYN-ACK` (1 RTT), the client sends the final `ACK` and can immediately follow it (in the same flight) with TLS `ClientHello`—so TCP setup adds **1 RTT** to the critical path, not 1.5 RTT.
3. **"DNS always uses UDP."** False. Standard DNS queries use UDP port 53, but DNS falls back to **TCP port 53** for responses > 512 bytes (without EDNS0) or zone transfers, and modern browsers frequently use **DoH (DNS over HTTPS, TCP/443)** or **DoT (TCP/853)**.

---

## 11. Quick Revision
- Order of operations: **URL parse + HSTS + Cache -> DNS -> ARP (Gateway MAC) -> TCP 3-way handshake -> TLS 1.3 handshake -> HTTP Request/Response -> DOM/CSSOM/JS Render**.
- **30s / 2m / 10m** depths let you tailor the answer to the interviewer's signal (high-level overview vs. kernel/BGP/TLS internals).
- **TLS 1.3** cuts handshake to **1 RTT** (from TLS 1.2's 2 RTT); **QUIC (HTTP/3)** merges transport + TLS into **1 RTT total**.
- **ALPN** negotiates `h2` inside TLS; **SNI** identifies the hostname for certificate selection.
- **1-Minute Spoken Interview Answer:** "When you type a URL and hit Enter, the browser first parses it, checks HSTS to upgrade HTTP to HTTPS, and checks its local HTTP cache. If uncached, it resolves the hostname to an IP via DNS—checking browser and OS caches before querying a recursive resolver. Next, the OS checks its routing table, ARPs for the default gateway's MAC address if needed, and sends packets through local NAT to the server's IP. It completes a TCP 3-way handshake and a 1-RTT TLS 1.3 handshake—or combines both into 1 RTT with QUIC for HTTP/3—negotiating the protocol via ALPN. Finally, the browser sends an HTTP GET request, receives the HTML response, and parses HTML, CSS, and JavaScript to build the DOM and CSSOM and paint the page."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does the browser need ARP if it already got the server's IP from DNS?</summary>

- **Concise Answer (2–5 sentences):** IP addresses route packets end-to-end across networks (Layer 3), but Ethernet and Wi-Fi frames only deliver data to a physical MAC address on the local LAN (Layer 2). Because the web server is on a remote network, the host uses ARP to resolve the **default gateway's** IP to its MAC address so the NIC can wrap the IP packet in an Ethernet/Wi-Fi frame and send it to the router.
- **Go Deeper:** For IPv6, ARP is replaced by **NDP (Neighbor Discovery Protocol)** using ICMPv6 Neighbor Solicitation/Advertisement messages.
- **Likely Follow-Up:** Does the server's NIC ever see your laptop's MAC address? (No—L2 MAC headers are stripped and replaced at every router hop along the Internet.)
- **Common Trap:** Saying the host ARPs for the *web server's* MAC address; ARP broadcasts cannot cross routers.
</details>

<details>
<summary>2. [Basic] In what order do DNS, TCP, TLS, and HTTP happen?</summary>

- **Concise Answer (2–5 sentences):** Strictly in that order: **DNS** resolves the domain name to an IP address first; **TCP** establishes a reliable connection to that IP and port; **TLS** establishes an encrypted, authenticated channel over TCP; and **HTTP** sends the application request inside the TLS tunnel. (With HTTP/3 over QUIC, TCP is replaced by UDP and transport + TLS handshakes are combined.)
- **Go Deeper:** If DNS over HTTPS (DoH) is enabled, the DNS query itself happens over an already-open HTTPS connection to the DoH provider (e.g., `1.1.1.1`).
- **Likely Follow-Up:** Can TCP and HTTP happen without TLS? (Yes, for plain `http://` on port 80, though modern browsers warn or upgrade via HSTS.)
- **Common Trap:** Putting TLS before TCP; TLS 1.3 runs *on top of* TCP (or inside QUIC).
</details>

<details>
<summary>3. [Intermediate] How does TLS 1.3 reduce handshake latency compared to TLS 1.2?</summary>

- **Concise Answer (2–5 sentences):** TLS 1.2 requires **2 RTTs** because the client waits for the server's `ServerHello` and cipher choice before sending its key exchange parameters. TLS 1.3 removes obsolete ciphers and has the client speculatively include its Diffie-Hellman `key_share` (e.g., X25519) right in `ClientHello`. The server responds with `ServerHello`, encrypted certificate, and `Finished` in **1 RTT**, allowing the client to send HTTP data immediately after.
- **Go Deeper:** With PSK session resumption, TLS 1.3 supports **0-RTT** early data, though servers must guard against replay attacks.
- **Likely Follow-Up:** What if the server doesn't support the curve in the client's speculative `key_share`? (The server sends a `HelloRetryRequest`, adding 1 extra RTT.)
- **Common Trap:** Counting TCP's 1 RTT as part of TLS 1.3; TCP (1 RTT) + TLS 1.3 (1 RTT) = 2 RTTs total.
</details>

<details>
<summary>4. [Intermediate] What is SNI, and why is it needed during the TLS handshake?</summary>

- **Concise Answer (2–5 sentences):** **SNI (Server Name Indication)** is an extension in the TLS `ClientHello` that tells the server which hostname the client is trying to reach (e.g., `example.com`). Because a single IP address or CDN edge server often hosts thousands of different domains, the server needs SNI *before* sending its certificate so it presents the matching TLS certificate.
- **Go Deeper:** Traditional SNI is sent in cleartext, which leaks the visited domain to passive network observers; **Encrypted ClientHello (ECH)** encrypts the SNI using a public key published in DNS `HTTPS` records.
- **Likely Follow-Up:** Why can't the server just read the HTTP `Host` header instead? (The HTTP `Host` header is encrypted inside TLS, which hasn't been established yet!)
- **Common Trap:** Confusing SNI (TLS layer) with the HTTP `Host` header (HTTP layer).
</details>

<details>
<summary>5. [Intermediate] Explain how a CDN changes what happens when you type a URL.</summary>

- **Concise Answer (2–5 sentences):** When a site uses a CDN, DNS returns the IP of a nearby CDN edge PoP (via **Anycast** BGP or Geo-DNS) rather than the origin server's IP. Your TCP and TLS handshakes terminate at that nearby edge server (e.g., 10 ms away instead of 150 ms). If the requested asset is cached at the edge, it is returned immediately; otherwise, the edge fetches it from the origin over a persistent, pre-warmed connection.
- **Go Deeper:** Even for uncacheable dynamic APIs, terminating TCP/TLS at the edge speeds up TLS/TCP slow-start ramp-up dramatically.
- **Likely Follow-Up:** How does Anycast ensure two users in Tokyo and New York hit different servers with the same IP? (BGP routers in each region forward packets to whichever PoP advertises the shortest AS path.)
- **Common Trap:** Thinking a CDN only caches static images; modern CDNs accelerate dynamic traffic via edge TLS termination and optimized backbone routing.
</details>

<details>
<summary>6. [Intermediate] What is "Happy Eyeballs" (RFC 8305)?</summary>

- **Concise Answer (2–5 sentences):** Happy Eyeballs is an algorithm browsers use on dual-stack networks to prevent slow page loads when IPv6 is broken or slow. The browser issues both `AAAA` (IPv6) and `A` (IPv4) DNS queries, starts the IPv6 TCP connection first, and if it doesn't succeed within a short delay (e.g., 250 ms), races an IPv4 TCP connection in parallel—using whichever completes first.
- **Go Deeper:** Without Happy Eyeballs, a misconfigured IPv6 path would cause the OS to hang for 20+ seconds waiting for TCP SYN timeouts before falling back to IPv4.
- **Likely Follow-Up:** Does it prefer IPv6 when both work? (Yes, by giving IPv6 a small head start.)
- **Common Trap:** Thinking Happy Eyeballs is a DNS protocol; it is a client-side connection-racing strategy.
</details>

<details>
<summary>7. [Advanced] Why do performance engineers aim to fit critical above-the-fold HTML/CSS into ~14 KB?</summary>

- **Concise Answer (2–5 sentences):** Modern Linux/CDN servers typically configure TCP's Initial Congestion Window (`initcwnd`) to **10 MSS** (Maximum Segment Size). With standard 1,460-byte TCP payloads (1,500 MTU − 20 IP − 20 TCP), $10 \times 1,460 = \mathbf{14,600\text{ bytes}}$ (~14 KB). Data beyond 14.6 KB must wait for a client TCP ACK (an extra full RTT) before the server can send the next window.
- **Go Deeper:** Fitting the initial HTML + inline critical CSS inside the first 14 KB lets the browser start rendering after just 1 data RTT.
- **Likely Follow-Up:** How does TLS record framing affect this? (TLS adds small record headers and padding, leaving slightly under 14 KB of usable application payload in `initcwnd`.)
- **Common Trap:** Thinking 14 KB is a hard browser limit; it is a consequence of TCP `initcwnd = 10` congestion control.
</details>

<details>
<summary>8. [Advanced] Trace what happens if your laptop's HTTP request arrives at a server whose listen backlog is full.</summary>

- **Concise Answer (2–5 sentences):** If the server's kernel **SYN queue** or **Accept queue** (`somaxconn`) is full because the application isn't calling `accept()` fast enough, the kernel either drops incoming `SYN` packets (causing client SYN retransmissions with exponential backoff: 1s, 2s, 4s) or drops the final `ACK` (if `tcp_abort_on_overflow` is set, sending `RST`). To the user, the browser hangs on "Connecting..." or fails with connection reset/timeout.
- **Go Deeper:** `SYN cookies` protect the SYN queue against SYN flood attacks, but a full Accept queue still stalls new connections.
- **Likely Follow-Up:** Which `ss` or `netstat` counter shows accept-queue drops? (`ListenOverflows` / `ListenDrops` in `nstat -s` or `netstat -s`.)
- **Common Trap:** Blaming DNS or TLS when the connection stalls right at TCP `SYN`.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A user visits `http://bank.example.com` (plain HTTP) for the second time. Their first visit returned `Strict-Transport-Security: max-age=31536000`. What happens before any packet leaves the laptop?
- **Solution:** The browser checks its local HSTS cache, sees `bank.example.com` has a valid HSTS entry, and **internally rewrites** `http://` to `https://` (port 443) before initiating DNS/TCP—zero cleartext HTTP packets are ever sent.

**Problem 2:** Calculate total handshake + first-byte latency for HTTP/2 + TLS 1.3 vs. HTTP/3 (QUIC) when DNS is cached (0 ms), server RTT is 40 ms, and server processing takes 10 ms.
- **Solution:**
  - *HTTP/2 + TLS 1.3:* TCP (1 RTT = 40 ms) + TLS 1.3 (1 RTT = 40 ms) + HTTP GET/response (1 RTT + 10 ms = 50 ms) = **130 ms**.
  - *HTTP/3 (QUIC):* Combined QUIC+TLS 1.3 (1 RTT = 40 ms) + HTTP GET/response (1 RTT + 10 ms = 50 ms) = **90 ms** (saves 1 full RTT = 40 ms).

---

## 14. Further Reading
- [RFC 9110 — HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc9110)
- [RFC 8446 — TLS 1.3](https://datatracker.ietf.org/doc/html/rfc8446)
- [RFC 9000 — QUIC Transport](https://datatracker.ietf.org/doc/html/rfc9000)
- [MDN — Populating the Page: How Browsers Work](https://developer.mozilla.org/en-US/docs/Web/Performance/How_browsers_work)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: How a Packet Travels](./01-how-a-packet-travels.md)
