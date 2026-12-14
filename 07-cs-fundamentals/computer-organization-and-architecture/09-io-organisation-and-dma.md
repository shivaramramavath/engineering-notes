# I/O Organisation and DMA

> **Summary:** I/O organisation connects the CPU and RAM to external peripherals using Programmed I/O (polling), Interrupt-Driven I/O, or Direct Memory Access (DMA) so high-speed devices transfer bulk data without stalling the processor.

| Attribute | Details |
| :--- | :--- |
| **Subject** | COA |
| **Level** | Intermediate |
| **Prerequisites** | [Virtual Memory (Hardware–OS Interface)](./08-virtual-memory-link-os.md) |
| **Interview Importance** | Editorial judgement: Common |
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
**I/O Organisation** encompasses the buses (PCIe, USB, NVMe), controller interfaces (**Memory-Mapped I/O** vs. **Port-Mapped I/O**), and data transfer mechanisms (**Programmed I/O**, **Interrupt-Driven I/O**, and **Direct Memory Access — DMA**) used to move data between peripherals and main memory.

## 2. Why It Exists
External devices (SSDs, NICs, GPUs, keyboards) are orders of magnitude slower than CPU registers—or transfer gigabytes per second of bulk data. If the CPU had to spin-wait or manually copy every byte through its own registers, it would waste 90%+ of its compute cycles on I/O bookkeeping.

## 3. Intuition & Analogy
- **Programmed I/O (Polling):** Repeatedly walking to the front door every 5 seconds to check if a package arrived.
- **Interrupt-Driven I/O:** Working at your desk until the doorbell rings (IRQ), then carrying each box inside yourself.
- **DMA (Direct Memory Access):** Giving a delivery crew the warehouse key and a checklist; they unload the entire truck directly into the warehouse (RAM) and ring the doorbell **once** when the whole truck is empty.

## 4. How It Works
```mermaid
sequenceDiagram
    participant CPU
    participant DMA as DMA Controller
    participant DEV as Disk / NIC
    participant RAM as Main Memory
    CPU->>DMA: 1. Program (Src, Dst RAM Addr, Byte Count)
    Note over CPU: CPU continues running other tasks
    DEV->>DMA: 2. Device ready with data
    DMA->>RAM: 3. Cycle Stealing / Burst Transfer directly to RAM
    DMA-->>CPU: 4. Single IRQ ("Transfer Complete")
```

### I/O Addressing Modes
- **Memory-Mapped I/O (MMIO):** Device control/status registers are mapped into the normal physical memory address space; CPU uses standard `LOAD`/`STORE` instructions (used by ARM, RISC-V, PCIe BARs).
- **Port-Mapped / Isolated I/O (PMIO):** Separate I/O address space accessed via dedicated instructions (`IN`/`OUT` on x86).

### DMA Transfer Modes
- **Burst Mode:** DMA holds the memory bus until the entire block finishes (fastest I/O, temporarily blocks CPU RAM access).
- **Cycle Stealing:** DMA transfers one word at a time when the CPU isn't using the bus (interleaved, avoids starving the CPU).
- **Transparent Mode:** DMA only transfers when the CPU is completely idle on the memory bus.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **MMIO** | Memory-Mapped I/O: device registers share the physical address space with DRAM (must be marked uncacheable). |
| **IRQ / Interrupt Vector** | Hardware signal alerting the CPU to jump to a registered Interrupt Service Routine (ISR). |
| **DMA Controller** | Dedicated hardware engine that acts as a bus master to transfer blocks between I/O and RAM without CPU intervention. |
| **Cycle Stealing** | DMA taking brief control of the memory bus for one transfer cycle without stalling the CPU for an entire burst. |
| **IOMMU** | Input–Output Memory Management Unit; translates device DMA addresses to physical RAM frames and isolates devices (prevents rogue DMA writes). |
| **MSI / MSI-X** | Message Signaled Interrupts; PCIe devices write a small value to a special memory address instead of using dedicated physical IRQ pins. |

## 6. Worked Example / Numerical

### CPU Overhead: Interrupt-Driven I/O vs. DMA
Suppose a 10 Gbps NIC receives **4 KB** packets at **500 MB/s**, on a **2 GHz** CPU:
- **Interrupt-Driven I/O (4-byte word per interrupt):**
  - Interrupts/sec $= 500\text{ MB/s} / 4\text{ B} = 1.25 \times 10^8$ interrupts/sec — impossible! Even at 1 interrupt per 4 KB packet ($125{,}000$ IRQs/s), if each ISR + copy takes $2000$ cycles ($1\;\mu\text{s}$), CPU spends $125{,}000 \times 1\;\mu\text{s} = 12.5\%$ of a core just servicing I/O.
