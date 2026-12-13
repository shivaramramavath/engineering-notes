# MAC and Multiple Access Protocols (ALOHA, CSMA/CD, CSMA/CA)

> **Summary:** Medium Access Control (MAC) protocols coordinate how multiple nodes share a broadcast channel—spanning random access (ALOHA, CSMA/CD for wired Ethernet, CSMA/CA for Wi-Fi), controlled access, and channelization.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Flow Control and ARQ](./03-flow-control-and-arq.md), [Network Devices](../00-foundations/06-network-devices.md) |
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
The **MAC (Medium Access Control)** sublayer of Layer 2 governs who gets to transmit on a shared broadcast medium (radio airwaves, coax bus, or half-duplex hub). Protocols fall into three families:
1. **Channel Partitioning:** TDMA (time slots), FDMA (frequency bands), CDMA (orthogonal spreading codes).
2. **Random Access:** **Pure ALOHA**, **Slotted ALOHA**, **CSMA/CD** (Carrier Sense Multiple Access with Collision Detection—classic Ethernet), and **CSMA/CA** (Collision Avoidance—IEEE 802.11 Wi-Fi).
3. **Taking Turns (Controlled Access):** Polling, Token Passing (Token Ring / FDDI).

## 2. Why It Exists
When multiple stations share one medium (e.g., 20 laptops on one Wi-Fi channel), simultaneous transmissions interfere and corrupt every overlapping frame. MAC protocols maximize shared channel throughput while preventing deadlocks, starvation, and endless collisions.

## 3. Intuition & Analogy
Imagine a **crowded dinner table conversation**:
- **Pure ALOHA:** Everyone speaks whenever they feel like it. If two people talk at once, both stop and try again after a random pause.
- **Slotted ALOHA:** Everyone can only start speaking at the tick of a metronome (halving the collision window!).
- **CSMA/CD (Wired Ethernet):** Listen before speaking; if someone starts talking at the exact same moment, *immediately stop* mid-sentence, say "sorry," and wait a random backoff.
- **CSMA/CA (Wi-Fi):** You can't hear others clearly while you're shouting, so you listen first, wait a polite random countdown, optionally raise your hand first (**RTS/CTS**), and wait for the listener to nod (**ACK**).

## 4. How It Works
```mermaid
flowchart TD
    Start["Frame Ready to Send"] --> Sense["Listen to Medium (Carrier Sense)"]
    Sense -->|"Busy"| Wait["Wait until Idle (+ DIFS in Wi-Fi)"]
    Sense -->|"Idle"| Mode{"Wired (CSMA/CD)<br/>or Wireless (CSMA/CA)?"}
    Mode -->|"CSMA/CD"| TxCD["Transmit & Monitor Wire"]
    TxCD -->|"Collision Detected!"| Jam["Send Jam Signal +<br/>Binary Exponential Backoff"]
    Jam --> Sense
    TxCD -->|"No Collision"| DoneCD["Frame Sent"]
    Mode -->|"CSMA/CA"| Backoff["Random Backoff Countdown<br/>(+ optional RTS/CTS)"]
    Backoff --> TxCA["Transmit Full Frame"]
    TxCA --> Ack{"ACK Received?"}
    Ack -->|"Yes"| DoneCA["Success"]
    Ack -->|"No (Collision/Loss)"| DoubleCW["Double Contention Window<br/>Retry"]
    DoubleCW --> Sense
```

### Key Mechanics
- **Pure ALOHA:** Vulnerable period = $2 T_t$ (any overlap before or after start causes collision). Max throughput $S = G e^{-2G} \implies S_{\max} = \frac{1}{2e} \approx 18.4\%$ (at $G = 0.5$).
- **Slotted ALOHA:** Synchronized slots of length $T_t$; vulnerable period = $T_t$. Max throughput $S = G e^{-G} \implies S_{\max} = \frac{1}{e} \approx 36.8\%$ (at $G = 1$).
- **CSMA/CD (802.3 Half-Duplex):**
  - **Binary Exponential Backoff:** After $c$ collisions (capped at $c = 10$, max 16 attempts), pick random $k \in [0, 2^{\min(c,10)} - 1]$ and wait $k \times \text{slotTime}$.
  - **Minimum Frame Size Condition:** To guarantee the sender detects a collision *before* finishing transmission, frame transmission time must satisfy:
    $$T_t \ge 2 T_p \implies L_{\min} = 2 T_p \cdot R$$
