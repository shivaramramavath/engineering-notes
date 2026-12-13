# Networks and Types

> **Summary:** A computer network is an interconnected collection of autonomous computing devices that exchange data and share resources over wired or wireless transmission media, classified primarily by geographic span into PAN, LAN, MAN, and WAN.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | None (entry point for Computer Networks) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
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
A **computer network** is a system of two or more autonomous hosts (computers, servers, phones, IoT sensors) connected by communication links and forwarding devices (switches, routers, access points) that follow shared protocols to exchange messages. Networks are commonly categorized by:
- **Geographic scale:** Personal Area Network (**PAN**, ~1–10 m), Local Area Network (**LAN**, room/building/campus), Metropolitan Area Network (**MAN**, city), and Wide Area Network (**WAN**, country/global).
- **Ownership & access:** Private enterprise networks, Virtual Private Networks (**VPNs**), and public networks such as the Internet.
- **Architectural role:** Client-server versus peer-to-peer (**P2P**).

## 2. Why It Exists
Standalone machines cannot share real-time state, distributed storage, or remote compute without physical media transport (like carrying USB drives). Computer networks exist to provide:
1. **Resource sharing:** Centralized printers, storage arrays, databases, and compute clusters.
2. **Communication:** Low-latency messaging, voice, video, and API calls across arbitrary distances.
3. **Reliability & redundancy:** Replicating data across geographically separated nodes so single-machine failures do not cause data loss.
4. **Scalability:** Horizontal scaling across many commodity servers rather than buying one monolithic mainframe.

## 3. Intuition & Analogy
Think of computer networks like the **postal and road system**:
- A **PAN** is passing a note across your desk (Bluetooth between phone and earbuds).
- A **LAN** is the internal mailroom and hallways inside one office building (fast, privately owned, no external tolls).
- A **MAN** is a city courier network connecting multiple branches across town.
- A **WAN** is the international highway, airline, and postal network connecting cities and continents (slower per hop, operated by multiple carriers/ISPs).

## 4. How It Works
Devices at the **network edge** (end hosts) connect to an **access network** (Wi-Fi, Ethernet switch, cellular tower), which connects to **network cores** (routers and fiber backbones operated by ISPs).

```mermaid
flowchart LR
    subgraph PAN["PAN (~10 m)"]
        Phone["Smartphone"] <-->|"Bluetooth"| Earbuds["Earbuds"]
    end
    subgraph LAN["LAN (Building)"]
        Phone <-->|"Wi-Fi"| AP["Access Point"]
        PC["Workstation"] <-->|"Ethernet"| SW["LAN Switch"]
        AP <--> SW
    end
    subgraph WAN["WAN (Global / ISP Core)"]
        SW <--> R1["Edge Router"]
        R1 <-->|"Fiber / MPLS"| ISP["ISP Core Routers"]
        ISP <--> R2["Remote Edge Router"]
    end
    subgraph DC["Remote LAN / Data Center"]
        R2 <--> Server["Application Server"]
    end
```

1. **Edge hosts** generate application messages and hand them to the OS network stack.
2. **Local switching (LAN)** forwards frames within a single broadcast domain using MAC addresses.
3. **Inter-network routing (WAN)** forwards packets across autonomous systems using IP addresses and routing tables.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Host / End System** | Any device at the edge of a network that originates or consumes data (laptop, server, phone). |
| **PAN (Personal Area Network)** | Short-range network (~1–10 m) around an individual, typically using Bluetooth or NFC. |
| **LAN (Local Area Network)** | High-speed, privately managed network covering a room, building, or campus (Ethernet, Wi-Fi). |
| **MAN (Metropolitan Area Network)** | Network spanning a city or metro region, often using metro Ethernet or fiber rings. |
| **WAN (Wide Area Network)** | Long-distance network spanning countries or continents, interconnecting multiple LANs via leased lines or ISP backbones. |
| **Client-Server Model** | Architecture where dedicated servers provide services and clients initiate requests. |
| **Peer-to-Peer (P2P)** | Architecture where hosts act simultaneously as clients and servers without a central coordinator. |
| **Internet** | The global "network of networks" interconnecting autonomous systems using the TCP/IP suite. |

## 6. Worked Example / Numerical
**Problem:** A university campus has 4 buildings, each 300 m apart, connected by 10 Gbps fiber links. Each building has 200 workstations connected at 1 Gbps to floor switches. Classify each segment and calculate the aggregate workstation-to-switch capacity in one building versus the inter-building backbone capacity (oversubscription ratio).

