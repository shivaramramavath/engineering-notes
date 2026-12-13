# Denial of Service (DoS) and Distributed DoS (DDoS)

> **Summary:** Denial of Service (DoS) degrades or halts system availability by exhausting bandwidth, protocol state, or application compute, while Distributed DoS (DDoS) coordinates traffic from many compromised hosts simultaneously.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Sniffing, Spoofing, and MitM](./00-sniffing-spoofing-and-mitm.md), [Module 00: Foundations](../00-foundations/README.md) |
| **Interview Importance** | Editorial judgement: Core |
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
- **Denial of Service (DoS):** Any attack that prevents legitimate users from accessing a network, host, or application by exhausting a finite resource (link bandwidth, CPU, memory, connection tables, or disk I/O), directly targeting the **Availability** pillar of the CIA triad.
- **Distributed Denial of Service (DDoS):** A DoS attack launched from thousands or millions of geographically distributed systems (often a **botnet** of compromised IoT devices or servers), making simple single-IP blocking ineffective and allowing traffic volumes that exceed a single target's upstream link capacity.

---

## 2. Why It Exists
Internet services must accept unsolicited traffic from unknown clients to be publicly reachable. Attackers exploit structural asymmetries in network and application protocols:
- **Bandwidth asymmetry:** A botnet or amplified reflection stream can send tens or hundreds of gigabits per second toward a server with a 1 Gbps or 10 Gbps uplink.
- **State asymmetry:** A single small SYN packet forces a naive TCP stack to allocate memory in a half-open connection table (`SYN_RCVD`), or a single HTTP request triggers an expensive database query or TLS handshake.

---

## 3. Intuition & Analogy
Imagine a popular restaurant with a single phone line and 20 tables:
- **Volumetric DDoS:** Thousands of prank callers dial the restaurant's phone line at once. Even if the kitchen is empty, legitimate customers cannot get a dial tone because the phone trunk itself is saturated.
- **Protocol Exhaustion (SYN Flood):** Callers ring, say "Hold a table for me," and hang up before giving their name. All 20 tables are marked "reserved," so real guests are turned away.
- **Application-Layer (L7) DoS:** A few callers place complex, custom 10-course orders that tie up the chefs for hours, appearing like normal customers while starving the kitchen.

---

## 4. How It Works
```mermaid
flowchart LR
    B["Botnet / Compromised Hosts"] -->|"1. Spoofed UDP Requests"| R["Open Reflectors (DNS/NTP/Memcached)"]
    R -->|"2. Amplified UDP Flood"| S["Anycast Scrubbing Center / CDN"]
    B -->|"3. Direct SYN / HTTP Flood"| S
    S -->|"Filtered Clean Traffic"| O["Origin Server (SYN Cookies + Rate Limits)"]
```

DDoS attacks fall into three primary categories:
1. **Volumetric Attacks (Layer 3/4):** Saturate the target's network pipe using high-bandwidth floods (e.g., UDP floods or **Reflection/Amplification**, where small requests with a spoofed victim source IP trigger much larger responses from misconfigured UDP services).
2. **Protocol / State-Exhaustion Attacks (Layer 3/4):** Exhaust stateful tables in firewalls, load balancers, or OS kernels—most famously a **TCP SYN Flood**, which leaves connections half-open without completing the three-way handshake.
3. **Application-Layer Attacks (Layer 7):** Mimic valid TCP/TLS connections and send HTTP requests targeting expensive endpoints (search, login, uncached APIs) to exhaust worker threads, database pools, or CPU.