- **CSMA/CA (802.11 Wi-Fi):**
  - Cannot detect collisions while transmitting (self-interference drowns out remote signals) and suffers from the **Hidden Node Problem** (A and C both hear B, but A cannot hear C).
  - Uses **DIFS/SIFS** interframe spacing, **Random Backoff**, mandatory **Layer 2 ACKs**, and optional **RTS/CTS** (Virtual Carrier Sensing via **NAV** timer) to reserve the airwaves around the receiver.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Carrier Sense (CS)** | Listening to the medium before transmitting to check if another station is active. |
| **Collision Detection (CD)** | Monitoring the medium *while* transmitting to abort immediately upon collision (wired only). |
| **Collision Avoidance (CA)** | Using backoff timers, IFS gaps, RTS/CTS, and ACKs to minimize collisions (wireless). |
| **Binary Exponential Backoff** | Doubling the random contention window $[0, 2^c - 1]$ after each collision to adapt to congestion. |
| **Hidden Node Problem** | Two wireless nodes out of range of each other collide at a shared Access Point; solved by RTS/CTS. |
| **Exposed Node Problem** | A wireless node unnecessarily defers because it hears a nearby transmitter communicating with a distant receiver. |
| **NAV (Network Allocation Vector)** | Virtual carrier-sense countdown timer in Wi-Fi frames telling neighbors how long the channel is reserved. |