**Solution:**
1. **Classification:**
   - Workstation to floor switch: **LAN** (single building, high-speed Ethernet).
   - Inter-building 300 m fiber: **Campus LAN** (still privately owned within one campus, though physically spanning buildings).
   - Campus border router to regional ISP: **WAN** access link.
2. **Aggregate access capacity per building:**
   $$C_{\text{access}} = 200 \times 1\,\text{Gbps} = 200\,\text{Gbps}$$
3. **Uplink (backbone) capacity per building:**
   $$C_{\text{uplink}} = 10\,\text{Gbps}$$
4. **Oversubscription ratio:**
   $$\text{Ratio} = \frac{200\,\text{Gbps}}{10\,\text{Gbps}} = 20:1$$
   This means if all 200 workstations transmit at full 1 Gbps simultaneously off-building, the 10 Gbps uplink becomes a bottleneck—which is acceptable in practice because typical bursty traffic rarely saturates all ports at once.

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantage | Disadvantage / Trade-Off |
| :--- | :--- | :--- |
| **LAN** | Very high bandwidth (1–100 Gbps), low latency (<1 ms), low cost per bit, full administrative control. | Limited geographic reach; requires local cabling/AP infrastructure. |
| **WAN** | Connects arbitrary global locations; leverages shared carrier infrastructure. | Higher latency (10–200+ ms), lower bandwidth per dollar, jitter, and reliance on third-party ISPs. |
| **Client-Server** | Centralized security, backups, and access control; predictable capacity planning. | Central server is a single point of failure (without clustering) and a scaling bottleneck. |
| **P2P** | Self-scaling (each peer adds bandwidth/storage); resilient to single-node failure. | Harder to secure, authenticate, and enforce consistent state or NAT traversal. |

## 8. Comparison Table
| Feature | PAN | LAN | MAN | WAN |
| :--- | :--- | :--- | :--- | :--- |
| **Typical Span** | 1–10 m | 10 m – 2 km | 5 – 50 km | > 50 km (Global) |
| **Ownership** | Individual | Private organization | Consortium / Telecom | Telecom / ISPs |
| **Typical Tech** | Bluetooth, Zigbee, NFC | Ethernet (802.3), Wi-Fi (802.11) | Metro Ethernet, Fiber Ring | MPLS, BGP over Fiber, Satellite |
| **Typical Speed** | 1–50 Mbps | 100 Mbps – 100 Gbps | 1 – 100 Gbps | 10 Mbps – 100 Gbps (leased) |
| **Propagation Delay** | Nanoseconds | Microseconds | Tens of microseconds | Milliseconds to hundreds of ms |
| **Error Rate** | Moderate (wireless) | Very low (wired) / Low (Wi-Fi) | Low | Higher (multi-hop, heterogeneous) |

## 9. Real-World Usage
- **Home & Office:** Smartphones pair with wearables over **PAN** (Bluetooth), connect to a router via **LAN** (Wi-Fi 6 / Gigabit Ethernet), and reach cloud services over the **WAN** (ISP fiber/cable).
- **Cloud Data Centers:** Thousands of servers form massive **LANs** (Clos/leaf-spine fabrics) interconnected across regions via private **WAN** backbones (e.g., subsea fiber).
- **Content Distribution & P2P:** BitTorrent and WebRTC use **P2P** overlays for bulk file distribution or direct media calls, while web APIs predominantly use **Client-Server**.

## 10. Common Misconceptions
1. **"The Internet and the World Wide Web are the same thing."**
   - *Correction:* The **Internet** is the global physical and logical network infrastructure (IP routers, fiber, BGP). The **Web** is an application-layer service running on top of it using HTTP/HTTPS.
2. **"WANs are defined solely by using wireless or satellite links."**
   - *Correction:* Most global WAN traffic travels over **undersea and terrestrial fiber-optic cables**, not satellites. Classification is by geographic scope and administrative/routing boundaries.
3. **"A VPN creates a separate physical WAN."**
   - *Correction:* A VPN creates an encrypted logical tunnel *over* an existing public WAN (the Internet).