**Layered Defences:**
- **SYN Cookies (RFC 4987):** Encode connection parameters into the server's Initial Sequence Number (ISN) instead of allocating state on `SYN`, only creating a socket when the client returns the valid `ACK`.
- **Anycast & Scrubbing Centers:** Announce the same IP prefix from dozens of global PoPs via BGP Anycast, absorbing and filtering volumetric floods close to their sources before forwarding clean traffic to the origin.
- **Rate Limiting, Caching & WAF:** Offload static/cacheable responses to CDNs, enforce per-IP/per-token rate limits, and use Web Application Firewall (WAF) rules or proof-of-work/challenge pages for suspicious Layer 7 spikes.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Botnet** | Network of compromised hosts (e.g., poorly secured IoT devices) remotely coordinated to send attack traffic. |
| **Amplification Factor** | Ratio of response payload size to request payload size in a UDP reflection attack. |
| **SYN Flood** | Protocol attack sending many TCP `SYN` packets without completing the `ACK` step, filling the `SYN` backlog. |
| **SYN Cookies** | Stateless TCP handshake technique encoding state in the `SYN-ACK` sequence number to resist SYN floods. |
| **BGP Anycast** | Routing technique announcing one IP prefix from multiple global locations so traffic distributes to the nearest PoP. |
| **Scrubbing Center** | Specialized high-capacity filtering infrastructure that separates malicious DDoS packets from legitimate traffic. |
| **RTBH / FlowSpec** | Remotely Triggered Black Hole / BGP FlowSpec; ISP-level mechanisms to drop or rate-limit attack traffic upstream. |

---

## 6. Worked Example / Numerical
**Scenario:** Calculating a UDP Reflection/Amplification attack's bandwidth impact and SYN backlog exhaustion.
1. **Amplification Math:** Suppose a botnet controls `2,000` hosts, each sending `500 requests/sec` of a `60-byte` UDP query to open reflectors that return a `3,000-byte` response:
   - Amplification factor = `3,000 / 60 = 50x`.
   - Botnet outbound traffic = `2,000 * 500 * 60 B = 60,000,000 B/s = 480 Mbps`.
   - Victim inbound traffic = `480 Mbps * 50 = 24,000 Mbps = 24 Gbps`.
   - *Takeaway:* Even a modest `480 Mbps` botnet saturates a `10 Gbps` victim uplink by `2.4x`.
2. **SYN Backlog Math:** Suppose a server's `somaxconn` / SYN backlog holds `4,096` half-open connections with a `60-second` timeout. An attacker sending just `100 SYN packets/sec` fills `4,096` slots in `~41 seconds`—using only `~64 Kbps` of bandwidth—unless **SYN cookies** are enabled.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **SYN Cookies:**
  - *Pros:* Zero memory allocated per half-open `SYN`, completely neutralizing basic SYN-queue exhaustion.
  - *Cons:* Cannot preserve all TCP options (like Window Scaling or SACK) in the 32-bit ISN unless encoded via TCP timestamps, slightly reducing peak throughput on high-BDP links while under active flood.
- **Anycast CDN / Scrubbing:**
  - *Pros:* Absorbs multi-terabit volumetric floods across global PoPs without saturating the origin link.
  - *Cons:* Adds vendor dependency, cost, and potential latency if traffic is hairpinned through distant scrubbing centers; origin IP must remain hidden/firewalled so attackers cannot bypass the CDN.
- **Aggressive Rate Limiting / Challenges:**
  - *Pros:* Stops Layer 7 resource exhaustion quickly.
  - *Cons:* Overly tight IP-based limits can block legitimate users behind shared **Carrier-Grade NAT (CGNAT)** or corporate proxies.

---

## 8. Comparison Table

| Attack Category | Target Layer | Primary Bottleneck | Typical Signature | Core Mitigation |
| :--- | :---: | :--- | :--- | :--- |
| **Volumetric (UDP / Amplification)** | L3 / L4 | Upstream link bandwidth (Gbps) | High packet/bit rate from many IPs | BGP Anycast scrubbing, BCP 38 upstream, FlowSpec |
| **Protocol (SYN / ACK / RST Flood)** | L4 | Kernel/firewall state tables (pps) | Massive half-open `SYN`s or invalid flags | SYN cookies, stateless packet filtering |
| **Application (HTTP Flood / Slowloris)** | L7 | App CPU, worker threads, DB pool | Valid TCP/TLS, expensive URI spikes or slow headers | CDN caching, WAF, token/API rate limiting, short timeouts |

