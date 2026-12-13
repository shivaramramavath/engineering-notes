# Sniffing, Spoofing, and Man-in-the-Middle (MitM)

> **Summary:** Packet sniffing passively captures network traffic, spoofing forges source identities (MAC, IP, or ARP), and Man-in-the-Middle (MitM) intercepts or alters communications between two parties who believe they are talking directly.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [Module 00: Foundations](../00-foundations/README.md), [Module 01: Cryptography](../01-cryptography/README.md) |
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
- **Packet Sniffing:** Capturing and inspecting frames or packets traversing a network segment. Sniffing is **passive** when an interface in promiscuous or monitor mode merely records traffic without modifying it, and is legitimate when used by network engineers for diagnostics.
- **Spoofing:** Forging protocol identifiers—such as a source MAC address, source IP address, or Address Resolution Protocol (ARP) binding—to impersonate another host or bypass naive trust controls.
- **Man-in-the-Middle (MitM):** An **active** interception position in which an attacker sits logically or physically on the communication path between a client and server, relaying, reading, or modifying messages while each endpoint believes it is communicating directly with the other.

---

## 2. Why It Exists
Early internet and LAN protocols (Ethernet, ARP, IPv4, HTTP, Telnet, FTP) were engineered in an era of small, trusted research networks. They prioritized simplicity and interoperability over cryptographic authentication:
- **ARP** has no built-in authentication—any host on a Layer 2 broadcast domain can send an unsolicited ARP reply claiming an IP-to-MAC mapping.
- **IPv4 headers** do not cryptographically bind a packet to its claimed source IP address.
- **Plaintext application protocols** transmit credentials and payloads without confidentiality or integrity protection, meaning anyone on-path can read or tamper with them.

Understanding these weaknesses explains why modern networks layer **link-layer protections** (DAI, port security) with **end-to-end cryptographic transport** (TLS 1.3 per RFC 8446).

---

## 3. Intuition & Analogy
Imagine two people passing handwritten postcards through a mailroom:
- **Sniffing:** A mailroom clerk reads every postcard as it passes by without changing a word. If the postcard is written in plain English (HTTP), the clerk learns everything.
- **Spoofing:** Someone writes a postcard with your neighbor's return address on it. The recipient cannot tell from the envelope alone who actually dropped it in the box.
- **MitM:** A rogue clerk intercepts your postcard to the bank, opens it, changes the destination account number, puts it in a new envelope, and forwards it—while doing the same in reverse. Only **tamper-evident, authenticated, sealed envelopes** (TLS with certificate validation) stop the clerk from reading or altering the message undetected.

---

## 4. How It Works
```mermaid
sequenceDiagram
    participant C as Client
    participant M as "On-Path Adversary (MitM)"
    participant S as Server

    Note over C,S: Without End-to-End Authentication (e.g., ARP Spoofing + Plaintext)
    M->>C: "Spoofed ARP: Gateway IP is at Attacker MAC"
    M->>S: "Spoofed ARP: Client IP is at Attacker MAC"
    C->>M: Packet intended for Gateway
    M->>S: Relayed / Inspected / Altered Packet
    S->>M: Response intended for Client
    M->>C: Relayed Response

    Note over C,S: With TLS 1.3 (RFC 8446) + HSTS
    C->>S: TLS ClientHello
    S->>C: "Certificate (signed by trusted CA) + Signed Key Share"
    Note over C: "Client verifies CA chain & hostname; MitM cannot forge signature"
```

