# Thrashing & Working Set

> **Summary:** Thrashing occurs when a system spends more time paging data between RAM and disk than executing instructions because the combined working sets of active processes exceed available physical RAM.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Belady's Anomaly](./08-beladys-anomaly.md) |
| **Interview Importance** | Editorial judgement: Core |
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
**Thrashing** is a severe performance collapse in a virtual memory system where **high paging activity dominates execution**: processes spend nearly all their time waiting on major page faults (swapping pages in and out of disk/SSD) while **CPU utilization plummets**.

The **Working Set ($WS(t, \Delta)$)** (Peter Denning, 1968) is the set of distinct pages a process has actively referenced during its most recent $\Delta$ memory references (the working-set window). Let $WSS_i = |WS_i|$ be process $i$'s working-set size, and $m$ be total available physical frames:
- If $\sum_{i} WSS_i \le m$: all active processes fit comfortably in RAM.
- If $\sum_{i} WSS_i > m$: **thrashing occurs**!

## 2. Why It Exists
OS schedulers aim to increase the **degree of multiprogramming** (number of concurrent processes in RAM) to keep the CPU busy when processes wait on I/O. However, beyond a critical point, adding one more process steals frames from already-running processes, pushing them below their working-set sizes and triggering a catastrophic feedback loop of page faults.

## 3. Intuition & Analogy
Imagine a chef who needs **6 ingredients** on the counter (**working set = 6**) to cook a dish, and the kitchen counter only holds **4 bowls** (**RAM = 4**):
- Every time the chef reaches for an ingredient, it's in the pantry (**disk**), so the chef walks to the pantry, puts 1 bowl away, brings 1 bowl out, and by the time they need the first ingredient again, they already put it back in the pantry!
- The chef spends 99% of their time walking back and forth to the pantry and 1% actually cooking (**thrashing**).

## 4. How It Works

```mermaid
flowchart LR
    M["Increase Multiprogramming<br/>(More processes in RAM)"] --> CPU1["CPU Utilization rises"]
    CPU1 --> OVER{"Σ WSS_i > Total RAM m?"}
    OVER -- "Yes" --> FAULT["Processes steal frames;<br/>Page-fault rate spikes"]
    FAULT --> WAIT["Processes block on disk I/O;<br/>CPU Utilization PLUMMETS"]
    WAIT --> BAD["Naive OS sees idle CPU<br/>& admits MORE processes!"]
    BAD --> OVER
```

**Two Classic Mitigations:**
1. **Working-Set Model (Denning):** Track each process's $WSS_i$ over window $\Delta$. If $\sum WSS_i > m$, **suspend (swap out)** a process so the remaining processes get enough frames to run without thrashing.
2. **Page-Fault Frequency (PFF) Control:** Monitor each process's page-fault rate directly against upper and lower bounds:
   - Fault rate $>$ Upper Threshold $\implies$ allocate **more** frames to this process (or suspend a process if no free frames exist).
   - Fault rate $<$ Lower Threshold $\implies$ reclaim **excess** frames from this process.

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Thrashing** | State where excessive paging causes CPU utilization to collapse while disk I/O saturates at 100%. |
| **Locality of Reference** | Tendency of programs to access a clustered subset of pages repeatedly over short intervals (temporal & spatial locality). |
| **Working Set ($WS(t, \Delta)$)** | Set of distinct pages referenced in the last $\Delta$ memory accesses. |
| **Working-Set Size ($WSS$)** | Number of pages in the working set ($|WS(t, \Delta)|$). |
| **Page-Fault Frequency (PFF)** | Direct feedback mechanism adjusting a process's frame allocation based on its observed fault rate. |

## 6. Worked Example / Numerical
**Working-Set Calculation:**
Suppose $\Delta = 10$ accesses, and a process's reference trace is:
`... 2, 6, 1, 5, 7, 7, 7, 7, 5, 1, 6, 2, 3, 4, 1, 2, 3, 4, 4, 4, 3, 4, 3, 4, 4, 4 ...`

- At **$t_1$** (after `... 2, 6, 1, 5, 7, 7, 7, 7, 5, 1`):
  - Last 10 references: `{2, 6, 1, 5, 7, 7, 7, 7, 5, 1}`.
  - Distinct pages = **`{1, 2, 5, 6, 7}`** $\implies WSS(t_1) = \mathbf{5\text{ frames}}$.
