# DNS Attacks and Defences

> **Summary:** DNS attacks exploit the unauthenticated, hierarchical, and plaintext nature of classic DNS (RFC 1034/1035) to redirect traffic, amplify floods, or covertly exfiltrate data—and are mitigated by DNSSEC, DoH/DoT, RPZ, and resolver hardening.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Sniffing, Spoofing, and MitM](./00-sniffing-spoofing-and-mitm.md), [DoS and DDoS](./01-dos-and-ddos.md) |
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
DNS (Domain Name System, RFC 1034 / RFC 1035) translates human-readable domain names into IP addresses and other resource records. **DNS attacks** target either the integrity of name resolution, the availability of DNS infrastructure, or the trust placed in DNS traffic:
- **DNS Cache Poisoning (Spoofing):** Injecting forged resource records into a recursive resolver's cache so users querying a legitimate domain are directed to an attacker-controlled IP.
- **DNS Hijacking:** Taking unauthorized control of a domain's registrar account, authoritative nameserver, or local host/router DNS settings.
- **DNS Amplification:** Using open recursive resolvers with spoofed victim source IPs to turn tiny DNS queries into huge `ANY`/`TXT`/`DNSSEC` responses aimed at a victim.
- **DNS Tunnelling:** Encoding non-DNS data (command-and-control or exfiltrated data) inside DNS query subdomains and `TXT`/`CNAME` responses to bypass firewalls that permit port 53.

---

## 2. Why It Exists
Classic DNS was designed in the 1980s for speed and global caching over UDP port 53:
- **Plaintext UDP:** Queries and responses have no encryption or cryptographic origin authentication.
- **Small Transaction IDs:** Classic DNS uses a 16-bit Transaction ID (`65,536` values), which historically made off-path guessing feasible before source-port randomization (RFC 5452) and DNSSEC.
- **Permissive Egress:** Because nearly every application needs DNS, corporate firewalls almost always allow outbound DNS, making it an attractive covert channel if resolvers are not monitored.

---

## 3. Intuition & Analogy
Imagine a city directory service where anyone can call a receptionist (recursive resolver) to ask for a bank's street address:
- **Cache Poisoning:** Before the official city clerk calls back with the bank's real address, a fraudster yells the wrong address into the receptionist's ear, and the receptionist writes it in pencil on the whiteboard for the next hour (TTL).
- **DNSSEC:** The official city clerk attaches a **tamper-proof cryptographic seal** (digital signature) to every address card. Even if a fraudster yells faster, the receptionist rejects any card without a valid seal.
- **DoH / DoT:** You speak to the receptionist inside a soundproof encrypted booth so eavesdroppers on the street cannot hear which businesses you are looking up.

---

## 4. How It Works
```mermaid
flowchart TB
    C["Client Stub Resolver"] -->|"DoH (443) or DoT (853): Encrypted"| R["Recursive Resolver (RPZ + Rate Limiting)"]
    R -->|"Query + Random Source Port + 16-bit TXID"| A["Authoritative Nameserver (DNSSEC Signed)"]
    A -->|"Signed RRset + RRSIG"| R
    R -->|"Verify Chain of Trust (Root -> TLD -> Zone)"| V{"Signature Valid?"}
    V -->|"Yes"| C
    V -->|"No (SERVFAIL)"| D["Drop / Reject Forged Record"]
```

1. **Defending Integrity (DNSSEC — RFC 4033/4034/4035):** Authoritative zones sign record sets (`RRSIG`) using a Zone Signing Key (ZSK), which is verified by a Key Signing Key (KSK) anchored to a `DS` record in the parent zone, forming a chain of trust up to the DNS root. Note: DNSSEC provides **origin authentication and integrity**, *not* confidentiality.
2. **Defending Confidentiality (DoT & DoH):**
   - **DNS over TLS (DoT, RFC 7858):** Wraps DNS in TLS on TCP port `853`, visible as dedicated DNS traffic to network admins.
   - **DNS over HTTPS (DoH, RFC 8484):** Wraps DNS inside HTTPS on TCP port `443`, blending with web traffic (useful on hostile Wi-Fi, though harder for enterprise firewalls to inspect unless controlled).
