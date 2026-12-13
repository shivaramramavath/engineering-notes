# DNS in Depth (RFC 1034 / RFC 1035)

> **Summary:** The Domain Name System (DNS, RFC 1034/1035) is a hierarchical, distributed database that translates human-readable domain names into IP addresses and service records via recursive and iterative queries.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [Network Layer Module](../02-network-layer/README.md), [Transport Layer Module](../03-transport-layer/README.md) |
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
The **Domain Name System (DNS)**, standardized in **RFC 1034** (concepts/facilities) and **RFC 1035** (implementation/specification), is the internet's distributed directory service. It maps domain names (e.g., `api.example.com`) to IPv4/IPv6 addresses, mail servers, text verification records, and service endpoints. DNS operates primarily over **UDP port 53** for fast single-packet queries, falling back to **TCP port 53** for large responses (>512 B without EDNS0) and zone transfers.

---

## 2. Why It Exists
In the early ARPANET, hostnames were mapped in a single central `HOSTS.TXT` file. That approach failed to scale as hosts grew from hundreds to billions:
- **Single point of failure & bottleneck:** One file could not handle global update traffic.
- **Namespace collisions:** Without hierarchy, two organizations could claim the same name.
- **DNS solves both** by delegating authority hierarchically (Root -> TLD -> Authoritative) and caching results globally using Time-To-Live (**TTL**).

---

## 3. Intuition & Analogy
DNS resolution is like finding an office in a massive global corporation without a master phonebook:
- **Recursive Query (Client -> Resolver):** You ask your company's receptionist (`8.8.8.8`), "Get me the phone number for `api.example.com` and don't come back until you have the final answer."
- **Iterative Queries (Resolver -> Hierarchy):** The receptionist calls the **Root** directory ("Who handles `.com`?"), then calls the **`.com` TLD** directory ("Who handles `example.com`?"), then calls **`example.com`'s Authoritative** desk ("What is `api.example.com`?"), caches the answer for `TTL` seconds, and hands it to you.

---

## 4. How It Works

### Recursive vs Iterative Resolution Flow
```mermaid
sequenceDiagram
    participant Client as Stub Resolver (OS/Browser)
    participant Rec as Recursive Resolver (ISP / 1.1.1.1)
    participant Root as Root Server (.)
    participant TLD as TLD Server (.com)
    participant Auth as Authoritative NS (example.com)

    Client->>Rec: 1. Recursive Query: api.example.com (A)?
    Note over Rec: Cache miss! Starts iterative walk:
    Rec->>Root: 2. Iterative: api.example.com?
    Root-->>Rec: Referral to .com TLD NS
    Rec->>TLD: 3. Iterative: api.example.com?
    TLD-->>Rec: Referral to example.com Authoritative NS
    Rec->>Auth: 4. Iterative: api.example.com?
    Auth-->>Rec: Answer: 93.184.216.34 (TTL=300s)
    Note over Rec: Caches record for 300s
    Rec-->>Client: 5. Final Answer: 93.184.216.34
```

### Common DNS Resource Records (RRs)

| Record | Meaning | Example |
| :--- | :--- | :--- |
| **`A`** | Maps hostname to 32-bit **IPv4** address | `example.com -> 93.184.216.34` |
| **`AAAA`** | Maps hostname to 128-bit **IPv6** address | `example.com -> 2606:2800:220:1:...` |
| **`CNAME`** | Canonical Name (alias pointing to another domain) | `www.example.com -> example.com` |
| **`MX`** | Mail Exchanger (with priority number; lower = higher priority) | `10 mail1.example.com` |
| **`NS`** | Authoritative Name Server for a zone | `ns1.cloudflare.com` |
| **`TXT`** | Arbitrary text (SPF, DKIM, domain ownership verification) | `"v=spf1 include:_spf.google.com ~all"` |
| **`PTR`** | Pointer record for reverse DNS (IP -> hostname) | `34.216.184.93.in-addr.arpa` |
| **`SOA`** | Start of Authority (zone admin, serial, refresh/retry timers) | `ns1.example.com hostmaster...` |
| **`SRV` / `HTTPS`** | Service location (port/priority) & modern HTTP/3/ECH hints | `_sip._tcp.example.com` |

