# TCP Congestion Control

> **Summary:** TCP congestion control dynamically adjusts the sender's congestion window (`cwnd`) using Slow Start, AIMD (Congestion Avoidance), Fast Retransmit/Fast Recovery, or modern algorithms like CUBIC and BBR to maximize link utilization without collapsing router queues.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [TCP Reliability and Flow Control](./04-tcp-reliability-and-flow-control.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
**TCP congestion control** is a sender-side feedback loop that estimates available network capacity and bounds unacknowledged bytes in flight via the **congestion window (`cwnd`)**, keeping `in_flight <= min(rwnd, cwnd)`. Classic loss-based algorithms (Tahoe, Reno, NewReno, CUBIC) probe for bandwidth until packet loss occurs, whereas model-based algorithms (**BBR**) directly estimate bottleneck bandwidth and minimum RTT to avoid filling router buffers.

## 2. Why It Exists
If every host transmitted at full NIC speed (`rwnd` only), shared bottleneck routers would suffer **buffer overflow**, massive queuing delay (**bufferbloat**), and **congestion collapse**—where almost all bandwidth is wasted retransmitting dropped packets (as happened on the early ARPANET/Internet in 1986). Congestion control ensures **stability, high utilization, and fairness** across competing flows.

## 3. Intuition & Analogy
Imagine merging onto a highway with **no traffic signs**:
- **Slow Start:** You accelerate quickly (doubling speed each second) until you reach a cautious threshold (`ssthresh`).
- **Congestion Avoidance (AIMD):** You gently add +1 mph per mile (`Additive Increase`) to test if traffic stays smooth.
- **3 Duplicate ACKs (Mild congestion):** You tap the brakes and cut speed in half (`Multiplicative Decrease`).
- **RTO Timeout (Gridlock):** You stop completely and restart from 1st gear (`cwnd = 1 MSS`).
- **BBR:** Instead of accelerating until you rear-end someone (packet loss), you watch the spacing of cars ahead (delivery rate) and the minimum travel time (min RTT) to cruise right at the highway's sweet spot.

## 4. How It Works
```mermaid
stateDiagram-v2
    [*] --> SlowStart: cwnd = IW (e.g. 10 MSS)
    SlowStart --> CongestionAvoidance: cwnd >= ssthresh
    SlowStart --> FastRecovery: 3 Dup ACKs (Reno)
    SlowStart --> SlowStart: RTO Timeout (ssthresh=cwnd/2, cwnd=1)
    CongestionAvoidance --> FastRecovery: 3 Dup ACKs (ssthresh=cwnd/2, cwnd=ssthresh+3)
    CongestionAvoidance --> SlowStart: RTO Timeout (ssthresh=cwnd/2, cwnd=1)
    FastRecovery --> CongestionAvoidance: New ACK arrives (cwnd=ssthresh)
    FastRecovery --> SlowStart: RTO Timeout
```

1. **Slow Start (`cwnd < ssthresh`):**
   - `cwnd` starts at Initial Window (`IW`, historically `1–4 MSS`, modern Linux `10 MSS` per RFC 6928).
   - Every ACK increases `cwnd` by `1 MSS`, so `cwnd` **doubles every RTT** (exponential growth!).
2. **Congestion Avoidance / AIMD (`cwnd >= ssthresh`):**
   - **Additive Increase:** `cwnd` grows by `~1 MSS` per RTT (`cwnd += MSS * (MSS / cwnd)` per ACK).
3. **Loss Detection & Recovery (TCP Reno vs Tahoe):**
   - **3 Duplicate ACKs (Fast Retransmit):** Indicates mild loss (packets are still flowing). `ssthresh = max(cwnd / 2, 2 MSS)`.
     - *Tahoe:* Resets `cwnd = 1 MSS` (enters Slow Start).
     - *Reno (Fast Recovery):* Sets `cwnd = ssthresh + 3 MSS`, retransmits the lost segment immediately, and drops to `cwnd = ssthresh` (Congestion Avoidance) when the new ACK arrives.
   - **RTO Timeout:** Severe congestion. Both Tahoe and Reno set `ssthresh = cwnd / 2` and reset `cwnd = 1 MSS` (Slow Start).
4. **CUBIC (RFC 9438, Linux/Windows/macOS default):**
   - Replaces linear AIMD with a **cubic function** of time since the last loss event—growing fast far from the previous max `W_max`, flattening near `W_max`, and probing aggressively again afterward, making it scale far better on high-BDP links.