1. **Passive Sniffing:** On shared media (legacy hubs or unencrypted Wi-Fi) or via a configured switch SPAN/mirror port, a NIC in promiscuous mode captures frames not addressed to its own MAC.
2. **ARP Spoofing (Layer 2):** On a switched LAN, switches isolate unicast traffic by MAC table. An attacker can send forged ARP replies associating the default gateway's IP with the attacker's MAC (and vice versa), redirecting LAN traffic through the attacker's host before forwarding it.
3. **Defence in Depth:**
   - **Layer 2:** **DHCP Snooping** builds a trusted IP-to-MAC binding table; **Dynamic ARP Inspection (DAI)** drops ARP packets that contradict that table; **802.1X** authenticates devices before granting switch port access.
   - **Layer 3:** **Unicast Reverse Path Forwarding (uRPF)** and **BCP 38** egress filtering drop packets with spoofed source IPs that could not legitimately originate from the ingress interface.
   - **Layer 4/7:** **TLS 1.3 (RFC 8446)** authenticates the server via X.509 certificates and encrypts the session with forward-secret ephemeral keys; **HSTS** prevents protocol-downgrade attempts from HTTPS to HTTP.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Promiscuous Mode** | NIC configuration allowing all frames on the wire segment to be passed to the OS kernel regardless of destination MAC. |
| **Monitor Mode** | Wireless NIC mode capturing all 802.11 frames on a channel without associating to an access point. |
| **ARP Cache Poisoning** | Corrupting a host's ARP table with forged IP-to-MAC mappings on a local broadcast domain. |
| **IP Spoofing** | Setting a forged source IP address in an IP header to mask origin or trigger reflection attacks. |
| **Dynamic ARP Inspection (DAI)** | Switch security feature that validates ARP packets against a trusted DHCP snooping binding database. |
| **BCP 38 / uRPF** | Ingress/egress source-address validation techniques that reject packets with spoofed source IPs. |
| **HSTS** | HTTP Strict Transport Security; instructs browsers to connect strictly over HTTPS and reject certificate bypasses. |

---

## 6. Worked Example / Numerical
**Scenario:** Assessing exposure on a 250-host corporate VLAN during an internal network audit.
- Suppose a segment carries **12,000 packets/sec** at an average frame size of **800 bytes** (`6,400 bits`).
- Total segment throughput:
  `12,000 * 6,400 bits/sec = 76,800,000 bps = 76.8 Mbps`.
- If **85%** of flows use TLS 1.3 (`65.28 Mbps`) and **15%** are legacy plaintext internal protocols (`11.52 Mbps`), a passive tap sees **all 76.8 Mbps** of metadata (IPs, ports, TLS SNI if unencrypted, packet sizes/timing), while **11.52 Mbps** exposes full payload contents.
- **Mitigation Impact:** Migrating the remaining 15% to TLS 1.3/SSH reduces exposed plaintext payload from `11.52 Mbps` to `0 Mbps`, while enabling **DAI + DHCP Snooping** on access switches blocks unauthorized Layer 2 traffic redirection across all 250 hosts.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Passive Sniffing (Diagnostic vs. Risk):**
  - *Pros (when authorized):* Essential for troubleshooting latency, packet loss, and protocol errors via SPAN/TAPs.
  - *Cons:* If traffic is unencrypted, unauthorized taps leak credentials and data silently without altering packet timing.
- **Layer 2 Defences (DAI / 802.1X):**
  - *Pros:* Stops ARP spoofing and rogue devices at the access switch edge.
  - *Cons:* Requires managed switches, careful handling of static-IP servers (manual ARP ACLs), and operational overhead for 802.1X supplicant/RADIUS management.
- **End-to-End Encryption (TLS 1.3):**
  - *Pros:* Protects confidentiality and integrity even on completely untrusted networks.
  - *Cons:* Reduces visibility for legacy network IDS unless organizations deploy controlled TLS inspection proxies (which themselves introduce key-management and privacy trade-offs).

---

## 8. Comparison Table

| Attack / Technique | OSI Layer | Active or Passive | Primary Target | Primary Defence |
| :--- | :---: | :---: | :--- | :--- |
| **Packet Sniffing** | Layer 2–7 | Passive | Unencrypted traffic on wire/air | TLS 1.3, SSH, IPsec, switched segmentation |
| **ARP Spoofing** | Layer 2 | Active | LAN hosts & default gateway | DHCP Snooping + DAI, static ARP for critical links |
| **IP Spoofing** | Layer 3 | Active | Source-based ACLs / reflection victims | BCP 38 egress filtering, uRPF, cryptographic auth |
| **Active MitM** | Layer 2–7 | Active | Unauthenticated sessions / weak TLS | TLS 1.3 + strict cert validation, HSTS, DNSSEC |