### Encrypted DNS & Security Extensions
- **Plain DNS (UDP/53):** Unencrypted and unauthenticated—ISPs can see every domain queried, and responses can be spoofed.
- **DoT (DNS over TLS, port 853):** Wraps DNS in TLS on a dedicated port.
- **DoH (DNS over HTTPS, port 443):** Tunnels DNS inside HTTPS requests, blending in with normal web traffic.
- **DNSSEC:** Digitally signs DNS records (`RRSIG`, `DNSKEY`) so resolvers can verify responses weren't forged (provides **integrity/authenticity**, *not* encryption).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Stub Resolver** | Lightweight OS/browser DNS client that delegates full resolution to a recursive resolver. |
| **Recursive Resolver** | DNS server (ISP, `1.1.1.1`, `8.8.8.8`) that performs the full hierarchy walk on behalf of the client and caches results. |
| **Authoritative Name Server** | The source-of-truth server holding the actual DNS zone records for a domain. |
| **Root Name Servers** | 13 logical clusters (`a.root-servers.net`–`m.root-servers.net`, anycasted globally) at the apex `.` of the DNS tree. |
| **TTL (Time-To-Live)** | Duration (in seconds) a resolver may cache a DNS record before querying the authoritative server again. |
| **Anycast** | Routing technique where multiple geographically distributed servers share one IP, routing clients to the nearest node. |

---

## 6. Worked Example / Numerical

**Scenario:** A user visits `www.shop.com` with cold caches everywhere. Suppose `www.shop.com` is a `CNAME` to `cdn.provider.net`, and the `A` record has `TTL = 300s`:
- Client -> Recursive Resolver RTT: `10 ms`
- Resolver -> Root RTT: `20 ms`
- Resolver -> `.com` TLD RTT: `25 ms`
- Resolver -> `shop.com` Auth NS RTT: `30 ms`
- Resolver -> `.net` TLD RTT: `25 ms`
- Resolver -> `provider.net` Auth NS RTT: `30 ms`
1. **Cold-cache resolution:** `10` (to resolver) + `20` (Root) + `25` (`.com`) + `30` (`shop.com` returns `CNAME cdn.provider.net`) + `25` (`.net`) + `30` (`provider.net` returns `A`) = **`140 ms`**.
2. **Warm-cache resolution (within 300s):** Client -> Recursive Resolver = **`10 ms`** (or `0 ms` if OS/browser cache hits).

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Long TTL (e.g., 86400s = 24h) vs Short TTL (e.g., 60s):** Long TTL reduces DNS query load and latency, *but* slows down emergency failover if an origin IP dies. Short TTL enables fast failover/load-balancing, *but* increases query volume and cold-lookup latency.
- **CNAME Convenience vs Apex Rule:** `CNAME` lets you point `www` to a CDN without managing IPs, *but* RFC 1034 forbids placing a `CNAME` at the **zone apex** (`example.com`) because it conflicts with mandatory `NS` and `SOA` records (CDNs work around this with `ALIAS`/`ANAME` flattening).
- **UDP/53 vs TCP/53:** UDP avoids the 1-RTT TCP handshake for tiny queries, *but* is susceptible to source-IP spoofing and amplification if misconfigured.

---

## 8. Comparison Table

| Protocol / Extension | Port | Encrypts DNS? | Authenticates Data? | Primary Purpose |
| :--- | :---: | :---: | :---: | :--- |
| **Plain DNS** | UDP/TCP 53 | No | No | Classic fast resolution |
| **DoT (DNS over TLS)** | TCP 853 | **Yes** | Server cert only | Encrypts client-to-resolver hop |
| **DoH (DNS over HTTPS)** | TCP 443 | **Yes** | Server cert only | Encrypts DNS inside HTTPS |
| **DNSSEC** | UDP/TCP 53 | **No** | **Yes** (signatures) | Prevents cache poisoning / forged records |

---