- At **$t_2$** (later, after `... 3, 4, 4, 4, 3, 4, 3, 4, 4, 4`):
  - Last 10 references: `{3, 4, 4, 4, 3, 4, 3, 4, 4, 4}`.
  - Distinct pages = **`{3, 4}`** $\implies WSS(t_2) = \mathbf{2\text{ frames}}$.

**System Admission Check:**
Suppose total available user frames $m = 10$, and three processes have $WSS_1 = 5, WSS_2 = 4, WSS_3 = 4$.
- Total demand $D = 5 + 4 + 4 = 13 > 10$.
- To prevent thrashing, the OS suspends one process (e.g., $P_3$), leaving $5 + 4 = 9 \le 10$ frames for $P_1$ and $P_2$.

## 7. Advantages, Disadvantages & Trade-Offs
- **Working-Set Model:**
  - *Pros:* Directly prevents thrashing; adapts as processes shift between locality phases.
  - *Cons:* Tracking exact $\Delta$-window references on every memory access is too expensive in hardware (approximated via periodic timer interrupts and `R` bits).
- **Page-Fault Frequency (PFF):**
  - *Pros:* Much simpler to measure (just count faults per second) than tracking $\Delta$ windows.
  - *Cons:* Doesn't handle sudden phase transitions cleanly until faults spike.

## 8. Comparison Table

| Mechanism | What It Measures | Action on Overload | Hardware/OS Overhead |
| :--- | :--- | :--- | :--- |
| **Working-Set Model** | Distinct pages touched in last $\Delta$ accesses | Suspend a process when $\sum WSS_i > m$ | High (approximated via periodic `R`-bit sweeps) |
| **Page-Fault Frequency (PFF)** | Page faults per unit time per process | Give more frames (or suspend if RAM full) | **Low** (counted in OS fault handler) |
| **Local Replacement** | Per-process frame cap | Isolates thrashing to the offending process | Low |

## 9. Real-World Usage
- **Linux (`PSI` — Pressure Stall Information & `oomd`):** Linux tracks memory pressure (`some` / `full` stall percentages in `/proc/pressure/memory`) to detect thrashing early. User-space daemons like Meta's **`oomd`** or **`systemd-oomd`** kill or freeze a memory-hogging cgroup *before* the entire machine locks up in swap thrashing!
- **Cloud / Kubernetes (`memory.limits`):** Setting container memory limits triggers cgroup-level paging/OOM instead of letting one container thrash the entire host node.

## 10. Common Misconceptions
- **Misconception:** *"During thrashing, CPU utilization is 100%."*
  - **Correction:** During thrashing, **CPU utilization drops near 0%** while **disk/swap I/O hits 100%**, because all processes are blocked waiting for page faults to finish!
- **Misconception:** *"Adding more processes to the ready queue always improves CPU utilization."*
  - **Correction:** It improves CPU utilization only up to the knee of the curve; past $\sum WSS_i > m$, adding another process causes thrashing and collapses CPU utilization.

## 11. Quick Revision
- **Thrashing:** $\sum WSS_i > m$ $\implies$ constant page faults, 100% disk I/O, ~0% CPU utilization.
- **Working Set ($WSS$):** Distinct pages used in the last $\Delta$ references.
- **Two fixes:** Working-set admission control (suspend a process) and **Page-Fault Frequency (PFF)** bounds; also **local replacement** limits blast radius.
- **Modern Linux:** Uses Pressure Stall Information (PSI) and `systemd-oomd` to stop thrashing before total system freeze.
- **1-Minute Spoken Interview Answer:** *"Thrashing happens when the combined working sets of active processes exceed physical RAM, causing processes to continuously steal frames from each other. Instead of doing useful work, the system spends all its time swapping pages to and from disk, so disk I/O saturates while CPU utilization collapses toward zero. We prevent thrashing using Denning's Working-Set model—suspending processes whenever the sum of working-set sizes exceeds available frames—or Page-Fault Frequency control, which dynamically adjusts frame allocations based on each process's fault rate. In modern Linux, Pressure Stall Information and userspace OOM daemons detect thrashing early and terminate offending cgroups before the host freezes."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What happens to CPU utilization and Disk I/O when a system enters thrashing?</summary>