5. **BBR (Bottleneck Bandwidth and RTT):**
   - Ignores random packet loss as the primary signal; probes **bottleneck bandwidth (`BtlBw`)** and **minimum RTT (`RTprop`)** to pace packets at `BtlBw`, keeping queues nearly empty and dramatically cutting latency.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`cwnd` (Congestion Window)** | Sender-side limit (in bytes or MSS) on unacknowledged data in flight to avoid network congestion. |
| **`ssthresh` (Slow Start Threshold)** | Window size at which TCP transitions from exponential Slow Start to linear Congestion Avoidance. |
| **Slow Start** | Exponential probing phase (`cwnd` doubles every RTT) used at connection start or after an RTO timeout. |
| **AIMD** | Additive Increase (`+1 MSS/RTT`), Multiplicative Decrease (`cwnd / 2` on loss)—produces the classic TCP sawtooth. |
| **Fast Retransmit** | Retransmitting a missing segment immediately upon receiving **3 duplicate ACKs**, without waiting for RTO. |
| **Fast Recovery** | Skipping Slow Start after 3 duplicate ACKs by setting `cwnd = ssthresh` (halving rather than resetting to 1). |
| **ECN (Explicit Congestion Notification)** | Router marks IP ECN bits (`CE`) instead of dropping packets; receiver echoes `ECE`, sender reduces `cwnd` via `CWR`. |
| **Bufferbloat** | Excessively large router buffers causing huge queuing delays before loss-based TCP detects congestion. |

## 6. Worked Example / Numerical
### Part A: TCP Reno `cwnd` Progression
**Problem:** A TCP Reno connection has `MSS = 1 KB`, initial `cwnd = 1 MSS`, and `ssthresh = 8 MSS`.
- At **RTT 4**, `3 Duplicate ACKs` arrive.
- At **RTT 8**, an `RTO Timeout` occurs.
Trace `cwnd` and `ssthresh` from RTT 0 to RTT 9.

**Step-by-step Trace:**
| RTT | Phase | `cwnd` (MSS) | `ssthresh` (MSS) | Event |
| :---: | :--- | :---: | :---: | :--- |
| **0** | Slow Start | `1` | `8` | Initial state |
| **1** | Slow Start | `2` | `8` | Doubled |
| **2** | Slow Start | `4` | `8` | Doubled |
| **3** | Congestion Avoidance | `8` | `8` | Reached `ssthresh` |
| **4** | Fast Retransmit / Recovery | `9` -> **`4`** | `4` | `cwnd` hit `9` (AI), then **3 Dup ACKs**: `ssthresh = 9/2 = 4` (floor), `cwnd = 4` |
| **5** | Congestion Avoidance | `5` | `4` | `+1 MSS` (Additive Increase) |
| **6** | Congestion Avoidance | `6` | `4` | `+1 MSS` |
| **7** | Congestion Avoidance | `7` | `4` | `+1 MSS` |
| **8** | Slow Start (Timeout!) | `8` -> **`1`** | `4` | `cwnd` hit `8`, then **RTO Timeout**: `ssthresh = 8/2 = 4`, `cwnd = 1` |
| **9** | Slow Start | `2` | `4` | Doubled (`2 < 4`) |

### Part B: Mathis Steady-State Throughput Formula
**Problem:** Estimate TCP Reno's maximum throughput when `MSS = 1,460` bytes, `RTT = 40 ms`, and packet loss probability `p = 0.01%` (`10^-4`).
```text
Throughput ≈ (MSS / RTT) * (1.22 / sqrt(p))
           = ((1,460 * 8 bits) / 0.040 s) * (1.22 / sqrt(0.0001))
           = (292,000 bps) * (1.22 / 0.01)
           = 292,000 * 122 = 35,624,000 bps = 35.62 Mbps
```
Notice how even a tiny `0.01%` packet loss caps TCP Reno at `35.62 Mbps` on a 40 ms path!

## 7. Advantages, Disadvantages & Trade-Offs
- **Loss-Based (Reno / CUBIC):**
  - *Advantage:* Simple, requires zero router cooperation, converges fairly when all flows use the same algorithm.
  - *Disadvantage:* Must **fill router queues until packets drop** (causing bufferbloat latency spikes) and confuses wireless/bit-error loss with congestion.
- **Model-Based (BBR):**
  - *Advantage:* Keeps queues near empty (low latency) and ignores random low-level packet loss.
  - *Trade-off:* Can be unfair to competing CUBIC flows in shallow-buffered bottlenecks (BBRv2/v3 add ECN and loss-sensitivity to improve fairness).