---

## 9. Real-World Usage
- **Cloudflare / AWS Shield / Akamai:** Protect public web services using Anycast edge networks that absorb volumetric floods at the network edge while serving cached content.
- **Linux Kernel (`net.ipv4.tcp_syncookies=1`):** Enabled by default on modern Linux distributions as an automatic fallback when the SYN backlog fills.
- **Origin Shielding:** Production architectures configure origin firewalls to **allow traffic only from the CDN/WAF IP ranges**, preventing attackers from discovering and hitting the origin IP directly.

---

## 10. Common Misconceptions
- **"A firewall on our server can stop a 50 Gbps DDoS."** A local host firewall still receives the packets *after* they have already saturated your 1 Gbps or 10 Gbps upstream ISP link. Volumetric floods must be mitigated upstream (ISP/Anycast).
- **"SYN floods saturate bandwidth."** SYN packets are tiny (~60 bytes); SYN floods exhaust *connection state tables*, not bandwidth.
- **"Rate limiting by IP is always safe."** Many mobile carriers and universities place thousands of users behind a single CGNAT IP; naive IP blocking causes collateral damage.

---

## 11. Quick Revision
- **DoS** exhausts availability from one source; **DDoS** distributes the load across a botnet.
- Three classes: **Volumetric** (bandwidth), **Protocol** (state tables like SYN backlog), **Application** (CPU/DB).
- **Reflection/Amplification** abuses spoofed source IPs and stateless UDP services to multiply traffic toward the victim.
- **SYN cookies** prevent half-open state exhaustion by encoding state into the TCP `SYN-ACK` sequence number.
- **Anycast scrubbing + origin IP hiding + CDN caching + WAF rate limiting** form the standard defence-in-depth stack.
- **1-Minute Spoken Interview Answer:** "DoS and DDoS attacks target the Availability pillar by exhausting bandwidth, protocol state, or application compute. Volumetric attacks—often using UDP reflection and amplification with spoofed source IPs—saturate the network pipe; protocol attacks like SYN floods fill kernel or firewall state tables; and Layer 7 attacks send valid-looking HTTP requests to exhaust app workers or databases. A single on-prem firewall can't stop a volumetric flood once the upstream link is full, so defence requires layers: upstream BCP 38 and BGP Anycast scrubbing for volumetric traffic, SYN cookies for state exhaustion, and CDN caching, strict timeouts, and WAF rate limiting for Layer 7—while locking down the origin firewall to accept traffic only from the CDN."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between DoS and DDoS, and why is DDoS much harder to mitigate?</summary>

- **Concise Answer (2–5 sentences):** DoS originates from a single host or network, whereas DDoS coordinates thousands of distributed systems (a botnet) simultaneously. DDoS is harder to mitigate because simple source-IP blocking fails against thousands of distinct IPs and the aggregate bandwidth can exceed the victim's upstream link.
- **Go Deeper:** Distributed traffic also blends geographically with legitimate users, making threshold-based blocking prone to false positives.
- **Likely Follow-Up:** *What makes IoT devices common in botnets?* Default credentials, lack of automated patching, and always-on internet connectivity.
- **Common Trap:** Saying DDoS just means "a bigger DoS from one fast server."
</details>

<details>
<summary>2. [Basic] How does a TCP SYN flood work, and how do SYN cookies stop it?</summary>

- **Concise Answer (2–5 sentences):** A SYN flood sends many TCP `SYN` packets without responding to the server's `SYN-ACK`, filling the server's half-open connection queue (`SYN_RCVD`) so legitimate clients are dropped. SYN cookies avoid allocating memory on `SYN`; instead, the server encodes connection parameters into the `SYN-ACK` Initial Sequence Number and only allocates state when the client returns a valid `ACK`.
- **Go Deeper:** The cookie ISN hashes the client/server IPs, ports, timestamp, and a secret key, allowing stateless verification.
- **Likely Follow-Up:** *Is there any downside to SYN cookies?* Limited support for certain TCP options (e.g., Window Scaling/SACK) if timestamps are disabled.
- **Common Trap:** Thinking SYN cookies block the incoming SYN packets; they don't drop packets—they make the server stateless until handshake completion.
</details>

