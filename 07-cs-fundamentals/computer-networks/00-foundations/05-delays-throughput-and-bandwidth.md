# Delays, Throughput, and Bandwidth

> **Summary:** End-to-end packet latency is the sum of transmission, propagation, queuing, and processing delays, while sustained throughput is bounded by the bottleneck link and Bandwidth-Delay Product (BDP).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Circuit vs Packet Switching](./04-circuit-vs-packet-switching.md) |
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
Network performance is governed by four distinct **nodal delay** components and two capacity metrics:
1. **Processing Delay ($T_{\text{proc}}$):** Time a router takes to inspect headers, check bit errors, and determine the output port.
2. **Queuing Delay ($T_q$):** Time a packet waits in an outbound buffer behind other packets.
3. **Transmission Delay ($T_t$):** Time to push all $L$ bits of the packet onto the wire at link rate $R$: $T_t = L / R$.
4. **Propagation Delay ($T_p$):** Time for a single bit's electromagnetic/optical signal to travel distance $d$ at medium speed $s$: $T_p = d / s$.

Meanwhile, **Bandwidth** is the raw link bit rate ($R$), **Throughput** is the actual rate of bits delivered end-to-end (bounded by the **bottleneck link**), and **Goodput** is the application-payload-only delivery rate.

## 2. Why It Exists
Engineers often confuse "higher bandwidth" with "lower latency." Separating these four delays explains why:
1. Upgrading from 100 Mbps to 10 Gbps **does not** reduce the speed-of-light latency between New York and London ($T_p$ stays the same).
2. Large packets suffer from $T_t$, while small packets across continents are dominated by $T_p$.
3. Under heavy load, $T_q$ explodes non-linearly, causing tail latency spikes and jitter.

## 3. Intuition & Analogy
Imagine a **tollbooth and a highway** with a caravan of 10 cars:
- **Transmission Delay ($T_t$):** How long it takes the tollbooth to wave all 10 cars through the gate (depends on caravan size $L$ and tollbooth service rate $R$).
- **Propagation Delay ($T_p$):** How long it takes one car to drive down the 100 km highway at the speed limit (depends on distance $d$ and physical speed $s$).
- **Queuing Delay ($T_q$):** How long your caravan waits behind other cars already backed up at the tollbooth.
- **Processing Delay ($T_{\text{proc}}$):** How long the toll attendant takes to read your license plate and decide which lane you belong in.

## 4. How It Works
```mermaid
flowchart LR
    A["Packet Arrives at Router"] -->|"T_proc: Inspect header"| B["Outbound Queue"]
    B -->|"T_q: Wait in buffer"| C["NIC Serializer"]
    C -->|"T_t = L / R: Push bits onto wire"| D["Physical Medium (Distance d, Speed s)"]
    D -->|"T_p = d / s: Signal travels"| E["Next Hop Receives Packet"]
```

### Core Formulas
- **Total Single-Hop Nodal Delay:**
  $$T_{\text{nodal}} = T_{\text{proc}} + T_q + T_t + T_p = T_{\text{proc}} + T_q + \frac{L}{R} + \frac{d}{s}$$
- **Typical Propagation Speeds ($s$):**
  - Vacuum / Free space: $c \approx 3 \times 10^8\,\text{m/s}$
  - Copper / Fiber-optic cable: $s \approx 2 \times 10^8\,\text{m/s}$ (since refractive index of glass $n \approx 1.5$, $c/1.5 = 2 \times 10^8\,\text{m/s}$)
- **Traffic Intensity ($\rho$):** $\rho = \frac{L \cdot a}{R}$ where $a$ is average packet arrival rate (packets/s). As $\rho \to 1$, queuing delay $T_q \to \infty$.
- **Bandwidth-Delay Product (BDP):**
  $$\text{BDP} = R \times \text{RTT} \quad (\text{or } R \times T_p \text{ for one-way pipe})$$
  BDP represents the maximum number of bits "in flight" on the wire at any instant—and thus the minimum TCP window size needed to saturate the link.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Transmission Delay ($T_t$)** | $L / R$: time to serialize a packet of $L$ bits onto a link of rate $R$ bps. |
