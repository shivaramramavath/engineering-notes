# Circuit vs Packet Switching

> **Summary:** Circuit switching reserves a dedicated end-to-end communication path for the duration of a session, whereas packet switching splits data into independent packets that statistically multiplex across shared links.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [Encapsulation and Layering](./03-encapsulation-and-layering.md) |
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
**Circuit switching** and **packet switching** are the two fundamental paradigms for sharing links across a network core:
- **Circuit Switching:** Establishes a dedicated physical or logical circuit (a reserved time slot via TDM or frequency band via FDM) between sender and receiver *before* data flows, holding those resources exclusively until teardown.
- **Packet Switching:** Breaks messages into discrete **packets** (each carrying a destination header) and forwards them **store-and-forward** across shared links on demand. Packet switching further divides into **datagram networks** (each packet routed independently, like IP) and **virtual-circuit networks** (a fixed path label is set up, like MPLS).

## 2. Why It Exists
Communication links are expensive, and user traffic varies drastically by workload:
1. **Constant-rate voice (PSTN):** Legacy telephony needed guaranteed, zero-jitter bandwidth, which circuit switching provided.
2. **Bursty computer data:** Web browsing, file transfers, and RPCs are idle most of the time and bursty for milliseconds. Reserving dedicated circuits for idle terminals wastes 90%+ of link capacity. Packet switching solves this via **statistical multiplexing**.

## 3. Intuition & Analogy
- **Circuit Switching** is like **reserving an entire highway lane exclusively for your motorcade** from NYC to Boston: you pay setup time to clear the lane, nobody else can use it even when your cars aren't driving, and you get zero traffic jams.
- **Packet Switching** is like **standard public highways with package delivery trucks**: every truck shares the road, carries a destination address, waits briefly at busy intersections (queuing), and lets far more total travelers share the same asphalt.

## 4. How It Works
```mermaid
flowchart LR
    subgraph CS["Circuit Switching (3 Phases)"]
        direction LR
        C1["1. Call Setup<br/>(Reserve FDM/TDM slot)"] --> C2["2. Dedicated Transfer<br/>(Constant rate, no header needed)"]
        C2 --> C3["3. Teardown<br/>(Release circuit)"]
    end
    subgraph PS["Packet Switching (Store-and-Forward)"]
        direction LR
        P1["Host splits data<br/>into Packets"] --> P2["Router 1 buffers<br/>entire packet, checks IP"]
        P2 --> P3["Shared Link<br/>(Statistical Multiplexing)"]
        P3 --> P4["Router 2 forwards<br/>to Destination"]
    end
```

1. **Circuit Switching:**
   - **Setup:** Signaling reserves a fixed slice (e.g., 64 kbps TDM slot) on every switch along the path. If any link is full, the call is **blocked** (busy signal).
   - **Transfer:** Bits flow continuously with fixed propagation delay and zero queuing delay.
   - **Teardown:** Resources are explicitly freed.
2. **Packet Switching (Store-and-Forward):**
   - Each router must receive the **entire packet** before transmitting it onto the next link (unless using specialized cut-through switching).
   - Packets from many users interleave dynamically on the same link. If instantaneous demand exceeds link capacity, packets wait in router **queues** (and drop if queues overflow).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Circuit Switching** | Paradigm that reserves dedicated end-to-end bandwidth for a session's lifetime. |
| **Packet Switching** | Paradigm that divides data into addressed packets sharing links dynamically without pre-reservation. |
| **Statistical Multiplexing** | Sharing a link on demand among bursty flows so total subscribed capacity can exceed physical link rate. |
| **Store-and-Forward** | Router behavior where the entire packet must arrive and be verified before transmission starts on the outbound link. |
| **TDM / FDM** | Time-Division Multiplexing (fixed time slots) and Frequency-Division Multiplexing (fixed frequency bands) used in circuit switching. |
| **Datagram Network** | Connectionless packet switching where every packet is routed independently (e.g., IP). |
| **Virtual Circuit (VC)** | Connection-oriented packet switching where packets follow a pre-signaled label path (e.g., MPLS, ATM). |

## 6. Worked Example / Numerical
**Problem:** A single **1 Mbps** link is shared by users who each require **100 kbps** when active, and each user is active only **10%** of the time.
1. How many users can **circuit switching** support simultaneously?
2. How many users can **packet switching** support if we allow up to ~0.0004 (0.04%) probability that >10 users are active simultaneously? (Given: for $N = 35$ users with $p = 0.1$, the binomial probability $P(X > 10) = \sum_{k=11}^{35} \binom{35}{k} (0.1)^k (0.9)^{35-k} \approx 0.00042$.)