## 8. Comparison Table
| Algorithm | Primary Signal | Growth Function | On 3 Dup ACKs | Key Strength |
| :--- | :--- | :--- | :--- | :--- |
| **TCP Tahoe** | Packet loss | Exponential (SS) + Linear (AI) | `cwnd = 1 MSS` (Slow Start) | Simple, conservative |
| **TCP Reno** | Packet loss | Exponential (SS) + Linear (AI) | `cwnd = cwnd / 2` (Fast Recovery) | Avoids Slow Start on mild loss |
| **TCP CUBIC** | Packet loss | Cubic function of time | `cwnd = 0.7 * cwnd` (beta = 0.7) | Scales to high-BDP WANs |
| **BBR** | `BtlBw` + `minRTT` | Pacing at estimated `BtlBw` | Adjusts pacing/model, no blind halving | Low latency, resilient to random loss |

## 9. Real-World Usage
- **Linux Default:** `net.ipv4.tcp_congestion_control = cubic` (with `bbr` widely enabled on CDNs like Google, Cloudflare, and YouTube).
- **Initial Window (`IW10`):** Modern servers start at `cwnd = 10 MSS` (`~14.6 KB`) instead of `1 MSS` so small web responses finish in the very first RTT without waiting for Slow Start to ramp up.
- **ECN in Datacenters (DCTCP):** Uses Explicit Congestion Notification markings from switches to keep datacenter microsecond-level tail latencies flat.

## 10. Common Misconceptions
- **Misconception 1: "Slow Start grows `cwnd` slowly (linearly)."**
  - *Correction:* Despite its name, Slow Start grows **exponentially** (doubling `cwnd` every RTT). It is only "slow" compared to blasting the entire `rwnd` at line rate on packet 1.
- **Misconception 2: "Packet loss always means network congestion."**
  - *Correction:* On Wi-Fi, cellular, or satellite links, random RF interference drops packets even when queues are empty—causing loss-based TCP (Reno/CUBIC) to unnecessarily halve its speed.
- **Misconception 3: "3 Duplicate ACKs means 3 packets were lost."**
  - *Correction:* 3 Duplicate ACKs means **1 packet was lost**, followed by 3 *subsequent* packets arriving out of order at the receiver.

## 11. Quick Revision
- `cwnd` limits unACKed bytes in flight to protect the network; actual send limit = `min(rwnd, cwnd)`.
- **Slow Start:** `cwnd` doubles every RTT (exponential) until `cwnd >= ssthresh`.
- **Congestion Avoidance (AIMD):** `cwnd` increases by `~1 MSS` per RTT (linear) until loss.
- **3 Dup ACKs (Fast Retransmit/Recovery):** `ssthresh = cwnd / 2`, `cwnd = ssthresh` (Reno); **RTO Timeout:** `ssthresh = cwnd / 2`, `cwnd = 1 MSS` (Slow Start).
- **CUBIC** uses a cubic time curve for high-BDP links; **BBR** estimates `BtlBw` and `minRTT` to avoid bufferbloat.
- **1-Minute Spoken Interview Answer:** "TCP congestion control prevents network collapse by bounding in-flight data with a sender-side congestion window, `cwnd`. It starts in Slow Start, where `cwnd` actually doubles every RTT until reaching `ssthresh`, then switches to Congestion Avoidance—growing linearly via AIMD (`+1 MSS` per RTT). On mild loss signaled by 3 duplicate ACKs, TCP Reno triggers Fast Retransmit and Fast Recovery, halving `cwnd`; on a severe RTO timeout, it resets `cwnd` to `1 MSS`. Modern stacks use CUBIC for better high-BDP scaling, or BBR, which models bottleneck bandwidth and minimum RTT to avoid filling router queues."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is "Slow Start" called Slow Start if `cwnd` grows exponentially?</summary>

- **Concise Answer (2–5 sentences):** It is called "Slow Start" because the connection starts conservatively with a small initial window (e.g., `1–10 MSS`) rather than immediately blasting an entire 64 KB+ `rwnd` into an unknown network. From that small starting point, it doubles `cwnd` every RTT so it can still discover available bandwidth quickly.
- **Go Deeper:** Before Slow Start was introduced by Van Jacobson in 1988, TCP implementations immediately dumped `rwnd` packets onto the wire, causing severe congestion collapse.
- **Likely Follow-Up:** What is the typical initial `cwnd` on modern Linux servers? *Answer:* `10 MSS` (~14.6 KB) per RFC 6928.
- **Common Trap:** Saying Slow Start grows linearly (`+1 MSS` per RTT)—linear growth is **Congestion Avoidance**, not Slow Start.
</details>

<details>
<summary>2. [Basic] Why does TCP treat 3 Duplicate ACKs differently from an RTO timeout?</summary>

