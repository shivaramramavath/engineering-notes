# Module 05: Network Security (`05-network-security/`)

> **Scope:** Defensive and educational network security concepts—firewalls, IDS/IPS, WAFs, VPNs and IPsec, PKI and X.509 certificates, conceptual network attacks and defences (DDoS, ARP/DNS spoofing, MitM, BGP hijacking), Wi-Fi security (WPA2 vs WPA3), and Zero Trust Architecture (NIST SP 800-207).

## Contents

| # | Topic | Level | Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | [Firewalls, IDS & IPS](./00-firewalls-ids-ips.md) | Beginner / Intermediate | Editorial judgement: Core | Complete |
| 01 | [VPNs & IPsec Overview](./01-vpn-and-ipsec-overview.md) | Intermediate | Editorial judgement: Common | Complete |
| 02 | [PKI & Digital Certificates (X.509, CAs, Revocation)](./02-pki-and-certificates.md) | Intermediate | Editorial judgement: Core | Complete |
| 03 | [Common Network Attacks & Defences (Conceptual)](./03-common-network-attacks-and-defences.md) | Intermediate | Editorial judgement: Core | Complete |
| 04 | [Wi-Fi Security (WEP, WPA2 vs WPA3)](./04-wifi-security.md) | Beginner / Intermediate | Editorial judgement: Common | Complete |
| 05 | [Zero Trust Networking Overview](./05-zero-trust-overview.md) | Intermediate | Editorial judgement: Core | Complete |

## Learning Outcomes
- Distinguish stateless firewalls, stateful firewalls, inline IPS, out-of-band IDS, and Layer 7 WAFs.
- Explain IPsec (IKEv2, ESP vs AH, Tunnel vs Transport mode, NAT-T) and compare IPsec, WireGuard, and TLS VPNs.
- Trace the X.509 Chain of Trust (Root CA -> Intermediate CA -> Leaf), OCSP Stapling, ACME automation, and mTLS.
- Identify common network threats conceptually (SYN floods, UDP amplification, ARP spoofing, MitM, BGP hijacking) and map each to its defensive controls (SYN cookies, BCP 38, DAI, TLS 1.3 + HSTS, RPKI).
- Contrast WPA2-Personal vs WPA3-Personal (SAE, Forward Secrecy, mandatory PMF, OWE) and Enterprise 802.1X.
- Explain Zero Trust Architecture (NIST SP 800-207) principles: PEP/PDP, ZTNA, device posture, and micro-segmentation.

## Prerequisites
- [Module 02: Network Layer](../02-network-layer/README.md)
- [Module 03: Transport Layer](../03-transport-layer/README.md)
- [Module 04: Application Layer](../04-application-layer/README.md)

## Cross-Links
- Practical Nginx TLS & reverse-proxy hardening: [Nginx Notes](../../../04-devops/nginx/README.md)

---
**Next Module:** [Module 06: Modern Networking](../06-modern-networking/README.md)
