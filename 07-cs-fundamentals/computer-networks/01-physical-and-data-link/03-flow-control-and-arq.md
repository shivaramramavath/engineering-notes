# Flow Control and ARQ (Stop-and-Wait, Go-Back-N, Selective Repeat)

> **Summary:** Sliding-window Automatic Repeat Request (ARQ) protocols—Stop-and-Wait, Go-Back-N, and Selective Repeat—prevent fast senders from overwhelming slow receivers and recover lost frames via ACKs, timers, and pipelining.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Delays, Throughput, and Bandwidth](../00-foundations/05-delays-throughput-and-bandwidth.md), [Framing and Error Detection](./01-framing-and-error-detection.md) |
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
**Flow control** paces a sender so it does not overflow a receiver's buffer, while **ARQ (Automatic Repeat Request)** combines error detection with acknowledgments (ACKs/NAKs) and timeouts to guarantee reliable delivery:
- **Stop-and-Wait ARQ:** Sender transmits 1 frame and waits for its ACK before sending the next (window size $W = 1$).
- **Go-Back-N (GBN) ARQ:** Sender pipelines up to $W \le 2^k - 1$ frames; receiver accepts frames strictly in order (receiver window = 1) and discards out-of-order frames, forcing the sender to retransmit from the lost frame onward.
- **Selective Repeat (SR) ARQ:** Sender pipelines up to $W \le 2^{k-1}$ frames; receiver buffers out-of-order frames (receiver window = $W$) and ACKs them individually, so only the lost frame is retransmitted.

## 2. Why It Exists
1. **Buffer protection:** A 10 Gbps server can overwhelm a slow IoT receiver's 64 KB buffer in microseconds without flow control.
2. **Loss recovery:** Links drop or corrupt frames.
3. **Link utilization on high-BDP paths:** Waiting 1 RTT per frame (Stop-and-Wait) wastes >80% of bandwidth on WANs; **pipelining** (GBN/SR) keeps the pipe full.

## 3. Intuition & Analogy
Imagine **mailing 10 numbered boxes** to a friend across the country:
- **Stop-and-Wait:** You mail Box 1, wait 5 days for a text saying "Got Box 1," then mail Box 2. Painfully slow!
- **Go-Back-N:** You mail Boxes 1, 2, 3, 4, 5 back-to-back. If Box 2 gets lost, your friend throws Boxes 3, 4, and 5 in the trash because they want Box 2 next—so you have to re-mail 2, 3, 4, and 5.
- **Selective Repeat:** You mail Boxes 1–5. Box 2 is lost, so your friend stores 3, 4, and 5 on their porch and texts "Got 3, 4, 5—just resend Box 2!"

## 4. How It Works
```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    Note over S,R: Go-Back-N (Loss of Frame 1)
    S->>R: Frame 0
    R-->>S: ACK 0
    S->>R: Frame 1 (Lost!)
    S->>R: Frame 2 (Out of order -> Discarded!)
    S->>R: Frame 3 (Out of order -> Discarded!)
    Note over S: Timeout for Frame 1
    S->>R: Retransmit Frame 1
    S->>R: Retransmit Frame 2
    S->>R: Retransmit Frame 3
```

### Core Efficiency Formulas (Error-Free Link)
Let $T_t = L / R$ be frame transmission time, $T_p = d / s$ be one-way propagation delay, and $a = T_p / T_t$ (assuming negligible ACK transmission time and processing delay):
- **Stop-and-Wait Efficiency ($\eta_{\text{SW}}$):**
  $$\eta_{\text{SW}} = \frac{T_t}{T_t + 2 T_p} = \frac{1}{1 + 2a}$$
- **Sliding Window Efficiency (GBN / SR) with Window Size $W$:**
  $$\eta = \min\left(1,\; \frac{W}{1 + 2a}\right)$$
  To achieve 100% link utilization, $W \ge 1 + 2a$.
- **Maximum Window Sizes for $k$-bit Sequence Numbers:**
  - **Go-Back-N:** $W_{\text{sender}} \le 2^k - 1$, $W_{\text{receiver}} = 1$.
  - **Selective Repeat:** $W_{\text{sender}} = W_{\text{receiver}} \le 2^{k-1}$.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **ARQ (Automatic Repeat Request)** | Reliable delivery using error detection, ACKs, timeouts, and retransmissions. |
