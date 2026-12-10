# Operating Systems Cheatsheets

> **Summary:** One-stop reference for OS exam and interview numericals: CPU scheduling formulas, page-replacement grid template, deadlock & Banker's checklist, memory-size & EAT formulas, and disk scheduling comparison table.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | All Levels |
| **Prerequisites** | [OS Module Index](../README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 10–15 min (Quick Reference) |
| **Status** | Complete |

---

## Table of Contents
- [1. CPU Scheduling Formulas & Summary](#1-cpu-scheduling-formulas--summary)
- [2. Page Replacement Grid Template](#2-page-replacement-grid-template)
- [3. Deadlock & Banker's Algorithm Checklist](#3-deadlock--bankers-algorithm-checklist)
- [4. Memory Size, Page Table & EAT Formulas](#4-memory-size-page-table--eat-formulas)
- [5. Disk Scheduling Algorithms Table](#5-disk-scheduling-algorithms-table)
- [6. Linux Exit Codes & Signals Quick Reference](#6-linux-exit-codes--signals-quick-reference)

---

## 1. CPU Scheduling Formulas & Summary

### Core Formulas
```text
Turnaround Time (TAT) = Completion Time (CT) - Arrival Time (AT)
Waiting Time (WT)     = Turnaround Time (TAT) - Burst Time (BT)
Response Time (RT)    = First Run Time - Arrival Time (AT)
CPU Utilization       = (Total Busy Time / Total Elapsed Time) * 100%
Throughput            = Number of Completed Processes / Total Elapsed Time
```

### Algorithm Quick Comparison
| Algorithm | Preemptive? | Starvation? | Convoy Effect? | Key Property |
| :--- | :---: | :---: | :---: | :--- |
| **FCFS** | No | No | **Yes** | Simple FIFO queue; short jobs wait behind long CPU bursts |
| **SJF** | No | **Yes** | No | Provably minimum average WT (non-preemptive) |
| **SRTF** | **Yes** | **Yes** | No | Provably minimum average WT (preemptive) |
| **Round Robin (RR)** | **Yes** | No | No | Time quantum $q$; large $q \to$ FCFS, tiny $q \to$ high context-switch overhead |
| **Priority** | Either | **Yes** | No | Fix starvation with **Aging** (gradually boost priority over time) |
| **MLFQ** | **Yes** | Possible (needs aging) | No | Adapts without knowing burst time; interactive jobs stay in top queues |
| **Linux CFS** | **Yes** | No | No | Tracks `vruntime` in Red-Black Tree; weighted by `nice` (`-20` to `+19`) |

---

## 2. Page Replacement Grid Template

### Step-by-Step Solving Template
1. Draw columns for every page reference in the reference string.
2. Draw $F$ rows (one per physical frame, initially empty).
3. On each reference:
   - **Hit:** Page is already in a frame $\to$ mark `H` (no fault).
   - **Fault (Free frame):** Load into empty frame $\to$ mark `F`.
   - **Fault (Full frames):** Evict victim according to policy $\to$ mark `F`:
     - **FIFO:** Evict the page that entered **earliest** (watch for **Belady's Anomaly**: more frames can cause *more* faults!).
     - **LRU:** Evict the page **used furthest back in the past** (stack algorithm $\to$ no Belady's anomaly).
     - **Optimal (OPT):** Evict the page **needed furthest in the future** (theoretical lower bound; no Belady's anomaly).
     - **Clock (Second-Chance):** Circular pointer checks reference bit `R`: if `R == 1`, clear to `0` and advance; if `R == 0`, evict.

### Reusable Grid Example (3 Frames, String: `7, 0, 1, 2, 0, 3, 0, 4`)
```text
Ref:    7   0   1   2   0   3   0   4
F1:     7   7   7   2   2   2   2   4
F2:     -   0   0   0   0   3   3   3
F3:     -   -   1   1   1   1   0   0   <-- Example shown: FIFO would evict 7->0->1
Status: F   F   F   F   H   F   F   F   (FIFO Faults = 7, Hits = 1)
```

---

## 3. Deadlock & Banker's Algorithm Checklist

### 4 Coffman Conditions (ALL 4 Must Hold Simultaneously)
1. **Mutual Exclusion:** Resource cannot be shared concurrently.
2. **Hold and Wait:** Process holds $\ge 1$ resource while waiting for another.
3. **No Preemption:** Resources cannot be forcibly taken away.
4. **Circular Wait:** Closed chain $P_0 \to P_1 \to \dots \to P_n \to P_0$ of waiting processes.

> **Prevention:** Break **any one** of the 4 conditions (e.g., impose strict global lock ordering to break **Circular Wait**).

### Banker's Algorithm (Avoidance) Checklist
1. Compute `Need[i] = Max[i] - Allocation[i]` for every process $i$.
2. Initialize `Work = Available` and `Finish[i] = false`.
3. Find an $i$ with `Finish[i] == false` AND `Need[i] <= Work` (element-wise).
4. If found: `Work = Work + Allocation[i]`, `Finish[i] = true`, append $P_i$ to Safe Sequence, repeat step 3.
5. If **all** `Finish[i] == true` $\implies$ **Safe State** (no deadlock). Otherwise $\implies$ **Unsafe State** (deadlock *possible*, not guaranteed).

---

## 4. Memory Size, Page Table & EAT Formulas

### Address & Table Sizing
```text
Virtual Address Bits (VA)  = log2(Virtual Address Space Size)
Page Offset Bits (d)       = log2(Page Size)
Virtual Page Number (VPN)  = VA - d
Number of Virtual Pages    = 2^VPN = Virtual Address Space / Page Size

Physical Address Bits (PA) = log2(Physical RAM Size)
Frame Number Bits (PFN)    = PA - d
Number of Physical Frames  = Physical RAM / Page Size

Single-Level PT Size       = (Number of Virtual Pages) * (Page Table Entry Size)
Multilevel PT Bits         = Split VPN into k levels of <= log2(Page Size / PTE Size) bits each
```

### Effective Access Time (EAT)
- **With TLB (no page faults):**
  $$\text{EAT} = h \cdot (\text{TLB} + \text{Mem}) + (1 - h) \cdot (\text{TLB} + (L + 1) \cdot \text{Mem})$$
  *(where $h$ = TLB hit ratio, $L$ = page-table levels; for single-level paging, $L = 1$ so miss = $\text{TLB} + 2 \cdot \text{Mem}$).*
- **With Page Faults (Virtual Memory):**
  $$\text{EAT} = (1 - p) \cdot \text{MemAccess} + p \cdot \text{PageFaultServiceTime}$$
  *(where $p$ = page fault rate; even $p = 0.001$ destroys performance if PageFaultServiceTime $\approx 8\text{ ms}$ vs $\text{MemAccess} \approx 100\text{ ns}$!)*

---

## 5. Disk Scheduling Algorithms Table

| Algorithm | How It Chooses Next Request | Starvation? | Pros | Cons |
| :--- | :--- | :---: | :--- | :--- |
| **FCFS** | Strict arrival order | No | Fair, simple | Wild head swings, poor throughput |
| **SSTF** | Closest cylinder to current head | **Yes** | Low average seek distance | Starves edge cylinders under heavy middle load |
| **SCAN (Elevator)** | Sweeps one direction to disk end (`0` or `Max`), then reverses | No | Bounded wait, high throughput | Just-visited cylinders wait almost 2 full sweeps |
| **C-SCAN** | Sweeps one direction to end, jumps to `0`, repeats same direction | No | Uniform wait time across all cylinders | Extra jump to `0` (usually counted if specified) |
| **LOOK** | Like SCAN, but reverses at **last pending request** (not disk end) | No | Saves wasted seeks to empty disk ends | Slightly less uniform than C-LOOK |
| **C-LOOK** | Like C-SCAN, but jumps from **last request** back to **first request** | No | Best balance of uniform wait + minimal seeks | Slightly more complex queue tracking |

> **Exam Tip:** Always check whether the problem specifies **initial head direction** (e.g., "moving toward higher cylinders") and whether the **return jump** in C-SCAN/C-LOOK is counted in total head movement.

---

## 6. Linux Exit Codes & Signals Quick Reference
```text
Exit Code 0       : Success
Exit Code 1–125   : Application-defined error
Exit Code 126     : Permission denied / not executable
Exit Code 127     : Command not found
Exit Code 128 + N : Terminated by Signal N
  - 130 (128 + 2) : SIGINT  (Ctrl+C)
  - 137 (128 + 9) : SIGKILL (kill -9 / OOMKilled)
  - 139 (128 + 11): SIGSEGV (Segmentation fault)
  - 141 (128 + 13): SIGPIPE (Broken pipe)
  - 143 (128 + 15): SIGTERM (Graceful termination default)
```

---
**Navigation:** Previous: — | [Module Index](./README.md) | [OS Root Index](../README.md)
