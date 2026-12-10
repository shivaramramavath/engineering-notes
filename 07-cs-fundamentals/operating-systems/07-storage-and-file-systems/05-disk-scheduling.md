# Disk Scheduling Algorithms

> **Summary:** Disk scheduling algorithms reorder pending disk I/O requests by cylinder/track address to minimize mechanical seek time, maximize throughput, and prevent request starvation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Journaling](./04-journaling.md) |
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
**Disk scheduling** is the OS (or disk controller) policy for choosing the order in which queued block I/O requests are serviced. The five classical algorithms—**FCFS**, **SSTF**, **SCAN**, **C-SCAN**, and **LOOK** (plus **C-LOOK**)—optimize total **head movement** (seek distance across cylinders) and response-time fairness on Hard Disk Drives (HDDs).

## 2. Why It Exists
On an HDD, total I/O service time has three components:
$$\text{Access Time} = \text{Seek Time} + \text{Rotational Latency} + \text{Transfer Time}$$
- **Seek Time** (moving the mechanical arm to the target cylinder) is typically **4–12 ms**—orders of magnitude slower than RAM or transfer time.
- Servicing requests in random arrival order causes wild back-and-forth arm swings. Reordering queued requests by cylinder position slashes average seek distance and boosts IOPS.

## 3. Intuition & Analogy
Imagine an **elevator** in a 200-floor building (`0` to `199`) with passengers waiting on different floors:
- **FCFS:** Answer call buttons strictly in the order pressed—zooming from floor 53 -> 98 -> 183 -> 37 -> 122! Exhausting and slow.
- **SSTF:** Always go to whichever waiting floor is **closest** to the current floor. Fast, but if new people keep calling floors 60–70, someone on floor 14 might wait forever (**starvation**).
- **SCAN (Elevator):** Sweep all the way up to floor 199, picking up everyone along the way, then reverse and sweep all the way down to 0.
- **C-SCAN (Circular Elevator):** Sweep up to 199, then drop straight back to 0 without picking anyone up on the way down, and sweep up again—so every floor gets uniform wait times!
- **LOOK:** Like SCAN, except the elevator **stops at the highest requested floor (183)** and reverses immediately instead of wasting a trip to empty floor 199.

## 4. How It Works

```mermaid
flowchart LR
    Q["I/O Request Queue (Cylinders)"] --> Sched{"Disk Scheduler"}
    Sched -->|Arrival Order| FCFS["FCFS: No reordering"]
    Sched -->|Nearest Cylinder| SSTF["SSTF: min |next - head|"]
    Sched -->|Sweep to End & Back| SCAN["SCAN: Hit 0 or max_cyl"]
    Sched -->|One-Way Sweep + Wrap| CSCAN["C-SCAN: Hit max_cyl -> 0"]
    Sched -->|Sweep to Last Request| LOOK["LOOK: Reverse at last req"]
```

1. **FCFS (First-Come, First-Served):** Services requests in strict queue arrival order.
2. **SSTF (Shortest Seek Time First):** Always selects the pending request with minimum $|r - \text{head}|$.
3. **SCAN (Elevator):** Moves in one direction servicing all requests until reaching the physical end of the disk (`0` or `max_cyl`), then reverses direction.
4. **C-SCAN (Circular SCAN):** Moves in one direction to `max_cyl`, immediately returns to `0` without servicing requests on the return trip, and sweeps in the same direction again.
5. **LOOK:** Moves in one direction servicing requests only as far as the **last request** in that direction, then immediately reverses (avoiding the wasted trip to `0` or `max_cyl`). *(C-LOOK does the same with a one-way wrap to the lowest request.)*

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Seek Time** | Mechanical time for the read/write head assembly to move to the target cylinder. |
| **Rotational Latency** | Time waiting for the target sector on the spinning platter to rotate under the head (avg = $\frac{1}{2}$ rotation). |
| **Cylinder** | The set of all tracks at the same radial distance across all platters of an HDD. |
| **Starvation** | A request waiting indefinitely because closer requests keep arriving ahead of it (occurs in SSTF). |
| **C-LOOK** | Circular LOOK; sweeps up to the highest request, jumps directly to the lowest request, and sweeps up again. |

