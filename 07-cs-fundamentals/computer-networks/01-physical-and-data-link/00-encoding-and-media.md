# Encoding and Transmission Media

> **Summary:** Line coding and modulation map digital bitstreams onto physical signals across guided (twisted-pair, coax, fiber) and unguided (RF/wireless) media while preserving clock synchronization and DC balance.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [OSI vs TCP/IP Models](../00-foundations/02-osi-vs-tcp-ip.md), [Delays, Throughput, and Bandwidth](../00-foundations/05-delays-throughput-and-bandwidth.md) |
| **Interview Importance** | Editorial judgement: Common |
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
At Layer 1 (Physical), raw binary data (`0`s and `1`s) must be converted into physical waveforms that propagate over a medium:
- **Baseband Line Coding:** Represents bits as discrete voltage/light pulses (e.g., **NRZ**, **NRZI**, **Manchester**, **4B/5B**, **PAM-4**).
- **Passband Modulation:** Modulates amplitude, frequency, or phase of a high-frequency carrier wave (e.g., **QAM**, **OFDM** in Wi-Fi/5G/cable).
- **Transmission Media:** Divided into **Guided Media** (Twisted-Pair UTP/STP, Coaxial Cable, Single-Mode & Multi-Mode Fiber) and **Unguided Media** (Radio/Wi-Fi, Microwave, Satellite).

## 2. Why It Exists
Sending raw DC voltages (`+5V` for `1`, `0V` for `0` — simple NRZ) over a real wire fails quickly because:
1. **Clock drift:** A long run of `0`s (`00000000`) has zero voltage transitions, so the receiver's clock drifts and cannot tell whether 7 or 8 zeros arrived.
2. **Baseline wander (DC balance):** Long runs of `1`s or `0`s build up a DC offset across transformers/capacitors, distorting bit thresholds.
3. **Noise & Attenuation:** Signals weaken over distance and pick up electromagnetic interference (EMI), requiring shielding, differential signaling, or optical glass.

## 3. Intuition & Analogy
Imagine **flashing a flashlight** across a dark valley to send Morse code:
- If "on for 1 second" = `1` and "off for 1 second" = `0`, staying off for 10 seconds makes your friend lose count of how many `0`s you meant (**clock drift**).
- If instead you *always* flip the switch in the middle of every beat—off-to-on for `1`, on-to-off for `0` (**Manchester encoding**)—your friend always hears/sees a rhythmic beat to stay in sync, at the cost of flipping the switch twice as often!

## 4. How It Works
```text
Bit Stream:      1     0     1     1     0     0
NRZ-L:         +V    -V    +V    +V    -V    -V   (No transition on 00 or 11 -> clock drift!)
Manchester:    -+    +-    -+    -+    +-    +-   (Mid-bit transition on EVERY bit -> self-clocking)
               (0->1 = L->H? IEEE 802.3: 0 = H->L, 1 = L->H; Thomas: opposite)
```

```mermaid
flowchart LR
    Bits["Digital Bits (MAC Frame)"] -->|"Line Coding / Block Code<br/>(e.g., 8b/10b, 64b/66b, PAM-4)"| Tx["Physical Transmitter<br/>(LED/Laser, NIC PHY)"]
    Tx -->|"Guided (UTP / Fiber)<br/>or Unguided (RF)"| Med["Channel<br/>(Attenuation + Noise)"]
    Med --> Rx["Receiver PHY<br/>(Clock Recovery + Equalizer)"]
    Rx --> BitsOut["Recovered Bits"]
```

### Channel Capacity Bounds
- **Nyquist Theorem (Noiseless Channel):** Maximum bit rate for bandwidth $B$ Hz and $V$ discrete signal levels:
  $$C_{\text{Nyquist}} = 2 B \log_2(V)\,\text{bps}$$