| **Propagation Delay ($T_p$)** | $d / s$: time for a physical signal to travel distance $d$ at speed $s$. |
| **Queuing Delay ($T_q$)** | Variable time spent waiting in a router's output buffer before serialization. |
| **Processing Delay ($T_{\text{proc}}$)** | Time to parse headers, verify checksums, and perform routing table lookup. |
| **RTT (Round-Trip Time)** | Time for a small packet to travel from client to server and back ($\approx 2 T_p + \text{queues}$). |
| **Bandwidth-Delay Product (BDP)** | $R \times \text{RTT}$; total bits needed in flight to keep a full-duplex pipe 100% full. |
| **Throughput vs Goodput** | Throughput = total bits/sec delivered at L3/L4; Goodput = useful application bytes/sec excluding headers/retransmissions. |
| **Bottleneck Link** | The slowest link along an end-to-end path, capping maximum achievable throughput ($\min_i R_i$). |

## 6. Worked Example / Numerical
*(Verified via Python script in `E:\Learning\cs-scratch\`)*

**Problem:** A **1,500-byte** packet is sent over a **2,000 km** fiber-optic link ($s = 2 \times 10^8\,\text{m/s}$) with bandwidth $R = 100\,\text{Mbps}$. Assume queuing delay $T_q = 0.2\,\text{ms}$ and processing delay $T_{\text{proc}} = 0.05\,\text{ms}$.
1. Compute $T_t$, $T_p$, and total one-way delay $T_{\text{total}}$.
2. Compute the **RTT** (ignoring return queuing/processing) and the **Bandwidth-Delay Product (BDP)** in bits and bytes.

**Solution:**
1. **Packet Size in Bits:**
   $$L = 1500\,\text{bytes} \times 8 = 12{,}000\,\text{bits}$$
2. **Transmission Delay ($T_t$):**
   $$T_t = \frac{L}{R} = \frac{12{,}000\,\text{bits}}{100 \times 10^6\,\text{bps}} = 0.00012\,\text{s} = 0.1200\,\text{ms}$$
3. **Propagation Delay ($T_p$):**
   $$T_p = \frac{d}{s} = \frac{2{,}000 \times 10^3\,\text{m}}{2 \times 10^8\,\text{m/s}} = 0.010\,\text{s} = 10.0000\,\text{ms}$$
4. **Total One-Way Delay:**
   $$T_{\text{total}} = T_t + T_p + T_q + T_{\text{proc}} = 0.12 + 10.00 + 0.20 + 0.05 = 10.3700\,\text{ms}$$
   Notice that **96.4%** of the delay is speed-of-light propagation ($10\,\text{ms}$), not transmission!
5. **RTT and BDP:**
   $$\text{RTT} = 2 \times T_p = 20.00\,\text{ms} = 0.02\,\text{s}$$
   $$\text{BDP} = R \times \text{RTT} = 100 \times 10^6\,\text{bps} \times 0.02\,\text{s} = 2{,}000{,}000\,\text{bits} = 250{,}000\,\text{bytes} = 250.00\,\text{KB}$$
   To keep this 100 Mbps WAN pipe 100% busy, the sender must keep **250 KB** of unacknowledged data in flight!

## 7. Advantages, Disadvantages & Trade-Offs
| Metric / Design Choice | Trade-Off |
| :--- | :--- |
| **Larger Packet Size ($L$)** | Reduces header overhead percentage (higher goodput), but increases $T_t$ and head-of-line blocking for interactive packets behind it. |
| **Larger Router Buffers** | Absorbs short traffic bursts without dropping packets, but inflates worst-case queuing delay $T_q$ (**bufferbloat**). |
| **Higher Link Bandwidth ($R$)** | Shrinks $T_t$ and increases throughput, but increases BDP—requiring larger TCP buffers to actually utilize the speed over WANs. |

## 8. Comparison Table
| Delay Type | Formula / Cause | Depends on Packet Size ($L$)? | Depends on Distance ($d$)? | Depends on Congestion? |
| :--- | :--- | :--- | :--- | :--- |
| **Transmission ($T_t$)** | $L / R$ | Yes (linear) | No | No |
| **Propagation ($T_p$)** | $d / s$ | No | Yes (linear) | No |
| **Queuing ($T_q$)** | Buffer wait | Indirectly (bursts) | No | Yes (explodes as $\rho \to 1$) |
| **Processing ($T_{\text{proc}}$)** | Header/lookup | Usually constant | No | Slightly (CPU load) |

## 9. Real-World Usage
- **CDN & Edge Computing:** Because $T_p$ is bound by physics ($c/1.5$), CDNs place servers in local cities to cut $d$ from 5,000 km to 50 km—dropping RTT from ~50 ms to ~1 ms.
- **TCP Window Scaling (RFC 7323):** Classic 16-bit TCP receive windows cap at 64 KB. On high-BDP links (e.g., 1 Gbps at 50 ms RTT -> BDP = 6.25 MB), TCP window scaling is mandatory to reach full throughput.
- **Bufferbloat & Active Queue Management (AQM):** Modern routers use **FQ-CoDel** or **CAKE** to keep $T_q$ low for interactive flows instead of letting giant FIFO buffers fill up.

## 10. Common Misconceptions
1. **"Upgrading from 100 Mbps to 1 Gbps makes `ping` 10x faster."**
   - *Correction:* `ping` sends tiny ~64-byte packets whose $T_t$ is microseconds; `ping` RTT is dominated by $T_p$ (distance) and $T_q$, so upgrading bandwidth barely changes `ping` unless the old link was saturated.
2. **"Throughput equals the bandwidth of your local NIC."**
   - *Correction:* End-to-end throughput is capped by the **bottleneck link** ($\min R_i$) along the path, packet loss, and TCP window limits.
3. **"Light in fiber travels at $3 \times 10^8\,\text{m/s}$."**
   - *Correction:* Glass has a refractive index of ~1.5, so light in fiber travels at $\approx 2 \times 10^8\,\text{m/s}$ (~5 µs per km one-way, or ~1 ms per 100 km round-trip).

## 11. Quick Revision
- $T_{\text{total}} = T_{\text{proc}} + T_q + T_t + T_p$.
- $T_t = L / R$ (packet size / bit rate); $T_p = d / s$ (distance / signal speed).
- Fiber speed $s \approx 2 \times 10^8\,\text{m/s}$ (5 µs/km one-way).
- **Throughput** $\le \min(\text{link rates along path})$; **Goodput** = app payload / time.
- **BDP** $= R \times \text{RTT}$ = bits in flight needed to saturate the link.
- **1-Minute Spoken Interview Answer:** "Total packet latency has four components: processing delay to inspect headers, queuing delay waiting in router buffers, transmission delay $L/R$ to push the packet's bits onto the wire, and propagation delay $d/s$ for the signal to travel across the physical medium. Crucially, bandwidth only shrinks transmission delay—it cannot beat the speed of light in propagation delay, which is why CDNs move content closer to users. Meanwhile, end-to-end throughput is capped by the slowest bottleneck link on the path and by the Bandwidth-Delay Product, $R \times \text{RTT}$, which tells us how much unacknowledged data must be in flight to keep a WAN pipe full."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between transmission delay and propagation delay?</summary>

- **Concise Answer (2–5 sentences):** Transmission delay ($T_t = L/R$) is the time required to push all bits of a packet onto the link and depends on packet size and bandwidth. Propagation delay ($T_p = d/s$) is the time for a single bit's signal to travel from sender to receiver and depends only on physical distance and medium speed.
- **Go Deeper:** Think of transmission delay as how fast a firehose fills a bucket, and propagation delay as how long it takes the first drop of water to reach the end of a long hose.
- **Likely Follow-Up:** *Does increasing link speed from 1 Gbps to 10 Gbps reduce propagation delay?* No—signal speed in fiber remains $\approx 2 \times 10^8\,\text{m/s}$.
- **Common Trap:** Saying propagation delay depends on packet size or bandwidth.
</details>

<details>
<summary>2. [Basic] What is the difference between bandwidth, throughput, and goodput?</summary>

- **Concise Answer (2–5 sentences):** Bandwidth is the theoretical maximum bit rate of a link. Throughput is the actual rate of bits delivered over the network in practice (limited by bottlenecks, contention, and loss), while goodput measures only useful application-layer payload bits per second, excluding protocol headers and retransmissions.
- **Go Deeper:** For example, on a 100 Mbps link, TCP/IP/Ethernet headers plus 2% packet loss might yield 92 Mbps throughput and 87 Mbps goodput.
- **Likely Follow-Up:** *If a path has 1 Gbps -> 50 Mbps -> 10 Gbps links, what is the maximum throughput?* 50 Mbps (the bottleneck link).
- **Common Trap:** Using "bandwidth" and "throughput" interchangeably in performance debugging.
</details>

<details>
<summary>3. [Basic] What is the Bandwidth-Delay Product (BDP) and why does it matter for TCP?</summary>

- **Concise Answer (2–5 sentences):** BDP equals link bandwidth multiplied by Round-Trip Time ($R \times \text{RTT}$), representing how many bits can be "in flight" on the network pipe simultaneously. If a sender's TCP window is smaller than the BDP, the sender stops and waits for ACKs before the pipe is full, underutilizing the link.
- **Go Deeper:** On a 1 Gbps transatlantic link with 80 ms RTT, $\text{BDP} = 10^9 \times 0.08 = 80\,\text{Mbits} = 10\,\text{MB}$. Without TCP Window Scaling (default 64 KB cap), throughput is capped at $64\,\text{KB} / 0.08\,\text{s} \approx 6.4\,\text{Mbps}$.
- **Likely Follow-Up:** *How do you compute the maximum throughput of a window-limited TCP flow?* $\text{Throughput} \le \text{Window Size} / \text{RTT}$.
- **Common Trap:** Multiplying by one-way delay when the problem asks for round-trip window sizing (though one-way BDP is $R \times T_p$, TCP must wait a full RTT for ACKs).
</details>

<details>
<summary>4. [Intermediate] Why does queuing delay behave non-linearly as link utilization approaches 100%?</summary>

- **Concise Answer (2–5 sentences):** By queueing theory (e.g., M/M/1 model, where average wait scales with $\frac{\rho}{1-\rho}$), as traffic intensity $\rho$ approaches 1.0, any random burst causes the queue to grow faster than it drains, making queuing delay shoot toward infinity.
- **Go Deeper:** That is why well-engineered networks target 40–70% peak utilization rather than 99%—the last 20% of utilization causes catastrophic tail latency (p99 spikes).
- **Likely Follow-Up:** *What happens if the router buffer is finite?* Once the buffer is full, packets are tail-dropped, causing TCP retransmissions and sawtooth throughput drops.
- **Common Trap:** Assuming a 95% utilized link only has slightly higher latency than a 50% utilized link.
</details>

<details>
<summary>5. [Intermediate] What is bufferbloat, and how does it hurt interactive traffic?</summary>

- **Concise Answer (2–5 sentences):** Bufferbloat occurs when routers or modems have excessively large FIFO buffers that stay perpetually full during bulk uploads/downloads. Instead of dropping a packet early to signal TCP to slow down, the router queues packets for hundreds of milliseconds, ruining latency for gaming, VoIP, and DNS.
- **Go Deeper:** Active Queue Management (AQM) algorithms like CoDel and FQ-CoDel detect standing queues and drop/ECN-mark packets early, keeping queues shallow.
- **Likely Follow-Up:** *Why didn't larger buffers help throughput?* Once the queue is full, throughput is already at 100% of the bottleneck link; extra buffer only adds pure latency!
- **Common Trap:** Thinking "bigger router buffers always mean better network performance."
</details>

<details>
<summary>6. [Intermediate] If 10 flows share a single bottleneck link of 100 Mbps, what is the fair-share throughput, and how do small vs large flows interact?</summary>

- **Concise Answer (2–5 sentences):** Under ideal max-min fairness, each flow gets $100 / 10 = 10\,\text{Mbps}$. However, in a shared FIFO queue, a large bulk download ("elephant flow") can fill the queue and inflict high queuing delay on tiny interactive flows ("mice flows") unless Fair Queuing (FQ) isolates them.
- **Go Deeper:** FQ-CoDel hashes flows into separate sub-queues so small DNS/SSH/ACK packets bypass the bulk download queue.
- **Likely Follow-Up:** *Why do delayed ACKs hurt download speed?* Because if ACK packets get stuck behind outbound upload traffic in a bloated uplink queue, the sender cannot advance its window smoothly.
- **Common Trap:** Assuming all 10 flows share latency equally without Fair Queuing.
</details>

<details>
<summary>7. [Advanced] Why can hollow-core fiber or low-Earth-orbit (LEO) satellites beat standard terrestrial fiber on propagation delay?</summary>

- **Concise Answer (2–5 sentences):** Standard glass fiber slows light down by a refractive index of ~1.5 ($s \approx 2 \times 10^8\,\text{m/s}$). Both hollow-core fiber (light through air/vacuum) and LEO satellites (radio through vacuum at $3 \times 10^8\,\text{m/s}$) travel ~50% faster per kilometer, which can beat winding terrestrial fiber routes over very long distances.
- **Go Deeper:** High-frequency trading firms pay millions for microwave towers and hollow-core fiber between Chicago and New Jersey solely to shave milliseconds off $T_p$.
- **Likely Follow-Up:** *Why don't geostationary (GEO) satellites beat fiber?* GEO satellites orbit at ~35,786 km, giving a minimum RTT of ~240–500 ms just from altitude!
- **Common Trap:** Confusing GEO satellite latency (~500 ms RTT) with LEO satellite latency (~25–40 ms RTT).
</details>

<details>
<summary>8. [Advanced] How does HTTP/1.1's 1-request-at-a-time model suffer on high-BDP links compared to HTTP/2 and HTTP/3?</summary>

- **Concise Answer (2–5 sentences):** Over a high-RTT WAN link, sequential request-response cycles waste an entire RTT per asset instead of filling the BDP pipe. HTTP/2 and HTTP/3 multiplex dozens of concurrent requests over a single connection, keeping the pipe saturated and amortizing handshake RTTs.
- **Go Deeper:** Even with HTTP/2, TCP's single-stream ordering causes Transport-level head-of-line blocking if one packet drops; HTTP/3 over QUIC eliminates this by giving each stream independent loss recovery.
- **Likely Follow-Up:** *How did HTTP/1.1 work around this?* Browsers opened 6 parallel TCP connections per domain and used domain sharding, which hurt TCP congestion control and TLS handshake overhead.
- **Common Trap:** Thinking compression alone fixes high-RTT web page load times; reducing round-trips is usually far more impactful.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Compute $T_t$ and $T_p$ for a 1,000-byte packet sent over a 500 km copper link ($s = 2 \times 10^8\,\text{m/s}$) at $R = 10\,\text{Mbps}$.
   - **Solution:**
     - $T_t = \frac{1000 \times 8}{10 \times 10^6} = 0.0008\,\text{s} = 0.8\,\text{ms}$.
     - $T_p = \frac{500 \times 10^3}{2 \times 10^8} = 0.0025\,\text{s} = 2.5\,\text{ms}$.

2. **Problem:** A transatlantic link has $R = 10\,\text{Gbps}$ and $\text{RTT} = 80\,\text{ms}$. What is the BDP in Megabytes (MB, base 10)?
   - **Solution:** $\text{BDP} = 10 \times 10^9\,\text{bps} \times 0.08\,\text{s} = 8 \times 10^8\,\text{bits} = 10^8\,\text{bytes} = 100\,\text{MB}$.

## 14. Further Reading
- [RFC 7323 — TCP Extensions for High Performance (Window Scaling)](https://datatracker.ietf.org/doc/html/rfc7323)
- [RFC 8290 — The Flow Queue CoDel Packet Scheduler and Active Queue Management Algorithm](https://datatracker.ietf.org/doc/html/rfc8290)
- [Cloudflare — What is Latency / Throughput?](https://www.cloudflare.com/learning/performance/glossary/what-is-latency/)

---
**Navigation:** [Previous: Circuit vs Packet Switching](./04-circuit-vs-packet-switching.md) | [Module Index](./README.md) | [Next: Network Devices](./06-network-devices.md)