3. **Defending Availability (Amplification):** Disable open recursion (`allow-recursion` restricted to internal clients), enable **Response Rate Limiting (RRL)** on authoritative servers, and enforce **BCP 38** upstream.
4. **Defending Against Tunnelling & Malware (RPZ & Protective DNS):** Enterprise resolvers use **Response Policy Zones (RPZ)** to sinkhole known malicious domains and flag high-entropy/unusually long subdomains (e.g., `a9f3c8...evil.example`) indicative of DNS tunnelling.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Recursive Resolver** | Server that queries root, TLD, and authoritative nameservers on behalf of a client and caches results. |
| **DNS Cache Poisoning** | Injecting forged DNS records into a resolver's cache before the legitimate authoritative reply arrives. |
| **DNSSEC** | DNS Security Extensions; adds cryptographic signatures (`RRSIG`, `DNSKEY`, `DS`) to verify record authenticity. |
| **DoT / DoH** | DNS over TLS (port 853) / DNS over HTTPS (port 443); encrypts stub-to-resolver DNS queries. |
| **Response Policy Zone (RPZ)** | Mechanism allowing recursive resolvers to block, redirect (sinkhole), or log queries to malicious domains. |
| **DNS Tunnelling** | Encapsulating arbitrary data within DNS query names and responses to bypass network controls. |
| **Open Resolver** | A recursive DNS server that answers queries from any internet IP, creating an amplification hazard. |

---

## 6. Worked Example / Numerical
**Scenario:** Why source-port randomization (RFC 5452) and DNSSEC matter against off-path cache poisoning.
- **Classic DNS (fixed port 53):** Only a 16-bit Transaction ID (`2^16 = 65,536` possibilities) had to be guessed during the brief window while the resolver waited for an authoritative reply.
- **With Source-Port Randomization:** The resolver also randomizes the 16-bit UDP source port (`~64,000` ephemeral ports), expanding the search space to `65,536 * 64,000 ≈ 4.19 * 10^9` (4.19 billion) combinations per query—dramatically raising the cost of blind guessing.
- **With DNSSEC:** Even an **on-path** attacker who sees the exact TXID and source port cannot forge a valid `RRSIG` without the authoritative zone's private signing key; the resolver returns `SERVFAIL` rather than caching the forged IP.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **DNSSEC:**
  - *Pros:* Cryptographically prevents cache poisoning and forged DNS responses even against on-path attackers.
  - *Cons:* Operational complexity (key rollovers can cause outages if misconfigured), larger UDP responses (increasing amplification potential unless RRL/TCP fallback is tuned), and **does not encrypt** queries.
- **DoH vs. DoT:**
  - *Pros:* Prevents local ISP/Wi-Fi snooping and tampering between client and recursive resolver.
  - *Cons:* Browser-enabled public DoH can bypass corporate **Protective DNS / RPZ** logging unless enterprises manage browser policies or block known public DoH endpoints.
- **Protective DNS / RPZ:**
  - *Pros:* Blocks malware C2 callbacks and phishing domains at the first step of almost every connection.
  - *Cons:* Does not stop malware that hardcodes raw IP addresses instead of domain names.

---

## 8. Comparison Table

| Protocol / Control | Protects Confidentiality? | Protects Integrity / Authenticity? | Primary Scope |
| :--- | :---: | :---: | :--- |
| **Plain DNS (UDP/53)** | No | No | Legacy baseline |
| **DNSSEC** | No | Yes (cryptographic signatures) | Authoritative -> Recursive Resolver |
| **DoT (TCP/853)** | Yes (TLS) | Transport integrity only | Client -> Recursive Resolver |
| **DoH (TCP/443)** | Yes (TLS/HTTPS) | Transport integrity only | Client -> Recursive Resolver |
| **RPZ / Protective DNS** | No | Policy enforcement (sinkholing) | Recursive Resolver filtering |

---

