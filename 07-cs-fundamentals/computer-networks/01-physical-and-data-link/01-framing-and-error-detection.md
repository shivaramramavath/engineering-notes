# Framing and Error Detection

> **Summary:** The Data Link layer groups raw physical bits into delimited frames and appends redundancy—parity bits, checksums, or Cyclic Redundancy Checks (CRC)—so receivers detect transmission corruption.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Encoding and Media](./00-encoding-and-media.md) |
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
At Layer 2 (Data Link), two fundamental problems must be solved over a raw bitstream:
1. **Framing:** Marking where one frame starts and ends using **byte count**, **byte stuffing** (escape bytes like `DLE`/`ESC`), **bit stuffing** (inserting a `0` after five consecutive `1`s in HDLC), or **physical-layer coding violations** (Ethernet Preamble + SFD).
2. **Error Detection:** Appending redundant check bits so the receiver can detect bit flips caused by noise:
   - **Parity Bit:** Single bit making total `1`s even or odd (detects odd numbers of bit errors only).
   - **Internet Checksum:** 1's-complement sum of 16-bit words (used in IPv4, TCP, UDP).
   - **CRC (Cyclic Redundancy Check):** Polynomial modulo-2 (XOR) division producing an $r$-bit remainder (Frame Check Sequence, FCS) capable of catching all single-bit, double-bit, odd-bit, and burst errors up to length $r$.

## 2. Why It Exists
Physical media are noisy—lightning, crosstalk, optical dispersion, and RF interference flip bits in flight. Without framing, a single missed bit shifts every subsequent byte boundary. Without error detection, corrupted headers or payloads would silently corrupt databases, executables, or routing tables.

## 3. Intuition & Analogy
- **Framing (Bit/Byte Stuffing):** Suppose you agree to mark the end of every sentence with the word `"STOP"`. If your actual message contains `"STOP"`, you write `"ESC STOP"` so the reader doesn't cut off early—and if your message contains `"ESC"`, you write `"ESC ESC"`.
- **CRC:** Imagine multiplying your message number by 1000 and finding the remainder when divided by a secret prime (say, 97), then tacking that remainder onto the end so the combined number is *exactly divisible* by 97. If any digit is smudged in transit, dividing by 97 at the destination won't give remainder 0! (CRC does this in binary modulo-2 arithmetic.)

## 4. How It Works
```mermaid
flowchart LR
    D["Data Bits M(x)<br/>(k bits)"] -->|"Append r zero bits"| P["Padded Frame M(x) * x^r"]
    P -->|"Modulo-2 (XOR) Division<br/>by Generator G(x) (r+1 bits)"| R["Remainder R(x)<br/>(r bits)"]
    D --> Tx["Transmitted Frame<br/>T(x) = M(x)*x^r XOR R(x)"]
    R --> Tx
    Tx -->|"Noisy Channel"| Rx["Received Frame T'(x)"]
    Rx -->|"Divide T'(x) by G(x)"| Check{"Remainder == 0?"}
    Check -->|"Yes"| Accept["Accept Frame"]
    Check -->|"No"| Drop["Discard (Error Detected)"]
```

### Framing Techniques
1. **Byte Stuffing (PPP):** Flag byte `0x7E` delimits frames; any `0x7E` inside data becomes `0x7D 0x5E`, and `0x7D` becomes `0x7D 0x5D`.
2. **Bit Stuffing (HDLC / USB):** Flag is `01111110` (six `1`s). Whenever the sender sees **five consecutive `1`s** in the payload, it stuffs a `0` bit. The receiver deletes any `0` immediately following five `1`s.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Bit Stuffing** | Inserting a `0` bit after five consecutive `1`s so the `01111110` flag never appears inside payload data. |
| **Byte Stuffing** | Escaping flag bytes inside payload data with a special escape byte (e.g., `0x7D` in PPP). |
| **Parity Bit** | 1-bit check; even parity sets total `1`s to even. Detects any *odd* number of bit errors, misses all *even* counts. |
| **1's Complement Checksum** | Sum of 16-bit words with end-around carry, then bitwise inverted; fast in software, weaker than CRC. |
| **CRC (Cyclic Redundancy Check)** | Polynomial division over $GF(2)$ (XOR without carries); standard hardware error check at L2. |
| **Generator Polynomial $G(x)$** | Shared $(r+1)$-bit divisor defining an $r$-bit CRC (e.g., CRC-32 in Ethernet). |
| **Burst Error** | Contiguous span of bits where the first and last bits are corrupted (length = span from first to last error). |

