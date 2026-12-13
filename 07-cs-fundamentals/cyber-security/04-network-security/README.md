# Module 04: Network Security (`04-network-security/`)

> **Scope:** Defensive and educational overview of network-layer and transport-layer threats alongside protocol and infrastructure countermeasures—covering packet sniffing, spoofing, Man-in-the-Middle (MitM), DoS/DDoS, DNS attacks, scanning/reconnaissance concepts, firewalls/IDS/IPS/SIEM, wireless security, and VPNs.

---

## Contents

| # | Topic | Level | Interview Importance | Status |
| :-: | :--- | :---: | :---: | :---: |
| 00 | [Sniffing, Spoofing, and Man-in-the-Middle (MitM)](./00-sniffing-spoofing-and-mitm.md) | Beginner–Intermediate | Editorial judgement: Core | Complete |
| 01 | [Denial of Service (DoS) and Distributed DoS (DDoS)](./01-dos-and-ddos.md) | Intermediate | Editorial judgement: Core | Complete |
| 02 | [DNS Attacks and Defences](./02-dns-attacks.md) | Intermediate | Editorial judgement: Core | Complete |
| 03 | [Scanning and Reconnaissance Concepts](./03-scanning-and-reconnaissance-concepts.md) | Beginner–Intermediate | Editorial judgement: Common | Complete |
| 04 | [Firewalls, IDS, IPS, and SIEM](./04-firewalls-ids-ips-and-siem.md) | Intermediate | Editorial judgement: Core | Complete |
| 05 | [Wireless Attacks Concepts and Defences](./05-wireless-attacks-concepts.md) | Intermediate | Editorial judgement: Common | Complete |
| 06 | [Virtual Private Networks (VPNs)](./06-vpns.md) | Intermediate | Editorial judgement: Core | Complete |

---

## Learning Outcomes
By completing this module, you will be able to:
1. Explain how passive sniffing, address spoofing (ARP/IP), and active MitM attacks operate conceptually and how TLS 1.3, DAI, DHCP snooping, and HSTS prevent them.
2. Distinguish volumetric, protocol-exhaustion, and application-layer DoS/DDoS attacks and design layered mitigations (SYN cookies, rate limiting, anycast scrubbing, WAF).
3. Describe DNS cache poisoning, amplification, and tunnelling conceptually and explain how DNSSEC, DoH/DoT, and Response Policy Zones (RPZ) defend against them.
4. Contrast passive OSINT with active port/service discovery conceptually and outline defensive visibility and attack-surface reduction.
5. Differentiate stateless/stateful/NGFW firewalls, signature vs. anomaly-based IDS/IPS, and SIEM correlation pipelines.
6. Compare WEP, WPA2, and WPA3 security models and explain defences against evil-twin and deauthentication threats.
7. Compare IPsec (IKEv2/ESP) and WireGuard/TLS VPN architectures, split vs. full tunnelling, and modern Zero Trust Network Access (ZTNA) trade-offs.

---

## Prerequisites
- [Module 00: Security Foundations](../00-foundations/README.md)
- [Module 01: Cryptography](../01-cryptography/README.md) (especially TLS, symmetric encryption, and PKI)
- Basic TCP/IP, ARP, DNS, and OSI/TCP-IP layering concepts

---

**Next Module:** [Module 05: Malware and Endpoint Security](../05-malware-and-endpoint/README.md)