- **Concise Answer (2–5 sentences):** Receiving 3 duplicate ACKs proves that subsequent segments are still successfully reaching the receiver, meaning the network is only mildly congested (one packet dropped). An RTO timeout means *no* ACKs arrived at all—indicating severe congestion or a broken path—so TCP reacts much more aggressively by resetting `cwnd = 1 MSS`.
- **Go Deeper:** Wait for 3 duplicate ACKs (rather than 1) avoids false retransmissions caused by minor packet reordering in the network.
- **Likely Follow-Up:** What is the difference between TCP Tahoe and TCP Reno on 3 duplicate ACKs? *Answer:* Both retransmit immediately, but Tahoe drops `cwnd` to `1 MSS` (Slow Start), whereas Reno halves `cwnd` to `ssthresh` (Fast Recovery).
- **Common Trap:** Saying 3 duplicate ACKs means the receiver received 3 corrupted packets.
</details>

<details>
<summary>3. [Basic] Explain AIMD (Additive Increase, Multiplicative Decrease) and why it is fair.</summary>

- **Concise Answer (2–5 sentences):** During Congestion Avoidance, TCP increases `cwnd` additively (`+1 MSS` per RTT) and decreases it multiplicatively (`cwnd / 2` on loss). Mathematically, if two competing flows share a bottleneck, additive increase shifts their bandwidth equally while multiplicative decrease shrinks the larger flow's share by more absolute bytes—causing them to converge to equal fairness.
- **Go Deeper:** This creates the iconic TCP "sawtooth" pattern, where throughput ramps up linearly and drops by half periodically.
- **Likely Follow-Up:** Why not use Additive Increase + Additive Decrease? *Answer:* AIAD would maintain whatever unfair imbalance existed initially and never converge to 50/50 fairness.
- **Common Trap:** Confusing Multiplicative Decrease (`cwnd / 2`) with resetting to `1 MSS` (which only happens on RTO).
</details>

<details>
<summary>4. [Intermediate] How does TCP CUBIC improve on TCP Reno for high-BDP networks?</summary>

