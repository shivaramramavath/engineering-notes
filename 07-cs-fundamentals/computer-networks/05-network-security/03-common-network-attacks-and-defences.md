# Common Network Attacks & Defences (Conceptual)

> **Summary:** Network threats exploit trust gaps across Layers 2–7—including DDoS floods, ARP/DNS spoofing, Man-in-the-Middle interception, and BGP hijacking—and are mitigated through layered defences such as Anycast scrubbing, DAI, DNSSEC, TLS, and RPKI.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Firewalls, IDS & IPS](./00-firewalls-ids-ips.md), [PKI & Certificates](./02-pki-and-certificates.md), [DNS in Depth](../04-application-layer/03-dns-in-depth.md) |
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
*(Defensive & Educational Framing Only)*  
Many core internet protocols (ARP, DNS, BGP, IP, TCP) were designed in an era of mutual trust without built-in authentication or rate limits. Understanding how attackers conceptually abuse these trust gaps at each OSI layer explains *why* modern defensive controls exist:
- **Layer 2:** ARP Spoofing -> mitigated by **Dynamic ARP Inspection (DAI)** and **802.1X**.
- **Layer 3/4:** SYN Floods, UDP Amplification DDoS, BGP Hijacking -> mitigated by **SYN Cookies**, **BCP 38**, **Anycast Scrubbing**, and **RPKI**.
- **Layer 7:** DNS Cache Poisoning, MitM, L7 HTTP Floods -> mitigated by **DNSSEC**, **TLS 1.3**, **WAF**, and **Rate Limiting**.

---

## 2. Why It Exists
Studying threat models conceptually is essential for systems architects and network engineers because **every defensive protocol** (TLS, DNSSEC, SYN cookies, RPKI) was engineered specifically to close a known protocol weakness. You cannot design resilient infrastructure without understanding what each defense actually protects against—and what it leaves exposed.

---

## 3. Intuition & Analogy
- **ARP Spoofing:** Someone in an office shouting, "I'm the reception desk!" so everyone hands their mail to them instead of the real receptionist. **DAI** is a security guard checking the employee badge table (`DHCP Snooping`) before letting anyone claim a desk.
- **UDP Amplification DDoS:** Sending 1,000 fake pizza-delivery orders with the victim's phone number as the return address—causing 1,000 delivery drivers to overwhelm the victim's porch. **BCP 38** stops ISPs from letting customers forge someone else's return address.
- **SYN Flood:** Thousands of prank callers ringing a restaurant, saying "Hold on, I'll order in a second," and hanging up—filling every phone line so real customers can't get through. **SYN Cookies** let the host verify the caller *without* reserving a phone line upfront.

---

## 4. How It Works

### Layered Threat & Defence Map
```mermaid
flowchart TB
    L2["L2: ARP Spoofing / MAC Flooding\n-> Defence: DAI + DHCP Snooping + Port Security"]
    L3["L3: IP Spoofing / BGP Hijacking\n-> Defence: BCP 38 (uRPF) + RPKI Route Origin Validation"]
    L4["L4: TCP SYN Flood / UDP Amplification\n-> Defence: SYN Cookies + Anycast Scrubbing + Rate Limits"]
    L7["L7: MitM / DNS Poisoning / HTTP Floods\n-> Defence: TLS 1.3 + DNSSEC + WAF + Bot Management"]

    L2 --- L3 --- L4 --- L7
```

### Key Conceptual Mechanisms & Defences
1. **DDoS (Distributed Denial of Service):**
   - **Volumetric (L3/L4):** Saturates link bandwidth (e.g., UDP reflection/amplification using spoofed source IPs against open DNS/NTP/memcached servers). **Defences:** Anycast CDN scrubbing centers, ISP **BCP 38** (ingress source-IP filtering), disabling open resolvers.
   - **Protocol Exhaustion (L4):** **TCP SYN Flood** fills the server's half-open `SYN_RECV` backlog queue. **Defence:** **SYN Cookies** (encodes connection state in the `SYN-ACK` sequence number so no RAM is allocated until the client returns a valid `ACK`).
   - **Application-Layer (L7):** Floods expensive endpoints (`/search`, `/login`) with valid-looking HTTPS requests. **Defences:** WAF, token-bucket rate limiting, caching, and behavioral bot challenges.