## 6. Worked Example / Numerical
*(All head-movement totals below were verified via Python script in `E:\Learning\cs-scratch\verify_disk_scheduling.py`.)*

**Given:**
- Cylinders: `0` to `199` (200 cylinders)
- Request queue: `[98, 183, 37, 122, 14, 124, 65, 67]`
- Initial head position: `53`
- Initial direction (for SCAN / C-SCAN / LOOK): moving **upward** (toward `199`).

### 1. FCFS
- **Sequence:** `53 -> 98 -> 183 -> 37 -> 122 -> 14 -> 124 -> 65 -> 67`
- **Movements:** $|98-53| + |183-98| + |37-183| + |122-37| + |14-122| + |124-14| + |65-124| + |67-65|$
  $= 45 + 85 + 146 + 85 + 108 + 110 + 59 + 2$
- **Total Head Movement:** **`640` cylinders**

### 2. SSTF
- **Sequence:** `53 -> 65 -> 67 -> 37 -> 14 -> 98 -> 122 -> 124 -> 183`
- **Movements:** $12 + 2 + 30 + 23 + 84 + 24 + 2 + 59$
- **Total Head Movement:** **`236` cylinders**

### 3. SCAN (toward `199`)
- **Sequence:** `53 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183 -> 199 -> 37 -> 14`
- **Movements:** $12 + 2 + 31 + 24 + 2 + 59 + 16 + 162 + 23$
- **Total Head Movement:** **`331` cylinders**

### 4. C-SCAN (toward `199`, wrapping `199 -> 0`)
- **Sequence:** `53 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183 -> 199 -> 0 -> 14 -> 37`
- **Movements:** $12 + 2 + 31 + 24 + 2 + 59 + 16 + 199 + 14 + 23$
- **Total Head Movement:** **`382` cylinders** *(Note: some textbooks exclude the `199 -> 0` return sweep if treated as a fast retrace, which would give `382 - 199 = 183` cylinders; standard OS exams usually include the full `199` jump—state your convention clearly!)*

### 5. LOOK (toward `199`)
- **Sequence:** `53 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183 -> 37 -> 14`
- **Movements:** $12 + 2 + 31 + 24 + 2 + 59 + 146 + 23$
- **Total Head Movement:** **`299` cylinders**

*(For reference, **C-LOOK** gives `53 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183 -> 14 -> 37` = **`322` cylinders**.)*

## 7. Advantages, Disadvantages & Trade-Offs
- **FCFS:** Fair and starvation-free, but terrible seek performance under heavy random load.
- **SSTF:** Often achieves the lowest total head movement for a static batch, but can **starve** distant cylinders if local requests keep arriving.
- **SCAN:** Eliminates starvation and bounds max wait time, but visits empty disk ends (`0` or `max_cyl`) and favors middle cylinders (visited twice as often as outer edges).
- **C-SCAN:** Provides **uniform wait time** across all cylinders (treats disk as a circular list), at the cost of the return sweep distance.
- **LOOK / C-LOOK:** Strictly dominates SCAN / C-SCAN in head movement by reversing at the last actual request instead of `0`/`max_cyl`.

## 8. Comparison Table
| Algorithm | Total Movement (Worked Ex.) | Starvation? | Wait-Time Variance | Unnecessary End Travel? |
| :--- | :---: | :---: | :---: | :---: |
| **FCFS** | 640 | No | Low (fair order) | No |
| **SSTF** | 236 | **Yes** | High (outer cylinders wait) | No |
| **SCAN** | 331 | No | Moderate (favors middle) | **Yes** (hits `199`) |
| **C-SCAN** | 382 (183 excl. wrap) | No | **Lowest / Uniform** | **Yes** (hits `199` & `0`) |
| **LOOK** | 299 | No | Moderate | No |
| **C-LOOK** | 322 | No | Low / Uniform | No |

## 9. Real-World Usage
- **Linux Block Layer (`blk-mq`):** Modern Linux uses multi-queue schedulers:
  - **`mq-deadline`:** Combines sorted sector-order sweeps (like **LOOK**) with per-request **expiration deadlines** (e.g., 500 ms reads, 5 s writes) so reads aren't starved by heavy writes.
  - **`BFQ` (Budget Fair Queueing):** Fair-share I/O scheduler for desktop/interactive HDDs.
  - **`none` (noop):** Best for fast **NVMe SSDs**, where mechanical seek time is zero and CPU scheduling overhead is counterproductive!