- **Concise Answer (2–5 sentences):** On a 10 Gbps, 100 ms RTT link (`BDP ≈ 8,560 MSS`), TCP Reno's `+1 MSS/RTT` additive increase would take over **4,000 RTTs (~7 minutes)** to recover after a single packet loss! **CUBIC** makes `cwnd` growth a cubic function of elapsed time `t` since the last loss (independent of RTT), ramping up quickly toward the previous `W_max`, plateauing there, and probing aggressively beyond it.
- **Go Deeper:** CUBIC also uses a gentler multiplicative decrease factor (`0.7 * cwnd` instead of Reno's `0.5 * cwnd`), preserving more throughput after loss.
- **Likely Follow-Up:** Why does CUBIC's independence from RTT matter? *Answer:* Reno penalizes long-RTT flows (`throughput ∝ 1/RTT`), whereas CUBIC's time-based growth gives fairer bandwidth sharing across different RTTs.
- **Common Trap:** Thinking CUBIC eliminates packet loss—it is still a loss-based algorithm that fills buffers until loss occurs.
</details>

<details>
<summary>5. [Intermediate] How does BBR differ fundamentally from CUBIC and Reno?</summary>

- **Concise Answer (2–5 sentences):** CUBIC and Reno are **loss-based**: they keep increasing `cwnd` until router queues overflow and drop packets, causing latency spikes (bufferbloat). **BBR** is **model-based**: it continuously measures maximum delivery rate (`BtlBw`) and minimum propagation RTT (`RTprop`), pacing packets right at `BtlBw` with an in-flight target of `1–2 * BDP` so router queues stay nearly empty.
- **Go Deeper:** BBR cycles through `Startup`, `Drain`, `ProbeBW`, and `ProbeRTT` phases. Because it doesn't halve throughput on random 1% packet loss, BBR shines on lossy Wi-Fi and long-haul mobile/WAN links.
- **Likely Follow-Up:** What is a known downside of BBRv1? *Answer:* BBRv1 can be overly aggressive against competing CUBIC flows in shallow-buffered networks (which BBRv2/v3 address by respecting loss and ECN signals).
- **Common Trap:** Saying BBR disables congestion control—it replaces *loss-triggered* congestion control with *rate-and-RTT-paced* congestion control.
</details>

<details>
<summary>6. [Intermediate] What is Explicit Congestion Notification (ECN), and how does it work?</summary>

- **Concise Answer (2–5 sentences):** **ECN (RFC 3168)** lets congested routers signal impending congestion *before* dropping packets. The router sets the `CE` (Congestion Experienced) codepoint in the IP header; the receiver echoes this back via the TCP `ECE` flag; and the sender reduces `cwnd` just as if a packet were lost, acknowledging the reduction with the `CWR` flag.
- **Go Deeper:** ECN requires support from sender, receiver, and intermediate routers (e.g., RED/FQ-CoDel AQM queues). It eliminates retransmission delays while still preventing queue overflow.
- **Likely Follow-Up:** Does ECN require retransmission? *Answer:* No—since the packet was marked rather than dropped, no retransmission is needed!
- **Common Trap:** Thinking ECN is a replacement for `cwnd`—it's just an early, lossless congestion *signal* that triggers `cwnd` reduction.
</details>

<details>
<summary>7. [Advanced] What is Bufferbloat, and why does loss-based TCP make it worse?</summary>

- **Concise Answer (2–5 sentences):** **Bufferbloat** is excessive queuing delay caused by oversized, unmanaged FIFO buffers in routers and modems. Because loss-based TCP (Reno/CUBIC) does not slow down until a packet is *dropped*, it completely fills those multi-megabyte buffers first—inflating RTT from 20 ms to 500+ ms for all interactive traffic sharing the link.
- **Go Deeper:** Bufferbloat is solved either in the network via Active Queue Management (**FQ-CoDel**, **CAKE**) that drops/ECN-marks packets early, or at the sender via delay/model-based congestion control (**BBR**).
- **Likely Follow-Up:** Why did router vendors make buffers so large in the first place? *Answer:* To avoid dropping bursty traffic—mistakenly assuming bigger buffers always improve performance.
- **Common Trap:** Thinking larger router buffers increase bandwidth—they only increase *latency* once saturated.
</details>

<details>
<summary>8. [Advanced] What happens to `cwnd` during an idle period in TCP (Slow Start Restart)?</summary>

- **Concise Answer (2–5 sentences):** Per RFC 5681, if a TCP connection sits idle for longer than one RTO (e.g., between HTTP/2 bursts on a persistent connection), the sender should decay `cwnd` back toward the initial window (**Slow Start Restart / SSR**) because old network capacity estimates may no longer be valid.
- **Go Deeper:** In practice, on Linux (`net.ipv4.tcp_slow_start_after_idle = 1` by default), this can hurt bursty HTTP/2 or gRPC traffic over persistent connections, so many high-traffic servers explicitly disable `tcp_slow_start_after_idle = 0` to keep their warmed-up `cwnd`.
- **Likely Follow-Up:** Why might disabling `tcp_slow_start_after_idle` be risky? *Answer:* If network conditions worsened during the idle gap, blasting a large stale `cwnd` can cause a burst of packet drops.
- **Common Trap:** Assuming a persistent keep-alive TCP connection always keeps its peak `cwnd` forever by default.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A TCP Reno flow has `cwnd = 32 KB`, `MSS = 1 KB`, and `ssthresh = 64 KB`. Suppose `3 Duplicate ACKs` arrive. What are the new `ssthresh` and `cwnd` once Fast Recovery finishes (new ACK arrives)?
   - **Solution:** `ssthresh = 32 / 2 = 16 KB`. Upon exiting Fast Recovery, `cwnd = ssthresh = 16 KB` (entering Congestion Avoidance).

2. **Problem:** Using the Mathis formula (`Throughput ≈ (MSS / RTT) * (1.22 / sqrt(p))`), by what factor does TCP Reno throughput drop if packet loss `p` increases by `4x` (from `0.01%` to `0.04%`)?
   - **Solution:** Since `Throughput ∝ 1 / sqrt(p)`, increasing `p` by `4x` reduces throughput by `sqrt(4) = 2x` (cuts throughput in half).

## 14. Further Reading
- [RFC 5681: TCP Congestion Control](https://datatracker.ietf.org/doc/html/rfc5681)
- [RFC 9438: CUBIC for Fast and Long-Distance Networks](https://datatracker.ietf.org/doc/html/rfc9438)
- [RFC 3168: The Addition of Explicit Congestion Notification (ECN) to IP](https://datatracker.ietf.org/doc/html/rfc3168)
- [ACM Queue / Google: BBR Congestion-Based Congestion Control](https://queue.acm.org/detail.cfm?id=3022184)

---
**Navigation:** [Previous: TCP Reliability and Flow Control](./04-tcp-reliability-and-flow-control.md) | [Module Index](./README.md) | [Next: TCP States and TIME_WAIT](./06-tcp-states-and-time-wait.md)