<details>
<summary>3. [Intermediate] Explain UDP reflection and amplification attacks and how to defend against them.</summary>

- **Concise Answer (2–5 sentences):** An attacker sends small UDP requests with the victim's IP spoofed as the source to misconfigured open servers (like DNS, NTP, or Memcached), which then send much larger responses to the victim. Defence requires BCP 38 source validation to stop spoofing, disabling/securing open reflectors, and upstream Anycast scrubbing.
- **Go Deeper:** Because UDP is connectionless, reflectors cannot verify the sender's IP before replying.
- **Likely Follow-Up:** *Why can't TCP be used easily for reflection amplification?* TCP's three-way handshake requires the client to receive and acknowledge the `SYN-ACK` before payload data is sent.
- **Common Trap:** Confusing reflection (bouncing off third parties) with amplification (response larger than request); most real-world attacks combine both.
</details>

<details>
<summary>4. [Intermediate] Why can't an on-premise firewall stop a large volumetric DDoS attack?</summary>

- **Concise Answer (2–5 sentences):** Even if a firewall drops 100% of malicious packets, those packets have already consumed the organization's upstream ISP link before reaching the firewall. Once the pipe is saturated, legitimate packets are dropped upstream at the ISP router.
- **Go Deeper:** Volumetric floods must be absorbed or dropped *before* the bottleneck link, using BGP Anycast scrubbing centers or ISP-level BGP FlowSpec/RTBH.
- **Likely Follow-Up:** *What happens if you use RTBH (blackholing)?* It protects the broader network by dropping all traffic to the targeted IP, which unfortunately also takes that IP offline (collateral DoS).
- **Common Trap:** Recommending "buy a bigger firewall" as the primary fix for a 100 Gbps volumetric flood on a 10 Gbps circuit.
</details>

<details>
<summary>5. [Intermediate] How do Layer 7 (Application-Layer) DDoS attacks differ from Layer 3/4 attacks?</summary>

- **Concise Answer (2–5 sentences):** Layer 7 attacks complete valid TCP and TLS handshakes and send seemingly normal HTTP/API requests targeting expensive operations (like uncached search or database queries). They consume little bandwidth and look legitimate at the packet level, exhausting app servers or databases instead of the network pipe.
- **Go Deeper:** Slow-rate variants (like Slowloris) hold connections open by sending partial HTTP headers very slowly, tying up thread-per-connection servers.
- **Likely Follow-Up:** *How do you mitigate Slowloris?* Use event-driven reverse proxies (like Nginx) with strict header/body read timeouts.
- **Common Trap:** Relying solely on network-layer packet-rate thresholds to catch Layer 7 floods.
</details>

<details>
<summary>6. [Intermediate] Why must you lock down your origin server's IP when using a DDoS-mitigating CDN?</summary>

- **Concise Answer (2–5 sentences):** If attackers discover the origin server's real IP (via historical DNS records, leaked headers, or outbound webhooks), they can attack the origin directly and bypass the CDN's scrubbing and caching entirely.
- **Go Deeper:** Origin firewalls or cloud security groups must allow inbound HTTP/HTTPS **only** from the CDN's published IP ranges (or use authenticated origin pulls/tunnels).
- **Likely Follow-Up:** *How can an origin IP accidentally leak?* MX records on the same host, SSL certificate SANs, or SSRF/debug endpoints.
- **Common Trap:** Assuming putting Cloudflare/CDN in front of DNS automatically hides and protects the origin server without firewalling direct access.
</details>

<details>
<summary>7. [Advanced] How does BGP Anycast help absorb massive DDoS attacks?</summary>