- **Concise Answer (2–5 sentences):** Disk/swap I/O shoots up toward **100%**, while **CPU utilization collapses toward 0%**. Because every runnable process quickly hits a major page fault and blocks waiting for disk I/O, the ready queue empties and the CPU sits idle.
- **Go Deeper:** In older OSes with naive medium-term schedulers, seeing low CPU utilization tricked the OS into admitting *even more* processes from disk—making thrashing exponentially worse!
- **Likely Follow-Up:** *How do you break that feedback loop?* By monitoring page-fault rates or disk-paging wait time (like Linux PSI) and **suspending** processes instead of admitting more.
- **Common Trap:** Saying CPU utilization hits 100% during thrashing.
</details>

<details>
<summary>2. [Basic] Define a process's Working Set ($WS$) and explain how it relates to locality.</summary>

- **Concise Answer (2–5 sentences):** The Working Set $WS(t, \Delta)$ is the set of distinct virtual pages a process has referenced during its last $\Delta$ memory accesses. Because programs exhibit **temporal and spatial locality** (executing loops over specific arrays/functions), $WSS$ stays relatively small and stable within each execution phase, then shifts when the program moves to a new phase.
- **Go Deeper:** Choosing $\Delta$ is a trade-off: too small misses the active locality set; too large merges multiple sequential phases together.
- **Likely Follow-Up:** *What happens if a process is given fewer frames than its $WSS$?* It immediately begins thrashing.
- **Common Trap:** Confusing $WSS$ (distinct pages in window $\Delta$) with total virtual memory size (`VSZ`).
</details>

<details>
<summary>3. [Intermediate] How does Page-Fault Frequency (PFF) prevent thrashing?</summary>

- **Concise Answer (2–5 sentences):** PFF sets an upper and lower threshold on each process's page-fault rate. If a process's fault rate exceeds the upper threshold, the OS gives it additional free frames; if it falls below the lower threshold, the OS reclaims frames from it. If no free frames exist when a process exceeds the upper threshold, the OS suspends a process.
- **Go Deeper:** PFF is a direct closed-loop feedback controller that doesn't require tracking $\Delta$-window reference sets.
- **Likely Follow-Up:** *What happens during a legitimate phase transition (e.g., switching from initialization to main query loop)?* The fault rate spikes temporarily while loading the new working set; PFF should smooth or allow brief bursts before suspending.
- **Common Trap:** Thinking PFF can magically create physical RAM when all processes exceed the upper threshold (it must suspend/swap out a process).
</details>

<details>
<summary>4. [Intermediate] How does Local Page Replacement help contain thrashing compared to Global Replacement?</summary>

- **Concise Answer (2–5 sentences):** Under **local replacement**, a thrashing process can only evict its *own* allocated frames, so it cannot steal frames from other healthy processes—containing the thrashing to that single process. Under **global replacement**, a thrashing process steals frames from everyone else, potentially dragging the entire system into thrashing.
- **Go Deeper:** Note that local replacement doesn't stop the offending process from thrashing or saturating the shared swap disk queue, so I/O bandwidth can still affect neighbors unless I/O cgroups (`io.max`) are used.
- **Likely Follow-Up:** *Why do most OSes still default to global replacement?* Because global replacement lets processes dynamically share unused RAM and yields higher overall throughput when nobody is thrashing.
- **Common Trap:** Claiming local replacement completely prevents thrashing (it only *isolates* frame stealing).
</details>

<details>
<summary>5. [Intermediate] Why is SSD swap still dangerous for thrashing even though NVMe SSDs are 100× faster than HDDs?</summary>

- **Concise Answer (2–5 sentences):** Even a fast NVMe SSD (~50–100 µs latency) is still **~1,000× slower than DRAM (~50–100 ns)**. If a process faults on 1% of accesses, EAT still degrades by ~10×; worse, heavy continuous swap writes rapidly wear out SSD flash endurance (TBW).
- **Go Deeper:** Additionally, when swap is enabled on Linux, a thrashing machine can become completely unresponsive to SSH/Ctrl+C for minutes before the OOM killer finally fires—which is why many cloud/Kubernetes nodes disable disk swap or use `systemd-oomd` with PSI.
- **Likely Follow-Up:** *What is `vm.swappiness` in Linux?* A sysctl tuning how aggressively the kernel prefers swapping anonymous pages vs. reclaiming file-backed page cache.
- **Common Trap:** Assuming NVMe eliminates thrashing.
</details>

<details>
<summary>6. [Basic] What is the difference between `VSZ` (Virtual Size) and `RSS` (Resident Set Size) in `ps` / `top`, and how do they relate to Working Set?</summary>

