# SSD vs. HDD (Flash Internals & NVMe)

> **Summary:** **HDDs** store data magnetically on spinning platters with millisecond mechanical seeks, whereas **SSDs** store data electronically in NAND flash cells managed by a **Flash Translation Layer (FTL)** that handles out-of-place updates, wear leveling, and garbage collection.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [RAID Levels](./06-raid-levels.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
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
- **HDD (Hard Disk Drive):** An electromechanical block device using spinning magnetic platters (5,400–15,000 RPM) and a moving actuator arm with read/write heads.
- **SSD (Solid-State Drive):** A semiconductor storage device built on non-volatile **NAND flash memory** (SLC/MLC/TLC/QLC) and an embedded controller running a **Flash Translation Layer (FTL)**, connected via SATA, SAS, or **NVMe (over PCIe)**.

## 2. Why It Exists
HDDs offer unmatched cost-per-terabyte for cold/bulk storage, but physical mechanics hit a wall around ~150–250 random IOPS and ~5–12 ms latency. SSDs eliminate moving parts to deliver **tens of microseconds** latency, **hundreds of thousands to millions of IOPS**, and multi-GB/s throughput—fundamentally reshaping OS I/O stacks (like Linux `blk-mq` and `io_uring`).

## 3. Intuition & Analogy
- **HDD:** Like a **vinyl record player**—to hear track 7 after track 1, the needle must physically swing across the disc and wait for the song's start to spin underneath it.
- **SSD (NAND Flash):** Like a **chalkboard with weird rules**: you can read any word instantly, and you can write new words on clean space in pages—**but you cannot overwrite a single word in place!** To reuse an old word, you must erase an entire *big section (erase block)* at once, after copying any still-valid words elsewhere first.

## 4. How It Works

```mermaid
flowchart LR
    OS["OS / File System (LBA 0..N)"] --> FTL["SSD Controller + FTL (LBA -> Physical Page Map)"]
    FTL --> GC["Garbage Collection & Wear Leveling"]
    FTL --> NAND["NAND Flash: Erase Blocks (e.g., 4-8 MiB) -> Pages (e.g., 16 KiB)"]
```

### Crucial NAND Flash Constraints (Why the FTL Exists)
1. **Read/Program at Page Granularity (e.g., 4–16 KiB), Erase at Block Granularity (e.g., 256–512 pages = several MiB):** You cannot overwrite a 4 KiB flash page in place.
2. **Out-of-Place Writes:** When the OS overwrites LBA `100`, the FTL writes the new data to a **fresh erased page**, updates its internal **LBA-to-PBA mapping table** in DRAM, and marks the old physical page **stale (invalid)**.
3. **Garbage Collection (GC):** Periodically, the FTL picks a flash block full of stale pages, copies any remaining **valid** pages to a free block, and **erases** the whole old block. This extra copying causes **Write Amplification**.
4. **Wear Leveling:** Flash cells wear out after a finite number of Program/Erase (P/E) cycles (e.g., ~1,000–3,000 for TLC). The FTL spreads writes evenly across all physical blocks so hot LBAs (like file system journals) don't burn out one block early.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **FTL (Flash Translation Layer)** | SSD firmware mapping logical block addresses (LBAs) to physical flash pages while managing GC and wear leveling. |
| **Write Amplification (WA)** | Ratio of physical bytes written to NAND flash divided by logical bytes written by the host ($\ge 1$). |
| **Garbage Collection (GC)** | Background process copying valid pages out of partially stale blocks and erasing those blocks to reclaim free space. |
| **Wear Leveling** | Distributing P/E cycles uniformly across all NAND blocks to maximize drive lifespan. |
| **Over-Provisioning (OP)** | Extra hidden flash capacity (e.g., 7%–28%) reserved for the FTL to keep GC fast and write amplification low. |
| **NVMe (Non-Volatile Memory Express)** | High-speed PCIe storage protocol supporting up to 64K parallel I/O queues with 64K commands each (vs. SATA AHCI's 1 queue of 32). |
| **TRIM / Deallocate** | OS command telling the FTL which LBAs are deleted so GC doesn't waste time copying dead data. |

## 6. Worked Example / Numerical
**1. HDD Access Time Calculation:**
Suppose a **7,200 RPM** HDD has an average seek time of **8 ms** and transfers at **150 MB/s**. How long does a random **4 KiB** read take?
- Rotational speed = $7,200\text{ RPM} = 120\text{ rev/s} \implies 1\text{ rotation} = \frac{1,000}{120} = 8.33\text{ ms}$.
- Average rotational latency = $\frac{1}{2} \times 8.33\text{ ms} = 4.17\text{ ms}$.
- Transfer time = $\frac{4\text{ KiB}}{150\text{ MB/s}} \approx 0.027\text{ ms}$ (negligible!).
- **Total random read time** $= 8 + 4.17 + 0.03 = 12.2\text{ ms} \implies \frac{1,000}{12.2} \approx \mathbf{82\text{ IOPS}}$.

**2. Write Amplification Example:**
Suppose a flash erase block has **128 pages**. Half of its pages (`64`) are valid and `64` are stale.
- To reclaim 1 free block, GC must read and copy the `64` valid pages to a new block, then erase the old block.
- Now `64` new host pages can be written into the newly freed space.
- Total physical pages written = $64\text{ (GC copy)} + 64\text{ (host)} = 128$ pages for $64$ logical pages written.
- **Write Amplification Factor (WAF)** $= \frac{128}{64} = \mathbf{2.0}$.

## 7. Advantages, Disadvantages & Trade-Offs
- **HDD:**
  - *Pros:* Very low cost per TB (~$12–$20/TB), high endurance for sequential writes, retains data unpowered for years.
  - *Cons:* Slow random IOPS (~80–200), millisecond latency, fragile to physical shock, higher power/heat/noise.
- **SSD (NVMe):**
  - *Pros:* Microsecond latency (~20–100 µs), 100K–1M+ IOPS, multi-GB/s throughput (PCIe 4.0/5.0), shockproof, low idle power.
  - *Cons:* Higher cost per TB (~$60–$100+/TB), finite P/E write endurance, performance cliff when nearly full (high GC overhead), requires TRIM and power-loss protection (PLP) for enterprise metadata integrity.

## 8. Comparison Table
| Attribute | HDD (7,200 RPM SATA/SAS) | SATA SSD (AHCI) | NVMe SSD (PCIe 4.0/5.0) |
| :--- | :--- | :--- | :--- |
| **Media** | Magnetic spinning platters | NAND Flash | NAND Flash |
| **Random Read Latency** | ~8–12 ms | ~100–200 µs | ~20–80 µs |
| **Random 4K IOPS** | ~80–200 | ~50,000–95,000 | 500,000–1,500,000+ |
| **Seq. Throughput** | ~150–260 MB/s | ~550 MB/s (SATA cap) | 3,500–14,000 MB/s |
| **Command Queues** | 1 queue, 32 deep (NCQ) | 1 queue, 32 deep (AHCI) | Up to 64K queues, 64K deep |
| **OS I/O Scheduler** | `mq-deadline` / `BFQ` | `none` / `mq-deadline` | `none` |
| **Overwrite Mechanism** | In-place magnetic overwrite | Out-of-place via FTL | Out-of-place via FTL |

## 9. Real-World Usage
- **Cloud & Database Servers:** NVMe SSDs for OS, hot databases, and ephemeral scratch; HDDs for cold object storage backups (S3/Glacier tiers) and large archival NAS pools.
- **OS Stack Adaptation:** Linux uses `blk-mq` (multi-queue block layer) and `io_uring` (async ring buffers) specifically so CPU/software overhead doesn't bottleneck million-IOPS NVMe drives.
- **SLC Caching:** Consumer TLC/QLC SSDs run a portion of flash in fast 1-bit-per-cell **SLC mode** as a write buffer; sustained writes past the cache drop to native TLC/QLC speed.

## 10. Common Misconceptions
- **"You should defragment an SSD like an HDD."** -> **False!** Defragmenting an SSD wastes P/E write endurance for almost zero benefit (no seek time!). Instead, SSDs need periodic **`TRIM` (`fstrim`)**, not defragmentation.
- **"An SSD's LBA 100 always points to the exact same physical flash chip location."** -> False. Every overwrite remaps LBA 100 to a *new* physical page via the FTL.
- **"All SSDs use the same speed interface."** -> False. A SATA M.2 SSD is capped at ~550 MB/s with 1 AHCI queue, whereas a PCIe NVMe M.2 SSD reaches 7,000+ MB/s with massive queue parallelism.

## 11. Quick Revision
- **HDD:** Mechanical seek + rotational latency (~10 ms random I/O, ~100 IOPS), cheap per TB, in-place overwrites.
- **SSD:** NAND flash reads/writes **pages**, erases **blocks** -> requires **FTL** for out-of-place writes.
- **FTL duties:** LBA->PBA mapping, **Garbage Collection**, **Wear Leveling**, bad-block management.
- **Write Amplification:** Extra internal flash writes caused by GC copying valid pages; reduced by **TRIM** and **Over-Provisioning**.
- **NVMe vs. SATA:** NVMe runs directly over PCIe with 64K queues $\times$ 64K depth, eliminating AHCI's single-queue bottleneck.
- **1-Minute Spoken Interview Answer:** "HDDs store data on spinning magnetic platters, so random I/O is bottlenecked by millisecond mechanical seek and rotational latency—giving roughly 100 IOPS—though they remain unbeatable for cheap bulk capacity. SSDs use NAND flash with no moving parts, delivering microsecond latency and hundreds of thousands of IOPS. Because NAND flash can write in pages but must erase in much larger blocks, SSDs use a Flash Translation Layer to perform out-of-place writes, update an LBA-to-physical mapping table, and run background garbage collection and wear leveling. The OS helps by sending `TRIM` commands on file deletion to lower write amplification, and modern NVMe drives connect over PCIe with massive queue parallelism instead of SATA's single 32-deep queue."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why can't an SSD overwrite a single 4 KiB page in place like an HDD?</summary>

- **Concise Answer (2–5 sentences):** NAND flash memory can only program (write) bits from `1` to `0` at the page level (e.g., 4–16 KiB), whereas resetting cells back to `1` requires applying a high-voltage **erase** pulse across an entire **erase block** (hundreds of pages, several MiB). Therefore, the SSD's FTL writes updated data to a fresh erased page and remaps the logical address instead of overwriting in place.
- **Go Deeper:** Erasing a single page independently would disturb neighboring wordlines in the dense 3D NAND array.
- **Likely Follow-Up:** What happens to the old physical page? (It is marked *invalid/stale* and reclaimed later during Garbage Collection.)
- **Common Trap:** Saying SSDs are literally RAM (RAM is byte-addressable and volatile; NAND flash is block-erased and non-volatile).
</details>

<details>
<summary>2. [Basic] What does the Flash Translation Layer (FTL) do?</summary>

- **Concise Answer (2–5 sentences):** The FTL is firmware on the SSD controller that presents a standard block-device interface (LBAs) to the OS while hiding NAND flash quirks. It maintains an LBA-to-physical-page mapping table, performs out-of-place writes, runs **garbage collection** to reclaim stale pages, and executes **wear leveling** so all flash blocks age evenly.
- **Go Deeper:** High-performance SSDs cache the FTL mapping table in onboard DRAM (roughly 1 GB DRAM per 1 TB of flash); DRAM-less SSDs use Host Memory Buffer (HMB) over PCIe or suffer higher latency.
- **Likely Follow-Up:** What happens if power is lost before the FTL's DRAM mapping table is persisted? (Enterprise SSDs use supercapacitors—PLP—to flush the DRAM map to flash cleanly.)
- **Common Trap:** Thinking the OS kernel manages flash wear leveling directly (unless using raw MTD flash like UBIFS/JFFS2 on embedded boards).
</details>

<details>
<summary>3. [Intermediate] What is Write Amplification, and how do TRIM and Over-Provisioning reduce it?</summary>

- **Concise Answer (2–5 sentences):** Write amplification is the ratio of physical bytes written to NAND flash versus logical bytes written by the OS. It exceeds $1.0$ because Garbage Collection must copy valid pages out of partially stale blocks before erasing them. **`TRIM`** tells the SSD which pages are deleted so GC skips copying them, and **Over-Provisioning** reserves extra spare blocks so GC finds nearly-empty blocks with fewer valid pages to copy.
- **Go Deeper:** Keeping an SSD 95%+ full without over-provisioning causes write amplification to spike ($3\times$–$5\times+$), tanking write speeds and wearing out the flash faster.
- **Likely Follow-Up:** What is the difference between dynamic and static wear leveling? (Dynamic only rotates newly written blocks; static also periodically moves cold, unchanging data off low-wear blocks so they can be reused.)
- **Common Trap:** Confusing write amplification with journaling's $2\times$ write overhead (both exist, and they multiply together!).
</details>

<details>
<summary>4. [Intermediate] Why did NVMe replace SATA/AHCI for high-speed SSDs?</summary>

- **Concise Answer (2–5 sentences):** SATA/AHCI was designed for slow spinning HDDs: it caps bandwidth at ~600 MB/s and supports only **1 command queue with 32 entries**, forcing multi-core CPUs to contend on a single lock. NVMe runs directly over PCIe lanes and supports up to **64,000 queues with 64,000 commands per queue**, allowing each CPU core its own lockless submission/completion queue.
- **Go Deeper:** NVMe also halves the number of uncacheable MMIO register reads/writes per I/O compared to AHCI, slashing CPU overhead at 1M+ IOPS.
- **Likely Follow-Up:** Does NVMe still need NCQ? (No—NVMe's native multi-queue architecture supersedes SATA NCQ.)
- **Common Trap:** Thinking M.2 automatically means NVMe (M.2 is just a physical form factor that can carry either SATA or PCIe/NVMe!).
</details>

<details>
<summary>5. [Intermediate] Why is running a traditional HDD defragmenter on an SSD harmful?</summary>

- **Concise Answer (2–5 sentences):** Traditional defragmentation tries to make LBAs physically contiguous to eliminate HDD arm seeks—but SSDs have zero seek time, and the FTL already scatters LBAs across parallel NAND channels for speed. Moving gigabytes of data during defragmentation burns valuable P/E write cycles and increases write amplification for zero gain.
- **Go Deeper:** Windows "Optimize Drives" recognizes SSDs and runs `TRIM` (`retrim`) instead of physical defragmentation (except occasional metadata-extent consolidation if Volume Shadow Copy / NTFS hits extent limits).
- **Likely Follow-Up:** How often should `fstrim` run on Linux? (Weekly via `fstrim.timer` is standard on most distros.)
- **Common Trap:** Saying SSDs never suffer from filesystem-level fragmentation (extreme extent fragmentation can still increase CPU/metadata overhead, just not seek time).
</details>

<details>
<summary>6. [Intermediate] Compare SLC, MLC, TLC, and QLC NAND flash.</summary>

- **Concise Answer (2–5 sentences):** They differ in how many bits are stored per flash transistor cell: **SLC** (1 bit), **MLC** (2 bits), **TLC** (3 bits), and **QLC** (4 bits). Storing more bits per cell increases density and lowers cost per GB, but requires finer voltage-level sensing—reducing read/write speed and P/E endurance (from ~50K–100K cycles for SLC down to ~1K for TLC and ~100–500 for QLC).
- **Go Deeper:** Modern TLC/QLC drives use a dynamic **SLC write cache** to absorb bursty writes at high speed before folding data into dense TLC/QLC blocks in the background.
- **Likely Follow-Up:** Why do enterprise write-intensive SSDs use extra over-provisioning? (To absorb high DWPD—Drive Writes Per Day—endurance requirements.)
- **Common Trap:** Thinking QLC is faster than SLC because it holds 4x more bits per cell (it is actually *slower* due to 16 voltage states!).
</details>

<details>
<summary>7. [Advanced] Why does `fsync()` on a consumer SSD sometimes perform orders of magnitude worse than on an enterprise SSD?</summary>

- **Concise Answer (2–5 sentences):** `fsync()` forces the drive to flush its volatile DRAM write cache to non-volatile NAND flash (`FLUSH CACHE` / FUA). Enterprise SSDs have **Power-Loss Protection (PLP)** capacitors, allowing them to acknowledge `fsync()` immediately from battery-backed DRAM in microseconds. Consumer SSDs lack PLP, so they must physically program NAND flash pages synchronously on every `fsync()`, stalling the pipeline.
- **Go Deeper:** This is why PostgreSQL/etcd/database benchmarks show massive latency differences between consumer NVMe and enterprise NVMe under `fsync`-heavy workloads.
- **Likely Follow-Up:** How does `etcd` measure disk health? (By measuring `fdatasync` latency—if it exceeds ~10–25 ms, Raft heartbeats can miss!)
- **Common Trap:** Looking only at sequential MB/s on a spec sheet when choosing an SSD for a database.
</details>

<details>
<summary>8. [Basic] Why can an HDD still be the right choice over an SSD in 2026?</summary>

- **Concise Answer (2–5 sentences):** HDDs remain roughly $4\times$–$6\times$ cheaper per terabyte than SSDs at high capacities (16–24+ TB per drive), and their sequential read/write bandwidth (~250 MB/s) is plenty for backups, video archives, cold object storage, and large sequential data lakes.
- **Go Deeper:** In cloud object stores (like S3), hot metadata indexes sit on NVMe SSDs while bulk immutable object blobs sit on high-capacity HDDs.
- **Likely Follow-Up:** What happens to HDD endurance under heavy writes? (Unlike NAND flash, magnetic platters have effectively unlimited write endurance.)
- **Common Trap:** Claiming HDDs are completely obsolete in data centers.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A **10,000 RPM** HDD has an average seek time of **5 ms** and a transfer rate of **200 MB/s**. Estimate the time to read a random **8 KiB** block, and the resulting random IOPS.
- **Solution:**
  - Rotation time = $\frac{60\text{ s}}{10,000\text{ rev}} = 6\text{ ms}$.
  - Avg rotational latency = $\frac{6}{2} = 3\text{ ms}$.
  - Transfer time = $\frac{8\text{ KiB}}{200\text{ MB/s}} \approx 0.04\text{ ms}$.
  - Total time $\approx 5 + 3 + 0.04 = 8.04\text{ ms}$.
  - Random IOPS $\approx \frac{1,000\text{ ms}}{8.04\text{ ms}} \approx \mathbf{124\text{ IOPS}}$.

**Problem 2:** An SSD block contains **256 pages**. During garbage collection of a block that is **75% valid** (25% stale), how many pages must be copied, how many free pages are gained net, and what is the Write Amplification Factor (WAF) for that cycle?
- **Solution:**
  - Valid pages copied = $0.75 \times 256 = 192$ pages.
  - Net free pages gained = $256 - 192 = 64$ pages (the stale ones).
  - Total physical writes for 64 new host pages = $192\text{ (GC)} + 64\text{ (host)} = 256$ pages.
  - $\text{WAF} = \frac{256}{64} = \mathbf{4.0}$ (showing why GC on a nearly full disk is so expensive!).

## 14. Further Reading
- [OSTEP Chapter 44: Flash-based SSDs](https://pages.cs.wisc.edu/~remzi/OSTEP/file-ssd.pdf)
- [NVM Express Base Specification Overview](https://nvmexpress.org/developers/nvme-specification/)

---
**Navigation:** [Previous: RAID Levels](./06-raid-levels.md) | [Module Index](./README.md) | [Next: I/O, DMA, and Device Drivers](./08-io-dma-and-drivers.md)