**Solution:**
1. **Circuit Switching:**
   Each user needs a dedicated 100 kbps slice regardless of whether they are talking or silent:
   $$N_{\text{circuit}} = \frac{1\,\text{Mbps}}{100\,\text{kbps}} = \frac{1000}{100} = 10\,\text{users}$$
   The 11th user is blocked even though the 10 active circuits are idle 90% of the time!
2. **Packet Switching (Statistical Multiplexing):**
   The link only saturates if **more than 10** users transmit *at the exact same instant*. With $N = 35$ users, the probability of $>10$ simultaneous active users is only **0.042%**—meaning packet switching supports **3.5x more users** (35 vs 10) on the exact same 1 Mbps wire with negligible congestion.

## 7. Advantages, Disadvantages & Trade-Offs
| Paradigm | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Circuit Switching** | Guaranteed bandwidth, fixed latency, zero jitter, in-order delivery, minimal per-data header overhead. | Wastes bandwidth during silence; setup delay before first bit; call blocking under load; poor resilience if a link fails mid-call. |
| **Packet Switching** | High link utilization (statistical multiplexing); no setup delay; survives link failures via dynamic rerouting. | Variable queuing delay (jitter); potential packet loss/reordering; per-packet header overhead; requires congestion control. |

## 8. Comparison Table
| Feature | Circuit Switching | Datagram Packet Switching (IP) | Virtual-Circuit Packet Switching (MPLS) |
| :--- | :--- | :--- | :--- |
| **Path Setup Required?** | Yes (reserves bandwidth) | No | Yes (sets up label path, usually no hard BW lock) |
| **Bandwidth Sharing** | Dedicated (FDM/TDM) | Shared (Statistical Multiplexing) | Shared (Statistical Multiplexing) |
| **Per-Packet Overhead** | None during transfer | Full IP src/dst header (20–40+ B) | Short label (e.g., 4-byte MPLS label) |
| **Packet Ordering** | Guaranteed in-order | May arrive out of order | Typically in-order along VC |
| **Router State** | Per-call circuit table | Stateless per flow (destination prefix table) | Per-VC label table |
| **Failure Recovery** | Call drops; must re-dial | Routers automatically reroute around failed link | Must fail over to backup LSP/VC |

## 9. Real-World Usage
- **The Internet (IP):** Pure datagram packet switching—even voice (VoIP/Zoom) and video (Netflix) now run over packet-switched IP rather than circuit-switched PSTN.
- **Carrier Optical Cores (DWDM / OTN):** Physical-layer circuit switching (allocating dedicated wavelengths/lambdas of light) still underpins the fiber trunks connecting packet-switched IP routers.
- **MPLS / Traffic Engineering:** Telecom backbones use virtual-circuit packet switching (MPLS) to pin latency-sensitive traffic along predictable paths while still statistically multiplexing links.

## 10. Common Misconceptions
1. **"Circuit switching is always faster than packet switching."**
   - *Correction:* Circuit switching has *predictable* delay (no queuing), not necessarily lower total completion time—because it pays a full round-trip **call setup delay** before sending the first byte, and cannot exceed its fixed slice even when the rest of the link is idle.
2. **"Packet switching can never support real-time audio or video."**
   - *Correction:* Modern VoIP, WebRTC, and cloud gaming run over packet switching using jitter buffers, QoS prioritization, and low-latency codecs.
3. **"Every router in a packet-switched network must keep state for every user connection."**
   - *Correction:* Datagram routers (IP) only store destination network prefixes in their forwarding table, not per-connection state.

## 11. Quick Revision
- **Circuit switching:** Setup -> Dedicated transfer -> Teardown; guarantees bandwidth/zero jitter, wastes idle capacity.
- **Packet switching:** Store-and-forward packets with headers; enables **statistical multiplexing** for bursty data.
- **Datagram (IP):** No setup, independent routing per packet. **Virtual Circuit (MPLS):** Fixed path setup via labels.
- **1-Minute Spoken Interview Answer:** "Circuit switching reserves a dedicated end-to-end path—like a time slot or frequency—for the entire duration of a session, which guarantees fixed latency and zero jitter but wastes bandwidth whenever the sender is idle. Packet switching breaks data into addressed packets that travel store-and-forward across shared links, using statistical multiplexing so many bursty users can share the same wire efficiently. That's why the Internet uses packet switching: it maximizes link utilization, requires no call-setup delay, and automatically routes around failed links, trading off deterministic latency for variable queuing delay and congestion control."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the core difference between circuit switching and packet switching?</summary>