## 11. Quick Revision
- A computer network links autonomous hosts via shared media and protocols to share resources and communicate.
- **PAN** (~10 m, Bluetooth), **LAN** (building/campus, Ethernet/Wi-Fi), **MAN** (city), **WAN** (global, ISP backbones).
- LANs offer high speed, low latency, and private control; WANs offer global reach at higher latency and cost.
- **Client-Server** centralizes control and state; **P2P** distributes load across peers.
- The **Internet** is the network-of-networks; the **Web** is just one application running on it.
- **1-Minute Spoken Interview Answer:** "A computer network is a collection of interconnected autonomous devices that exchange data using standardized protocols. We classify networks primarily by geographic scale: PANs cover a few meters around a person using Bluetooth; LANs connect devices within a building or campus at high speeds and low latency using Ethernet or Wi-Fi; MANs span a city; and WANs connect networks across countries or continents over ISP fiber backbones. Architecturally, networks run either client-server models—which centralize data and security—or peer-to-peer models, which distribute load across nodes. Understanding the boundary between a local LAN and a high-latency WAN is crucial because it dictates how we design protocols, caching, and fault tolerance."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a LAN and a WAN?</summary>

- **Concise Answer (2–5 sentences):** A LAN (Local Area Network) covers a small geographic area like an office or campus, is privately owned, and provides high bandwidth with sub-millisecond latency. A WAN (Wide Area Network) spans cities, countries, or continents, typically relies on leased carrier or ISP infrastructure, and has higher latency and lower bandwidth per dollar.
- **Go Deeper:** LANs generally operate at Layer 2 (Ethernet switching) within a single administrative domain. WANs require Layer 3 routing (IP, BGP) across multiple autonomous systems and must handle heterogeneous link speeds, packet loss, and congestion.
- **Likely Follow-Up:** *Can a LAN span multiple buildings?* Yes—if privately connected on a single campus, it is called a Campus Area Network (CAN) or campus LAN.
- **Common Trap:** Saying "LANs are wired and WANs are wireless." Both can be wired or wireless; the distinction is geographic scope and administrative/routing structure.
</details>

<details>
<summary>2. [Basic] How does the Internet differ from an intranet and an extranet?</summary>

- **Concise Answer (2–5 sentences):** The Internet is the public global network of interconnected networks accessible to anyone. An intranet is a private network restricted to members of a single organization, while an extranet extends controlled access of an intranet to external partners, suppliers, or customers.
- **Go Deeper:** All three use the same TCP/IP protocol suite. Access boundaries are enforced using firewalls, VLANs, authentication, and VPNs rather than different networking protocols.
- **Likely Follow-Up:** *How do remote employees access a corporate intranet securely?* Through a VPN or Zero Trust Network Access (ZTNA) gateway over the public Internet.
- **Common Trap:** Confusing "intranet" with "Internet" or claiming intranets don't use HTTP/TCP/IP.
</details>

<details>
<summary>3. [Basic] Compare Client-Server and Peer-to-Peer (P2P) architectures.</summary>

- **Concise Answer (2–5 sentences):** In a client-server model, dedicated servers wait for and fulfill requests from clients, centralizing data and security. In a P2P model, every node acts as both client and server, sharing resources directly without a central bottleneck.
- **Go Deeper:** Client-server is easier to manage, secure, and back up, but requires scaling the server tier as users grow. P2P scales naturally with user count (e.g., BitTorrent) but suffers from churn, NAT traversal issues, and harder trust enforcement.
- **Likely Follow-Up:** *Can a system be hybrid?* Yes—many systems use a central server for discovery/signaling and P2P for bulk data or media (e.g., WebRTC calls).
- **Common Trap:** Assuming P2P means "no server exists anywhere." Most practical P2P systems still use bootstrap or tracker servers for initial peer discovery.
</details>

<details>
<summary>4. [Intermediate] Why is oversubscription common in enterprise LANs and data centers?</summary>

- **Concise Answer (2–5 sentences):** Oversubscription occurs when the aggregate bandwidth of access ports exceeds the uplink bandwidth to the core. It is used because real-world host traffic is bursty, so provisioning 1:1 non-blocking uplinks everywhere would be prohibitively expensive and largely idle.
- **Go Deeper:** Typical office access switches use 10:1 to 20:1 oversubscription, whereas high-performance AI/ML or storage data center fabrics aim for 1:1 to 3:1.
- **Likely Follow-Up:** *What happens during a simultaneous all-to-all burst?* Switch uplink buffers fill, causing queuing delay and eventually tail-drop packet loss.
- **Common Trap:** Thinking oversubscription is a misconfiguration rather than an intentional cost-capacity trade-off.
</details>

<details>
<summary>5. [Intermediate] What is the difference between a PAN and a LAN in terms of protocol design?</summary>