---

## 9. Real-World Usage
- **Enterprise Campus Networks:** Access switches enforce **802.1X**, **DHCP Snooping**, and **DAI** so a compromised laptop plugged into a wall jack cannot intercept neighbor traffic.
- **Public Wi-Fi & Zero Trust:** Modern browsers and OSes assume every local network is hostile; **HTTPS Everywhere / HSTS** and **TLS 1.3** ensure coffee-shop or airport Wi-Fi operators cannot read or alter web sessions.
- **ISP Backbone Filtering:** Tier-1/Tier-2 ISPs implement **BCP 38 / SAV (Source Address Validation)** to prevent customer networks from emitting spoofed-source DDoS traffic.

---

## 10. Common Misconceptions
- **"Switched networks completely prevent sniffing."** Switches isolate unicast frames by MAC table, stopping casual passive sniffing, *unless* an attacker uses ARP spoofing, MAC flooding (on misconfigured switches), or an authorized SPAN port.
- **"HTTPS only encrypts the password, not the rest of the page."** TLS encrypts the entire HTTP request and response (headers, cookies, URL path, body), leaving only IP/port and (unless Encrypted ClientHello is used) the SNI hostname visible.
- **"IP spoofing lets you easily receive the server's reply."** If you forge a source IP that routes elsewhere, the server's SYN-ACK goes to the forged IP, not you—unless you are already on-path (MitM) or using a reflection/amplification vector.

---

## 11. Quick Revision
- **Sniffing** is passive observation; **spoofing** is identity forgery; **MitM** is active on-path interception/modification.
- Switched Ethernet stops trivial passive sniffing, but **ARP spoofing** can still redirect LAN traffic without Layer 2 controls.
- Defend Layer 2 with **DHCP Snooping + Dynamic ARP Inspection (DAI) + 802.1X**.
- Defend Layer 3 against source spoofing with **BCP 38** and **uRPF**.
- Defend end-to-end transport with **TLS 1.3 (RFC 8446)**, strict certificate validation, and **HSTS**.
- **1-Minute Spoken Interview Answer:** "Sniffing is passively capturing packets on a network, spoofing is forging source identifiers like MAC, IP, or ARP bindings, and Man-in-the-Middle is actively sitting on-path to intercept or alter traffic between two endpoints. On a LAN, attackers historically used ARP spoofing to redirect traffic through their machine, while over the internet, IP spoofing is mainly used to mask origin in DoS reflection attacks because replies route to the forged IP. We defend against these in layers: at Layer 2 using DHCP snooping and Dynamic ARP Inspection on switches, at Layer 3 using BCP 38 and uRPF source validation, and end-to-end using TLS 1.3 with strict certificate validation and HSTS so even an on-path adversary cannot decrypt or tamper with traffic undetected."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between passive sniffing and an active MitM attack?</summary>

- **Concise Answer (2–5 sentences):** Passive sniffing only reads traffic already passing across a medium without altering packets or injecting traffic. An active MitM attack places the adversary on-path—often via spoofing or rogue infrastructure—and relays, modifies, or drops packets in transit.
- **Go Deeper:** Passive sniffing is harder to detect on the wire because it generates no anomalous frames, whereas active MitM often alters ARP tables, routing paths, latency, or TLS certificates.
- **Likely Follow-Up:** *Why does encryption defeat passive sniffing?* Because even if every bit is captured, an eavesdropper without the session keys only sees ciphertext.
- **Common Trap:** Claiming a switch makes sniffing impossible; misconfigured switches, SPAN ports, and ARP spoofing still expose traffic.
</details>

<details>
<summary>2. [Basic] Why does ARP spoofing work on a standard Ethernet LAN?</summary>