- **Concise Answer (2–5 sentences):** Circuit switching reserves dedicated bandwidth along a fixed path before communication starts and holds it until teardown. Packet switching splits data into independent packets that share links on demand without pre-reserving bandwidth.
- **Go Deeper:** Circuit switching excels for constant-bitrate traffic (legacy PSTN voice), whereas packet switching excels for bursty traffic (web, APIs, file transfers) via statistical multiplexing.
- **Likely Follow-Up:** *Which one does the Internet use?* Packet switching (specifically datagram packet switching at the IP layer).
- **Common Trap:** Saying packet switching doesn't use any routing tables; every packet is still routed hop-by-hop.
</details>

<details>
<summary>2. [Basic] What is statistical multiplexing, and why does it matter?</summary>

- **Concise Answer (2–5 sentences):** Statistical multiplexing dynamically shares a single link's bandwidth among multiple bursty flows based on instantaneous demand rather than fixed reservations. Because not all users transmit at the exact same millisecond, a link can support far more total users than its peak-rate division would allow.
- **Go Deeper:** The trade-off is that occasional simultaneous bursts cause temporary queuing delay or packet drops, requiring router buffers and end-to-end congestion control.
- **Likely Follow-Up:** *What happens if all users suddenly become 100% active at once?* Queues fill up, latency spikes (bufferbloat), and tail-drop packet loss occurs.
- **Common Trap:** Confusing statistical multiplexing with TDM (which assigns fixed, wasted time slots).
</details>

<details>
<summary>3. [Basic] What does "store-and-forward" mean in packet switching?</summary>

- **Concise Answer (2–5 sentences):** Store-and-forward means a router must receive the entire packet, verify its integrity, and look up its destination before it begins transmitting the first bit of that packet onto the outbound link.
- **Go Deeper:** As a result, a packet of $L$ bits traversing $N$ identical links of rate $R$ incurs $N \times (L/R)$ total transmission delay (ignoring propagation).
- **Likely Follow-Up:** *Is there an alternative to store-and-forward?* Yes—cut-through switching (used in some low-latency data center switches) starts forwarding as soon as the destination header is read.
- **Common Trap:** Assuming a router forwards bits instantaneously as they arrive like an electrical repeater.
</details>

<details>
<summary>4. [Intermediate] Compare Datagram networks and Virtual-Circuit networks within packet switching.</summary>

- **Concise Answer (2–5 sentences):** In a datagram network (like IP), there is no connection setup and each packet is routed independently using its full destination address, so packets can take different paths and arrive out of order. In a virtual-circuit network (like MPLS), a signaling phase establishes a fixed path and assigns short labels, so packets follow the same route in order.
- **Go Deeper:** Datagram networks handle link failures seamlessly because routers simply recompute next hops, whereas virtual-circuit networks require re-signaling a new label-switched path (or pre-computing backup paths like MPLS Fast Reroute).
- **Likely Follow-Up:** *Why does IP use datagrams while ISPs often use MPLS underneath?* IP provides universal, stateless reachability, while MPLS lets ISPs engineer traffic across specific fiber paths.
- **Common Trap:** Equating Virtual Circuits with Circuit Switching—a Virtual Circuit still statistically multiplexes packets on shared links.
</details>

<details>
<summary>5. [Intermediate] Why is circuit switching less resilient to link failures than datagram packet switching?</summary>

- **Concise Answer (2–5 sentences):** In circuit switching, all switches along the path hold per-call reservation state; if an intermediate link or switch dies, the entire circuit breaks and the call drops. In datagram packet switching, routers hold no per-flow state and automatically route subsequent packets around the failed link.
- **Go Deeper:** This resilience was the original military/research motivation behind ARPANET: surviving physical node destruction without tearing down active communications.
- **Likely Follow-Up:** *How do voice calls survive today over IP?* SIP/RTP sessions simply keep flowing as soon as IGP/BGP reconverges around the broken link.
- **Common Trap:** Claiming circuit-switched networks have zero redundancy; they can have backup trunks, but an active call still fails unless explicitly re-established.
</details>