## 9. Real-World Usage
- **Public Resolvers (1.1.1.1, 8.8.8.8, 9.9.9.9):** Enforce DNSSEC validation, support both DoT and DoH, and (in the case of Quad9 `9.9.9.9`) integrate threat-intelligence RPZ feeds to block malicious domains.
- **Registrar Lock & MFA:** Organizations enable **Registry Lock** and hardware-key MFA on domain registrars to prevent **DNS hijacking** (where attackers log into the registrar and change `NS` records).
- **Enterprise Network Security:** Internal endpoints are forced to use internal recursive resolvers (blocking outbound port `53` directly from workstations) so SOC teams retain DNS query visibility for threat hunting.

---

## 10. Common Misconceptions
- **"DNSSEC encrypts DNS traffic."** False. DNSSEC signs records for integrity and authenticity; queries and responses remain plaintext unless wrapped in DoT or DoH.
- **"DoH replaces DNSSEC."** False. DoH only encrypts the hop between your device and the recursive resolver; it does not prove the recursive resolver's upstream data wasn't poisoned without DNSSEC.
- **"Blocking port 53 at the firewall stops all DNS."** Applications or browsers using DoH over port `443` can still resolve domains via external HTTPS endpoints unless explicitly governed by policy.

---

## 11. Quick Revision
- Classic DNS is plaintext and unauthenticated, enabling **cache poisoning**, **hijacking**, **amplification**, and **tunnelling**.
- **DNSSEC** provides cryptographic integrity/authenticity (chain of trust via `RRSIG`/`DNSKEY`/`DS`)—not confidentiality.
- **DoT (853)** and **DoH (443)** encrypt the client-to-resolver hop—not the upstream authoritative lookups.
- **Close open resolvers**, enable **Response Rate Limiting (RRL)**, and enforce **BCP 38** to stop DNS amplification.
- **Protective DNS (RPZ)** and **egress port-53 restrictions** detect tunnelling and block malware C2 domains early.
- **1-Minute Spoken Interview Answer:** "Classic DNS runs over unauthenticated, plaintext UDP port 53, which creates four major risks: cache poisoning, registrar or resolver hijacking, UDP amplification DDoS, and DNS tunnelling. We defend against these with complementary controls: DNSSEC cryptographically signs resource records to stop cache poisoning, though it doesn't encrypt traffic; DoT and DoH encrypt the client-to-resolver hop for privacy; disabling open recursion and enabling Response Rate Limiting prevents resolvers from being abused in amplification attacks; and enterprises use Protective DNS with RPZ sinkholing and registrar MFA to block malicious domains, detect high-entropy tunnelling queries, and prevent domain hijacking."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is DNS cache poisoning, and why is it dangerous even if HTTPS is used?</summary>

- **Concise Answer (2–5 sentences):** DNS cache poisoning injects a forged IP mapping into a recursive resolver's cache so all clients using that resolver are sent to an attacker-controlled server. Even though HTTPS prevents the attacker from impersonating a valid TLS certificate for the real domain, it still causes Denial of Service, breaks non-HTTPS services, or enables phishing on lookalike flows.
- **Go Deeper:** In addition, if an attacker also controls a misissued certificate or targets plaintext protocols (like SMTP without MTA-STS or internal HTTP), traffic interception succeeds.
- **Likely Follow-Up:** *What stops cache poisoning cryptographically?* DNSSEC validation on the recursive resolver.
- **Common Trap:** Saying DNSSEC encrypts the DNS lookup so attackers can't see it.
</details>

<details>
<summary>2. [Basic] What is the difference between DNSSEC and DoH/DoT?</summary>

- **Concise Answer (2–5 sentences):** DNSSEC provides cryptographic authenticity and integrity for DNS records from the authoritative nameserver using digital signatures (`RRSIG`), without encrypting the traffic. DoH and DoT encrypt the transport channel between the client and the recursive resolver using TLS, protecting privacy on the local network without authenticating the upstream DNS records themselves.
- **Go Deeper:** Using both together gives end-to-end integrity (DNSSEC) plus last-mile confidentiality (DoT/DoH).
- **Likely Follow-Up:** *Which port does DoT use vs. DoH?* DoT uses TCP `853`; DoH uses TCP `443`.
- **Common Trap:** Treating DoH and DNSSEC as interchangeable alternatives.
</details>

