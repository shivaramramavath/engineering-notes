# Page Replacement (FIFO, LRU, Optimal, Clock)

> **Summary:** Page replacement algorithms select which resident page frame to evict when a page fault occurs and no free frames remain—balancing fault rate against hardware/software overhead across FIFO, Optimal, LRU, and Clock.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Virtual Memory & Demand Paging](./06-virtual-memory-and-demand-paging.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 30–35 min |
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
When a page fault occurs and all physical RAM frames are occupied, the OS must run a **page replacement algorithm** to choose a **victim frame** to evict:
1. **FIFO (First-In, First-Out):** Evicts the page that has been in RAM the **longest** (oldest load time).
2. **Optimal (OPT / Belady's MIN):** Evicts the page that will **not be used for the longest time in the future** (theoretically minimum page faults, impossible to implement without future knowledge).
3. **LRU (Least Recently Used):** Evicts the page that has **not been used for the longest time in the past** (approximates Optimal using temporal locality).
4. **Clock (Second-Chance):** Approximates LRU in $O(1)$ using a circular buffer of frames, a **clock hand**, and each PTE's hardware **Reference/Accessed (`R`) bit**.

## 2. Why It Exists
Physical RAM is finite while virtual address spaces are huge. Because even a small increase in page-fault rate destroys Effective Access Time, choosing the right victim page—without spending excessive CPU time on every memory access—is critical to OS performance.

## 3. Intuition & Analogy
Imagine a small 3-slot coat rack (**3 RAM frames**) at a busy café:
- **FIFO:** Always throw out the coat that arrived earliest, even if its owner keeps putting it on every 5 minutes.
- **Optimal:** Look into a crystal ball and throw out the coat whose owner won't need it for the next 3 hours.
- **LRU:** Throw out the coat that has been hanging untouched the longest.
- **Clock:** Walk around the circular rack with a pointer: if a coat has a *"recently worn"* sticker (`R = 1`), peel off the sticker (`R = 0`, giving it a **second chance**) and move on; the first coat you see with `R = 0` gets evicted.

## 4. How It Works

```mermaid
flowchart LR
    PF["Page Fault<br/>(All frames full)"] --> ALG{"Replacement Policy"}
    ALG --> FIFO["FIFO: Evict oldest arrival"]
    ALG --> OPT["Optimal: Evict furthest future use"]
    ALG --> LRU["LRU: Evict oldest last-access"]
    ALG --> CLK["Clock: Scan circularly;<br/>R=1 -> R=0 & advance;<br/>R=0 -> Evict & set R=1"]
```

**Clock (Second-Chance) Mechanics:**
- Frames are arranged in a circular array with a pointer `hand`.
- On a **Hit**: hardware sets `R = 1` for that frame (`hand` does not move).
- On a **Fault** (when full):
  1. Inspect frame at `hand`.
  2. If `R == 1`: set `R = 0`, advance `hand = (hand + 1) % N`, repeat.
  3. If `R == 0`: **evict** this frame, place the new page here with `R = 1`, and advance `hand = (hand + 1) % N`.

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Victim Frame** | The currently occupied frame chosen for eviction on a page fault. |
| **Reference (Accessed) Bit (`R`)** | Hardware PTE bit set to `1` on every read/write, cleared by OS replacement sweeps. |
| **Stack Algorithm** | Replacement algorithm (like LRU and Optimal) whose resident set with $N$ frames is always a subset of $N+1$ frames (immune to Belady's anomaly). |
| **Enhanced Clock (NRU)** | Uses `(R, Dirty)` pairs (`0,0` $\to$ `0,1` $\to$ `1,0` $\to$ `1,1`) to prefer evicting clean pages over dirty ones. |

## 6. Worked Example / Numerical
*(All four traces verified via `E:\Learning\cs-scratch\verify_os_numericals.py`)*

**Reference String (20 accesses), 3 Frames (initially empty):**
`7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1`

### A. FIFO (3 Frames) — **15 Faults, 5 Hits**
| Step | Ref | Status | Frames `[0, 1, 2]` |
| :---: | :---: | :---: | :--- |
| 1–3 | `7, 0, 1` | F, F, F | `[7]`, `[7,0]`, `[7,0,1]` |
| 4 | `2` | **F** | `[2, 0, 1]` (evict `7`) |
| 5 | `0` | H | `[2, 0, 1]` |
| 6 | `3` | **F** | `[2, 3, 1]` (evict `0`) |
| 7 | `0` | **F** | `[2, 3, 0]` (evict `1`) |
| 8 | `4` | **F** | `[4, 3, 0]` (evict `2`) |
| 9 | `2` | **F** | `[4, 2, 0]` (evict `3`) |
| 10 | `3` | **F** | `[4, 2, 3]` (evict `0`) |
| 11 | `0` | **F** | `[0, 2, 3]` (evict `4`) |
| 12–13 | `3, 2` | H, H | `[0, 2, 3]` |
| 14 | `1` | **F** | `[0, 1, 3]` (evict `2`) |
| 15 | `2` | **F** | `[0, 1, 2]` (evict `3`) |
| 16–17 | `0, 1` | H, H | `[0, 1, 2]` |
| 18–20 | `7, 0, 1` | **F, F, F** | `[7,1,2]`, `[7,0,2]`, `[7,0,1]` |

### B. LRU (3 Frames) — **12 Faults, 8 Hits**
| Step | Ref | Status | Frames | Victim Evicted |
| :---: | :---: | :---: | :--- | :--- |
| 1–3 | `7, 0, 1` | F, F, F | `[7, 0, 1]` | — |
| 4 | `2` | **F** | `[2, 0, 1]` | `7` (oldest) |
| 5 | `0` | H | `[2, 0, 1]` | — (`0` refreshed) |
| 6 | `3` | **F** | `[2, 0, 3]` | `1` |
| 7 | `0` | H | `[2, 0, 3]` | — |
| 8 | `4` | **F** | `[4, 0, 3]` | `2` |
| 9 | `2` | **F** | `[4, 0, 2]` | `3` |
| 10 | `3` | **F** | `[4, 3, 2]` | `0` |
| 11 | `0` | **F** | `[0, 3, 2]` | `4` |
| 12–13 | `3, 2` | H, H | `[0, 3, 2]` | — |
| 14 | `1` | **F** | `[1, 3, 2]` | `0` |
| 15 | `2` | H | `[1, 3, 2]` | — |
| 16 | `0` | **F** | `[1, 0, 2]` | `3` |
| 17 | `1` | H | `[1, 0, 2]` | — |
| 18 | `7` | **F** | `[1, 0, 7]` | `2` |
| 19–20 | `0, 1` | H, H | `[1, 0, 7]` | — |

### C. Optimal (3 Frames) — **9 Faults, 11 Hits**
- Faults occur at steps: `1(7), 2(0), 3(1), 4(2 evicts 7), 6(3 evicts 1), 8(4 evicts 0), 11(0 evicts 4), 14(1 evicts 3), 18(7 evicts 2)` $\implies$ **9 faults** total (theoretical lower bound).

### D. Clock / Second-Chance (3 Frames) — **14 Faults, 6 Hits**
- Initial fill `7, 0, 1`: frames `[7, 0, 1]`, bits `[1, 1, 1]`, `hand = 0`.
- Step 4 (`2`): `hand=0` clears `7,0,1` bits to `0`, wraps to `0`, evicts `7` $\to$ `[2, 0, 1]`, bits `[1, 0, 0]`, `hand = 1`.
- Step 5 (`0`): HIT $\to$ bits `[1, 1, 0]`, `hand = 1`.
- Step 6 (`3`): `hand=1` (`R=1` $\to$ `0`), `hand=2` (`R=0`) $\to$ evicts `1` $\to$ `[2, 0, 3]`, bits `[1, 0, 1]`, `hand = 0`.
- Continuing this rule through step 20 yields **14 faults, 6 hits** (better than FIFO's 15, close to LRU's 12).

## 7. Advantages, Disadvantages & Trade-Offs
- **FIFO:** $O(1)$ queue, zero hardware support needed, but ignores recency and suffers from **Belady's anomaly**.
- **Optimal:** Lowest possible faults (benchmark), but **unrealizable** in general OSes (cannot predict future accesses).
- **LRU:** Exploits temporal locality well and never suffers Belady's anomaly, but **exact LRU is too expensive in hardware** (updating a timestamp or doubly-linked list on *every* memory access).
- **Clock:** Approximates LRU using only a 1-bit `R` flag per PTE; $O(1)$ on hits, fast in practice.

## 8. Comparison Table

| Algorithm | Faults (Above Trace) | Hardware Support | Belady's Anomaly? | Practicality |
| :--- | :---: | :--- | :---: | :--- |
| **Optimal** | **9** (best) | Impossible (oracle) | No | Benchmark only |
| **LRU** | **12** | High (timestamps / stack) | No | Exact in software caches; approximated in OS |
| **Clock** | **14** | Low (`R` bit in PTE) | No (for standard Clock) | **Widely used in real OSes** |
| **FIFO** | **15** (worst) | None | **Yes** | Too naive alone |

## 9. Real-World Usage
- **Linux (`2Q` / `LRU Active & Inactive Lists` + `MGLRU`):** Linux approximates LRU using two lists (`Active` and `Inactive`) scanned like a Clock using PTE `Accessed` bits, and modern kernels (6.1+) add **Multi-Gen LRU (MGLRU)** for even better accuracy under heavy memory pressure.
- **PostgreSQL Buffer Pool:** Uses a **Clock-Sweep** algorithm to evict shared buffer pages in $O(1)$ without global LRU lock contention.
- **Application Caches (Redis, CPU caches):** Use exact or sampled LRU (e.g., Redis approximates LRU by sampling 5 random keys) or LFU.

## 10. Common Misconceptions
- **Misconception:** *"Modern OSes like Linux run exact LRU on every memory read."*
  - **Correction:** Updating a global LRU linked list on every CPU memory instruction (billions/sec) would be impossibly slow. OSes use **Clock / 2-list / MGLRU approximations** driven by hardware `Accessed` bits.
- **Misconception:** *"Clock is identical to FIFO."*
  - **Correction:** Clock gives pages with `R = 1` a **second chance** by clearing `R = 0` and moving on, so frequently used pages stay in RAM instead of being blindly evicted by age.

## 11. Quick Revision
- **FIFO:** Evict oldest loaded page; simple, but suffers Belady's anomaly.
- **Optimal:** Evict page used furthest in the future; impossible online, serves as theoretical lower bound.
- **LRU:** Evict least recently used page; great locality, stack algorithm (no Belady's anomaly), expensive in exact hardware.
- **Clock:** Circular scan using `R` bit (`R=1 -> R=0`, `R=0 -> evict`); practical LRU approximation used in OS kernels and databases.
- **1-Minute Spoken Interview Answer:** *"When a page fault occurs and RAM is full, the OS uses a page replacement algorithm to pick a victim frame. FIFO evicts the oldest loaded page—it's simple, but ignores usage and can suffer from Belady's anomaly. Optimal evicts the page needed furthest in the future, giving the theoretical minimum faults, though it's impossible to implement without future knowledge. LRU evicts the least recently used page and works great for temporal locality, but exact LRU is too expensive to maintain on every memory access. That's why real OSes use Clock—a circular scan over frames using the hardware Accessed bit to give recently used pages a second chance."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why can't we implement Optimal page replacement in a real OS, and why do we still study it?</summary>

- **Concise Answer (2–5 sentences):** Optimal (Belady's MIN) requires knowing the exact future sequence of memory references, which an OS cannot know ahead of time for interactive or branching programs. We study it because it provides the **theoretical lower bound** on page faults, letting us measure how close practical algorithms like LRU and Clock come to perfection.
- **Go Deeper:** In specialized domains like compiler register allocation or offline video/cache pre-computation where the access trace *is* known in advance, Belady's MIN can actually be run!
- **Likely Follow-Up:** *Which practical algorithm is closest to Optimal?* LRU (and its modern variants like MGLRU / ARC / LFU-LRU hybrids).
- **Common Trap:** Saying Optimal is "just LRU in reverse" without noting it requires *future* knowledge.
</details>

<details>
<summary>2. [Basic] How does the Clock (Second-Chance) algorithm approximate LRU?</summary>

- **Concise Answer (2–5 sentences):** Clock arranges frames in a circle with a clock hand and uses each frame's hardware Reference (`R`) bit (set to `1` by the MMU on any access). On a fault, the hand scans forward: if `R == 1`, it clears `R = 0` (a second chance) and advances; the first frame it finds with `R == 0` is evicted.
- **Go Deeper:** Because any page referenced since the hand's last sweep has `R = 1`, Clock effectively evicts a page that hasn't been touched for at least one full revolution of the hand.
- **Likely Follow-Up:** *What happens if all frames have `R == 1`?* The hand sweeps once around, setting every `R` to `0`, and then evicts the frame it started at (degrading gracefully to FIFO for that cycle).
- **Common Trap:** Forgetting to advance the hand *after* evicting and inserting the new page!
</details>

<details>
<summary>3. [Intermediate] Why is exact LRU impractical for hardware/OS page replacement, even though it's easy for an in-memory cache like LeetCode's `LRU Cache`?</summary>

- **Concise Answer (2–5 sentences):** In a software `LRU Cache` (like Redis or a hash-map + doubly-linked list), every `get()` is a function call where paying 20–50 ns to move a node to the head is fine. At the OS/CPU level, **every instruction** performs 1–2 memory accesses (~1 ns); updating a linked list or 64-bit timestamp on every RAM read/write would add massive hardware complexity and lock contention across cores.
- **Go Deeper:** Instead, the MMU only flips a single `Accessed` bit in the PTE (and only when `Accessed` was `0`), and the OS scans those bits lazily in the background.
- **Likely Follow-Up:** *How does Linux's Active/Inactive list work?* New pages enter Inactive; if accessed again while on Inactive, they promote to Active; `kswapd` demotes cold pages from Active back to Inactive and evicts from the tail of Inactive.
- **Common Trap:** Proposing a `HashMap + DoublyLinkedList` inside the CPU MMU for all 4 GB–1 TB of RAM frames.
</details>

<details>
<summary>4. [Intermediate] How does the Enhanced Clock (Two-Bit / NRU) algorithm account for Dirty pages?</summary>

- **Concise Answer (2–5 sentences):** Enhanced Clock inspects both the Reference (`R`) bit and Dirty (`M`) bit as an ordered pair `(R, M)`, preferring to evict `(0, 0)` (not recently used, clean) first, then `(0, 1)` (not recently used, dirty—requires writeback), then `(1, 0)`, and finally `(1, 1)`.
- **Go Deeper:** By evicting `(0, 0)` before `(0, 1)`, the OS avoids a costly disk write whenever a clean cold frame is available.
- **Likely Follow-Up:** *Does it still clear `R` to `0` during scans?* Yes, if no `(0, 0)` or `(0, 1)` is found, it clears `R` bits as it sweeps so it eventually finds a victim.
- **Common Trap:** Evicting a dirty `(0, 1)` page when a clean `(0, 0)` page was available.
</details>

<details>
<summary>5. [Basic] What is the minimum and maximum number of page faults for a reference string of length $L$ with $F$ frames?</summary>

- **Concise Answer (2–5 sentences):** The minimum possible number of page faults is the number of **distinct pages** in the reference string (assuming at least 1 distinct page, and $F \ge 1$—because every distinct page must fault on its very first cold access). The maximum possible number of page faults is **$L$** (every single access faults, e.g., scanning $F+1$ distinct pages cyclically under FIFO/LRU).
- **Go Deeper:** Those unavoidable first-time faults are called **compulsory (cold) misses**.
- **Likely Follow-Up:** *When does FIFO hit $L$ faults on a string of length $L$?* When $F = 3$ and the string repeats `1, 2, 3, 4, 1, 2, 3, 4, ...`—every single access is a fault!
- **Common Trap:** Answering `0` for the minimum number of faults when frames start empty.
</details>

<details>
<summary>6. [Intermediate] When can FIFO outperform LRU?</summary>

- **Concise Answer (2–5 sentences):** On a **sequential cyclic scan** of $F + 1$ pages (e.g., `1, 2, 3, 4, 1, 2, 3, 4` with 3 frames), both FIFO and LRU get 100% faults; however, on workloads with rare bursts or specific periodic patterns where an older page is about to be reused while a recently scanned page won't be, FIFO (or MRU—Most Recently Used) can occasionally beat LRU.
- **Go Deeper:** For example, scanning a 10 GB table larger than RAM repeatedly in a loop: **MRU** beats LRU because the *most* recently used block won't be needed again until the end of the next full scan, whereas the *least* recently used block (from the start of the scan) is about to be needed next!
- **Likely Follow-Up:** *How does Linux prevent a sequential file scan (`grep -r`) from flushing the hot working set out of LRU?* Via its 2-list (`Inactive` / `Active`) design: single-use streamed pages stay on `Inactive` and get evicted quickly without polluting `Active`.
- **Common Trap:** Claiming LRU *always* beats FIFO on every possible input.
</details>

<details>
<summary>7. [Intermediate] Explain Global vs. Local page replacement.</summary>

- **Concise Answer (2–5 sentences):** In **local replacement**, a faulting process can only evict one of its *own* allocated frames. In **global replacement**, a faulting process can evict a frame belonging to *another* process (typically the coldest frame system-wide).
- **Go Deeper:** Global replacement generally achieves higher overall throughput because busy processes can grow their resident set at the expense of idle processes, but it means one misbehaving process can trigger thrashing in innocent neighbors.
- **Likely Follow-Up:** *Which does Linux use?* Global replacement (with cgroup memory limits to isolate containers).
- **Common Trap:** Ignoring cross-process interference in global replacement.
</details>

<details>
<summary>8. [Basic] What is LFU (Least Frequently Used), and what is its main weakness?</summary>

- **Concise Answer (2–5 sentences):** LFU evicts the page with the lowest access count. Its classic weakness is **cache pollution by historical heavyweights**: a page accessed 10,000 times during startup stays pinned in RAM forever even if it is never needed again, starving newly hot pages with small counts.
- **Go Deeper:** Modern systems fix this with **decaying/aging LFU** (halving counters periodically) or **W-TinyLFU** (used in Caffeine/Java caches).
- **Likely Follow-Up:** *What about MFU (Most Frequently Used)?* MFU assumes pages with low counts were just loaded and will be used soon; rarely used in practice.
- **Common Trap:** Confusing LFU (frequency/count) with LRU (recency/time).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Reference string: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5` with **3 frames**. Count the page faults for **LRU** and **Optimal**.

<details>
<summary>Solution</summary>

- **LRU (3 frames):**
  1. `1` (F) `[1]`
  2. `2` (F) `[1,2]`
  3. `3` (F) `[1,2,3]`
  4. `4` (F) `[4,2,3]` (evict 1)
  5. `1` (F) `[4,1,3]` (evict 2)
  6. `2` (F) `[4,1,2]` (evict 3)
  7. `5` (F) `[5,1,2]` (evict 4)
  8. `1` (H) `[5,1,2]`
  9. `2` (H) `[5,1,2]`
  10. `3` (F) `[3,1,2]` (evict 5)
  11. `4` (F) `[3,4,2]` (evict 1)
  12. `5` (F) `[3,4,5]` (evict 2)
  - **LRU Total = 10 faults.**
- **Optimal (3 frames):**
  1–3. `1, 2, 3` (F, F, F) `[1,2,3]`
  4. `4` (F) evict `3` (furthest) $\to$ `[1,2,4]`
  5–6. `1, 2` (H, H)
  7. `5` (F) evict `4` (furthest) $\to$ `[1,2,5]`
  8–9. `1, 2` (H, H)
  10. `3` (F) evict `1` or `2` (neither used again) $\to$ `[3,2,5]`
  11. `4` (F) evict `2` or `3` $\to$ `[3,4,5]`
  12. `5` (H)
  - **Optimal Total = 7 faults.**

</details>

**Problem 2:** With 3 frames currently holding `[A (R=1), B (R=1), C (R=0)]` and Clock `hand` pointing to `A`, page `D` faults. Which page is evicted, and what is the final state of frames, `R` bits, and `hand`?

<details>
<summary>Solution</summary>

1. `hand` checks `A` (`R=1` $\to$ set `R=0`, advance to `B`).
2. `hand` checks `B` (`R=1` $\to$ set `R=0`, advance to `C`).
3. `hand` checks `C` (`R=0` $\to$ **evict `C`**!).
4. Insert `D` at `C`'s slot with `R=1`, advance `hand` back to `A` (`(2+1)%3 = 0`).
5. **Final state:** `[A (R=0), B (R=0), D (R=1)]`, `hand` pointing to `A`.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Section: Page Replacement)
- Arpaci-Dusseau — *OSTEP*, Beyond Physical Memory: Policies: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf
- Linux Kernel Documentation — Multi-Gen LRU (MGLRU): https://docs.kernel.org/admin-guide/mm/multigen_lru.html

---
**Navigation:** [Previous: Virtual Memory & Demand Paging](./06-virtual-memory-and-demand-paging.md) | [Module Index](./README.md) | [Next: Belady's Anomaly](./08-beladys-anomaly.md)