## 9. Real-World Usage
- **Global Server Load Balancing (GSLB) & CDNs:** Authoritative DNS servers inspect the client/resolver IP (EDNS Client Subnet) and return the IP of the nearest healthy edge PoP.
- **Zero-Downtime Migrations:** Before changing servers, engineers lower DNS `TTL` from `3600s` to `60s` a day in advance, switch the `A` record, verify traffic shifts within 60s, and then raise `TTL` back.
- **Email Deliverability & Anti-Spoofing:** `MX` records route mail, while `TXT` records store `SPF`, `DKIM`, and `DMARC` policies.

---

## 10. Common Misconceptions
- **"There are only 13 physical root DNS servers in the world."** False. There are 13 logical root *IP addresses/identities* (`A` through `M`), but each is replicated across hundreds of physical servers worldwide using **Anycast**.
- **"DNS only uses UDP."** False. DNS uses TCP port 53 for zone transfers (`AXFR`), DNSSEC responses exceeding UDP/EDNS limits, and DoT/DoH.
- **"DNSSEC encrypts DNS queries."** False. DNSSEC provides cryptographic *authenticity and integrity* via signatures, but queries and answers remain in cleartext unless paired with DoT or DoH.
- **"Setting `TTL = 0` forces every client to refresh immediately."** False. Some ISPs and stub resolvers ignore `TTL = 0` or enforce minimum cache floors (e.g., 30–60s).

---

## 11. Quick Revision
- **RFC 1034/1035** define DNS: hierarchical (`Root -> TLD -> Authoritative`), distributed, and cached via **TTL**.
- **Recursive query:** Client asks resolver to do all the work; **Iterative query:** Resolver walks the hierarchy step by step via referrals.
- **Key records:** `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX` (mail), `NS` (nameserver), `TXT` (SPF/DKIM/verification), `PTR` (reverse IP->name), `SOA` (zone authority).
- **Zone Apex Rule:** Cannot use `CNAME` at the root domain (`example.com`) because it conflicts with `NS`/`SOA`.
- **UDP 53** for standard queries; **TCP 53** for large payloads/zone transfers; **DoT (853)** & **DoH (443)** encrypt; **DNSSEC** signs.
- **1-Minute Spoken Interview Answer:** "DNS, defined in RFC 1034 and 1035, is the internet's hierarchical distributed directory that maps domain names to IP addresses and metadata. When you type a URL, your OS stub resolver sends a recursive query to a recursive resolver. On a cache miss, the resolver performs iterative queries—first asking a Root server for the TLD, then the TLD for the domain's Authoritative Name Server, and finally the Authoritative server for the A or AAAA record, caching the result for its TTL. Key records include A, AAAA, CNAME, MX, NS, TXT, and PTR. Standard DNS runs over UDP port 53, falling back to TCP 53 for large payloads or zone transfers. Because plain DNS is unencrypted and unauthenticated, DNSSEC adds cryptographic signatures to prevent spoofing, while DoT and DoH encrypt the client-to-resolver lookup."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain the difference between a recursive DNS query and an iterative DNS query.</summary>

- **Concise Answer (2–5 sentences):** In a **recursive query** (client to recursive resolver), the client demands the final answer—the resolver must do whatever work is needed to return the IP or an error. In an **iterative query** (resolver to Root/TLD/Authoritative servers), the queried server replies with the best information it has, which is usually a referral to the next name server down the hierarchy.
- **Go Deeper:** Root and TLD servers refuse recursive queries from the public because doing so would overwhelm them; they only answer iteratively.
- **Likely Follow-Up:** What is a stub resolver? (The minimal DNS client built into your OS that forwards recursive queries to a configured resolver.)
- **Common Trap:** Mixing up which hop is recursive and which hops are iterative.
</details>

<details>
<summary>2. [Basic] When does DNS use TCP instead of UDP?</summary>

- **Concise Answer (2–5 sentences):** DNS uses UDP port 53 by default because a single request/response fits in one packet without a 3-way handshake. It switches to TCP port 53 when the response exceeds the UDP size limit (historically 512 bytes, or EDNS0 limit—indicated by the `TC` truncated bit), for zone transfers (`AXFR`/`IXFR`) between servers, and for encrypted DNS (DoT/DoH).
- **Go Deeper:** DNSSEC signatures significantly increase response sizes, making TCP fallback more common when DNSSEC is enabled.
- **Likely Follow-Up:** Why didn't DNS just use TCP from the start? (Adding 1 RTT for TCP handshake to every tiny lookup would double DNS latency.)
- **Common Trap:** Saying DNS *only* uses UDP.
</details>