<details>
<summary>3. [Intermediate] How does DNS amplification work, and how do DNS administrators prevent their servers from being used?</summary>

- **Concise Answer (2–5 sentences):** Attackers send small DNS queries (such as `ANY` or DNSSEC-heavy queries) with the victim's IP spoofed as the source to open recursive resolvers, which reply with much larger responses to the victim. Administrators prevent abuse by disabling open recursion (answering recursive queries only for authorized clients), enabling Response Rate Limiting (RRL), and minimizing `ANY` responses.
- **Go Deeper:** RFC 5358 outlines how to prevent recursive nameservers from acting as reflectors, while RFC 8482 allows minimal responses to `ANY` queries.
- **Likely Follow-Up:** *Why is BCP 38 also needed?* Because stopping source IP spoofing at the attacker's ISP prevents the reflection step entirely.
- **Common Trap:** Thinking DNS amplification targets the DNS server itself; the open resolver is merely the *amplifier* used against a third-party victim.
</details>

<details>
<summary>4. [Intermediate] How does DNS tunnelling bypass traditional firewalls, and how can defenders detect it?</summary>

- **Concise Answer (2–5 sentences):** Because almost all networks allow outbound DNS resolution, DNS tunnelling encodes arbitrary payloads inside long, high-entropy subdomain labels (e.g., `<base32>.c2.example`) and receives data back in `TXT` or `CNAME` records. Defenders detect it by monitoring for unusually long domain labels, high Shannon entropy, spikes in `TXT`/`NULL` queries, and high unique-subdomain counts to a single parent domain.
- **Go Deeper:** Enforcing that internal clients only query internal recursive resolvers (blocking direct outbound port `53` and unmanaged DoH) ensures all DNS telemetry passes through centralized logging/RPZ.
- **Likely Follow-Up:** *Why is DNS tunnelling usually slow?* Because DNS labels are capped at 63 characters per label and 253 characters total, with high query overhead.
- **Common Trap:** Assuming a firewall rule allowing "UDP/53 outbound to any" is harmless because DNS is "just name lookups."
</details>

<details>
<summary>5. [Intermediate] What is DNS hijacking, and how do you protect a domain against it?</summary>

- **Concise Answer (2–5 sentences):** DNS hijacking occurs when an attacker gains unauthorized control of DNS settings—via compromised domain registrar credentials, hacked authoritative DNS panels, or rogue DHCP/router DNS settings—and points traffic to malicious servers. Defences include hardware-key MFA on registrar accounts, Registry Lock, least-privilege IAM, and monitoring for unexpected `NS`/`A`/`MX` changes.
- **Go Deeper:** If an attacker changes the `NS` records at the registrar, they can even obtain valid Let's Encrypt certificates via DNS-01 validation, defeating basic TLS checks.
- **Likely Follow-Up:** *How does CAA (Certification Authority Authorization) help?* A `CAA` DNS record restricts which CAs may issue certificates for your domain, though registrar-level hijacking can still alter `CAA` unless Registry Lock is enabled.
- **Common Trap:** Focusing only on server security while leaving the domain registrar protected by a weak password or SMS MFA.
</details>

<details>
<summary>6. [Intermediate] Why might an enterprise prefer DoT over uncoordinated DoH on corporate endpoints?</summary>

- **Concise Answer (2–5 sentences):** DoT uses dedicated port `853`, making it easy for network firewalls to route traffic to an approved enterprise resolver or audit usage, whereas browser-based DoH blends into port `443` HTTPS traffic and can bypass internal split-horizon DNS and RPZ security controls.
- **Go Deeper:** Enterprises can still use DoH safely by configuring managed browsers to point exclusively to the organization's internal/managed DoH resolver.
- **Likely Follow-Up:** *What breaks if an employee's browser bypasses internal DNS?* Access to internal intranet hostnames (`.corp`/private zones) and SOC visibility into malware DNS queries.
- **Common Trap:** Blocking all port 443 traffic (impossible) instead of managing endpoint browser policies and blocking known public DoH provider IPs/domains.
</details>

