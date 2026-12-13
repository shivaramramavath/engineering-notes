# Wi-Fi and Cellular Basics

> **Summary:** Wireless local area networking (IEEE 802.11 Wi-Fi) and wide-area mobile cellular networks (4G LTE / 5G NR) transmit frames over shared radio spectrum using contention-based or centrally scheduled medium access.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Physical & Data Link Layer](../01-physical-and-data-link/README.md), [Network Layer](../02-network-layer/README.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–25 min |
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
**Wi-Fi (IEEE 802.11)** is a family of wireless LAN (WLAN) standards operating in unlicensed ISM radio bands (2.4 GHz, 5 GHz, and 6 GHz) that uses **CSMA/CA** (Carrier Sense Multiple Access with Collision Avoidance) or OFDMA scheduling (in Wi-Fi 6/7) to connect devices to an Access Point (AP). **Cellular networks (4G LTE, 5G NR)** are wide-area wireless networks operating in licensed (and some shared) spectrum where base stations (**eNodeB** in 4G, **gNodeB** in 5G) centrally schedule time-frequency resource blocks for User Equipment (UE) and support seamless mobility (handover) across cells.

---

## 2. Why It Exists
Wired Ethernet requires physical cables, which limits mobility and makes last-meter/last-mile deployment expensive or impossible for smartphones, laptops, and sensors. Wireless communication solves physical mobility, but introduces fundamental radio challenges:
1. **Half-duplex radio & hidden terminals:** A wireless transceiver generally cannot listen while transmitting on the same frequency (making Ethernet's CSMA/CD impossible), and two stations may be out of range of each other while both reach the AP (**hidden node problem**).
2. **Path loss, multipath fading, and interference:** Signal strength drops rapidly with distance and obstacles, and reflections cause inter-symbol interference.
3. **Seamless mobility:** Moving at highway or train speeds requires transferring active IP/transport sessions between towers without dropping calls or connections.

---

## 3. Intuition & Analogy
- **Wi-Fi (CSMA/CA)** is like a polite group conversation in a dark room: before speaking, you listen to make sure nobody else is talking. Because you cannot hear someone on the far side of the room (hidden terminal), you can optionally raise your hand ("Request to Send") and wait for the host to say "Clear to Send" so everyone near the host stays quiet while you speak.
- **Cellular (4G/5G)** is like an air-traffic-controlled airport: no pilot speaks or lands whenever they feel like it. The control tower (gNodeB) assigns each plane an exact time slot and runway (resource block in time and frequency), eliminating random collisions and handing the plane off to the next tower as it flies across regions.

---

## 4. How It Works

### Wi-Fi (802.11) CSMA/CA + RTS/CTS & Link-Layer ACKs
Because wireless nodes cannot reliably detect collisions while transmitting, 802.11 requires an explicit **link-layer ACK** for every unicast frame. If no ACK arrives, the sender assumes a collision or bit error and backs off exponentially.

```mermaid
sequenceDiagram
    participant A as "Station A (Sender)"
    participant AP as "Access Point (AP)"
    participant B as "Station B (Hidden Node)"
    A->>AP: "RTS (Duration = NAV)"
    Note over B: "B does not hear A"
    AP->>A: "CTS (Duration = NAV)"
    AP->>B: "CTS (B sets NAV timer, stays silent)"
    A->>AP: "Data Frame"
    AP->>A: "802.11 ACK"
```

### Cellular (4G/5G) Architecture & Handover
A cellular network splits into two major parts:
1. **RAN (Radio Access Network):** Base stations (eNodeB / gNodeB) divide licensed spectrum into **OFDM/OFDMA** subcarriers and time slots, dynamically allocating Resource Blocks (RBs) based on channel quality indicators (CQI) reported by the UE.
2. **Core Network (EPC in 4G / 5GC in 5G):** Separates control plane (authentication, mobility management via MME/AMF, session management via SMF) from user plane (packet forwarding via SGW/PGW in 4G or UPF in 5G). During **handover**, as signal strength (RSRP) from the serving cell drops below a threshold compared to a neighbor cell, the RAN/Core transfers context and buffers packets so the UE keeps its IP address.

```mermaid
flowchart LR
    UE["User Equipment (UE)"] <-->|"Radio (OFDMA)"| gNB["gNodeB (5G RAN)"]
    gNB <-->|"User Plane (N3)"| UPF["UPF (User Plane Function)"]
    gNB <-->|"Control Plane (N2)"| AMF["AMF (Access & Mobility)"]
    AMF <-->|"N11"| SMF["SMF (Session Mgmt)"]
    UPF <-->|"N6"| Internet["Internet / Data Network"]
```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **CSMA/CA** | Carrier Sense Multiple Access with Collision Avoidance; stations sense the medium, wait DIFS + random backoff, and rely on link-layer ACKs. |
| **Hidden Node Problem** | Two stations cannot hear each other's transmissions, causing collisions at the shared Access Point. Mitigated by RTS/CTS. |
| **NAV (Network Allocation Vector)** | Virtual carrier-sense timer set by RTS/CTS Duration fields telling nearby stations how long to defer transmission. |
| **OFDMA** | Orthogonal Frequency-Division Multiple Access; divides a channel into orthogonal subcarriers and time slots shared across multiple users simultaneously (used in 4G/5G and Wi-Fi 6/7). |
| **MIMO / MU-MIMO** | Multiple-Input Multiple-Output; uses multiple antennas at transmitter/receiver for spatial multiplexing or beamforming to increase throughput or serve multiple users concurrently. |
| **eNodeB / gNodeB** | 4G LTE / 5G NR radio base station responsible for radio resource management and scheduling. |
| **Handover (Handoff)** | Process of transferring an active UE radio connection from one base station/cell to another without terminating the session. |
| **5G NR** | 5G New Radio; supports eMBB (high throughput), URLLC (ultra-reliable low-latency), and mMTC (massive IoT). |

---

## 6. Worked Example / Numerical

**Problem:** An 802.11g/n Wi-Fi station sends a 1,500-byte IP packet at a physical data rate of 54 Mbps. Assume:
- DIFS = 28 µs, SIFS = 10 µs
- Average random backoff = 67.5 µs (7.5 slots × 9 µs)
- PHY preamble + header = 20 µs (for both Data and ACK)
- MAC header + FCS = 34 bytes
- 802.11 ACK = 14 bytes transmitted at 24 Mbps

Calculate the **effective MAC throughput** (payload bits / total cycle time).

**Solution:**
1. **Data frame size:** $1500 + 34 = 1534\text{ bytes} = 12,272\text{ bits}$.
2. **Data transmission time:** $\frac{12,272\text{ bits}}{54\text{ Mbps}} \approx 227.26\text{ }\mu\text{s}$.
3. **ACK transmission time:** $14\text{ bytes} = 112\text{ bits}$. $\frac{112\text{ bits}}{24\text{ Mbps}} \approx 4.67\text{ }\mu\text{s}$.
4. **Total cycle time per frame:**
   $$T_{\text{total}} = \text{DIFS} + \text{Backoff} + (\text{PHY} + T_{\text{data}}) + \text{SIFS} + (\text{PHY} + T_{\text{ACK}})$$
   $$T_{\text{total}} = 28 + 67.5 + (20 + 227.26) + 10 + (20 + 4.67) = 377.43\text{ }\mu\text{s}$$
5. **Effective throughput:**
   $$\text{Throughput} = \frac{1500 \times 8\text{ bits}}{377.43\text{ }\mu\text{s}} = \frac{12,000}{377.43 \times 10^{-6}} \approx 31.79\text{ Mbps}$$

Even with zero collisions and a 54 Mbps PHY rate, protocol overhead limits single-frame throughput to ~58.9% (this is why Wi-Fi 4/5/6 use **frame aggregation** like A-MPDU to amortize DIFS/backoff/ACK overhead).

---

## 7. Advantages, Disadvantages & Trade-Offs

| Technology | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Wi-Fi (802.11)** | Unlicensed free spectrum; very high local peak throughput; low deployment cost for homes/offices. | Contention degrades under high density (unless Wi-Fi 6 OFDMA); limited range (tens of meters); susceptible to neighbor interference in 2.4 GHz. |
| **Cellular (4G/5G)** | Wide-area coverage (km-scale); deterministic centralized scheduling; seamless high-speed mobility; QoS slicing (5G). | Expensive licensed spectrum and infrastructure; higher per-GB cost; indoor penetration challenges at high frequencies (5G mmWave). |

---

## 8. Comparison Table

| Feature | Wi-Fi 6 (802.11ax) | 4G LTE | 5G NR |
| :--- | :--- | :--- | :--- |
| **Spectrum** | Unlicensed (2.4 / 5 / 6 GHz) | Licensed (700 MHz – 2.6 GHz) | Licensed Sub-6 GHz + mmWave (24+ GHz) |
| **Medium Access** | CSMA/CA + UL/DL OFDMA | Centralized OFDMA (DL) / SC-FDMA (UL) | Centralized OFDMA (flexible numerology) |
| **Typical Range** | 10–100 m | 1–10+ km | 100 m (mmWave) – several km (Sub-6) |
| **Mobility Support** | Basic (roaming within ESS) | High-speed seamless handover | High-speed seamless handover |
| **Typical Latency** | ~2–10 ms (uncongested) | ~20–40 ms | ~1–10 ms (URLLC target < 1 ms radio) |
| **Control/User Split** | AP + WLC (optional) | EPC (MME / SGW-PGW) | 5GC (AMF, SMF / UPF) |

---

## 9. Real-World Usage
- **Enterprise & Home WLANs:** Wi-Fi 6/6E/7 provides high-density connectivity in offices, stadiums, and homes, offloading cellular traffic.
- **Mobile Broadband & FWA:** 4G/5G powers smartphones, connected vehicles, and Fixed Wireless Access (FWA) home broadband where fiber is unavailable.
- **Private 5G:** Factories and ports deploy private 5G networks for deterministic latency and reliable handover of autonomous robots where Wi-Fi interference is unacceptable.

---

## 10. Common Misconceptions
1. **"Wi-Fi uses CSMA/CD like Ethernet."** False. Wireless radios are half-duplex on the same channel and cannot reliably hear collisions while transmitting; 802.11 uses **CSMA/CA** with link-layer ACKs.
2. **"5G always means ultra-fast mmWave."** False. Most wide-area 5G coverage uses low-band or mid-band (Sub-6 GHz) spectrum; mmWave (24–40+ GHz) gives multi-Gbps speeds but is blocked easily by walls, glass, and foliage.
3. **"Wi-Fi bars measure bandwidth."** False. Signal bars reflect received signal strength (RSSI), not channel utilization, interference, or backhaul speed.

---

## 11. Quick Revision
- Wi-Fi operates in unlicensed spectrum (2.4/5/6 GHz) and uses **CSMA/CA** with mandatory link-layer ACKs.
- **Hidden node problem** occurs when two stations cannot hear each other but collide at the AP; **RTS/CTS** and **NAV** mitigate it.
- **2.4 GHz** has longer range/better wall penetration but only 3 non-overlapping 20 MHz channels (1, 6, 11); **5/6 GHz** offers much more bandwidth and less interference.
- Cellular networks (4G/5G) use **centralized scheduling** (OFDMA resource blocks) by eNodeB/gNodeB, avoiding random contention.
- **5G Core (5GC)** cleanly separates Control Plane (**AMF**, **SMF**) from User Plane (**UPF**) and supports network slicing.
- **1-Minute Spoken Interview Answer:** "Wi-Fi and cellular both solve wireless access, but with opposite medium-access philosophies. Wi-Fi operates in unlicensed spectrum using distributed CSMA/CA with link-layer ACKs because radios can't detect collisions while transmitting, and it uses RTS/CTS to mitigate hidden nodes. Cellular networks like 4G and 5G operate primarily in licensed spectrum where base stations—eNodeBs or gNodeBs—centrally schedule time-frequency OFDMA resource blocks for each device. That centralized scheduling prevents contention collisions and enables seamless handover as users move at high speeds between cells."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does Wi-Fi use CSMA/CA instead of Ethernet's CSMA/CD?</summary>

- **Concise Answer (2–5 sentences):** Ethernet detects collisions by measuring voltage levels on a wire while transmitting. Wireless radios are half-duplex on a single frequency—their own transmission overwhelms any incoming signal at the receiver, making collision detection impossible. Therefore, Wi-Fi uses CSMA/CA (Collision Avoidance) with random backoff and explicit link-layer ACKs.
- **Go Deeper:** Even if a radio could receive while transmitting (full-duplex self-interference cancellation), the hidden node problem means two senders might not hear each other at all, only colliding at the AP.
- **Likely Follow-Up:** How does a Wi-Fi sender know a collision occurred? (By the absence of an 802.11 ACK within the SIFS + timeout window.)
- **Common Trap:** Saying Wi-Fi is "too slow" for CSMA/CD; the real reason is physics (dynamic range of own TX vs. remote RX) and hidden terminals.
</details>

<details>
<summary>2. [Basic] What is the hidden node problem, and how does RTS/CTS solve it?</summary>

- **Concise Answer (2–5 sentences):** The hidden node problem happens when Station A and Station B are both in range of an Access Point, but out of range of each other. Carrier sensing fails because A thinks the channel is idle while B is transmitting, causing collisions at the AP. RTS/CTS solves this by having A send Request-to-Send and the AP broadcast Clear-to-Send, which B hears and uses to set its NAV silence timer.
- **Go Deeper:** Because RTS/CTS adds control-frame overhead, it is typically enabled only for large frames (via an RTS threshold) rather than every small packet.
- **Likely Follow-Up:** What is the exposed node problem? (When a node hears a neighbor transmitting to a different receiver and unnecessarily defers, even though its own transmission wouldn't interfere.)
- **Common Trap:** Thinking RTS/CTS eliminates all collisions; RTS frames themselves can still collide with each other.
</details>

<details>
<summary>3. [Basic] Compare 2.4 GHz, 5 GHz, and 6 GHz Wi-Fi bands.</summary>

- **Concise Answer (2–5 sentences):** 2.4 GHz travels farther and penetrates walls better, but has only three non-overlapping 20 MHz channels (1, 6, 11) and suffers heavy interference from Bluetooth and microwaves. 5 GHz has shorter range but far more non-overlapping channels and wider 80/160 MHz channels for higher throughput. 6 GHz (Wi-Fi 6E/7) adds up to 1,200 MHz of clean, legacy-free spectrum with even shorter range.
- **Go Deeper:** Higher frequency increases free-space path loss ($20 \log_{10}(f)$) and material attenuation, which is why 6 GHz requires denser AP placement.
- **Likely Follow-Up:** Why shouldn't you use channels 2 or 3 on 2.4 GHz? (Each 2.4 GHz channel is 20–22 MHz wide while channel centers are 5 MHz apart, causing adjacent-channel interference with 1 and 6.)
- **Common Trap:** Assuming 5 GHz is always better; in thick-walled environments at long range, 2.4 GHz may maintain a link where 5 GHz drops.
</details>

<details>
<summary>4. [Intermediate] Why are Wi-Fi 802.11 frames acknowledged at Layer 2 when TCP already has ACKs at Layer 4?</summary>

- **Concise Answer (2–5 sentences):** Wireless links have orders of magnitude higher bit-error rates than wired links due to noise, fading, and collisions. Waiting for an end-to-end TCP ACK (tens or hundreds of milliseconds) and triggering TCP congestion control backoff for a local radio error would destroy throughput. Layer-2 ACKs retransmit lost frames in microseconds, hiding wireless loss from TCP.
- **Go Deeper:** If TCP interprets a wireless packet drop as network congestion, it halves its congestion window (`cwnd`), needlessly throttling the sender.
- **Likely Follow-Up:** What happens if Layer-2 retries are exhausted? (The frame is dropped, and TCP eventually recovers via duplicate ACKs or RTO.)
- **Common Trap:** Claiming Layer-2 ACKs guarantee end-to-end delivery; they only verify delivery to the AP, not the final destination.
</details>

<details>
<summary>5. [Intermediate] How does Wi-Fi 6 (802.11ax) improve performance in crowded environments compared to Wi-Fi 5?</summary>

- **Concise Answer (2–5 sentences):** Wi-Fi 5 (802.11ac) gives the entire channel to one user at a time via contention, wasting airtime on preamble/backoff overhead for small packets. Wi-Fi 6 introduces OFDMA, allowing the AP to split a channel into Resource Units (RUs) and serve multiple users simultaneously in both downlink and uplink. It also adds Target Wake Time (TWT) and BSS Coloring to reduce co-channel interference.
- **Go Deeper:** BSS Coloring tags frames with a 6-bit color so a station can ignore weak transmissions from a neighboring AP on the same channel (spatial reuse).
- **Likely Follow-Up:** What is the difference between MU-MIMO and OFDMA? (MU-MIMO separates users spatially with antennas for large payloads; OFDMA separates users in frequency/time subcarriers for efficiency with many small packets.)
- **Common Trap:** Thinking Wi-Fi 6's main benefit is higher single-device peak speed; its primary design goal is higher aggregate efficiency in dense environments.
</details>

<details>
<summary>6. [Intermediate] How does a cellular network manage handover without breaking your TCP connection?</summary>

- **Concise Answer (2–5 sentences):** As a phone moves, it continuously measures neighbor cell signal strength and reports it to the serving base station. The network triggers a handover to the target base station, transferring radio context and forwarding buffered packets while keeping the device's IP address anchored at the core gateway (PGW in 4G / UPF in 5G). Because the UE's IP address does not change, active TCP sockets remain intact.
- **Go Deeper:** In 4G/5G, the X2/Xn interface directly links neighboring base stations to forward in-flight downlink packets during handover, minimizing packet loss.
- **Likely Follow-Up:** What happens if you move from cellular to Wi-Fi? (Your IP address changes, so standard TCP breaks unless MPTCP or a roaming VPN/QUIC connection migration is used.)
- **Common Trap:** Thinking the phone itself decides when to switch towers; in cellular networks, the network controls handover based on UE measurement reports.
</details>

<details>
<summary>7. [Intermediate] Explain the Control Plane vs. User Plane separation (CUPS) in 5G.</summary>

- **Concise Answer (2–5 sentences):** 5G Core separates signaling/mobility decisions from packet forwarding. The AMF (Access and Mobility Management Function) and SMF (Session Management Function) handle authentication, registration, and session setup, while the UPF (User Plane Function) strictly forwards user IP packets. This allows UPFs to be placed close to the network edge for low latency while centralizing control logic.
- **Go Deeper:** Placing a local UPF at a factory or cell tower edge enables Mobile Edge Computing (MEC) without traffic hair-pinning back to a central data center.
- **Likely Follow-Up:** What are the 4G equivalents of AMF/SMF and UPF? (MME + SGW-C/PGW-C for control; SGW-U/PGW-U for user plane.)
- **Common Trap:** Confusing the gNodeB (RAN) with the UPF (Core); the gNodeB handles radio scheduling, while the UPF routes IP traffic to/from the Internet.
</details>

<details>
<summary>8. [Advanced] Why does 5G mmWave require beamforming and massive MIMO?</summary>

- **Concise Answer (2–5 sentences):** Millimeter-wave frequencies (24+ GHz) suffer severe free-space path loss and cannot easily diffract around obstacles. Massive MIMO uses large arrays of tiny antennas (which fit easily because wavelengths are millimeters long) to focus radio energy into narrow, steerable beams directly toward the user (**beamforming**). This directional gain compensates for path loss and reduces interference to other users.
- **Go Deeper:** Because beams are narrow, the gNodeB and UE must continuously perform beam tracking/sweeping to keep beams aligned as the user moves or rotates the phone.
- **Likely Follow-Up:** What are the three main 5G service categories? (eMBB for high bandwidth, URLLC for ultra-low latency, and mMTC for massive IoT density.)
- **Common Trap:** Assuming higher frequency always means faster speed at the same range; without directional beamforming, mmWave range would be unusably short.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A 2.4 GHz office deployment has 6 Access Points in close proximity. How should channels be assigned, and why?
- **Solution:** Assign only channels **1, 6, and 11** (assuming 20 MHz channel width) in an alternating pattern so adjacent APs do not share the same channel. Because 2.4 GHz channels are spaced 5 MHz apart but occupy 20–22 MHz, 1, 6, and 11 are the only three mutually non-overlapping channels.

**Problem 2:** An 802.11 link transmits 1,000-byte payloads at 100 Mbps PHY rate. Total fixed overhead (DIFS + Backoff + SIFS + PHY headers + MAC headers + ACK) per transmission is 160 µs. What is the effective throughput without frame aggregation, and what does it become if 10 frames are aggregated into one A-MPDU (with a single 160 µs overhead + 20 µs per extra subframe)?
- **Solution:**
  - *Single frame:* Payload = $8,000\text{ bits}$. TX time = $8000 / 100\text{ Mbps} = 80\text{ }\mu\text{s}$. Total time = $80 + 160 = 240\text{ }\mu\text{s}$. Throughput = $8000 / 240\text{ }\mu\text{s} = 33.33\text{ Mbps}$.
  - *10-frame A-MPDU:* Payload = $80,000\text{ bits}$. TX time = $800\text{ }\mu\text{s}$. Overhead = $160 + 9 \times 20 = 340\text{ }\mu\text{s}$. Total time = $1140\text{ }\mu\text{s}$. Throughput = $80,000 / 1140\text{ }\mu\text{s} \approx 70.18\text{ Mbps}$.

---

## 14. Further Reading
- [IEEE 802.11 Working Group](https://www.ieee802.org/11/)
- [3GPP 5G System Architecture (TS 23.501)](https://www.3gpp.org/specifications-technologies/specifications-by-series)
- [Wi-Fi Alliance — Wi-Fi 6 / 6E / 7 Overview](https://www.wi-fi.org/discover-wi-fi)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: SDN and NFV Overview](./01-sdn-and-nfv-overview.md)
