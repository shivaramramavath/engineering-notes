# Module 06: Modern Networking

> **Scope:** Wireless access (Wi-Fi 802.11 CSMA/CA & 4G/5G cellular), Software-Defined Networking (SDN) & Network Functions Virtualization (NFV), cloud VPC architecture, and lightweight IoT protocols (MQTT & CoAP).

## Contents
| # | Topic | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [Wi-Fi and Cellular Basics](./00-wifi-and-cellular-basics.md) | CSMA/CA, hidden node, OFDMA, 4G/5G RAN & 5GC, handover | Complete |
| 01 | [SDN and NFV Overview](./01-sdn-and-nfv-overview.md) | Control/data plane separation, North/South APIs, VNFs/CNFs, SD-WAN | Complete |
| 02 | [Cloud Networking and VPC Concepts](./02-cloud-networking-vpc-concepts.md) | Subnets, IGW/NAT, Security Groups vs. NACLs, Peering vs. Transit Gateway, PrivateLink | Complete |
| 03 | [IoT Protocols Overview](./03-iot-protocols-overview.md) | MQTT pub-sub & QoS 0/1/2, CoAP CON/NON over UDP, 6LoWPAN | Complete |

## Learning Outcomes
- Contrast contention-based wireless access (Wi-Fi CSMA/CA) with centrally scheduled cellular access (4G/5G OFDMA) and explain handover.
- Explain how SDN decouples control and forwarding planes, and how NFV virtualizes network appliances onto commodity servers.
- Design secure multi-tier cloud VPC topologies using public/private subnets, Security Groups, NACLs, NAT Gateways, Transit Gateways, and PrivateLink.
- Select between MQTT (TCP pub-sub) and CoAP (UDP REST) for constrained IoT deployments.

## Prerequisites
- [Module 01: Physical & Data Link](../01-physical-and-data-link/README.md)
- [Module 02: Network Layer](../02-network-layer/README.md)
- [Module 03: Transport Layer](../03-transport-layer/README.md)
- [Module 04: Application Layer](../04-application-layer/README.md)

---
**Next Module:** [Module 07: Real-World Scenarios](../07-scenarios/README.md)