- **Hardware NCQ (Native Command Queuing):** Modern SATA/SAS drives also reorder up to 32+ queued commands internally using **rotational position optimization** (both seek + rotational angle).

## 10. Common Misconceptions
- **"Disk scheduling is just as important on NVMe SSDs as on HDDs."** -> False. SSDs have **no moving heads or spinning platters** (zero seek time), so cylinder-reordering algorithms like SSTF/SCAN add CPU overhead with no seek benefit. SSDs use `none` or lightweight fairness/QoS schedulers (`kyber`, `mq-deadline`).
- **"SSTF is always optimal."** -> False. SSTF is a greedy heuristic—it is not guaranteed to be globally optimal even for a static queue, and under dynamic arrivals it causes starvation.
- **"SCAN and LOOK always give the exact same result."** -> False. They only match if there happens to be a request at `max_cyl` (or `0`); otherwise LOOK saves the trip to the empty boundary.

## 11. Quick Revision
- **FCFS:** Arrival order; fair, no starvation, high seek distance.
- **SSTF:** Closest cylinder first; minimal seeks in practice, **risk of starvation**.
- **SCAN:** Elevator sweep to `max_cyl`/`0` and back; no starvation, wastes travel to empty end.
- **C-SCAN:** One-way sweep + wrap to `0`; **uniform wait time** across all cylinders.
- **LOOK / C-LOOK:** Same as SCAN / C-SCAN, but reverses at the **last actual request** instead of disk boundaries.
- **SSDs:** No mechanical seeks -> Linux uses `none` (noop) or `mq-deadline` for read/write prioritization rather than seek minimization.
- **1-Minute Spoken Interview Answer:** "Disk scheduling reorders queued HDD I/O requests by cylinder to minimize slow mechanical seek time. FCFS processes requests in arrival order—fair, but terrible for seeks. SSTF always picks the closest cylinder, which minimizes head movement but can starve outer cylinders under continuous load. SCAN fixes starvation by sweeping like an elevator to the disk's end and reversing, while C-SCAN sweeps in one direction and wraps back to zero to give every cylinder uniform wait time. LOOK and C-LOOK improve on SCAN and C-SCAN by reversing at the furthest actual request instead of traveling to empty disk boundaries. On modern NVMe SSDs, seek time doesn't exist, so Linux typically uses the `none` or `mq-deadline` scheduler."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is seek time the primary target of classical disk scheduling algorithms?</summary>

- **Concise Answer (2–5 sentences):** On an HDD, moving the mechanical actuator arm across cylinders (seek time, ~4–12 ms) is the single slowest part of an I/O operation, often exceeding transfer time by orders of magnitude. Reordering requests by cylinder number drastically reduces total arm travel and boosts IOPS.
- **Go Deeper:** Rotational latency (avg ~4.17 ms on a 7,200 RPM drive) is the second mechanical bottleneck, which OSes can't easily optimize because they don't know the exact angular platter position—unlike the drive's own NCQ firmware.
- **Likely Follow-Up:** How do you compute average rotational latency for a 10,000 RPM disk? ($\frac{60\text{ s}}{10,000\text{ rev}} \times \frac{1}{2} = 3\text{ ms}$.)
- **Common Trap:** Confusing seek time (radial arm movement) with rotational latency (platter spin).
</details>

<details>
<summary>2. [Basic] Explain why SSTF can cause starvation and how SCAN fixes it.</summary>

- **Concise Answer (2–5 sentences):** SSTF always picks the request closest to the current head position. If a steady stream of requests arrives near cylinder 50, a distant request at cylinder 190 will repeatedly be bypassed and may starve indefinitely. SCAN fixes this by committing to sweep monotonically in one direction across all cylinders before reversing, guaranteeing every queued request is served within at most one full sweep.
- **Go Deeper:** Even SCAN can delay a newly arrived request *just behind* the head until the return sweep, which is still bounded—unlike SSTF's unbounded starvation.
- **Likely Follow-Up:** Does SCAN give equal wait time to all cylinders? (No—middle cylinders are passed twice at regular intervals, while edge cylinders wait a full round-trip.)
- **Common Trap:** Saying FCFS can cause starvation (FCFS never starves).
</details>