- **Concise Answer (2–5 sentences):** `VSZ` is the total virtual address space reserved by a process (including untouched `malloc`s and unreferenced shared libraries). `RSS` is the physical RAM frames currently mapped and resident for that process. The **Working Set** is the subset of `RSS` (or `VSZ`) actively being touched right now—typically `WSS <= RSS <= VSZ`.
- **Go Deeper:** Note that `RSS` double-counts shared library pages across processes, whereas `PSS` (Proportional Set Size) divides shared pages evenly among sharing processes.
- **Likely Follow-Up:** *If `RSS` is much larger than `WSS`, is the process thrashing?* No—it has plenty of cold resident pages that can be safely reclaimed if another process needs RAM.
- **Common Trap:** Using `VSZ` to estimate physical RAM demand.
</details>

<details>
<summary>7. [Advanced] How does Linux's Pressure Stall Information (PSI) detect thrashing?</summary>

- **Concise Answer (2–5 sentences):** PSI measures the exact percentage of wall-clock time that tasks are **stalled** waiting for memory (major page faults, direct reclaim, thrashing refaults) in `/proc/pressure/memory` (`some` = at least one task stalled; `full` = *all* non-idle tasks stalled). When `full` memory stall climbs (e.g., >20% over 10 seconds), the system is actively thrashing.
- **Go Deeper:** Unlike raw free-RAM metrics (which look low even when Linux is happily using free RAM for file cache), PSI directly measures *lost productivity* due to memory contention.
- **Likely Follow-Up:** *What does `systemd-oomd` do when PSI exceeds its threshold?* It kills the highest-memory/offending cgroup cleanly before the whole system becomes unresponsive.
- **Common Trap:** Relying on "free RAM = 0" to diagnose thrashing (Linux intentionally uses nearly all free RAM for page cache!).
</details>

<details>
<summary>8. [Basic] Name three practical ways an engineer or sysadmin can stop a thrashing server.</summary>

- **Concise Answer (2–5 sentences):** (1) Add more physical RAM, (2) reduce the number of concurrent memory-hungry processes/workers (e.g., lower Gunicorn/PostgreSQL worker counts), or (3) configure cgroup memory limits + `systemd-oomd` / OOM-killer tuning to terminate runaway processes early.
- **Go Deeper:** At the application level, fixing memory leaks, using streaming instead of loading huge datasets into RAM, and tuning JVM `-Xmx` or database `shared_buffers` prevent $\sum WSS_i$ from exceeding RAM.
- **Likely Follow-Up:** *Does adding a larger swap file fix thrashing?* No! Adding swap only prevents OOM crashes while letting thrashing run even longer; it does not add fast RAM.
- **Common Trap:** Recommending "just increase swap space" as a fix for thrashing.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A process has reference string `1, 2, 1, 3, 2, 1, 4, 5, 4, 5, 4, 5` with working-set window $\Delta = 4$. Compute $WSS$ immediately after step 6 (`1`) and immediately after step 12 (`5`).

<details>
<summary>Solution</summary>

- After step 6 (`1`): last 4 accesses are `{1, 3, 2, 1}` $\implies WS = \{1, 2, 3\} \implies WSS = \mathbf{3}$.
- After step 12 (`5`): last 4 accesses are `{4, 5, 4, 5}` $\implies WS = \{4, 5\} \implies WSS = \mathbf{2}$.

</details>

**Problem 2:** A server has **16 GB** of usable RAM for applications. Each worker process has a working set of **3.5 GB**. What is the maximum number of workers that can run concurrently without thrashing?

<details>
<summary>Solution</summary>

- $\lfloor 16 / 3.5 \rfloor = \lfloor 4.57 \rfloor = \mathbf{4\text{ workers}}$ ($4 \times 3.5 = 14\text{ GB} \le 16\text{ GB}$; 5 workers would need $17.5\text{ GB} > 16\text{ GB}$ and thrash).

</details>

## 14. Further Reading
- Peter J. Denning — *The Working Set Model for Program Behavior*, CACM 1968: https://dl.acm.org/doi/10.1145/363095.363141
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Section: Thrashing)
- Linux Kernel Documentation — PSI (Pressure Stall Information): https://docs.kernel.org/accounting/psi.html

---
**Navigation:** [Previous: Belady's Anomaly](./08-beladys-anomaly.md) | [Module Index](./README.md) | [Next: Copy-on-Write & `mmap`](./10-copy-on-write-and-mmap.md)