- **Concise Answer (2–5 sentences):** ARP (Address Resolution Protocol) is stateless and lacks cryptographic authentication. Hosts accept ARP replies even if they never sent a corresponding request (gratuitous ARP) and overwrite their local IP-to-MAC cache.
- **Go Deeper:** By sending forged ARP replies to both the victim host and the default gateway, an attacker tricks both into sending frames to the attacker's MAC address.
- **Likely Follow-Up:** *How do enterprise switches stop this?* By enabling DHCP Snooping and Dynamic ARP Inspection (DAI).
- **Common Trap:** Saying TLS stops ARP spoofing. TLS protects the *payload* from being read or tampered with, but it does not stop Layer 2 traffic redirection (denial of service is still possible).
</details>

<details>
<summary>3. [Intermediate] How do DHCP Snooping and Dynamic ARP Inspection (DAI) work together?</summary>

- **Concise Answer (2–5 sentences):** DHCP Snooping monitors DHCP traffic on untrusted switch ports and records legitimate IP-to-MAC-to-port leases in a trusted binding table. DAI then intercepts every ARP packet on untrusted ports and drops any packet whose sender IP/MAC pair does not match that binding table.
- **Go Deeper:** Ports facing legitimate DHCP servers are marked `trusted`, while user-facing ports are `untrusted`. Static-IP servers require explicit ARP ACLs so DAI does not drop their traffic.
- **Likely Follow-Up:** *What happens if an attacker plugs in a rogue DHCP server?* DHCP Snooping drops DHCP Offer/Ack messages arriving on untrusted ports.
- **Common Trap:** Enabling DAI without first enabling DHCP Snooping (or configuring static ARP ACLs), which causes DAI to drop valid ARP traffic.
</details>

<details>
<summary>4. [Intermediate] Can an attacker perform an interactive TCP session over IP spoofing from off-path?</summary>

- **Concise Answer (2–5 sentences):** Generally no, because the server's SYN-ACK (containing a randomized Initial Sequence Number) is routed to the *forged* source IP rather than the attacker. Without seeing that ISN, the attacker cannot complete the three-way handshake.
- **Go Deeper:** Off-path IP spoofing is therefore primarily used for stateless or UDP-based reflection/amplification DDoS attacks rather than interactive data exfiltration.
- **Likely Follow-Up:** *When could IP spoofing work for a full session?* Only if the attacker is already on-path (MitM) or the target uses predictable TCP sequence numbers (rare on modern OSes).
- **Common Trap:** Assuming IP spoofing gives the attacker two-way communication from anywhere on the internet.
</details>

<details>
<summary>5. [Intermediate] How does TLS 1.3 prevent a MitM attacker from reading or altering HTTPS traffic?</summary>

- **Concise Answer (2–5 sentences):** TLS 1.3 authenticates the server using an X.509 certificate signed by a trusted Certificate Authority (CA) and binds the handshake transcript with a digital signature. Ephemeral ECDHE key exchange ensures only the client and authentic server derive the symmetric session keys.
- **Go Deeper:** Because the attacker lacks the server's private key, they cannot sign the handshake for the genuine domain; substituting a self-signed or wrong-domain certificate triggers a browser trust error.
- **Likely Follow-Up:** *How do attackers try to bypass HTTPS anyway?* Via SSL stripping (downgrading `http://` links before TLS starts), which HSTS mitigates.
- **Common Trap:** Thinking TLS encryption alone (without certificate validation) stops MitM. Without verifying the certificate chain and hostname, a MitM simply terminates TLS with their own key.
</details>

<details>
<summary>6. [Intermediate] What is SSL stripping and how does HSTS mitigate it?</summary>

- **Concise Answer (2–5 sentences):** SSL stripping is a downgrade attack where an on-path adversary intercepts an initial plaintext HTTP request and proxies HTTPS to the server while serving plaintext HTTP back to the victim. HSTS (HTTP Strict Transport Security) instructs browsers to automatically upgrade all requests for a domain to HTTPS and refuse user click-through on certificate errors.
- **Go Deeper:** Because a first-time visitor might still hit `http://` before ever seeing an `HSTS` header, browsers ship an **HSTS Preload List** baked into the browser binary.
- **Likely Follow-Up:** *What is the operational risk of HSTS preloading?* If your TLS certificate expires or HTTPS breaks, users cannot bypass the warning to reach the site.
- **Common Trap:** Believing a `301 Redirect` from HTTP to HTTPS alone is enough; an active MitM intercepts that initial HTTP request before the redirect is ever received.
</details>