<details>
<summary>3. [Basic] What is the difference between an `A` record, an `AAAA` record, and a `CNAME` record?</summary>

- **Concise Answer (2–5 sentences):** An `A` record maps a hostname to a 32-bit IPv4 address, while an `AAAA` record maps a hostname to a 128-bit IPv6 address. A `CNAME` (Canonical Name) maps a hostname to *another domain name* rather than an IP address, requiring a second resolution step to get the final IP.
- **Go Deeper:** `CNAME` is useful when pointing `www.example.com` to a cloud provider or CDN endpoint whose underlying IP addresses change frequently.
- **Likely Follow-Up:** Can a domain have both a `CNAME` and an `MX` record on the same hostname? (No—RFC 1034 forbids a `CNAME` from coexisting with any other record type on the same name.)
- **Common Trap:** Putting a `CNAME` at the zone apex (`example.com`), which breaks `NS` and `SOA` records.
</details>

<details>
<summary>4. [Intermediate] How do you perform a zero-downtime server IP migration using DNS TTL?</summary>

- **Concise Answer (2–5 sentences):** At least one full old-TTL period *before* the migration, lower the `A` record's TTL from a high value (e.g., `3600s`) down to a low value (e.g., `60s`). Wait for old caches to expire, then update the `A` record to the new IP; clients will pick up the new IP within ~60 seconds. Once verified, raise the TTL back up.
- **Go Deeper:** Keep both old and new servers running in parallel during the transition window, because some clients/ISPs may cache slightly longer than the TTL.
- **Likely Follow-Up:** Why not leave TTL at `1s` all the time? (It increases DNS query traffic, adds resolution latency on cache misses, and makes you vulnerable if your DNS provider has a brief outage.)
- **Common Trap:** Changing the TTL and the IP at the exact same moment (resolvers still hold the *old* TTL until it expires).
</details>

<details>
<summary>5. [Intermediate] What is the difference between DNSSEC and DoH/DoT?</summary>

- **Concise Answer (2–5 sentences):** **DoH (DNS over HTTPS)** and **DoT (DNS over TLS)** encrypt the transport channel between the client and the recursive resolver so eavesdroppers cannot see which domains you look up. **DNSSEC** cryptographically signs DNS records at the authoritative server so resolvers can verify the answer wasn't tampered with or spoofed—it provides integrity/authenticity, not confidentiality.
- **Go Deeper:** In practice, you want both: DoH/DoT protects user privacy on the last mile, while DNSSEC prevents cache poisoning between resolvers and authoritative servers.
- **Likely Follow-Up:** Which port does DoT use vs DoH? (DoT uses TCP 853; DoH uses TCP 443.)
- **Common Trap:** Claiming DNSSEC encrypts DNS traffic.
</details>

<details>
<summary>6. [Intermediate] What is DNS Cache Poisoning conceptually, and how is it defended against?</summary>

- **Concise Answer (2–5 sentences):** DNS cache poisoning occurs when an attacker tricks a recursive resolver into caching a forged IP address for a legitimate domain (e.g., by racing spoofed UDP responses before the real authoritative server replies). Defenses include **source-port randomization** (16-bit port + 16-bit Transaction ID = 32 bits of entropy), **DNSSEC** cryptographic validation, and TCP fallback.
- **Go Deeper:** Historically (the 2008 Kaminsky attack), predictable source ports allowed attackers to guess the 16-bit Transaction ID in seconds.
- **Likely Follow-Up:** What is `0x20` encoding in DNS? (Randomizing uppercase/lowercase letters in the query name to add extra entropy against spoofing.)
- **Common Trap:** Assuming changing your local `/etc/hosts` file fixes cache poisoning on an ISP resolver.
</details>

<details>
<summary>7. [Advanced] Why are there 13 Root DNS server addresses, and how do they handle global traffic?</summary>