2. **Man-in-the-Middle (MitM):**
   - An on-path adversary intercepts/alters traffic between client and server (via rogue Wi-Fi, ARP spoofing, or BGP hijack).
   - **Defences:** End-to-end **TLS 1.3** with strict X.509 validation, **HSTS** (prevents HTTP->HTTPS stripping), and **SSH `known_hosts`**.
3. **ARP Spoofing (L2 LAN):**
   - Gratuitous/forged ARP replies map the default gateway's IP to an attacker's MAC address.
   - **Defences:** **DHCP Snooping** (builds trusted IP-to-MAC binding table) paired with **Dynamic ARP Inspection (DAI)** on managed switches, plus **802.1X** port authentication.
4. **DNS Cache Poisoning (L7):**
   - Forged UDP responses trick a recursive resolver into caching a wrong IP.
   - **Defences:** Source-port + Transaction-ID randomization (32-bit entropy) and **DNSSEC** cryptographic validation.
5. **BGP Hijacking (L3 Internet):**
   - An Autonomous System (AS) accidentally or maliciously announces an IP prefix it does not own.
   - **Defences:** **RPKI (Resource Public Key Infrastructure)** cryptographic Route Origin Authorizations (ROAs) so peers drop invalid announcements.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Amplification Factor** | Ratio of DDoS response bytes sent to the victim vs small spoofed request bytes sent by the attacker. |
| **BCP 38 (uRPF)** | Best Current Practice requiring ISPs to drop outbound packets with spoofed source IPs outside the customer's prefix. |
| **SYN Cookies** | Stateless TCP handshake technique avoiding `SYN_RECV` memory allocation during SYN floods. |
| **HSTS** | HTTP Strict Transport Security header forcing browsers to use HTTPS only, blocking SSL-stripping. |
| **DAI + DHCP Snooping** | Switch features validating ARP packets against a trusted DHCP IP-to-MAC table. |
| **RPKI** | Cryptographic framework verifying which Autonomous System is authorized to announce an IP prefix via BGP. |

---

## 6. Worked Example / Numerical

**Scenario (Amplification Math):** An unauthenticated UDP service (e.g., misconfigured DNSSEC or NTP) receives a `60-byte` spoofed UDP query and replies with a `3,000-byte` response to the victim's IP:
- **Amplification Factor:** $\frac{3,000}{60} = \mathbf{50\times}$.
- If a botnet sends `200 Mbps` of spoofed queries, the victim receives $200\text{ Mbps} \times 50 = \mathbf{10\text{ Gbps}}$ of unsolicited flood traffic.
- **Why BCP 38 stops it:** If the botnet's ISPs enforce **BCP 38** (drop packets whose source IP doesn't belong to the sender's subnet), the spoofed `60-byte` queries never leave the source network, eliminating amplification at the root.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **SYN Cookies:** Zero-memory SYN-flood survival, *but* disables some TCP options (like large Window Scaling or SACK) when active—so Linux enables SYN cookies automatically only when the `SYN` backlog overflows.
- **Anycast DDoS Scrubbing:** Absorbs multi-terabit volumetric floods by spreading traffic across hundreds of global PoPs, *but* requires routing all traffic through the CDN/scrubbing provider.
- **HSTS (`Strict-Transport-Security`):** Eliminates SSL-stripping attacks, *but* if your TLS cert expires, users are hard-blocked from clicking "Proceed anyway."

---

## 8. Comparison Table

| Attack | Layer | Core Weakness Exploited | Primary Defensive Controls |
| :--- | :---: | :--- | :--- |
| **ARP Spoofing** | L2 | ARP is stateless & unauthenticated | **DAI + DHCP Snooping**, 802.1X |
| **TCP SYN Flood** | L4 | Kernel allocates RAM on `SYN` before handshake finishes | **SYN Cookies**, SYN Proxy, rate limits |
| **UDP Amplification** | L3/L4 | Source IP spoofing + asymmetric UDP response sizes | **BCP 38**, disable open reflectors, Anycast scrubbing |
| **HTTP L7 Flood** | L7 | Valid TLS connections hitting expensive DB/API routes | **WAF**, CDN caching, token-bucket rate limits |
| **MitM / SSL Strip** | L7 | Cleartext HTTP initial hop or unverified keys | **TLS 1.3**, **HSTS** (preloaded), mTLS |
| **BGP Hijacking** | L3 | BGP trusts AS path announcements by default | **RPKI (ROV)**, IRR filtering |