- **Shannon-Hartley Theorem (Noisy Channel):** Theoretical maximum bit rate given bandwidth $B$ Hz and Signal-to-Noise Ratio ($\text{SNR}$, linear):
  $$C_{\text{Shannon}} = B \log_2(1 + \text{SNR})\,\text{bps}$$
  where $\text{SNR}_{\text{dB}} = 10 \log_{10}(\text{SNR}_{\text{linear}})$.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Baud Rate (Symbol Rate)** | Number of signal changes (symbols) per second; $\text{Bit Rate} = \text{Baud Rate} \times \text{bits per symbol}$. |
| **NRZ (Non-Return-to-Zero)** | Simple high/low voltage encoding; lacks guaranteed transitions for clock recovery. |
| **Manchester Encoding** | Self-clocking code with a mid-bit transition on every bit (50% baud efficiency). |
| **4B/5B & 64B/66B** | Block codes that map $k$ data bits into $n > k$ wire bits to guarantee transitions with far less overhead than Manchester. |
| **Twisted-Pair (UTP/STP)** | Copper pairs twisted together to cancel electromagnetic crosstalk (Cat5e/Cat6/Cat6a, 100 m max). |
| **Single-Mode vs Multi-Mode Fiber** | SMF uses a tiny ~9 µm core + laser for tens of km; MMF uses a wider 50/62.5 µm core + LED/VCSEL for <550 m. |
| **Attenuation & Crosstalk** | Signal power loss over distance (attenuation) and interference from adjacent wires (crosstalk). |

## 6. Worked Example / Numerical
**Problem:** A noisy communication channel has bandwidth $B = 3\,\text{MHz}$ and $\text{SNR} = 31$ (linear, $\approx 14.91\,\text{dB}$).
1. What is the **Shannon maximum capacity**?
2. If we transmit using **PAM-4** ($V = 4$ signal levels, i.e., 2 bits/symbol) at a symbol rate of $2\,\text{MBaud}$, what is the bit rate, and does it obey Shannon's limit?

**Solution:**
1. **Shannon Capacity:**
   $$C_{\text{Shannon}} = B \log_2(1 + \text{SNR}) = 3 \times 10^6 \times \log_2(1 + 31) = 3 \times 10^6 \times \log_2(32) = 3 \times 10^6 \times 5 = 15\,\text{Mbps}$$
2. **PAM-4 Bit Rate:**
   $$\text{Bits per symbol} = \log_2(4) = 2\,\text{bits/symbol}$$
   $$\text{Bit Rate} = 2 \times 10^6\,\text{baud} \times 2\,\text{bits/symbol} = 4\,\text{Mbps}$$
   Since $4\,\text{Mbps} \le 15\,\text{Mbps}$, reliable transmission is theoretically achievable.

## 7. Advantages, Disadvantages & Trade-Offs
| Medium / Coding | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **UTP Copper (Cat6/6a)** | Cheap, flexible, supports PoE (Power over Ethernet), easy RJ-45 termination. | Limited to 100 m; susceptible to EMI; heavier at high speeds (10G+). |
| **Multi-Mode Fiber (MMF)** | Cheaper optical transceivers than SMF; immune to EMI. | Modal dispersion limits reach to ~100–550 m at 10–100 Gbps. |
| **Single-Mode Fiber (SMF)** | Extreme bandwidth and reach (10–80+ km without repeaters); immune to EMI. | More expensive laser optics and precision splicing. |
| **Manchester vs 64B/66B** | Manchester has simple clock recovery. | Manchester wastes 50% of baud rate (2x clock); 64B/66B costs only ~3% overhead. |

## 8. Comparison Table
| Medium | Max Reach (Typical) | Typical Speeds | EMI Immunity | Cost | Primary Use |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cat5e / Cat6 / Cat6a UTP** | 100 m | 1 – 10 Gbps | Low–Moderate (twisted) | Low | Office drops, PoE APs/cameras |
| **Coaxial (RG-6)** | ~100–500 m | 1–10 Gbps (DOCSIS) | Moderate (shielded) | Low–Med | Cable broadband, RF |
| **Multi-Mode Fiber (OM3/OM4)** | 300–550 m | 10 – 400 Gbps | Complete | Medium | Data center intra-building |
| **Single-Mode Fiber (OS2)** | 10 – 100+ km | 10 – 800+ Gbps | Complete | Higher (optics) | Campus, metro, subsea WANs |
| **Wi-Fi (802.11ax/be)** | 30–100 m | 100 Mbps – Multi-Gbps | Low (shared RF) | Low | Mobile/client access |