<details>
<summary>7. [Advanced] What is Unicast Reverse Path Forwarding (uRPF) and how does strict vs. loose mode differ?</summary>

- **Concise Answer (2–5 sentences):** uRPF is a router mechanism that checks whether the source IP of an incoming packet would be reachable via the interface it arrived on. Strict mode requires the exact ingress interface to match the best reverse route, whereas loose mode only requires the source IP to exist in the routing table.
- **Go Deeper:** Strict mode is ideal at customer access edges (single-homed) to enforce BCP 38 anti-spoofing, while loose mode avoids false drops on multi-homed BGP peers with asymmetric routing.
- **Likely Follow-Up:** *Why does asymmetric routing break strict uRPF?* Because inbound traffic from a peer may arrive on Interface A while the outbound route to that peer prefers Interface B.
- **Common Trap:** Enabling strict uRPF on multi-homed core routers, causing legitimate asymmetric traffic to be dropped.
</details>

<details>
<summary>8. [Advanced] How can an organization inspect encrypted TLS traffic legitimately without breaking security guarantees?</summary>

- **Concise Answer (2–5 sentences):** Enterprises sometimes deploy a forward TLS inspection proxy that terminates client TLS using an internal enterprise CA trusted by managed endpoints, inspects the decrypted traffic for malware/DLP, and initiates a second TLS session to the destination server.
- **Go Deeper:** This requires strict controls: the proxy must rigorously validate the upstream server's certificate (never silently accepting invalid certs), protect the internal CA private key in an HSM, and bypass inspection for sensitive categories (e.g., healthcare/banking) per policy.
- **Likely Follow-Up:** *What breaks when TLS inspection is enabled?* Applications using certificate pinning (e.g., some mobile/CLI tools) fail because they reject the enterprise proxy's CA.
- **Common Trap:** Configuring a TLS proxy to ignore upstream certificate errors, which exposes internal users to real external MitM attacks.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A company's internal web app is served over `http://intranet.corp` on a shared office VLAN. An auditor notes that users' session cookies are exposed. Identify two distinct attacks possible on this VLAN and propose a defence for each.
- **Solution:**
  1. *Passive Sniffing / ARP-based MitM:* An adversary on the VLAN can poison ARP caches to intercept plaintext HTTP and read session cookies. **Defence:** Enable TLS 1.3 on `intranet.corp` with `HttpOnly; Secure` cookie flags, and enable DHCP Snooping + DAI on access switches.
  2. *Protocol Downgrade:* If users type `intranet.corp` without `https://`, an on-path attacker could intercept the initial HTTP request. **Defence:** Enable HSTS (`Strict-Transport-Security: max-age=31536000; includeSubDomains`) and configure internal DNS/bookmarks to use `https://`.

**Problem 2:** An ISP notices customers' infected IoT devices are sending UDP packets with forged source IPs belonging to external networks. Which control at the ISP's customer-aggregation router stops this at the source?
- **Solution:** Implement **BCP 38** source address validation using **strict uRPF** (or explicit ingress ACLs matching the customer's assigned IP prefix) on the customer-facing router interface, dropping any packet whose source IP does not belong to that customer's allocated subnet.

---

## 14. Further Reading
- [IETF RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://datatracker.ietf.org/doc/html/rfc8446)
- [IETF BCP 38 (RFC 2827) — Network Ingress Filtering](https://datatracker.ietf.org/doc/html/rfc2827)
- [IETF RFC 6797 — HTTP Strict Transport Security (HSTS)](https://datatracker.ietf.org/doc/html/rfc6797)
- [MITRE ATT&CK T1557 — Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/)

---
**Navigation:** [Previous: —](./README.md) | [Module Index](./README.md) | [Next: Denial of Service (DoS) and Distributed DoS (DDoS)](./01-dos-and-ddos.md)