- **Concise Answer (2–5 sentences):** PAN protocols like Bluetooth Low Energy (BLE) and Zigbee optimize for ultra-low power consumption, short range (~10 m), and simple pairing over high throughput. LAN protocols like Ethernet and Wi-Fi optimize for high throughput (hundreds of Mbps to Gbps), multi-user fairness, and bridging to IP networks.
- **Go Deeper:** PANs often run on battery-powered sensors with sleep duty cycles, whereas LAN hosts generally have continuous power or larger batteries and require full IP/DNS/DHCP stacks.
- **Likely Follow-Up:** *Can a PAN device reach the Internet?* Usually via a gateway/tethering device (like a smartphone bridging BLE to Wi-Fi/LTE) or Thread border routers.
- **Common Trap:** Treating Wi-Fi Direct or NFC as identical to Bluetooth without noting range, power, and throughput differences.
</details>

<details>
<summary>6. [Intermediate] What defines an Autonomous System (AS) on the Internet?</summary>

- **Concise Answer (2–5 sentences):** An Autonomous System is a collection of IP networks and routers under a single administrative organization (such as an ISP, university, or cloud provider) that presents a unified routing policy to the outside world. Each AS is identified by a globally unique Autonomous System Number (ASN) and exchanges reachability using BGP.
- **Go Deeper:** Inside an AS, the organization runs an Interior Gateway Protocol (IGP) like OSPF or IS-IS. Between ASes, they run an Exterior Gateway Protocol—specifically BGP-4 (RFC 4271).
- **Likely Follow-Up:** *Does every small company need an ASN?* No, single-homed organizations usually use their ISP's IP space and ASN.
- **Common Trap:** Confusing an AS with a single LAN; an AS can span an entire global WAN.
</details>

<details>
<summary>7. [Advanced] Why do WAN applications require fundamentally different protocol tuning than LAN applications?</summary>

- **Concise Answer (2–5 sentences):** WANs have much higher Bandwidth-Delay Product (BDP), higher packet loss, and variable queuing delay (jitter) compared to LANs. Without large TCP window scaling, pipelining, and congestion control, a protocol tuned for a LAN will sit idle waiting for ACKs across a WAN.
- **Go Deeper:** For example, a 10 Gbps link with 100 ms RTT has a BDP of 125 MB. A standard 64 KB TCP receive window without window scaling limits throughput to ~5.2 Mbps—under 0.06% of link capacity.
- **Likely Follow-Up:** *How do modern protocols mitigate WAN latency?* TCP Window Scaling (RFC 7323), BBR congestion control, HTTP/2–HTTP/3 multiplexing, and edge CDNs.
- **Common Trap:** Blaming "slow bandwidth" when the real bottleneck is small window sizes or chatty synchronous round-trips over high RTT.
</details>

<details>
<summary>8. [Advanced] Why is the Internet often described as having a "dumb core and smart edge"?</summary>

- **Concise Answer (2–5 sentences):** Following the end-to-end principle, core Internet routers only perform fast stateless packet forwarding without tracking per-flow reliability, ordering, or encryption. Complex state—such as TCP retransmissions, TLS encryption, and application retries—lives on the edge hosts.
- **Go Deeper:** Keeping the core simple allows routers to forward terabits per second in hardware ASICs and lets new protocols (like QUIC) be deployed at the edge without upgrading every core router.
- **Likely Follow-Up:** *Are there exceptions where the core inspects state?* Yes—middleboxes like NATs, stateful firewalls, and load balancers, though they can ossify protocol evolution.
- **Common Trap:** Claiming core routers guarantee reliable delivery; IP is best-effort, and reliability is provided end-to-end by TCP/QUIC.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Classify each scenario as PAN, LAN, MAN, or WAN:
   - (a) A smartwatch syncing heart-rate data to a phone in your pocket.
   - (b) 50 office PCs connected to a Gigabit switch on one floor.
   - (c) A bank connecting its headquarters in New York to a branch in London.
   - (d) A city-wide municipal fiber ring linking 12 public libraries.
   - **Solution:** (a) PAN, (b) LAN, (c) WAN, (d) MAN.

2. **Problem:** A startup has 80 developers on one floor, each with a 1 Gbps Ethernet drop. Their switch connects to the router via two 10 Gbps uplinks (20 Gbps total). What is the oversubscription ratio?
   - **Solution:** $\frac{80 \times 1\,\text{Gbps}}{20\,\text{Gbps}} = \frac{80}{20} = 4:1$.

## 14. Further Reading
- [RFC 1122 — Requirements for Internet Hosts (Communication Layers)](https://datatracker.ietf.org/doc/html/rfc1122)
- [RFC 1958 — Architectural Principles of the Internet](https://datatracker.ietf.org/doc/html/rfc1958)
- [Cloudflare Learning Center — What is a WAN / LAN?](https://www.cloudflare.com/learning/network-layer/what-is-a-wan/)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Network Topologies](./01-topologies.md)