<details>
<summary>7. [Advanced] Explain the DNSSEC chain of trust from the root zone down to `app.example.com`.</summary>

- **Concise Answer (2–5 sentences):** The resolver starts with a pre-configured **Root Trust Anchor** (the root's KSK). The root zone signs `.com`'s `DS` (Delegation Signer) hash; `.com` signs `example.com`'s `DS` hash; and `example.com`'s `DNSKEY` verifies the `RRSIG` covering `app.example.com`'s `A`/`AAAA` record.
- **Go Deeper:** If any signature or `DS` hash fails validation—and the zone has a `DS` record—the validating resolver must return `SERVFAIL` rather than returning potentially forged data.
- **Likely Follow-Up:** *What happens if a zone forgets to update its parent `DS` record during a KSK rollover?* The entire domain goes dark (`SERVFAIL`) for all DNSSEC-validating resolvers worldwide.
- **Common Trap:** Confusing `DNSKEY` (public key in the child zone) with `DS` (hash of the child's KSK stored in the parent zone).
</details>

<details>
<summary>8. [Advanced] What is a DNS Subdomain Takeover (Dangling DNS), and how is it prevented?</summary>

- **Concise Answer (2–5 sentences):** A dangling DNS attack happens when a `CNAME` or `A` record points to an external cloud resource (like a SaaS app, S3 bucket, or PaaS endpoint) that was deprovisioned, allowing an attacker to claim that same cloud resource name and serve content under the victim's subdomain. Prevention requires removing DNS records *before* deprovisioning cloud resources and auditing DNS zones for `NXDOMAIN`/unclaimed targets.
- **Go Deeper:** Because the attacker controls a legitimate subdomain of the organization, cookies scoped to the parent domain or trusted origins in CORS policies may be exposed.
- **Likely Follow-Up:** *Why doesn't TLS stop this?* The attacker can legitimately obtain a TLS certificate for that subdomain via HTTP-01 validation since DNS points to their claimed cloud endpoint.
- **Common Trap:** Thinking deleting a cloud app automatically cleans up the DNS `CNAME` pointing to it.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A SOC notices a single workstation sending 15,000 DNS `TXT` queries per hour to unique 50-character random-looking subdomains of `updates-sync.example`. What is likely happening, and what are three immediate containment/remediation steps?
- **Solution:**
  - *Diagnosis:* Likely **DNS Tunnelling** (C2 channel or data exfiltration).
  - *Remediation:*
    1. Sinkhole/block `updates-sync.example` in the internal recursive resolver's **RPZ** (Response Policy Zone).
    2. Isolate the workstation via EDR to investigate the initiating process.
    3. Verify outbound firewall rules block direct port `53` from endpoints (forcing all DNS through the monitored internal resolver).

**Problem 2:** An organization enables DNSSEC on `example.org`, but users on public Wi-Fi still worry their ISP can log which domains they visit. Why, and what fixes this?
- **Solution:** DNSSEC only provides *integrity/authentication*, not encryption—queries remain plaintext on the wire. Enabling **DoT (port 853)** or **DoH (port 443)** between the client stub resolver and a trusted recursive resolver encrypts the queries in transit.

---

## 14. Further Reading
- [IETF RFC 1035 — Domain Names: Implementation and Specification](https://datatracker.ietf.org/doc/html/rfc1035)
- [IETF RFC 4033 — DNS Security Introduction and Requirements (DNSSEC)](https://datatracker.ietf.org/doc/html/rfc4033)
- [IETF RFC 8484 — DNS Queries over HTTPS (DoH)](https://datatracker.ietf.org/doc/html/rfc8484)
- [CISA — Protective DNS (PDNS) Overview](https://www.cisa.gov/protective-dns)

---
**Navigation:** [Previous: Denial of Service (DoS) and Distributed DoS (DDoS)](./01-dos-and-ddos.md) | [Module Index](./README.md) | [Next: Scanning and Reconnaissance Concepts](./03-scanning-and-reconnaissance-concepts.md)
