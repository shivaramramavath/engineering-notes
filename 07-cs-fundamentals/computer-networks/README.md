# Computer Networks (`computer-networks/`)

> **Scope:** OSI/TCP-IP layering, delays/CRC/ARQ/Ethernet, IPv4 CIDR/VLSM/BGP/OSPF/IPv6, TCP RFC 9293/UDP/QUIC RFC 9000, HTTP 1.1/2/3 (RFC 9110/9113/9114)/TLS 1.3 (RFC 8446)/DNS, network security, modern networking, end-to-end scenarios ("what happens when you type a URL"), 155+ interview Q&As, and cheatsheets.

## Modules
| # | Module | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-foundations`](./00-foundations/README.md) | Network types, topologies, OSI vs TCP/IP, encapsulation, circuit vs packet switching, delays/throughput numericals, devices | Complete |
| 01 | [`01-physical-and-data-link`](./01-physical-and-data-link/README.md) | Encoding/media, framing & CRC numericals, Hamming ECC, ARQ efficiency numericals, ALOHA/CSMA, Ethernet, VLAN/STP, ARP | Complete |
| 02 | [`02-network-layer`](./02-network-layer/README.md) | IPv4/CIDR, subnetting & VLSM numericals, NAT (not a security feature), IP header/fragmentation, ICMP, routing, RIP/OSPF/BGP, IPv6, DHCP, multicast | Complete |
| 03 | [`03-transport-layer`](./03-transport-layer/README.md) | Ports/sockets, UDP, TCP header (RFC 9293), handshake/teardown, flow control, congestion control, TIME_WAIT, TCP vs UDP, QUIC (RFC 9000) | Complete |
| 04 | [`04-application-layer`](./04-application-layer/README.md) | HTTP 1.1/2/3, methods/status/caching, HTTPS & TLS 1.3, DNS, email, SSH/FTP/Telnet, WebSockets/SSE, REST/gRPC/GraphQL, CDN/proxies, load balancers | Complete |
| 05 | [`05-network-security`](./05-network-security/README.md) | Firewalls/IDS/IPS, VPN & IPsec, PKI & certificates, common attacks & defences (conceptual), Wi-Fi security, Zero Trust | Complete |
| 06 | [`06-modern-networking`](./06-modern-networking/README.md) | Wi-Fi & cellular basics, SDN & NFV, cloud VPC concepts, IoT protocols | Complete |
| 07 | [`07-scenarios`](./07-scenarios/README.md) | What happens when you type a URL (3 depths), how a packet travels, troubleshooting connectivity, office network design | Complete |
| 08 | [`08-interview-bank`](./08-interview-bank/README.md) | 155+ graded CN interview Q&As, rapid-fire one-liners, and scenario/numerical sets | Complete |
| 09 | [`09-cheatsheets`](./09-cheatsheets/README.md) | Subnet tables, well-known ports, header fields, HTTP status codes, TCP flags/states, formulas | Complete |

**Cross-Link:** For hands-on Nginx/reverse-proxy config, see [Nginx](../../04-devops/nginx/README.md).