## 9. Real-World Usage
- **10BASE-T Ethernet** used Manchester encoding; **100BASE-TX** switched to **4B/5B + MLT-3**; **10GbE+** uses **64B/66B**; **400GbE / PCIe 6.0** uses **PAM-4** (4 voltage/light levels = 2 bits per symbol).
- **Wi-Fi 6/7 & 5G:** Use **OFDMA** and **1024-QAM / 4096-QAM** to pack 10–12 bits per symbol when SNR is high, automatically stepping down to BPSK/QPSK when signal weakens.
- **Subsea Cables:** Single-mode fiber with **DWDM** (hundreds of distinct laser wavelengths on one hair-thin glass strand) carries >98% of intercontinental Internet traffic.

## 10. Common Misconceptions
1. **"Bit rate and baud rate are the same thing."**
   - *Correction:* Baud rate is symbols per second; bit rate is bits per second. With 64-QAM (6 bits/symbol), bit rate is **6x** the baud rate; with Manchester (1 bit = 2 signal transitions), baud rate is **2x** the bit rate.
2. **"Twisted-pair wires are twisted just to make the cable stronger."**
   - *Correction:* Twisting ensures both wires in a differential pair experience equal external electromagnetic noise, which cancels out at the receiver.
3. **"Multi-mode fiber is faster than single-mode fiber because it carries multiple light modes."**
   - *Correction:* Multiple light paths arrive at slightly different times (**modal dispersion**), smearing pulses and *limiting* multi-mode fiber to short distances compared to single-mode.

## 11. Quick Revision
- Line coding solves **clock recovery** and **DC balance** (NRZ fails both; Manchester guarantees transitions at 50% efficiency; 4B/5B & 64B/66B do it with low overhead).
- $\text{Bit Rate} = \text{Baud Rate} \times \log_2(V)$.
- **Nyquist:** $2 B \log_2 V$ (noiseless); **Shannon:** $B \log_2(1 + \text{SNR})$ (noisy upper bound).
- **UTP** (100 m, PoE, EMI-sensitive) vs **MMF** (<550 m, cheaper optics) vs **SMF** (10–80+ km, laser, highest reach).
- **1-Minute Spoken Interview Answer:** "At the Physical layer, encoding and modulation convert raw bits into electrical, optical, or radio signals. Plain NRZ voltages fail on long runs of zeros or ones because the receiver's clock drifts and DC bias builds up, so real standards use self-clocking or block codes like Manchester, 4B/5B, or 64B/66B, and high-speed links use multi-level symbols like PAM-4 or QAM to send multiple bits per baud. Physically, we choose between twisted-pair copper for short 100-meter office drops, multi-mode fiber for short data center links, and single-mode fiber for long-haul WANs where modal dispersion must be avoided."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between bit rate and baud rate?</summary>