---

## 9. Real-World Usage
- **Cloudflare / AWS Shield / Akamai:** Combine BGP Anycast scrubbing for L3/L4 volumetric floods with edge WAFs and rate-limiting rules for L7 HTTP floods.
- **Major ISPs & Cloud Providers:** Enforce RPKI Route Origin Validation (dropping RPKI-invalid BGP routes) and BCP 38 ingress filtering.
- **Browser HSTS Preload List:** Major domains (`google.com`, `github.com`) are hardcoded into browsers so even the *very first* visit never uses plaintext HTTP.

---

## 10. Common Misconceptions
- **"A firewall stops volumetric DDoS attacks."** False. If an attacker saturates your `1 Gbps` ISP pipe with `50 Gbps` of UDP junk, your firewall *behind* that pipe cannot save you—the pipe is already full. Volumetric DDoS must be absorbed upstream at the ISP or **Anycast scrubbing center**.
- **"TLS prevents DDoS attacks."** False. TLS encrypts data; it does not stop L3/L4 floods, and L7 HTTPS floods actually force the server to do *more* CPU work (TLS handshakes) unless offloaded to a CDN/LB.
- **"NAT is a security feature that stops network attacks."** False. NAT obscures internal private IPs, but does not inspect payloads, stop outbound malware/C2, or replace a stateful firewall.

---

## 11. Quick Revision
- **DDoS** spans **Volumetric** (Anycast scrubbing + BCP 38), **Protocol/SYN Flood** (SYN cookies), and **L7 HTTP Flood** (WAF + caching + rate limiting).
- **ARP Spoofing (L2):** Mitigated by **DHCP Snooping + Dynamic ARP Inspection (DAI)** on managed switches.
- **MitM:** Mitigated by **TLS 1.3** (server authentication) and **HSTS** (blocks HTTP downgrade).
- **DNS Poisoning:** Mitigated by port/ID randomization + **DNSSEC**.
- **BGP Hijacking:** Mitigated by **RPKI** Route Origin Validation.
- **1-Minute Spoken Interview Answer:** "Network attacks generally exploit legacy protocols that lacked built-in authentication or rate limits. At Layer 2, ARP spoofing is mitigated by pairing DHCP Snooping with Dynamic ARP Inspection on switches. At Layer 3 and 4, BGP hijacking is countered with RPKI route validation, UDP amplification DDoS is mitigated at the source with BCP 38 and absorbed upstream via Anycast scrubbing, and TCP SYN floods are neutralized using stateless SYN cookies. At Layer 7, Man-in-the-Middle interception is prevented by TLS 1.3 and HSTS, DNS cache poisoning by DNSSEC, and application floods by CDN caching, WAFs, and rate limiting."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why can't an on-premise firewall stop a large volumetric DDoS attack?</summary>

- **Concise Answer (2–5 sentences):** A volumetric DDoS saturates the ISP bandwidth pipe *before* packets ever reach your on-premise firewall. Even if your firewall drops 100% of the malicious packets, the incoming link is still clogged with junk traffic, starving legitimate users. Mitigation must happen upstream at the ISP or an Anycast cloud scrubbing center.
- **Go Deeper:** For example, a `100 Gbps` flood hitting a `1 Gbps` office fiber link fills the fiber 100x over regardless of how fast your local firewall drops packets.
- **Likely Follow-Up:** How does Anycast help absorb volumetric DDoS? (It spreads the flood across dozens of global scrubbing PoPs instead of one data center.)
- **Common Trap:** Buying a bigger on-premise firewall box to fix bandwidth saturation.
</details>

<details>
<summary>2. [Basic] How do SYN Cookies defend against a TCP SYN Flood?</summary>