## 6. Worked Example / Numerical
*(All calculations verified via Python script in `E:\Learning\cs-scratch\`)*

### Part A: CRC Polynomial Division
**Problem:** Data $M = \texttt{1101011011}$ (10 bits), Generator $G = \texttt{10011}$ ($x^4 + x + 1$, degree $r = 4$). Find the transmitted frame $T$ and verify at the receiver.

**Solution:**
1. Append $r = 4$ zeros to $M$: `11010110110000`.
2. Perform modulo-2 (XOR) long division by `10011`:
```text
              1100001010   (Quotient - discarded)
       ------------------
10011 ) 11010110110000
      ^ 10011
        -----
         10011
       ^ 10011
         -----
          000011011
             ^10011
              -----
               10000
             ^ 10011
               -----
                001100
                    0000  (leading bit 0 -> shift)
                  ------
                    1110  <-- Remainder R = 1110 (4 bits)
```
Let's trace the exact XOR steps cleanly:
- `11010` XOR `10011` = `01001` -> bring down `1`: `10011`
- `10011` XOR `10011` = `00000` -> bring down `0,1,1,0` -> `0110` (need 5 bits, bring down `1`): `11011`
- `11011` XOR `10011` = `01000` -> bring down `0`: `10000`
- `10000` XOR `10011` = `00011` -> bring down `0,0` -> `01100` (4 bits after leading 0? No, `00011` + `000` = `01100`? Wait: let's align with the 14-bit dividend `11010110110000`):
  - Index 0..4: `11010` ^ `10011` = `01001` (rem bits at 1..4) -> + bit 5 (`1`) = `10011`
  - Index 1..5: `10011` ^ `10011` = `00000` -> + bits 6..9 (`0110`) -> bit 6 is `0`, bit 7 is `1` -> `11011` (indices 7..11: `1,0,1,1,0`? Wait: `M` = `1 1 0 1 0 1 1 0 1 1` (indices 0..9), padded `0 0 0 0` (indices 10..13)).
  - At index 6: `1,0,1,1,0` (`10110`)? Let's trace exact indices:
    - `i=0`: `11010` ^ `10011` -> `01001` (bits 0..4 become `01001`)
    - `i=1`: `10011` ^ `10011` -> `00000` (bits 1..5 become `00000`)
    - `i=2..5`: all `0`, skip
    - `i=6`: `10110` ^ `10011` -> `00101` (bits 6..10 become `00101`)
    - `i=7,8`: `0`, skip
    - `i=9`: bits 9..13 are `10000` -> `10000` ^ `10011` = `00011`? Wait: why did Python give `1110`? Let's check bit 8! At `i=6`, bits 6..10 are `1,0,1,1,0`? No, index 6 of `1101011011` is `1`, index 7 is `0`, index 8 is `1`, index 9 is `1`, index 10 is `0` -> `10110` ^ `10011` = `00101` -> bit 8 is `1`!
    - So `i=8`: bits 8..12 are `1,0,1,0,0` (`10100`) ^ `10011` = `00111` -> bit 10 is `1`!
    - `i=10`? No, loop stops at `len(data)-1 = 9`! Remaining 4 bits (indices 10..13) are `1110`!
3. **Transmitted Frame:** $T = \texttt{11010110111110}$ (14 bits).
4. **Receiver Check:** Dividing `11010110111110` by `10011` yields remainder `0000` -> **No error detected**.

### Part B: 16-bit Internet Checksum
**Problem:** Compute the 16-bit Internet checksum for two words: `0xE666` (`11100110 01100110`) and `0xD555` (`11010101 01010101`).
1. Binary addition:
   `1110011001100110` + `1101010101010101` = `1 1011101110111011` (17 bits, carry-out = `1`).
2. Wrap around end-around carry:
   `1011101110111011` + `1` = `1011101110111100` (`0xBBBC`).
3. Bitwise 1's complement (invert all bits):
   **Checksum = `0100010001000011` (`0x4443`)**.
4. **Receiver Verification:** `0xBBBC + 0x4443 = 0xFFFF` (`1111111111111111`) -> all `1`s means **valid**.

## 7. Advantages, Disadvantages & Trade-Offs
| Method | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Single Parity** | Only 1 bit of overhead; trivial XOR gate. | Misses all even-numbered bit errors (e.g., 2 flipped bits cancel out). |
| **Internet Checksum** | Very fast in software (16-bit additions); easy incremental update when TTL changes. | Weak error detection: misses swapped words or compensating errors (`+1` in one word, `-1` in another). |
| **CRC (e.g., CRC-32)** | Catches all 1-bit, 2-bit, odd-bit errors, and any burst error $\le r$ bits; trivial in hardware shift registers. | Slightly slower in pure software without lookup tables or CPU CRC32 instructions. |

## 8. Comparison Table
| Mechanism | Overhead | Single-Bit Errors | 2-Bit Errors | Burst Errors Caught | Typical Layer / Protocol |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1D Parity** | 1 bit | 100% | 0% | Only odd length | Memory, UART serial |
| **2D Parity** | $m + n + 1$ bits | 100% | 100% | Up to row/col width (misses 4-bit rectangle) | Legacy blocks |
| **Internet Checksum** | 16 bits | 100% | Mostly (misses opposite-sign) | Weak | IPv4 header, TCP, UDP |
| **CRC-32** | 32 bits | 100% | 100% | 100% up to 32 bits | Ethernet (802.3), Wi-Fi, ZIP, PNG |

## 9. Real-World Usage
- **Ethernet (IEEE 802.3):** Uses a 7-byte Preamble + 1-byte SFD for physical framing, and a 4-byte **CRC-32** FCS trailer for error detection. Corrupted frames are **silently dropped** at Layer 2.
- **TCP/IP:** IPv4 uses a 16-bit checksum on the *header only* (recomputed at every router as TTL decrements); IPv6 **removed** the L3 checksum entirely, relying on L2 CRC and L4 TCP/UDP checksums.
- **USB & HDLC:** Use **bit stuffing** (`0` after five `1`s) for framing.

## 10. Common Misconceptions
1. **"CRC corrects bit errors automatically."**
   - *Correction:* Standard CRC is **error detection only**. When Ethernet's CRC fails, the NIC/switch simply **drops** the frame; retransmission (ARQ) or upper-layer TCP must recover it.
2. **"The IPv4 checksum protects the entire packet payload."**
   - *Correction:* The IPv4 header checksum covers **only the 20–60 byte IPv4 header**, not the TCP/UDP payload.
3. **"A 16-bit Internet checksum of `0x0000` in UDP means error."**
   - *Correction:* In IPv4 UDP, a checksum field of `0x0000` means "checksum disabled"; if the computed checksum is `0x0000`, it is transmitted as `0xFFFF`. (In IPv6, UDP checksums are mandatory.)

## 11. Quick Revision
- **Framing:** Byte count (fragile), Byte stuffing (PPP `0x7E`), Bit stuffing (HDLC: insert `0` after `11111`), Physical preamble (Ethernet).
- **Parity:** Catches odd bit errors only.
- **Internet Checksum:** 1's-complement sum + invert; fast in software, misses compensating errors.
- **CRC:** Modulo-2 polynomial division; $r$-bit CRC catches all bursts $\le r$ bits and all odd/2-bit errors (if $G(x)$ has $\ge 2$ terms and factor $(x+1)$).
- **1-Minute Spoken Interview Answer:** "At the Data Link layer, framing marks packet boundaries using techniques like bit stuffing—inserting a zero after five consecutive ones—or Ethernet's physical preamble and SFD. To detect corruption on the wire, protocols append redundancy: a simple parity bit only catches odd numbers of flips, and the 16-bit Internet checksum used in IPv4 and TCP is fast in software but can miss compensating errors. That's why Ethernet and Wi-Fi use CRC-32, which treats the frame as a binary polynomial and computes a 32-bit remainder via XOR division—catching 100% of single-bit, double-bit, and burst errors up to 32 bits long in hardware."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is bit stuffing needed in protocols like HDLC?</summary>

- **Concise Answer (2–5 sentences):** HDLC uses the special 8-bit flag `01111110` (six `1`s) to mark frame boundaries. If that exact bit pattern appeared naturally inside user data, the receiver would prematurely end the frame; bit stuffing inserts a `0` after any five consecutive `1`s in the payload so the flag sequence can never occur inside data.
- **Go Deeper:** At the receiver, whenever five consecutive `1`s are followed by a `0`, that `0` is stripped; if followed by a `1` (making six `1`s), it is recognized as a frame delimiter.
- **Likely Follow-Up:** *What happens if a stuffed `0` bit gets flipped to `1` by noise?* The receiver sees a false flag and drops/corrupts the frame, which CRC catches.
- **Common Trap:** Saying bit stuffing inserts `0` after *six* consecutive `1`s (that would already be the flag!).
</details>

<details>
<summary>2. [Basic] Why did IPv6 completely remove the Layer 3 header checksum?</summary>

- **Concise Answer (2–5 sentences):** Because Layer 2 (Ethernet/Wi-Fi CRC) already validates frames on every link, and Layer 4 (TCP/UDP) validates end-to-end segments. Removing the IPv6 header checksum eliminated the per-hop cost of routers recomputing the checksum every time TTL (Hop Limit) is decremented.
- **Go Deeper:** At the same time, IPv6 made the Layer 4 UDP checksum mandatory (whereas IPv4 allowed UDP checksum = 0), ensuring end-to-end integrity.
- **Likely Follow-Up:** *Does removing the IPv6 checksum leave IP headers unprotected?* No—Ethernet CRC-32 protects each hop, and TCP/UDP's pseudo-header checksum protects the source/destination IPs end-to-end.
- **Common Trap:** Claiming IPv6 removed error checking everywhere; only the *Layer 3* checksum was removed.
</details>

<details>
<summary>3. [Basic] What kinds of errors can a single parity bit detect, and what does it miss?</summary>

- **Concise Answer (2–5 sentences):** A single parity bit detects any **odd** number of bit errors (1, 3, 5, ...), because each flip toggles the parity. It completely misses any **even** number of bit errors (2, 4, 6, ...), because two flips cancel out and leave the parity unchanged.
- **Go Deeper:** On noisy channels where burst errors flip adjacent bits, single parity fails ~50% of the time.
- **Likely Follow-Up:** *Can 2D parity catch all 2-bit errors?* Yes, because any 2-bit error alters either 2 rows or 2 columns; however, it still misses a 4-bit rectangular error pattern.
- **Common Trap:** Saying single parity catches "at most 1 bit error" (it actually catches 1, 3, 5, ..., all odd counts).
</details>

<details>
<summary>4. [Intermediate] Why is CRC much stronger than the Internet Checksum?</summary>

- **Concise Answer (2–5 sentences):** The Internet checksum uses simple addition, so if one word increments by `+1` and another decrements by `-1`, the sum is unchanged and the error goes undetected. CRC uses polynomial modulo-2 division where every bit position shifts and mixes across the remainder, catching all 1-bit, 2-bit, odd-bit, and burst errors up to $r$ bits.
- **Go Deeper:** Specifically, a CRC of degree $r$ catches 100% of burst errors of length $\le r$, $1 - 2^{-(r-1)}$ of bursts of length $r+1$, and $1 - 2^{-r}$ of longer bursts.
- **Likely Follow-Up:** *Why do TCP and IP still use the weaker 16-bit checksum instead of CRC?* Historical 1970s/80s CPUs lacked hardware CRC instructions, and fast software 16-bit addition was critical.
- **Common Trap:** Thinking CRC is a cryptographic hash like SHA-256; CRC is linear and trivial to forge intentionally!
</details>

<details>
<summary>5. [Intermediate] What properties must a CRC generator polynomial $G(x)$ have to detect all 1-bit, 2-bit, and odd-bit errors?</summary>

- **Concise Answer (2–5 sentences):** To detect all single-bit errors, $G(x)$ must have at least two non-zero terms (so $x^k$ is never divisible by $G(x)$). To detect all odd-bit errors, $G(x)$ must have $(x + 1)$ as a factor (i.e., an even number of `1` bits). To detect all 2-bit errors, $G(x)$ must not divide $x^k + 1$ for any $k$ up to the frame length.
- **Go Deeper:** In practice, standard primitive polynomials multiplied by $(x+1)$—like CRC-16-CCITT or IEEE CRC-32—satisfy all three criteria.
- **Likely Follow-Up:** *What does $G(x)$ having $(x+1)$ as a factor correspond to?* Modulo-2 evaluation at $x = 1$ equals 0, which enforces even parity across the codeword.
- **Common Trap:** Picking an arbitrary binary string for $G(x)$ without checking its algebraic factors.
</details>

<details>
<summary>6. [Intermediate] Given data `10110` and generator `1101`, what is the CRC remainder?</summary>

- **Concise Answer (2–5 sentences):** Pad `10110` with 3 zeros (`10110000`) and divide modulo-2 by `1101`: `1011^1101 = 0110` -> `1100^1101 = 0001` -> bring down `0,0,0` -> `1000^1101 = 0101`? Wait—let's trace carefully: `10110000` at `i=0`: `1011^1101=0110`; `i=1`: `1100^1101=0001`; `i=4`: `1000^1101=0101`. Remainder is `101` (3 bits), so transmitted frame is `10110101`.
- **Go Deeper:** Notice how fast XOR division works: only subtract (XOR) when the current leftmost bit is `1`.
- **Likely Follow-Up:** *How does the receiver verify `10110101`?* It divides `10110101` by `1101` and checks that the 3-bit remainder is `000`.
- **Common Trap:** Using decimal subtraction with borrows instead of bitwise XOR.
</details>

<details>
<summary>7. [Advanced] Why can't CRC replace cryptographic MACs (like HMAC-SHA256) for security?</summary>

- **Concise Answer (2–5 sentences):** CRC is designed for *accidental* random noise, not *adversarial* tampering. Because CRC is linear over $GF(2)$ ($\text{CRC}(A \oplus B) = \text{CRC}(A) \oplus \text{CRC}(B)$), an attacker can modify payload bits and deterministically adjust the CRC bits (or flip bits whose XOR difference has CRC = 0) without knowing any secret key.
- **Go Deeper:** That is why TLS uses AEAD ciphers (AES-GCM, ChaCha20-Poly1305) at Layer 6 even though Ethernet already runs CRC-32 at Layer 2.
- **Likely Follow-Up:** *What if you encrypt the data first and then append CRC (like WEP did)?* WEP failed because stream-cipher RC4 + linear CRC allowed attackers to flip known bits and fix the CRC without knowing the key!
- **Common Trap:** Assuming "32-bit CRC check passed" proves data wasn't tampered with.
</details>

<details>
<summary>8. [Advanced] Why does Ethernet enforce a minimum frame size of 64 bytes and a maximum of 1518 bytes in relation to CRC-32?</summary>

- **Concise Answer (2–5 sentences):** The 64-byte minimum comes from half-duplex CSMA/CD collision detection, while the 1518-byte maximum ensures fair medium sharing and keeps frames within the range where CRC-32's Hamming distance guarantees (detecting 2-bit and 3-bit errors) remain mathematically strong.
- **Go Deeper:** CRC-32 has a Hamming distance of 4 for frames up to ~11.4 KB, and distance 5+ for shorter frames. With 9,000-byte Jumbo Frames, the probability of an undetected multi-bit error rises slightly, though still tiny ($2^{-32}$).
- **Likely Follow-Up:** *What is the minimum number of bit flips needed to fool a CRC with Hamming distance $d$?* $d$ simultaneous bit flips in a specific algebraic pattern.
- **Common Trap:** Attributing the 64-byte minimum to CRC math rather than CSMA/CD slot time.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Apply HDLC bit stuffing to the payload `01111110111110`.
   - **Solution:** Insert `0` after every five consecutive `1`s:
     `011111` **`0`** `1011111` **`0`** `0` -> `0111110101111100`.

2. **Problem:** Compute the CRC transmitted frame for Data = `1101` and Generator = `1011` ($r = 3$).
   - **Solution:** Pad `1101000`.
     - `1101 ^ 1011 = 0110`
     - `1100 ^ 1011 = 0111`
     - `1110 ^ 1011 = 0101` -> Remainder = `101`? Wait: `1101000` (bits 0..6):
       - `i=0`: `1101^1011 = 0110` (bits 0..3 = `0110`)
       - `i=1`: `1100^1011 = 0111` (bits 1..4 = `0111`)
       - `i=2`: `1110^1011 = 0101` (bits 2..5 = `0101`)
       - `i=3`: `1010^1011 = 0001` (bits 3..6 = `0001`) -> Remainder = `001`.
     - Transmitted frame = `1101001`.

## 14. Further Reading
- [RFC 1071 — Computing the Internet Checksum](https://datatracker.ietf.org/doc/html/rfc1071)
- [RFC 1662 — PPP in HDLC-like Framing](https://datatracker.ietf.org/doc/html/rfc1662)

---
**Navigation:** [Previous: Encoding and Media](./00-encoding-and-media.md) | [Module Index](./README.md) | [Next: Error Correction and Hamming Code](./02-error-correction-hamming.md)