| **Pipelining** | Sending multiple unacknowledged frames in flight simultaneously to fill the BDP pipe. |
| **Sliding Window ($W$)** | Range of sequence numbers a sender can have in flight without waiting for ACKs. |
| **Cumulative ACK** | `ACK n` confirms receipt of all frames up through $n$ (used in GBN and TCP). |
| **Selective ACK (SACK)** | Confirms specific out-of-order frames received beyond a gap (used in SR and TCP SACK). |
| **Sequence Number Wrap-Around** | Ambiguity if window size exceeds $2^k - 1$ (GBN) or $2^{k-1}$ (SR), causing a new frame to look like an old retransmission. |

## 6. Worked Example / Numerical
*(Verified via Python script in `E:\Learning\cs-scratch\`)*

**Problem:** A link has bandwidth $R = 1\,\text{Mbps}$, frame size $L = 1000\,\text{bytes}$ ($8000\,\text{bits}$), and one-way propagation delay $T_p = 20\,\text{ms}$. Sequence numbers use $k = 3$ bits (values `0..7`). Assume negligible ACK size and error-free transmission.
Calculate the link utilization ($\eta$) and effective throughput for:
1. **Stop-and-Wait**
2. **Go-Back-N** (using max valid window $W_{\text{GBN}}$)
3. **Selective Repeat** (using max valid window $W_{\text{SR}}$)

**Solution:**
1. **Compute $T_t$ and $a$:**
   $$T_t = \frac{8000\,\text{bits}}{10^6\,\text{bps}} = 8\,\text{ms}$$
   $$a = \frac{T_p}{T_t} = \frac{20\,\text{ms}}{8\,\text{ms}} = 2.5$$
   $$1 + 2a = 1 + 2(2.5) = 6$$
2. **Stop-and-Wait ($W = 1$):**
   $$\eta_{\text{SW}} = \frac{1}{1 + 2a} = \frac{1}{6} \approx 16.67\%$$
   $$\text{Throughput}_{\text{SW}} = 0.1667 \times 1\,\text{Mbps} \approx 166.7\,\text{kbps}$$
3. **Go-Back-N (3-bit seq $\implies W_{\max} = 2^3 - 1 = 7$):**
   $$\eta_{\text{GBN}} = \min\left(1, \frac{7}{6}\right) = 100.00\%$$
   $$\text{Throughput}_{\text{GBN}} = 1.00\,\text{Mbps}$$
4. **Selective Repeat (3-bit seq $\implies W_{\max} = 2^{3-1} = 4$):**
   $$\eta_{\text{SR}} = \min\left(1, \frac{4}{6}\right) = \frac{2}{3} \approx 66.67\%$$
   $$\text{Throughput}_{\text{SR}} = 0.6667 \times 1\,\text{Mbps} \approx 666.7\,\text{kbps}$$
   *(Note: On an error-free link, GBN allows a larger window $2^k-1=7$ than SR's $2^{k-1}=4$ for the same 3-bit header; however, as soon as packet loss occurs, GBN wastes bandwidth retransmitting $W$ frames per loss whereas SR retransmits only 1!)*

## 7. Advantages, Disadvantages & Trade-Offs
| Protocol | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Stop-and-Wait** | Minimal memory (1 buffer), simple 1-bit sequence number (`0`/`1`), zero out-of-order complexity. | Terrible utilization whenever $2 T_p \gg T_t$ (high-BDP WANs/satellites). |
| **Go-Back-N** | Simple receiver (needs only 1 buffer, discards out-of-order); larger max window ($2^k - 1$). | Retransmitting an entire window of $W$ frames on a single packet loss wastes huge bandwidth on high-BDP or lossy links. |
| **Selective Repeat** | Retransmits only the exact lost frame(s); best efficiency under packet loss. | Requires $W$-frame buffer at receiver, per-frame timers/tracking, and smaller max window ($2^{k-1}$) per $k$ bits. |

## 8. Comparison Table
| Feature | Stop-and-Wait | Go-Back-N (GBN) | Selective Repeat (SR) |
| :--- | :--- | :--- | :--- |
| **Sender Window** | $1$ | Up to $2^k - 1$ | Up to $2^{k-1}$ |
| **Receiver Window** | $1$ | $1$ | Up to $2^{k-1}$ |
| **Out-of-Order Handling** | N/A | Discarded | Buffered and ACKed |
| **ACK Type** | Individual (`0`/`1`) | Cumulative | Individual / Selective |
| **Retransmission on 1 Loss** | 1 frame | Up to $W$ frames | 1 frame |
| **Efficiency (No Loss)** | $\frac{1}{1+2a}$ | $\min(1, \frac{W}{1+2a})$ | $\min(1, \frac{W}{1+2a})$ |

## 9. Real-World Usage
- **TCP (Layer 4):** Historically behaved like Go-Back-N (cumulative ACKs), and modern TCP uses **Fast Retransmit + SACK (Selective Acknowledgment, RFC 2018)**—combining GBN's cumulative ACKs with SR's selective retransmission!
- **QUIC (RFC 9000):** Uses Selective Repeat-style ACK ranges over a huge 62-bit packet number space (never wraps!).
- **Wi-Fi (802.11n/ac/ax):** Uses **Block ACK** at Layer 2—a Selective Repeat mechanism that sends a bitmap of which aggregated frames arrived.
- **TFTP:** Classic example of Stop-and-Wait over UDP (painfully slow over WANs).

## 10. Common Misconceptions
1. **"Selective Repeat always beats Go-Back-N even with zero packet loss."**
   - *Correction:* With a fixed $k$-bit sequence number and *zero* loss, GBN's max window ($2^k - 1$) is nearly **double** SR's ($2^{k-1}$), so GBN can saturate a link with fewer sequence-number bits. SR wins decisively once *errors/losses* occur.
2. **"Flow control and congestion control are the same thing."**
   - *Correction:* **Flow control** protects the *receiver's* buffer (end-to-end pacing via `rwnd`). **Congestion control** protects the *network's* intermediate routers/links from overload (`cwnd`).
3. **"Stop-and-Wait doesn't need sequence numbers."**
   - *Correction:* It needs a **1-bit sequence number (`0` and `1`)** so the receiver can tell a duplicate retransmission (when an ACK was lost) apart from the next new frame!

## 11. Quick Revision
- **Stop-and-Wait:** $W=1$, 1-bit seq (`0`/`1`), $\eta = \frac{1}{1+2a}$ where $a = T_p / T_t$.
- **Go-Back-N:** Sender $W \le 2^k - 1$, Receiver $W = 1$, cumulative ACKs, discards out-of-order.
- **Selective Repeat:** Sender = Receiver $W \le 2^{k-1}$, buffers out-of-order, retransmits only lost frames.
- **Flow control** (protects receiver) $\ne$ **Congestion control** (protects network).
- **1-Minute Spoken Interview Answer:** "Flow control prevents a fast sender from overflowing a receiver's buffer, while ARQ handles reliable delivery over lossy links. Stop-and-Wait sends one frame per round-trip, which gives efficiency $1/(1+2a)$ and wastes bandwidth on high-latency links. Sliding-window protocols pipeline up to $W$ frames: Go-Back-N keeps the receiver simple by discarding out-of-order frames and using cumulative ACKs, allowing $W \le 2^k - 1$, but wastes bandwidth retransmitting the whole window on a single loss. Selective Repeat buffers out-of-order frames and retransmits only the lost frame, at the cost of receiver buffering and a smaller max window of $2^{k-1}$."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does Stop-and-Wait ARQ need a 1-bit sequence number (`0` and `1`)?</summary>

- **Concise Answer (2–5 sentences):** If Frame `0` arrives safely at the receiver, the receiver delivers it and sends `ACK 0`. If that `ACK 0` is lost in transit, the sender times out and retransmits Frame `0`; without a 1-bit sequence number, the receiver wouldn't know whether the arriving frame is a duplicate of the old frame or a brand-new frame.
- **Go Deeper:** The Alternating Bit Protocol (ABP) is the formal name for Stop-and-Wait with a 1-bit sequence number.
- **Likely Follow-Up:** *What happens if an ACK is merely delayed rather than lost?* The 1-bit sequence number still prevents duplicate delivery, though late ACKs in pipelined protocols require larger sequence spaces.
- **Common Trap:** Thinking Stop-and-Wait needs 0 bits of sequence number because $W = 1$.
</details>

<details>
<summary>2. [Basic] What is the difference between Flow Control and Congestion Control?</summary>

- **Concise Answer (2–5 sentences):** Flow control prevents a fast sender from overwhelming a slow receiver's finite buffer (e.g., TCP's advertised receive window `rwnd`). Congestion control prevents senders from overwhelming shared intermediate routers and links in the network (e.g., TCP's `cwnd`).
- **Go Deeper:** In TCP, the effective sending window is $\min(\text{cwnd}, \text{rwnd})$.
- **Likely Follow-Up:** *Which one is relevant if a supercomputer sends to a tiny microcontroller over a 10 Gbps LAN?* Flow control (`rwnd`), because the network isn't congested—the receiver's memory is!
- **Common Trap:** Treating them as synonyms.
</details>

<details>
<summary>3. [Basic] Why is the maximum window size in Go-Back-N $2^k - 1$ instead of $2^k$?</summary>

- **Concise Answer (2–5 sentences):** With $k=2$ bits (`0,1,2,3`), if $W = 2^2 = 4$, the sender could transmit frames `0, 1, 2, 3`. If all 4 arrive and all 4 ACKs are lost, the sender retransmits `0, 1, 2, 3`; the receiver, now expecting the *new* frame `0`, cannot distinguish the retransmitted `0` from a new `0` and accepts duplicate data! Limiting $W \le 2^k - 1$ avoids this overlap.
- **Go Deeper:** With $W = 3$, the receiver expects `3`, so a retransmitted `0, 1, 2` is immediately recognized as old and discarded.
- **Likely Follow-Up:** *What is the limit for Selective Repeat with $k=2$ bits?* $2^{k-1} = 2$.
- **Common Trap:** Answering $2^k$ for Go-Back-N.
</details>

<details>
<summary>4. [Intermediate] Why is Selective Repeat's maximum window size $2^{k-1}$ (half the sequence space)?</summary>

- **Concise Answer (2–5 sentences):** Because a Selective Repeat receiver buffers out-of-order frames and advances its window whenever the lowest expected frame arrives, the receiver's window can sit up to $W$ positions ahead of the sender's window if ACKs are lost. To ensure the sender's current window and the receiver's advanced window never overlap on the same sequence number, we require $W_{\text{sender}} + W_{\text{receiver}} \le 2^k$, giving $W \le 2^{k-1}$.
- **Go Deeper:** For $k=3$ (`0..7`), if $W=5$ and sender sends `0..4` which all arrive (receiver advances window to `5,6,7,0,1`), and all ACKs are lost, a retransmitted `0` falls inside the receiver's new window (`0` is accepted as new!). With $W=4$, receiver advances to `4,5,6,7`, completely disjoint from `0,1,2,3`.
- **Likely Follow-Up:** *What happens if you violate this rule in practice?* Silent data corruption (old frames accepted as new).
- **Common Trap:** Remembering the formula $2^{k-1}$ without being able to explain the disjoint sender/receiver window overlap.
</details>

<details>
<summary>5. [Intermediate] Compare Go-Back-N and Selective Repeat efficiency when frame loss probability is $p = 10\%$.</summary>

- **Concise Answer (2–5 sentences):** Under loss, Go-Back-N retransmits not only the lost frame but also up to $W-1$ subsequent frames that were already transmitted, causing throughput to collapse when $W$ (BDP) is large. Selective Repeat only retransmits the single lost frame, keeping utilization close to $1 - p$.
- **Go Deeper:** Roughly, GBN efficiency under loss is $\approx \frac{1 - p}{1 + 2ap}$ (for large $W$), whereas SR efficiency is $\approx 1 - p$ (when $W \ge 1 + 2a$).
- **Likely Follow-Up:** *How does TCP avoid GBN's collapse without pure SR?* TCP uses Fast Retransmit (3 duplicate ACKs) and SACK (RFC 2018) so it only resends missing segments.
- **Common Trap:** Claiming GBN and SR always have the same efficiency.
</details>

<details>
<summary>6. [Intermediate] A 10 Mbps link has $T_p = 15\,\text{ms}$ and frame size 1,500 bytes. What minimum window size $W$ achieves 100% utilization?</summary>

- **Concise Answer (2–5 sentences):** $T_t = (1500 \times 8) / 10^7 = 1.2\,\text{ms}$. Then $a = T_p / T_t = 15 / 1.2 = 12.5$. For 100% utilization, $W \ge 1 + 2a = 1 + 2(12.5) = 26$ frames.
- **Go Deeper:** With GBN, we need $2^k - 1 \ge 26 \implies k \ge 5$ bits ($2^5 - 1 = 31$). With SR, we need $2^{k-1} \ge 26 \implies k \ge 6$ bits ($2^5 = 32$).
- **Likely Follow-Up:** *What is the Stop-and-Wait efficiency on this same link?* $1 / 26 \approx 3.85\%$.
- **Common Trap:** Forgetting to convert 1,500 bytes to 12,000 bits before dividing by 10 Mbps.
</details>

<details>
<summary>7. [Advanced] Why does Stop-and-Wait efficiency also suffer when ACK frames are large or processing delay is non-zero?</summary>

- **Concise Answer (2–5 sentences):** The textbook formula $\frac{1}{1+2a}$ assumes $T_{t,\text{ack}} \approx 0$ and $T_{\text{proc}} \approx 0$. Including them gives $\eta = \frac{T_t}{T_t + 2T_p + T_{t,\text{ack}} + 2T_{\text{proc}}}$, which lowers efficiency further—and is why protocols **piggyback** ACKs onto reverse data frames when traffic is bidirectional.
- **Go Deeper:** Piggybacking saves both an extra frame header and an extra channel contention cycle (especially important in Wi-Fi!).
- **Likely Follow-Up:** *What if the receiver has no reverse data to send immediately?* It waits briefly (Delayed ACK, e.g., 40–200 ms in TCP) before sending a standalone ACK.
- **Common Trap:** Blindly applying $1/(1+2a)$ when a problem explicitly gives a non-negligible ACK transmission time.
</details>

<details>
<summary>8. [Advanced] How does HTTP/2 or Wi-Fi Block-ACK apply sliding-window concepts?</summary>

- **Concise Answer (2–5 sentences):** Both generalize sliding-window flow control: HTTP/2 uses per-stream and connection-level `WINDOW_UPDATE` frames to prevent a fast sender from saturating an application receiver's memory, while Wi-Fi (802.11n+) aggregates up to 64+ MPDUs into one transmission and uses a Selective-Repeat **Block ACK** bitmap to acknowledge them in a single response, amortizing MAC overhead.
- **Go Deeper:** Notice how the exact same ARQ and sliding-window principles appear at Layer 2 (Wi-Fi), Layer 4 (TCP/QUIC), and Layer 7 (HTTP/2).
- **Likely Follow-Up:** *Why couldn't Wi-Fi just rely on TCP's sliding window instead of Layer 2 Block ACK?* Wireless links have high transient bit-error rates (~1–5%); fixing losses locally at L2 in microseconds prevents TCP from misinterpreting wireless noise as network congestion and halving `cwnd`.
- **Common Trap:** Thinking ARQ only exists at Layer 4 (TCP).
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A 2 Mbps link has $T_p = 10\,\text{ms}$ and frame size $L = 500\,\text{bytes}$ ($4000\,\text{bits}$).
   - (a) Find $T_t$ and $a$.
   - (b) Find Stop-and-Wait utilization.
   - (c) Find GBN utilization with $W = 5$.
   - **Solution:**
     - (a) $T_t = 4000 / (2 \times 10^6) = 2\,\text{ms}$. $a = 10 / 2 = 5$.
     - (b) $\eta_{\text{SW}} = \frac{1}{1 + 2(5)} = \frac{1}{11} \approx 9.09\%$.
     - (c) $\eta_{\text{GBN}} = \min\left(1, \frac{5}{11}\right) \approx 45.45\%$.

2. **Problem:** A protocol uses a 4-bit sequence number ($0..15$). What is the maximum sender window size for (a) Go-Back-N and (b) Selective Repeat?
   - **Solution:** (a) $2^4 - 1 = 15$. (b) $2^{4-1} = 8$.

## 14. Further Reading
- [RFC 2018 — TCP Selective Acknowledgment Options (SACK)](https://datatracker.ietf.org/doc/html/rfc2018)
- [Tanenbaum & Wetherall — Computer Networks (Ch. 3: Elementary Data Link Protocols)](https://csc-knu.github.io/sys-prog/books/Andrew%20S.%20Tanenbaum%20-%20Computer%20Networks.pdf)

---
**Navigation:** [Previous: Error Correction and Hamming Code](./02-error-correction-hamming.md) | [Module Index](./README.md) | [Next: MAC and Multiple Access](./04-mac-and-multiple-access.md)