<details>
<summary>6. [Intermediate] Calculate the total time to send a 3 MB file as 1,000-byte packets over 2 hops of 10 Mbps (ignore propagation/headers) vs circuit switching with a 50 ms setup.</summary>

- **Concise Answer (2–5 sentences):** With store-and-forward packet switching, pipelining overlaps hops: the first packet takes $2 \times T_t$ and the remaining 2,999 packets finish every $T_t$, giving $3001 \times (8000 / 10^7) = 2.4008\,\text{s}$. With circuit switching, there is a 50 ms setup plus $3\,\text{MB} / 10\,\text{Mbps} = 2.4\,\text{s}$, totaling $2.45\,\text{s}$.
- **Go Deeper:** Pipelining makes packet switching's store-and-forward penalty negligible for large transfers—only one extra packet transmission time per hop!
- **Likely Follow-Up:** *What if you sent the entire 3 MB as one giant unsplit message store-and-forward?* Then it would take $2 \times 2.4\,\text{s} = 4.8\,\text{s}$—showing why splitting into small packets enables pipelining.
- **Common Trap:** Multiplying the *entire* file transmission time by the number of hops instead of pipelining individual packets.
</details>

<details>
<summary>7. [Advanced] Why did the world migrate voice and video from circuit-switched PSTN to packet-switched VoIP despite jitter?</summary>

- **Concise Answer (2–5 sentences):** Maintaining two separate global networks (one circuit-switched for voice, one packet-switched for data) was prohibitively expensive, and voice actually has ~50% silence (talking pauses) that statistical multiplexing can reclaim. Modern codecs, adaptive jitter buffers, and high-bandwidth fiber backbones make packet-switched voice indistinguishable from PSTN.
- **Go Deeper:** VoIP also enables HD wideband audio, instant conferencing, and integration with web/cloud applications that legacy 64 kbps PCM circuits could never support.
- **Likely Follow-Up:** *How does a jitter buffer work?* It deliberately delays incoming packets by a few tens of milliseconds at the receiver to smooth out variable network queuing delays before playout.
- **Common Trap:** Assuming VoIP uses TCP; real-time media uses RTP over UDP to avoid retransmission stalls.
</details>

<details>
<summary>8. [Advanced] Where does circuit switching still survive in modern networks?</summary>

- **Concise Answer (2–5 sentences):** Circuit switching survives at Layer 1 in optical transport networks (DWDM wavelengths and OTN), submarine cables, and legacy TDM/SONET backbones, where dedicating an entire optical wavelength between two core routers provides massive, deterministic, ultra-low-latency capacity.
- **Go Deeper:** Inside high-frequency trading or AI supercomputing interconnects, optical circuit switches (OCS) are also used to dynamically reconfigure physical light paths without electronic packet buffering.
- **Likely Follow-Up:** *Why use optical circuit switching instead of packet switching at Layer 1?* Electronic packet inspection at 400–800 Gbps per port consumes huge power and adds buffering latency; pure light switching avoids O-E-O conversion.
- **Common Trap:** Declaring circuit switching "100% dead everywhere in networking."
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A 2 Mbps link is shared by users who each need 250 kbps when active.
   - (a) How many users can circuit switching support?
   - (b) If each user is active 20% of the time, what is the average bandwidth used by 20 packet-switched users?
   - **Solution:**
     - (a) $2000 / 250 = 8$ users.
     - (b) $20 \times 250\,\text{kbps} \times 0.20 = 1000\,\text{kbps} = 1\,\text{Mbps}$ average (50% link utilization!).

2. **Problem:** A packet of 1,500 bytes (12,000 bits) traverses 3 store-and-forward routers (4 links total), each at 100 Mbps, with zero propagation/queuing delay. What is the total end-to-end delay for that single packet?
   - **Solution:** Each link takes $T_t = 12{,}000 / 10^8 = 0.12\,\text{ms}$. Across 4 links: $4 \times 0.12\,\text{ms} = 0.48\,\text{ms}$.

## 14. Further Reading
- [RFC 1958 — Architectural Principles of the Internet](https://datatracker.ietf.org/doc/html/rfc1958)
- [Kurose & Ross — Computer Networking: A Top-Down Approach (Ch. 1: Network Core)](https://gaia.cs.umass.edu/kurose_ross/index.php)

---
**Navigation:** [Previous: Encapsulation and Layering](./03-encapsulation-and-layering.md) | [Module Index](./README.md) | [Next: Delays, Throughput, and Bandwidth](./05-delays-throughput-and-bandwidth.md)