- **DMA (with Descriptor Ring + Interrupt Coalescing):**
  - Suppose DMA transfers 64 KB (16 packets) via a scatter-gather ring before raising **1** MSI-X interrupt.
  - DMA setup + single ISR $= 2000$ cycles ($1\;\mu\text{s}$) per 64 KB.
  - Interrupts/sec $= 500\text{ MB/s} / 64\text{ KB} \approx 7{,}812$ IRQs/sec $\implies$ CPU overhead $= 7{,}812 \times 1\;\mu\text{s} \approx \mathbf{0.78\%}$ of a core!

## 7. Advantages, Disadvantages & Trade-Offs
- **Polling vs. Interrupts:**
  - *Polling:* Zero interrupt-latency overhead and predictable latency for ultra-fast devices (e.g., NVMe poll mode, DPDK), but burns 100% CPU when idle.
  - *Interrupts:* CPU sleeps or runs other tasks when idle, but high interrupt rates cause "interrupt storms" (solved by NAPI / interrupt coalescing).
- **DMA Cache Coherence:**
  - If DMA writes new data to RAM while the CPU holds stale data in L1/L2 cache, the CPU could read stale bytes! Hardware either enforces **I/O Cache Coherence** (PCIe snoop / Intel DDIO) or the OS driver must explicitly flush/invalidate cache lines.

## 8. Comparison Table
| Transfer Method | CPU Involvement | Best For | Key Bottleneck |
| :--- | :--- | :--- | :--- |
| **Programmed I/O (Polling)** | 100% (CPU checks status & copies every word) | Ultra-low-latency NVMe/DPDK polling loops, simple MCUs | Burns CPU cycles waiting |
| **Interrupt-Driven I/O** | Medium (ISR per word or small buffer) | Low-rate peripherals (keyboard, mouse, UART) | Interrupt context-switch overhead at high rates |
| **DMA** | Minimal (setup + 1 completion IRQ) | Bulk high-speed I/O (NVMe SSD, 100G NIC, GPU) | Bus contention; requires IOMMU & cache coherence |