<details>
<summary>3. [Intermediate] What is the exact difference between SCAN and LOOK, and between C-SCAN and C-LOOK?</summary>

- **Concise Answer (2–5 sentences):** SCAN and C-SCAN always travel all the way to the physical boundary cylinders (`0` and `max_cyl`) even if no requests exist there. LOOK and C-LOOK only travel as far as the **furthest pending request** in the current direction before reversing (LOOK) or wrapping to the lowest pending request (C-LOOK), eliminating wasted head movement.
- **Go Deeper:** In the worked example (`53` moving up, max request `183`, `max_cyl = 199`), LOOK saves $2 \times (199 - 183) = 32$ cylinders of movement compared to SCAN.
- **Likely Follow-Up:** When do SCAN and LOOK produce identical head movement? (When there is a request at `max_cyl` or `0` at the end of the sweep.)
- **Common Trap:** Forgetting to include `199` (or `0`) in SCAN/C-SCAN calculations.
</details>

<details>
<summary>4. [Intermediate] Why does C-SCAN exist if its total head movement is often higher than SCAN or LOOK?</summary>

- **Concise Answer (2–5 sentences):** In SCAN, cylinders near the middle of the disk are visited twice per full cycle at regular intervals, whereas cylinders near the edges (`0` or `199`) must wait nearly a full round-trip between visits. C-SCAN provides **uniform wait-time variance** across all cylinders by servicing requests in only one direction and resetting to `0` for the next sweep.
- **Go Deeper:** Predictable tail latency is often more valuable than slightly lower average seek distance for interactive/server workloads.
- **Likely Follow-Up:** Which algorithm gives both uniform wait time *and* avoids empty boundary travel? (**C-LOOK**.)
- **Common Trap:** Assuming lower total head movement is the only metric that matters.
</details>

<details>
<summary>5. [Intermediate] Why do modern OSes disable seek-optimizing schedulers on NVMe SSDs?</summary>

- **Concise Answer (2–5 sentences):** SSDs are solid-state flash devices with zero moving parts—reading block 10 and block 1,000,000 takes the exact same microsecond-scale latency. Running cylinder-sorting algorithms on an NVMe drive wastes CPU cycles and lock contention on multi-core systems. Instead, Linux defaults to `none` (FIFO/pass-through) or `mq-deadline` for NVMe devices.
- **Go Deeper:** On NVMe, `blk-mq` gives each CPU core its own submission/completion queue pair matching the NVMe hardware queues, eliminating cross-core locking.
- **Likely Follow-Up:** Why might you still enable `mq-deadline` or `kyber` on an SSD? (To prevent heavy background writes from starving latency-sensitive synchronous reads, or for I/O QoS.)
- **Common Trap:** Saying SSDs don't have I/O queues at all (they have deep parallel hardware queues—up to 64K queues with 64K entries each in NVMe).
</details>

<details>
<summary>6. [Intermediate] How does Linux's `mq-deadline` scheduler work?</summary>

- **Concise Answer (2–5 sentences):** `mq-deadline` maintains two queues: a **sorted LBA queue** (sweeping in ascending sector order like C-LOOK) and **FIFO expiration queues** (separate for reads and writes, with shorter deadlines for reads—e.g., 500 ms vs. 5 s). Normally it dispatches from the sorted queue for throughput, but if any request's deadline expires, it immediately services the FIFO queue to guarantee bounded latency.
- **Go Deeper:** Prioritizing reads over writes is critical because applications usually *block* waiting for `read()`, whereas `write()` is often buffered asynchronously in the page cache.
- **Likely Follow-Up:** What is request merging in the OS I/O scheduler? (Combining adjacent block requests, e.g., sector `100` and `101`, into a single larger I/O before sending to the driver.)
- **Common Trap:** Thinking Linux still uses the old single-queue `CFQ` (Completely Fair Queuing) scheduler; it was removed in Linux 5.0 in favor of `blk-mq`.
</details>

<details>
<summary>7. [Advanced] Why can't the OS fully optimize HDD rotational latency, and how does NCQ help?</summary>