- **Concise Answer (2–5 sentences):** There are 13 root server *identities* (`A` through `M`) because historically all 13 root NS records and their glue IPv4 addresses had to fit inside a single 512-byte unfragmented DNS UDP packet. They handle global internet traffic without melting down because each of the 13 IPs is **Anycasted** across hundreds of physical servers worldwide, and TLD referrals are heavily cached by recursive resolvers.
- **Go Deeper:** With IPv6 and EDNS0, the 512-byte constraint is less rigid, but the 13 root identities remain entrenched in root hints files.
- **Likely Follow-Up:** What is a "glue record"? (An `A`/`AAAA` record included in a referral response to break a circular dependency when the authoritative nameserver lives inside the domain it serves, like `ns1.example.com` for `example.com`.)
- **Common Trap:** Believing there are literally only 13 physical machines serving the entire world's root DNS.
</details>

<details>
<summary>8. [Advanced] How does DNS-based load balancing (GSLB) work, and what are its limitations?</summary>

- **Concise Answer (2–5 sentences):** Global Server Load Balancing (GSLB) configures the authoritative DNS server to return different IP addresses based on client geolocation (using EDNS Client Subnet), server health checks, or weighted round-robin. Its main limitation is **TTL caching**: if a backend region fails, clients behind resolvers with cached records will keep hitting the dead IP until the TTL expires.
- **Go Deeper:** Additionally, if a user uses a centralized public resolver without EDNS Client Subnet, DNS sees the *resolver's* IP rather than the user's IP, potentially routing the user to a suboptimal region.
- **Likely Follow-Up:** How do CDNs achieve instant failover despite DNS TTL? (By using **BGP Anycast** at the network layer so the same IP routes to the next-nearest healthy PoP automatically.)
- **Common Trap:** Treating DNS round-robin as a replacement for an L4/L7 health-checking load balancer.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** Your browser cache and OS cache are empty. Your ISP recursive resolver already caches `.com` TLD NS (`TTL=172800s`), but does **not** cache `api.myapp.com`. Trace the exact packets exchanged and count the total round trips to resolve `api.myapp.com` (`A`).
   - **Solution:**
     1. Client -> Recursive Resolver: `api.myapp.com A?` (1/2 RTT)
     2. Resolver -> `.com` TLD (skips Root because `.com` is cached!): `api.myapp.com A?` -> Referral to `ns1.myapp.com` (1 RTT)
     3. Resolver -> `ns1.myapp.com`: `api.myapp.com A?` -> Answer `203.0.113.10` (1 RTT)
     4. Resolver -> Client: `203.0.113.10` (completes Client->Resolver RTT)
     - **Total:** **3 RTT** (Client->Resolver + Resolver->TLD + Resolver->Authoritative).

2. **Problem:** A startup wants `myapp.com` (the apex domain) to point to a cloud load balancer whose hostname is `lb-123.cloud.net` (whose IP changes dynamically). Why can't they create a standard `CNAME` at `myapp.com`, and what are two valid solutions?
   - **Solution:**
     - **Why:** RFC 1034 forbids a `CNAME` record from coexisting with other records (`SOA`, `NS`) at the same name, and the zone apex `myapp.com` *must* have `SOA` and `NS` records.
     - **Solutions:** (1) Use a DNS provider's **ALIAS / ANAME / CNAME Flattening** feature, which resolves `lb-123.cloud.net` dynamically and serves an `A`/`AAAA` record at the apex; or (2) Redirect `myapp.com` (via an `A` record to a redirector/Anycast IP) to `www.myapp.com`, where a standard `CNAME` is valid.

---

## 14. Further Reading
- [RFC 1034: Domain Names — Concepts and Facilities (IETF)](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035: Domain Names — Implementation and Specification (IETF)](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 8484: DNS Queries over HTTPS (DoH) (IETF)](https://www.rfc-editor.org/rfc/rfc8484)

---
**Navigation:** [Previous: HTTPS and the TLS Handshake](./02-https-and-tls-handshake.md) | [Module Index](./README.md) | [Next: Email Protocols (SMTP, IMAP, POP3)](./04-email-protocols.md)