## 6. Worked Example / Numerical
*(Verified via Python script in `E:\Learning\cs-scratch\`)*

### Part A: CSMA/CD Minimum Frame Size
**Problem:** A half-duplex **100 Mbps** Ethernet segment spans a maximum collision-domain diameter of $d = 2{,}500\,\text{m}$ with signal propagation speed $s = 2 \times 10^8\,\text{m/s}$. What is the minimum frame size $L_{\min}$ required for CSMA/CD to always detect collisions?

**Solution:**
1. **One-way propagation delay ($T_p$):**
   $$T_p = \frac{d}{s} = \frac{2500\,\text{m}}{2 \times 10^8\,\text{m/s}} = 12.5\,\mu\text{s}$$
2. **Worst-case Round-Trip Collision Detection Time ($2 T_p$):**
   $$2 T_p = 2 \times 12.5\,\mu\text{s} = 25.0\,\mu\text{s}$$
   *(Worst case: A starts at $t=0$; B starts just before A's signal arrives at $t = T_p - \epsilon$; collision reaches A at $t \approx 2 T_p$.)*
3. **Minimum Frame Size ($L_{\min}$):**
   $$L_{\min} = 2 T_p \times R = 25.0 \times 10^{-6}\,\text{s} \times 100 \times 10^6\,\text{bps} = 2{,}500\,\text{bits} = 312.5\,\text{bytes} \to 313\,\text{bytes}$$
   *(Note: Classic 10 Mbps Ethernet over 2,500 m with repeaters had a $51.2\,\mu\text{s}$ slot time $\implies 51.2\,\mu\text{s} \times 10\,\text{Mbps} = 512\,\text{bits} = 64\,\text{bytes}$! When 100 Mbps Fast Ethernet kept the 64-byte minimum frame, it shrunk the max collision diameter to ~200–412 m.)*

### Part B: Pure vs Slotted ALOHA Throughput
**Problem:** A shared channel has $1\,\text{Mbps}$ capacity. Compare maximum achievable throughput under Pure ALOHA vs Slotted ALOHA.
- **Pure ALOHA:** $S_{\max} = \frac{1}{2e} \approx 0.1839 \implies 183.9\,\text{kbps}$.
- **Slotted ALOHA:** $S_{\max} = \frac{1}{e} \approx 0.3679 \implies 367.9\,\text{kbps}$ (exactly **2x** Pure ALOHA).

## 7. Advantages, Disadvantages & Trade-Offs
| Protocol | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **ALOHA** | Zero coordination overhead; works with bursts of tiny packets. | Low peak efficiency (18.4% / 36.8%); unstable under heavy load without backoff. |
| **CSMA/CD** | Near-100% efficiency when lightly loaded; immediate collision abort. | Requires half-duplex; max distance shrinks as speed rises ($L_{\min} = 2 T_p R$); obsolete in full-duplex switched Ethernet. |
| **CSMA/CA** | Works over wireless RF where simultaneous listen-while-talk is impossible; RTS/CTS solves hidden nodes. | High control overhead (DIFS/SIFS, backoff, ACKs, RTS/CTS) caps Wi-Fi goodput at ~50–70% of PHY rate. |

## 8. Comparison Table
| Feature | Pure ALOHA | Slotted ALOHA | CSMA/CD | CSMA/CA |
| :--- | :--- | :--- | :--- | :--- |
| **Medium** | Shared / Radio | Shared / Radio | Wired (Half-Duplex) | Wireless (RF) |
| **Listen Before Talk?** | No | No | Yes | Yes |
| **Collision Detection?** | No (ACK timeout) | No (ACK timeout) | Yes (while transmitting) | No (ACK timeout) |
| **Max Utilization** | $1/(2e) \approx 18.4\%$ | $1/e \approx 36.8\%$ | High (if $T_t \gg 2 T_p$) | Moderate (overhead + backoff) |
| **Hidden Node Fix?** | No | No | N/A (wired) | Yes (RTS/CTS + NAV) |
| **Modern Standard** | LoRaWAN / Satellite RACH | Cellular RACH | Legacy 10/100BASE-T hubs | IEEE 802.11 (Wi-Fi) |

## 9. Real-World Usage
- **Switched Ethernet (1G/10G/100G):** Full-duplex point-to-point links eliminated collisions, so **CSMA/CD is disabled** on modern switched Ethernet—though Ethernet *kept* the 64-byte minimum frame size for backward compatibility!
- **Wi-Fi (802.11a/b/g/n/ac/ax/be):** Uses **CSMA/CA** (DCF/EDCA) as its core MAC; Wi-Fi 6 (802.11ax) also adds **OFDMA** scheduled resource units so APs can serve multiple clients simultaneously without pure contention.
- **Cellular (4G LTE / 5G NR):** Uses **Slotted ALOHA** on the Random Access Channel (RACH) when a phone first wakes up to request a scheduled time-frequency grant.

## 10. Common Misconceptions
1. **"Modern Gigabit Ethernet uses CSMA/CD."**
   - *Correction:* Gigabit+ switched Ethernet runs in **full-duplex** mode on dedicated switch ports with separate TX/RX paths; CSMA/CD is only for legacy **half-duplex** hubs/coax.
2. **"Wi-Fi uses CSMA/CD just like Ethernet."**
   - *Correction:* Wi-Fi uses **CSMA/CA** because a wireless radio's own transmission is orders of magnitude stronger than any remote signal at its antenna, making simultaneous collision detection practically impossible.
3. **"RTS/CTS is enabled for every Wi-Fi frame by default."**
   - *Correction:* RTS/CTS adds two extra control frames per packet, so it is typically only triggered above a configured frame-size threshold (`RTS Threshold`) or when hidden-node interference is high.

## 11. Quick Revision
- **Pure ALOHA:** Vulnerable = $2T_t$, max = $18.4\%$. **Slotted ALOHA:** Vulnerable = $T_t$, max = $36.8\%$.
- **CSMA/CD (Wired half-duplex):** Listen -> Send + Detect -> Jam + Binary Exponential Backoff; requires $L_{\min} \ge 2 T_p R$ (64 bytes for classic Ethernet).
- **CSMA/CA (Wi-Fi):** Listen -> DIFS + Random Backoff -> Send -> wait SIFS -> ACK; optional **RTS/CTS** solves **Hidden Node**.
- Modern full-duplex switched Ethernet disables CSMA/CD completely.
- **1-Minute Spoken Interview Answer:** "MAC protocols coordinate how multiple devices share a broadcast medium. ALOHA transmits without listening, capping efficiency at 18.4% for pure and 36.8% for slotted ALOHA. Wired half-duplex Ethernet improved this with CSMA/CD—listening before talking, detecting collisions mid-transmission, and backing off exponentially—which requires a minimum frame size of $2 T_p R$ (64 bytes in classic Ethernet) so senders always detect collisions before finishing a frame. Wi-Fi cannot detect collisions while transmitting and faces the hidden node problem, so it uses CSMA/CA: random backoff, short SIFS/DIFS spacing, mandatory Layer 2 ACKs, and optional RTS/CTS handshakes. Today, full-duplex switched Ethernet has retired CSMA/CD, while CSMA/CA remains central to Wi-Fi."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is Slotted ALOHA twice as efficient as Pure ALOHA?</summary>

- **Concise Answer (2–5 sentences):** In Pure ALOHA, a frame of duration $T_t$ collides with any frame starting within $T_t$ before it or $T_t$ after it, creating a vulnerable window of $2 T_t$. In Slotted ALOHA, stations only start at fixed slot boundaries, shrinking the vulnerable window to $T_t$ and doubling peak throughput from $1/(2e) \approx 18.4\%$ to $1/e \approx 36.8\%$.
- **Go Deeper:** The trade-off is that Slotted ALOHA requires global clock/slot synchronization across all stations.
- **Likely Follow-Up:** *At what offered load $G$ do they peak?* Pure ALOHA peaks at $G = 0.5$ frames/slot-time; Slotted ALOHA peaks at $G = 1.0$.
- **Common Trap:** Confusing offered load $G$ with carried throughput $S$.
</details>

<details>
<summary>2. [Basic] Why can't Wi-Fi use CSMA/CD like wired Ethernet?</summary>

- **Concise Answer (2–5 sentences):** First, a Wi-Fi radio's own transmit power is millions of times stronger than an incoming signal at its antenna, so it cannot hear another station colliding while it is transmitting. Second, wireless range limits create the **Hidden Node Problem**, where two senders can both hit the Access Point without ever hearing each other.
- **Go Deeper:** Therefore, Wi-Fi uses CSMA/CA with explicit Layer 2 ACKs—if no ACK returns after SIFS, the sender assumes a collision or loss occurred and doubles its contention window.
- **Likely Follow-Up:** *Does full-duplex wireless exist?* Only in specialized research/military radios with active self-interference cancellation; standard Wi-Fi is half-duplex per channel.
- **Common Trap:** Saying Wi-Fi doesn't use CSMA/CD "because radio waves are slower than copper" (both travel at ~$2–3 \times 10^8\,\text{m/s}$).
</details>

<details>
<summary>3. [Basic] What is the Hidden Node Problem in Wi-Fi, and how does RTS/CTS solve it?</summary>

- **Concise Answer (2–5 sentences):** The Hidden Node Problem occurs when Station A and Station C are both in range of Access Point B, but out of range of each other (e.g., behind a wall). Both sense the air as idle and transmit simultaneously, colliding at B. RTS/CTS solves this: A sends Request-to-Send to B, and B broadcasts Clear-to-Send, which C hears and sets its NAV timer to stay silent.
- **Go Deeper:** Because CTS is broadcast *from the AP*, every node in the AP's cell hears the reservation even if they couldn't hear A.
- **Likely Follow-Up:** *What is the Exposed Node Problem?* When B transmits to A, nearby node C hears B and needlessly defers even though C wants to transmit to D (which wouldn't interfere with A).
- **Common Trap:** Thinking RTS/CTS eliminates collisions between RTS frames themselves; two hidden nodes can still collide on RTS, but RTS is tiny (~20 bytes) compared to a 1500-byte data frame!
</details>

<details>
<summary>4. [Intermediate] Derive why CSMA/CD requires $L_{\min} \ge 2 \cdot T_p \cdot R$.</summary>

- **Concise Answer (2–5 sentences):** Suppose Station A at one end of the cable starts sending at $t=0$. Its signal reaches Station B at the far end at $t = T_p$; if B starts transmitting at $t = T_p - \epsilon$, the collision occurs near B and takes another $T_p$ to propagate back to A, arriving at $t \approx 2 T_p$. If A already finished sending its frame before $2 T_p$, A would falsely assume the frame succeeded—so transmission time $L/R$ must be at least $2 T_p$.
- **Go Deeper:** That is why Ethernet pads short payloads (like a 28-byte ARP packet) with zeros up to 46 bytes of data (+ 18 bytes Ethernet header/FCS = 64 bytes).
- **Likely Follow-Up:** *Why couldn't 10 Gbps Ethernet support CSMA/CD over 2,500 meters?* At 10 Gbps, $2 T_p R = 25\,\mu\text{s} \times 10^{10} = 250{,}000\,\text{bits} \approx 31\,\text{KB}$ minimum frame size!
- **Common Trap:** Using $1 \times T_p$ instead of $2 \times T_p$ (forgetting the round-trip back to the sender).
</details>

<details>
<summary>5. [Intermediate] How does Binary Exponential Backoff work in Ethernet and Wi-Fi?</summary>

- **Concise Answer (2–5 sentences):** After the $c$-th consecutive collision on a frame, a station picks a uniform random integer $k \in \{0, 1, \dots, 2^c - 1\}$ (with $c$ capped, e.g. at 10 in Ethernet) and waits $k \times \text{slotTime}$ before retrying. Doubling the contention window exponentially reduces the probability of repeated collisions as more stations contend.
- **Go Deeper:** In Ethernet, after 16 consecutive failures, the MAC aborts and drops the frame. Note also the "capture effect": the station that wins resets its $c=0$, while losers keep larger $c$, temporarily favoring the winner.
- **Likely Follow-Up:** *Why is randomness essential in backoff?* Deterministic fixed backoff would cause the same two colliding stations to collide again forever in lockstep.
- **Common Trap:** Thinking the station *always* waits the maximum $2^c - 1$ slots rather than picking randomly from $[0, 2^c - 1]$.
</details>

<details>
<summary>6. [Intermediate] Explain the purpose of SIFS and DIFS in IEEE 802.11 Wi-Fi.</summary>

- **Concise Answer (2–5 sentences):** SIFS (Short Interframe Space) is a very short wait used before high-priority control responses like ACKs and CTS, while DIFS (Distributed IFS, longer than SIFS) is the minimum idle time a station must wait before contending to start a *new* data frame. Because $\text{SIFS} < \text{DIFS}$, an ACK or CTS always wins the channel before any other station can jump in.
- **Go Deeper:** Wi-Fi QoS (802.11e EDCA) extends this with AIFS (Arbitration IFS), giving voice/video shorter AIFS than background bulk traffic.
- **Likely Follow-Up:** *Does a station still run a random backoff after waiting DIFS?* Yes, if the channel was busy or after sending a frame, it counts down a random backoff slot timer.
- **Common Trap:** Thinking SIFS and DIFS have the same duration.
</details>

<details>
<summary>7. [Advanced] Why does a single slow 802.11b/g client drag down the throughput of an entire Wi-Fi cell ("802.11 performance anomaly")?</summary>

- **Concise Answer (2–5 sentences):** CSMA/CA gives every contending station roughly equal *packet-transmission opportunities* rather than equal *airtime*. A distant slow client sending a 1500-byte frame at 1 Mbps occupies the shared airwaves for ~12 ms, whereas a fast client at 600 Mbps needs only ~20 µs—so the slow client monopolizes >99% of airtime and starves fast clients.
- **Go Deeper:** Modern Wi-Fi APs mitigate this using **Airtime Fairness** scheduling and Wi-Fi 6 **OFDMA**, allocating equal airtime rather than equal frame counts.
- **Likely Follow-Up:** *How does Frame Aggregation (A-MPDU) help fast clients?* It lets fast clients pack dozens of frames into one transmission opportunity, amortizing DIFS/backoff/ACK overhead.
- **Common Trap:** Assuming a fast Wi-Fi 6 laptop gets its full speed regardless of legacy/far-away clients on the same channel.
</details>

<details>
<summary>8. [Advanced] Compare Channel Partitioning (TDMA/FDMA/CDMA) vs Random Access (CSMA) for bursty vs steady workloads.</summary>

- **Concise Answer (2–5 sentences):** Channel partitioning (TDMA/FDMA) guarantees zero collisions and bounded latency under heavy load, but wastes each user's dedicated slice when traffic is bursty and only 1 user is active. Random access (CSMA) lets 1 active user burst at 100% of the channel rate with near-zero delay, but degrades under heavy contention.
- **Go Deeper:** Modern 5G and Wi-Fi 6/7 hybridize both: random access (RACH / contention) for initial requests or light load, and scheduled OFDMA/TDMA grants for heavy or real-time traffic.
- **Likely Follow-Up:** *How does CDMA allow all users to transmit at the same time on the same frequency?* Each user multiplies their signal by a unique orthogonal spreading code (chip sequence) so receivers can correlate out the desired user's signal.
- **Common Trap:** Claiming TDMA is always faster than CSMA; for 1 active user out of 100, TDMA gives 1/100th speed while CSMA gives ~100%!
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A 10 Mbps Ethernet bus has length $d = 1{,}000\,\text{m}$ and signal speed $s = 2 \times 10^8\,\text{m/s}$. What is the minimum frame size $L_{\min}$ in bytes for CSMA/CD?
   - **Solution:** $T_p = 1000 / (2 \times 10^8) = 5\,\mu\text{s}$. $2 T_p = 10\,\mu\text{s}$. $L_{\min} = 10 \times 10^{-6} \times 10 \times 10^6 = 100\,\text{bits} = 12.5 \to 13\,\text{bytes}$ (though IEEE 802.3 enforces 64 bytes for 2,500 m + repeaters).

2. **Problem:** In a Slotted ALOHA system, $N$ stations generate frames at a total combined rate of $G = 0.8$ frames per slot. What is the throughput $S$ (fraction of slots carrying successful frames)?
   - **Solution:** $S = G e^{-G} = 0.8 \times e^{-0.8} \approx 0.8 \times 0.4493 \approx 0.3595$ (35.95%).

## 14. Further Reading
- [IEEE 802.3 Ethernet Standard (CSMA/CD)](https://standards.ieee.org/standard/802_3-2022.html)
- [IEEE 802.11 Wireless LAN MAC Specification](https://standards.ieee.org/standard/802_11-2020.html)

---
**Navigation:** [Previous: Flow Control and ARQ](./03-flow-control-and-arq.md) | [Module Index](./README.md) | [Next: Ethernet and Switching](./05-ethernet-and-switching.md)