- **Concise Answer (2–5 sentences):** BGP Anycast announces the same destination IP prefix from dozens of globally distributed scrubbing PoPs. Internet routers naturally forward each bot's traffic to the topologically closest PoP, spreading a massive attack across global capacity rather than concentrating it at one site.
- **Go Deeper:** Each PoP filters malicious packets locally and forwards only clean traffic over private backbones or tunnels to the origin.
- **Likely Follow-Up:** *What challenge does Anycast pose for stateful TCP?* If BGP routes flap mid-connection, packets for one TCP flow might hit a different PoP; providers handle this via consistent routing and localized TCP termination.
- **Common Trap:** Confusing Anycast (one IP, many locations, nearest wins) with Multicast (one-to-many delivery).
</details>

<details>
<summary>8. [Advanced] How do you distinguish a sudden legitimate traffic spike ("flash crowd") from a Layer 7 DDoS attack?</summary>

- **Concise Answer (2–5 sentences):** A flash crowd typically shows normal browser TLS fingerprints, valid referrer/session behavior, realistic asset-loading patterns (HTML + CSS + JS + images), and diverse user-agents, whereas Layer 7 DDoS often exhibits uniform URI targeting, missing asset fetches, anomalous TLS/HTTP header fingerprints, or high error rates.
- **Go Deeper:** During a flash crowd, **graceful degradation** (aggressive CDN caching, read-only fallbacks, queuing/waiting rooms) preserves availability without blocking real users.
- **Likely Follow-Up:** *Why is aggressive CAPTCHA/challenge risky during a flash crowd?* It hurts conversion and blocks legitimate API clients or accessibility users if applied indiscriminately.
- **Common Trap:** Blocking every sudden traffic surge automatically without inspecting behavioral and protocol signals.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A web application behind a 1 Gbps circuit is hit by a 40 Gbps UDP flood. Meanwhile, its database CPU spikes to 100% from `/api/search?q=...` requests. Identify the two attack classes and design a remediation plan.
- **Solution:**
  1. *40 Gbps UDP Flood = Volumetric L3/4 DDoS:* Enable BGP Anycast scrubbing (e.g., cloud DDoS protection) and restrict the origin firewall to accept traffic only from the scrubbing provider's IPs (plus drop non-HTTP/HTTPS UDP at the edge).
  2. *`/api/search` CPU Spike = Application-Layer (L7) DDoS:* Cache common search results at the CDN/Redis, enforce per-user/API-key rate limits at the WAF/API gateway, and add query timeouts and pagination limits at the application layer.

**Problem 2:** Calculate the minimum bandwidth needed to exhaust a server's 8,192-entry SYN backlog if half-open entries time out after 30 seconds and each `SYN` packet is 64 bytes.
- **Solution:**
  - Required rate = `8,192 / 30 s = 273.07 packets/sec` (round up to `274 pps`).
  - Bandwidth = `274 * 64 bytes * 8 bits = 140,288 bps ≈ 140.3 Kbps`.
  - *Defence:* Enable `tcp_syncookies` so the 8,192-entry queue cannot be exhausted by uncompleted handshakes.

---

## 14. Further Reading
- [IETF RFC 4987 — TCP SYN Flooding Attacks and Common Mitigations](https://datatracker.ietf.org/doc/html/rfc4987)
- [CISA — Understanding Denial-of-Service Attacks](https://www.cisa.gov/news-events/news/understanding-denial-service-attacks)
- [IETF RFC 5358 — Preventing Use of Recursive Nameservers in Reflector Attacks](https://datatracker.ietf.org/doc/html/rfc5358)
- [MITRE ATT&CK T1498 — Network Denial of Service](https://attack.mitre.org/techniques/T1498/)

---
**Navigation:** [Previous: Sniffing, Spoofing, and MitM](./00-sniffing-spoofing-and-mitm.md) | [Module Index](./README.md) | [Next: DNS Attacks and Defences](./02-dns-attacks.md)
