# Module 02: Network Layer (`02-network-layer/`)

> **Scope:** IPv4 addressing and CIDR, fixed/VLSM subnetting numericals, RFC 1918 private addresses and NAT (explicitly noting NAT is not a security feature), IPv4 header and fragmentation numericals, ICMP/`ping`/`traceroute`, routing fundamentals (RIB/FIB/LPM/AD), Distance Vector vs. Link State, RIP/OSPF/BGP-4 (RFC 4271), IPv6, DHCP (DORA), and IP multicast.

## Contents
| # | Topic | Level | Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | [IPv4 Addressing and CIDR](./00-ipv4-addressing-and-cidr.md) | Beginner | Core | Complete |
| 01 | [Subnetting and VLSM](./01-subnetting-and-vlsm.md) | Intermediate | Core | Complete |
| 02 | [NAT and Private Addresses](./02-nat-and-private-addresses.md) | Intermediate | Core | Complete |
| 03 | [IP Header and Fragmentation](./03-ip-header-and-fragmentation.md) | Intermediate | Core | Complete |
| 04 | [ICMP, Ping, and Traceroute](./04-icmp-ping-and-traceroute.md) | Beginner | Core | Complete |
| 05 | [Routing Fundamentals](./05-routing-fundamentals.md) | Intermediate | Core | Complete |
| 06 | [Distance Vector vs Link State](./06-distance-vector-vs-link-state.md) | Intermediate | Core | Complete |
| 07 | [RIP, OSPF, and BGP](./07-rip-ospf-bgp.md) | Intermediate | Core | Complete |
| 08 | [IPv6](./08-ipv6.md) | Intermediate | Core | Complete |
| 09 | [DHCP](./09-dhcp.md) | Beginner | Core | Complete |
| 10 | [Multicast Overview](./10-multicast-overview.md) | Intermediate | Common | Complete |

## Learning Outcomes
- Perform binary/CIDR math, route aggregation, and non-overlapping VLSM allocations from memory.
- Explain why NAT/PAT conserves IPv4 addresses without acting as a security boundary.
- Compute IPv4 fragmentation sizes, `MF` flags, and 8-byte `Fragment Offset` values.
- Trace hop-by-hop packet forwarding (LPM, AD, metric, L2 MAC rewrites, TTL) and diagnose paths with `ping`/`traceroute`.
- Contrast Distance Vector (Bellman-Ford), Link State (Dijkstra SPF / OSPF), and Path Vector (BGP-4 RFC 4271).
- Compress/expand IPv6 addresses and explain SLAAC, NDP, DHCP DORA, and multicast trees.

## Prerequisites
- [Module 01: Physical and Data Link](../01-physical-and-data-link/README.md) (MAC addressing, Ethernet frames, ARP)

## Next Module
- [Module 03: Transport Layer](../03-transport-layer/README.md)