- **Concise Answer (2–5 sentences):** The OS only sees Logical Block Addresses (LBAs), not the exact physical platter sector angle or internal bad-sector remapping inside the drive. Modern drives support **Native Command Queuing (NCQ)**, allowing the OS to hand up to 32+ commands to the HDD controller simultaneously; the drive's firmware knows the exact head position and platter rotation angle and schedules commands using Shortest Positioning Time First (seek + rotation).
- **Go Deeper:** With NCQ, overly aggressive OS-level batching can actually hide options from the drive's smarter hardware scheduler, though OS merging still helps.
- **Likely Follow-Up:** What is Zoned Bit Recording (ZBR) and how does it affect LBA placement? (Outer tracks have more sectors per track than inner tracks, giving ~2x higher sequential throughput on outer cylinders—typically low LBAs.)
- **Common Trap:** Assuming LBA 0 is always at the center of the platter (on modern HDDs, LBA 0 is usually at the fastest outer edge!).
</details>

<details>
<summary>8. [Basic] In a SCAN numerical problem, why must the initial direction of the head be specified?</summary>

- **Concise Answer (2–5 sentences):** SCAN, C-SCAN, LOOK, and C-LOOK sweep in a chosen direction first before reversing or wrapping. Starting at cylinder `53` and moving *toward `199`* services `[65, 67, 98, ...]` first, whereas moving *toward `0`* services `[37, 14, 0, ...]` first—producing different total head movement and wait times.
- **Go Deeper:** If an exam problem gives `previous head = 40, current head = 53`, you infer the head is moving upward (`40 -> 53`, toward `199`).
- **Likely Follow-Up:** What if all pending requests are on one side of the current head? (Then direction doesn't change the service order, though SCAN would still hit `max_cyl` if moving toward it.)
- **Common Trap:** Picking an arbitrary direction without checking if a previous head position was given.
</details>

## 13. Practice Problems with Solutions

*(Verified via `E:\Learning\cs-scratch\verify_disk_scheduling.py`.)*

**Problem 1:** A disk drive has **5,000 cylinders** numbered `0` to `4999`. The head is currently at cylinder **`143`**, having just finished a request at **`125`** (so it is moving **upward** toward `4999`). The pending FIFO queue is:
`[86, 1470, 913, 1774, 948, 1509, 1022, 1750, 130]`

Compute the total head movement (in cylinders) for **FCFS**, **SSTF**, **SCAN**, **C-SCAN** (including `4999 -> 0`), and **LOOK**.
- **Solution:**
  - **FCFS:** `143 -> 86 -> 1470 -> 913 -> 1774 -> 948 -> 1509 -> 1022 -> 1750 -> 130`
    - Moves: `57 + 1384 + 557 + 861 + 826 + 561 + 487 + 728 + 1620` = **`7,081` cylinders**
  - **SSTF:** `143 -> 130 -> 86 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774`
    - Moves: `13 + 44 + 827 + 35 + 74 + 448 + 39 + 241 + 24` = **`1,745` cylinders**
  - **SCAN:** `143 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774 -> 4999 -> 130 -> 86`
    - Moves: `770 + 35 + 74 + 448 + 39 + 241 + 24 + 3225 + 4869 + 44` = **`9,769` cylinders**
  - **C-SCAN:** `143 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774 -> 4999 -> 0 -> 86 -> 130`
    - Moves: `770 + 35 + 74 + 448 + 39 + 241 + 24 + 3225 + 4999 + 86 + 44` = **`9,985` cylinders**
  - **LOOK:** `143 -> 913 -> 948 -> 1022 -> 1470 -> 1509 -> 1750 -> 1774 -> 130 -> 86`
    - Moves: `770 + 35 + 74 + 448 + 39 + 241 + 24 + 1644 + 44` = **`3,319` cylinders**

## 14. Further Reading
- [OSTEP Chapter 37: Hard Disk Drives](https://pages.cs.wisc.edu/~remzi/OSTEP/file-disks.pdf)
- [Linux Kernel `blk-mq` I/O Schedulers](https://docs.kernel.org/block/switching-sched.html)

---
**Navigation:** [Previous: Journaling](./04-journaling.md) | [Module Index](./README.md) | [Next: RAID Levels](./06-raid-levels.md)