## 9. Real-World Usage
- **NVMe & 100 Gbps NICs:** Use **scatter-gather DMA rings** (submission/completion queues in RAM) + **MSI-X** + **NAPI polling** under heavy load so the Linux kernel switches seamlessly between interrupts (idle) and polling (saturated).
- **Intel DDIO (Data Direct I/O):** Lets PCIe NICs DMA directly into the CPU's **L3 cache** instead of DRAM, cutting network packet latency.
- **IOMMU (VT-d / AMD-Vi):** Required for PCIe passthrough to VMs (so a guest VM's GPU/NIC can DMA safely without overwriting host memory) and prevents physical-port DMA attacks.

## 10. Common Misconceptions
1. **"DMA completely bypasses the CPU, so the CPU never touches it."** False. The CPU still programs the DMA descriptor (source, destination, length) and handles the completion interrupt (or polls the completion ring).
2. **"Polling is always bad and legacy."** False! At 10M+ IOPS on NVMe or 100 Gbps networking (DPDK), interrupt context-switch overhead is *too slow*, so high-performance systems deliberately use busy-polling (`io_uring` `SQPOLL`).
3. **"MMIO registers can be cached like normal RAM."** False! MMIO regions must be mapped as **Uncacheable (UC)** in page tables, or the CPU would read a stale cached status bit instead of the hardware register.

## 11. Quick Revision
- **MMIO** shares physical address space with RAM (standard `LOAD`/`STORE`, marked uncacheable); **PMIO** uses dedicated `IN`/`OUT` instructions.
- **Programmed I/O** = polling; **Interrupt I/O** = IRQ per event; **DMA** = hardware engine moves blocks directly between device and RAM.
- **DMA modes:** Burst (fast, blocks CPU), Cycle Stealing (interleaved), Transparent (idle bus only).
- **IOMMU** translates device physical addresses and prevents rogue DMA access.
- **1-Minute Spoken Interview Answer:** "I/O organisation balances CPU utilization against transfer throughput across three mechanisms: Programmed I/O polls device registers directly, Interrupt-Driven I/O lets the CPU do other work until a device raises an IRQ, and DMA offloads bulk block transfers to a dedicated bus-master controller that writes straight to RAM and raises a single completion interrupt. In modern servers, high-speed NICs and NVMe drives combine scatter-gather DMA rings, MSI-X interrupts, IOMMU address isolation, and adaptive polling to move tens of gigabytes per second with minimal CPU overhead."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Programmed I/O, Interrupt-Driven I/O, and DMA.</summary>

- **Concise Answer:** Programmed I/O uses CPU polling to check readiness and copy every word; Interrupt-Driven I/O frees the CPU until an IRQ fires for each transfer; DMA lets a dedicated controller move entire blocks directly between a device and RAM, interrupting the CPU only once at completion.
- **Go Deeper:** Programmed I/O is simple and predictable for tiny MCUs or saturated poll-mode drivers; Interrupts fit low-rate interactive devices; DMA is mandatory for disks, NICs, and GPUs.
- **Likely Follow-Up:** Which one has the lowest latency for a single 4-byte register read? *Answer:* Programmed I/O (no interrupt/DMA setup overhead).
- **Common Trap:** Saying DMA requires zero CPU instructions—the CPU must still initialize the DMA controller and handle the completion signal.
</details>

<details>
<summary>2. [Basic] What is Memory-Mapped I/O (MMIO) vs. Port-Mapped I/O (PMIO)?</summary>

- **Concise Answer:** MMIO maps device control/status registers into the CPU's regular physical memory address space (accessed via standard `LOAD`/`STORE`), whereas PMIO uses a separate I/O address space accessed via special instructions (`IN`/`OUT`).
- **Go Deeper:** MMIO works seamlessly with RISC load-store ISAs, virtual memory protection (page-level permissions), and pointer arithmetic in C, while PMIO is mostly legacy x86 (`0x0000`–`0xFFFF` ports).
- **Likely Follow-Up:** Why must MMIO pages be marked uncacheable in the page table? *Answer:* Caching a device status register would cause the CPU to read stale cached values instead of live hardware state, and writes wouldn't reach the device immediately.
- **Common Trap:** Thinking MMIO reduces the amount of *physical DRAM* you can install—on 64-bit systems, the physical address space is huge (48–52 bits), so MMIO holes don't eat into DRAM.
</details>

<details>
<summary>3. [Basic] What is Cycle Stealing in DMA?</summary>

- **Concise Answer:** Cycle stealing is a DMA mode where the DMA controller briefly takes control of the memory bus for a single word/burst transfer whenever the CPU is not actively using the bus, avoiding long CPU stalls.
- **Go Deeper:** Unlike Burst Mode (which locks the bus until the whole multi-KB block finishes), Cycle Stealing interleaves DMA and CPU memory accesses smoothly at a slight cost to peak DMA throughput.
- **Likely Follow-Up:** How do modern multi-core CPUs with PCIe avoid "halting the CPU" during DMA? *Answer:* Modern systems use point-to-point interconnects (PCIe, UPI/Infinity Fabric) and multi-channel memory controllers that arbitrate concurrent requests rather than a single shared front-side bus.
- **Common Trap:** Confusing cycle stealing with CPU context switching.
</details>

<details>
<summary>4. [Intermediate] How does DMA interact with CPU caches (the DMA Cache Coherence problem)?</summary>

- **Concise Answer:** If a device DMAs new data into RAM while the CPU still holds an older copy of that address in L1/L2 cache, the CPU will read stale cached data unless hardware snoops the DMA or the OS invalidates/flushes the cache lines.
- **Go Deeper:** Similarly, before an outbound DMA (RAM $\to$ NIC), dirty Write-Back lines in L1/L2 must be flushed to RAM (or snooped). x86 enforces hardware I/O coherence automatically; many ARM embedded SoCs require explicit software cache maintenance (`dma_map_single`).
- **Likely Follow-Up:** What is Intel DDIO? *Answer:* Data Direct I/O allows PCIe devices to DMA directly into/out of the CPU's L3 cache, avoiding DRAM round-trips.
- **Common Trap:** Assuming all architectures have hardware-coherent DMA by default.
</details>

<details>
<summary>5. [Intermediate] What is an IOMMU and why is it critical for security and virtualization?</summary>

- **Concise Answer:** An **IOMMU** (Input–Output MMU) sits between PCIe devices and RAM, translating device-visible I/O virtual addresses (IOVAs) into physical RAM frames and blocking unauthorized DMA writes.
- **Go Deeper:** Without an IOMMU, a malicious or buggy PCIe/Thunderbolt device can DMA-overwrite kernel memory anywhere in RAM! In virtualization, the IOMMU lets a VM safely own a physical GPU/NIC (VFIO passthrough) restricted strictly to that VM's guest memory.
- **Likely Follow-Up:** Does the IOMMU also support scatter-gather? *Answer:* Yes—an IOMMU can make scattered physical 4 KB pages appear as a single contiguous buffer to a device.
- **Common Trap:** Confusing the CPU's **MMU** (translates CPU virtual addresses) with the **IOMMU** (translates peripheral DMA addresses).
</details>

<details>
<summary>6. [Intermediate] Why do high-speed NICs and SSDs use Polling (e.g., DPDK, `io_uring`) instead of pure interrupts under heavy load?</summary>

- **Concise Answer:** At millions of packets or IOPS per second, servicing an interrupt for every event wastes more CPU time on context switches, pipeline flushes, and cache pollution than on actual data processing ("receive livelock").
- **Go Deeper:** Linux's **NAPI** uses interrupts when traffic is low (saving power) and switches to polling when traffic spikes, draining batches of packets per poll.
- **Likely Follow-Up:** What is Interrupt Coalescing? *Answer:* Configuring the NIC/SSD to delay raising an IRQ until either $N$ packets arrive or a microsecond timer expires.
- **Common Trap:** Thinking polling always wastes power—under 100% saturation, polling is *more* power-efficient per packet than thrashing in/out of interrupt handlers.
</details>

<details>
<summary>7. [Advanced] Explain Scatter-Gather DMA and why it matters for OS page-based memory.</summary>

- **Concise Answer:** Scatter-Gather DMA lets a device transfer a single logical I/O buffer across multiple non-contiguous physical RAM pages in one operation, using a linked list or ring of `(physical_addr, length)` descriptors.
- **Go Deeper:** Because virtual memory allocates buffers in scattered 4 KB physical pages, without scatter-gather the OS would have to copy data into a contiguous bounce buffer first (wasting memory bandwidth).
- **Likely Follow-Up:** How does `readv`/`writev` or zero-copy `sendfile` use this? *Answer:* The kernel builds a scatter-gather descriptor list pointing directly to the page-cache frames and hands it to the NIC's DMA engine.
- **Common Trap:** Assuming a single DMA transfer always requires physically contiguous RAM.
</details>

<details>
<summary>8. [Advanced] Compare traditional pin-based IRQs with PCIe MSI / MSI-X interrupts.</summary>

- **Concise Answer:** Traditional IRQs used shared physical interrupt wires (causing contention and limiting IRQ count), whereas **MSI/MSI-X** are in-band PCIe memory-write transactions to a special APIC address, supporting thousands of independent per-queue vectors routed directly to specific CPU cores.
- **Go Deeper:** With MSI-X, a 16-core server can assign one NIC RX/TX queue and one MSI-X vector per core, eliminating cross-core lock contention and cache bouncing.
- **Likely Follow-Up:** Can MSI-X be lost on the bus? *Answer:* No, PCIe guarantees ordered, reliable delivery of memory writes, and writing the MSI-X message also naturally orders prior DMA writes to RAM before the interrupt arrives!
- **Common Trap:** Thinking MSI-X still uses dedicated sideband IRQ wires on the motherboard.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A disk transfers data at $200\text{ MB/s}$ in 4-byte words using interrupt-driven I/O. If each interrupt takes $500\text{ ns}$ of CPU time, is this feasible on a single CPU core?
   - **Solution:** Words/sec $= 200\text{ MB/s} / 4\text{ B} = 5 \times 10^7$ IRQs/s. Time needed $= 5 \times 10^7 \times 500\text{ ns} = 25\text{ seconds per second}$! **Completely infeasible**—DMA is mandatory.
2. **Problem:** If the same $200\text{ MB/s}$ disk uses DMA with 64 KB blocks and 1 completion interrupt ($500\text{ ns}$) per block, what % of 1 CPU core is used for interrupts?
   - **Solution:** IRQs/s $= 200\text{ MB/s} / 64\text{ KB} = 3{,}125$ IRQs/s. CPU time $= 3{,}125 \times 500\text{ ns} = 1.5625\text{ ms/s} \approx \mathbf{0.156\%}$ of 1 core.
3. **Problem:** Why must `volatile` (or memory barriers + uncacheable MMIO) be used in C device drivers when polling a hardware status register?
   - **Solution:** Without `volatile`, the compiler optimizes `while (*status == 0);` into a single read hoisted outside the loop, causing an infinite hang; without uncacheable MMIO, the CPU reads stale L1 cache.

## 14. Further Reading
- [OSTEP — I/O Devices & DMA (Ch. 36)](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf)
- [Linux Kernel Documentation — Dynamic DMA Mapping](https://docs.kernel.org/core-api/dma-api.html)
- [PCIe Architecture & MSI-X — OSDev Wiki](https://wiki.osdev.org/PCI_Express)

---
**Navigation:** [Previous: Virtual Memory (Hardware–OS Interface)](./08-virtual-memory-link-os.md) | [Module Index](./README.md) | [Next: Performance Metrics and Amdahl's Law](./10-performance-metrics-and-amdahl.md)