- **Concise Answer (2–5 sentences):** Bit rate is the number of data bits transmitted per second (bps), whereas baud rate is the number of signal elements (symbols) transmitted per second. If each symbol encodes $k$ bits, then $\text{Bit Rate} = \text{Baud Rate} \times k$.
- **Go Deeper:** In QAM-256, $k = \log_2(256) = 8$ bits per symbol, so 1 MBaud yields 8 Mbps. Conversely, in Manchester encoding, each bit requires 2 signal elements, so 10 Mbps requires 20 MBaud.
- **Likely Follow-Up:** *Can we keep increasing $k$ forever to get infinite bit rate?* No—noise limits how many distinct amplitude/phase levels a receiver can reliably distinguish (Shannon's limit).
- **Common Trap:** Saying baud rate and bit rate are always equal.
</details>

<details>
<summary>2. [Basic] Why can't we just use simple NRZ (high voltage = 1, low voltage = 0) on high-speed cables?</summary>

- **Concise Answer (2–5 sentences):** Simple NRZ has no signal transitions during long runs of identical bits (`00000000` or `11111111`), causing the receiver's clock recovery circuit to drift out of sync. It also creates a DC baseline wander across AC-coupled transformers.
- **Go Deeper:** Block codes like 8B/10B or scrambling + 64B/66B guarantee frequent transitions and roughly equal numbers of `1`s and `0`s.
- **Likely Follow-Up:** *How does Manchester encoding fix this?* It forces a mid-bit voltage transition on every single bit, guaranteeing synchronization at the cost of doubling the required bandwidth.
- **Common Trap:** Thinking NRZ fails because of propagation delay rather than clock recovery and DC balance.
</details>

<details>
<summary>3. [Basic] Why are wires in Ethernet cables twisted in pairs?</summary>

- **Concise Answer (2–5 sentences):** Ethernet uses differential signaling (measuring the voltage difference between two wires in a pair). Twisting the wires ensures both conductors are exposed equally to external electromagnetic interference (EMI) and adjacent-pair crosstalk, so the induced noise cancels out when subtracted at the receiver.
- **Go Deeper:** Higher categories (Cat6 vs Cat5e) use tighter twist rates and sometimes internal plastic splines or shielding (STP) to support higher frequencies (250–500 MHz).
- **Likely Follow-Up:** *What is the maximum standard cable run for Ethernet over UTP?* 100 meters (90 m solid horizontal + 10 m patch).
- **Common Trap:** Saying twisting is just for mechanical flexibility.
</details>

<details>
<summary>4. [Intermediate] Compare Single-Mode Fiber (SMF) and Multi-Mode Fiber (MMF).</summary>

- **Concise Answer (2–5 sentences):** Multi-Mode Fiber has a wider core (50/62.5 µm) that allows multiple light angles (modes) to bounce down the fiber using cheaper LED/VCSEL transmitters, but modal dispersion limits its range to a few hundred meters. Single-Mode Fiber has a ~9 µm core that propagates a single straight light mode from a laser, supporting tens of kilometers at high speeds.
- **Go Deeper:** In modern data centers, MMF (OM3/OM4) is used within racks/rows, while SMF is used across large campuses, WANs, and increasingly even inside hyperscale data centers as speeds hit 400G/800G.
- **Likely Follow-Up:** *What color jackets typically distinguish them?* Aqua/magenta for OM3/OM4 MMF, yellow for OS2 SMF.
- **Common Trap:** Assuming "multi-mode" means higher bandwidth or longer distance than "single-mode."
</details>

<details>
<summary>5. [Intermediate] Explain the difference between the Nyquist limit and the Shannon-Hartley theorem.</summary>

- **Concise Answer (2–5 sentences):** Nyquist's formula ($2B \log_2 V$) gives the maximum bit rate of an idealized *noiseless* channel of bandwidth $B$ using $V$ signal levels. Shannon's theorem ($B \log_2(1 + \text{SNR})$) gives the theoretical upper bound on error-free bit rate in a *noisy* channel regardless of how many signal levels you try to use.
- **Go Deeper:** Nyquist suggests you could get infinite speed by making $V \to \infty$, while Shannon proves that finite SNR caps the maximum distinguishable levels.
- **Likely Follow-Up:** *If $\text{SNR}$ doubles, does capacity double?* No—capacity grows logarithmically with SNR, whereas it grows linearly with spectrum bandwidth $B$.
- **Common Trap:** Confusing Nyquist's bandwidth $B$ (in Hz) with bit rate (in bps).
</details>

<details>
<summary>6. [Intermediate] Why does Wi-Fi throughput drop sharply as you walk away from the router?</summary>

- **Concise Answer (2–5 sentences):** As distance and walls increase, signal attenuation drops the SNR at the receiver. Wi-Fi rate adaptation automatically steps down from dense constellations (like 1024-QAM, 10 bits/symbol) to simpler, noise-tolerant modulations (like 16-QAM or BPSK, 1 bit/symbol) and adds heavier Forward Error Correction, reducing bit rate.
- **Go Deeper:** On 5 GHz and 6 GHz bands, wall attenuation is much higher than on 2.4 GHz, trading range for wider, less congested channels.
- **Likely Follow-Up:** *Why not keep using 1024-QAM at long range?* The bit error rate would skyrocket, causing constant Layer 2 retransmissions and worse throughput than stepping down.
- **Common Trap:** Thinking Wi-Fi slows down because the propagation delay $d/s$ increased over 20 meters.
</details>

<details>
<summary>7. [Advanced] Why did 100G/400G Ethernet and PCIe 6.0 adopt PAM-4 instead of staying with NRZ?</summary>

- **Concise Answer (2–5 sentences):** Doubling NRZ baud rate from 25 GBaud to 50–100 GBaud causes severe high-frequency attenuation in copper traces and optical components. PAM-4 encodes 2 bits per symbol using 4 voltage/light levels, doubling bit rate at the *same* symbol frequency—trading off ~9.5 dB of SNR margin (requiring Forward Error Correction) to avoid pushing analog frequencies higher.
- **Go Deeper:** Because PAM-4's 4 levels have 1/3 the vertical eye height of NRZ, links running PAM-4 almost always mandate Reed-Solomon FEC at Layer 1.
- **Likely Follow-Up:** *Does PAM-4 reduce latency?* Actually, FEC encoding/decoding adds tens to hundreds of nanoseconds of serialization/processing latency, a known trade-off in ultra-low-latency trading networks.
- **Common Trap:** Assuming PAM-4 doubles the frequency on the wire; it doubles bits per symbol at the *same* baud rate.
</details>

<details>
<summary>8. [Advanced] How does 4B/5B (or 64B/66B) achieve clock recovery without doubling bandwidth like Manchester?</summary>

- **Concise Answer (2–5 sentences):** 4B/5B maps every 4 data bits into a 5-bit codeword chosen so that no valid codeword sequence ever contains more than three consecutive `0`s. Combined with NRZI (or MLT-3), this guarantees frequent transitions at only 25% overhead (vs 100% overhead for Manchester), while 64B/66B uses a scrambler + 2-bit sync header for only ~3.1% overhead.
- **Go Deeper:** Unused 5-bit codewords in 4B/5B also serve as out-of-band control symbols (Start/End of Stream delimiters, Idle, Error).
- **Likely Follow-Up:** *Why did 10GbE move from 8B/10B (20% overhead) to 64B/66B (3.1% overhead)?* Saving 17% of line overhead at 10+ Gbps saves massive optical and SERDES power/cost.
- **Common Trap:** Thinking 64B/66B guarantees transitions purely by its 2-bit header; it relies on a **scrambler** to randomize long runs of zeros/ones in the 64-bit payload.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A channel has bandwidth $B = 4\,\text{kHz}$ and uses 8 discrete voltage levels ($V = 8$). What is the Nyquist maximum bit rate?
   - **Solution:** $C = 2 \times 4000 \times \log_2(8) = 8000 \times 3 = 24{,}000\,\text{bps} = 24\,\text{kbps}$.

2. **Problem:** A 10 Gbps link uses 64B/66B encoding. What is the actual wire line rate (baud rate in NRZ) required to deliver 10 Gbps of MAC-layer data?
   - **Solution:** $10\,\text{Gbps} \times \frac{66}{64} = 10.3125\,\text{Gbps}$.

## 14. Further Reading
- [IEEE 802.3 Ethernet Standards](https://standards.ieee.org/standard/802_3-2022.html)
- [Cloudflare — How Fiber Optics Work](https://www.cloudflare.com/learning/network-layer/what-is-fiber-optics/)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Framing and Error Detection](./01-framing-and-error-detection.md)