- **Concise Answer (2–5 sentences):** Normally, a server allocates a `SYN_RECV` entry in memory when it receives a `SYN`, allowing a flood of spoofed `SYN`s to exhaust the backlog. With **SYN Cookies**, the server skips memory allocation and encodes the connection metadata (MSS, timestamp) cryptographically into the `SYN-ACK`'s 32-bit Initial Sequence Number; it only allocates state if the client completes the handshake with a valid `ACK`.
- **Go Deeper:** Because a spoofed source IP never receives the `SYN-ACK`, it can never return the matching `ACK = ISN + 1`, so the server wastes zero memory on spoofed floods.
- **Likely Follow-Up:** Why aren't SYN cookies used on 100% of connections even when there's no attack? (Encoding metadata in 32 bits leaves no room for all TCP options like Window Scaling or SACK.)
- **Common Trap:** Thinking SYN cookies block the incoming `SYN` packets (they respond statelessly instead of allocating kernel memory).
</details>

<details>
<summary>3. [Intermediate] Explain UDP Reflection/Amplification DDoS and the two ways to stop it.</summary>

- **Concise Answer (2–5 sentences):** An attacker sends tiny UDP requests (e.g., 60 bytes) to misconfigured public servers (DNS, NTP, memcached) with the **spoofed source IP** of the victim. Those servers send massive UDP replies (10x–50,000x larger) straight to the victim. Stopping it requires (1) ISPs enforcing **BCP 38** to block spoofed source IPs, and (2) operators securing/rate-limiting open UDP reflectors.
- **Go Deeper:** TCP cannot be used for amplification in the same way because the 3-way handshake requires the real client IP to receive and acknowledge the `SYN-ACK`.
- **Likely Follow-Up:** Why did `memcached` UDP port 11211 cause record-breaking amplification? (A 15-byte `stats` request could trigger up to a 750 KB response—an ~50,000x amplification!)
- **Common Trap:** Blaming the victim's network configuration for receiving unsolicited UDP amplification traffic.
</details>

<details>
<summary>4. [Intermediate] How do DHCP Snooping and Dynamic ARP Inspection (DAI) stop ARP Spoofing?</summary>

- **Concise Answer (2–5 sentences):** **DHCP Snooping** configures a managed switch to only trust DHCP server replies on designated uplink ports and records every legitimate `(IP, MAC, Switch Port)` lease in a binding table. **DAI** then inspects all incoming ARP packets on untrusted ports and drops any ARP claiming an IP-to-MAC mapping that doesn't match the trusted binding table.
- **Go Deeper:** For servers with static IPs (no DHCP), administrators add static ARP inspection entries to the switch's binding database.
- **Likely Follow-Up:** Does TLS protect your data even if someone succeeds in ARP spoofing on a café Wi-Fi? (Yes—TLS still encrypts the payload and validates the server certificate, preventing silent decryption.)
- **Common Trap:** Relying on ARP itself to detect spoofing (ARP has zero built-in authentication).
</details>

<details>
<summary>5. [Intermediate] What is an SSL-Stripping attack conceptually, and how does HSTS prevent it?</summary>

- **Concise Answer (2–5 sentences):** When a user types `bank.com` without `https://`, the browser first sends a plaintext `http://bank.com` request. An on-path MitM attacker can intercept that initial HTTP request, talk HTTPS to the real bank, and keep the user on unencrypted HTTP. **HSTS** (`Strict-Transport-Security`)—especially when **preloaded** in browsers—forces the browser to use HTTPS directly before any packet leaves the device.
- **Go Deeper:** `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload` ensures even `http://` links are internally upgraded to `https://` by the browser.
- **Likely Follow-Up:** What is the limitation of HSTS *without* preloading? (On the very first visit—Trust On First Use—the browser hasn't seen the HSTS header yet.)
- **Common Trap:** Thinking a `301 Redirect` from HTTP to HTTPS alone stops SSL-stripping (an active MitM intercepts the `301`).
</details>

<details>
<summary>6. [Intermediate] How does BGP Hijacking work conceptually, and how does RPKI defend against it?</summary>

- **Concise Answer (2–5 sentences):** BGP originally lacked cryptographic verification of IP ownership, so any Autonomous System could announce a more-specific prefix (e.g., `/24`) belonging to another organization, pulling global internet traffic toward itself. **RPKI** lets IP owners sign **Route Origin Authorizations (ROAs)** mapping their prefixes to authorized origin ASNs; BGP routers performing Route Origin Validation (ROV) drop invalid announcements.
- **Go Deeper:** Even accidental typos (like a regional ISP leaking a `/24` for a major CDN) have caused global outages before RPKI adoption grew.
- **Likely Follow-Up:** Does RPKI prevent *path* manipulation (forging the middle of an `AS_PATH`)? (Standard RPKI ROV only validates the *origin* AS; BGPsec was proposed for full path validation.)
- **Common Trap:** Confusing BGP Hijacking (L3 routing) with DNS Hijacking (L7 name resolution).
</details>

<details>
<summary>7. [Advanced] Compare L3/L4 DDoS vs L7 Application-Layer DDoS. Why is L7 harder to detect?</summary>

- **Concise Answer (2–5 sentences):** L3/L4 DDoS floods raw packets/bandwidth (SYN floods, UDP junk) and is easy to spot by traffic spikes and malformed headers. L7 DDoS completes full TCP + TLS handshakes from distributed residential/botnet IPs and sends valid-looking HTTP requests to expensive endpoints (like `/search` or `/checkout`), making it nearly indistinguishable from a real flash-sale crowd without behavioral/bot analysis.
- **Go Deeper:** A single expensive `/search` query hitting an uncached SQL `LIKE` query can consume 100 ms of DB CPU—so just 1,000 req/s from bots can take down a site without saturating network bandwidth.
- **Likely Follow-Up:** How do you defend expensive endpoints from L7 floods? (CDN edge caching, rate limiting by IP/user/JA4 fingerprint, WAF bot challenges, and circuit breakers.)
- **Common Trap:** Measuring DDoS readiness purely in Gbps when an L7 flood can crash your database at 50 Mbps.
</details>

<details>
<summary>8. [Advanced] Why is NAT *not* a security feature, despite often being described as one?</summary>

- **Concise Answer (2–5 sentences):** NAT merely translates private RFC 1918 addresses to a public IP; by itself, it does not inspect payloads, authenticate users, block outbound malware beacons, or prevent attacks on port-forwarded services. The only reason NAT *appeared* protective in home routers is that home routers pair NAT with a **default-deny stateful firewall** dropping unsolicited inbound packets.
- **Go Deeper:** With IPv6 (where NAT is unnecessary), a stateful firewall still provides the exact same unsolicited-inbound protection without breaking end-to-end addressing.
- **Likely Follow-Up:** Does IPv6 without NAT expose every home device to unsolicited inbound attacks? (No—IPv6 home routers still run a stateful firewall blocking unsolicited inbound traffic by default.)
- **Common Trap:** Turning off host/cloud firewalls because "our VMs only have private NAT IPs."
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A web application's `/api/export-pdf` endpoint takes 400 ms of backend CPU per request. An attacker uses 200 distributed IPs, each sending just 2 valid HTTPS requests/sec. Total bandwidth is under 5 Mbps, yet the server crashes with `504 Gateway Timeout`. Classify the attack layer and propose three defences.
   - **Solution:**
     - **Classification:** **Layer 7 Application-Layer DDoS** (low bandwidth, high CPU exhaustion).
     - **Defences:** (1) Move PDF generation off the synchronous request path to an async background queue; (2) Require authentication + per-user/IP rate limiting at the API gateway/WAF; (3) Add caching/idempotency or CAPTCHA/bot challenges on expensive unauthenticated routes.

2. **Problem:** Your Linux web server's `netstat`/`ss` shows 50,000 connections stuck in `SYN_RECV` state, and legitimate users cannot connect. What attack is occurring, and what kernel feature mitigates it?
   - **Solution:** A **TCP SYN Flood**. Mitigated by enabling **SYN Cookies** (`net.ipv4.tcp_syncookies = 1` in Linux) alongside upstream SYN-proxy/scrubbing.

---

## 14. Further Reading
- [Cloudflare Learning Center: What is a DDoS Attack?](https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/)
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987)
- [RFC 6811: BGP Prefix Origin Validation (RPKI)](https://www.rfc-editor.org/rfc/rfc6811)

---
**Navigation:** [Previous: PKI & Digital Certificates](./02-pki-and-certificates.md) | [Module Index](./README.md) | [Next: Wi-Fi Security (WPA2 vs WPA3)](./04-wifi-security.md)
