# RAID Levels

> **Summary:** **RAID (Redundant Array of Independent Disks)** combines multiple physical disks into one logical volume to improve **throughput/IOPS** (via striping), **fault tolerance** (via mirroring or parity), or both.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Disk Scheduling Algorithms](./05-disk-scheduling.md) |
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
**RAID** virtualizes multiple physical drives behind a single block device interface using three fundamental building blocks:
1. **Striping (RAID 0):** Splits consecutive data chunks across $N$ disks in parallel.
2. **Mirroring (RAID 1):** Writes identical copies of every block to $2$ (or more) disks.
3. **Parity (RAID 4, RAID 5, RAID 6):** Computes error-recovery blocks (via XOR or Galois-field arithmetic) so lost data can be mathematically reconstructed if 1 or 2 disks fail.
4. **Nested / Hybrid (RAID 10 = 1+0):** Stripes data across mirrored pairs.

## 2. Why It Exists
A single mechanical drive has limited capacity, bounded sequential throughput (~150–250 MB/s), low random IOPS (~100–200), and a single point of hardware failure. RAID solves these by:
- **Aggregating bandwidth and IOPS** across parallel spindles/channels.
- **Surviving disk failures** without downtime or data loss (high availability).
- **Presenting one large logical volume** to the OS and file system.

## 3. Intuition & Analogy
Imagine storing important notebooks across **4 desks**:
- **RAID 0 (Striping):** Put page 1 on Desk 1, page 2 on Desk 2, page 3 on Desk 3, page 4 on Desk 4. Four helpers can read pages simultaneously ($4\times$ speed!), but if Desk 2 catches fire, half your book is gone.
- **RAID 1 (Mirroring):** Keep an exact photocopy on a second desk. Twice the cost, instant backup if one desk burns.
- **RAID 5 (Distributed Parity):** Store 3 pages of numbers across 3 desks and their **sum** on the 4th desk (rotating which desk holds the sum for each row). If *any* single desk is destroyed, subtract the remaining 2 numbers from the sum to recover the missing page!

## 4. How It Works

```mermaid
flowchart TD
    subgraph RAID 0 Striping
        R0A["Disk 0: A1, A3"]
        R0B["Disk 1: A2, A4"]
    end
    subgraph RAID 1 Mirroring
        R1A["Disk 0: A1, A2"]
        R1B["Disk 1: A1, A2"]
    end
    subgraph RAID 5 Distributed Parity
        R5A["Disk 0: A1 | B1 | Cp"]
        R5B["Disk 1: A2 | Bp | C1"]
        R5C["Disk 2: Ap | B2 | C2"]
    end
    subgraph RAID 10 Mirror+Stripe
        R10A["Mirror Pair 1: D0, D1 (A1, A3)"]
        R10B["Mirror Pair 2: D2, D3 (A2, A4)"]
    end
```

### How XOR Parity Works (RAID 5)
- Given 3 data blocks $D_0, D_1, D_2$, parity is $P = D_0 \oplus D_1 \oplus D_2$.
- If $D_1$ fails, the controller reconstructs it as:
  $$D_1 = D_0 \oplus D_2 \oplus P$$
- **RAID 5** rotates $P$ across all $N$ disks so no single disk becomes a parity write bottleneck (unlike **RAID 4**, which puts all parity on one dedicated disk).
- **RAID 6** adds a **second independent parity block ($Q$)** using Reed-Solomon / Galois-field math, surviving **any 2 simultaneous disk failures**.

### The RAID 5 Small-Write Penalty
To update *one* small block $D_0 \to D_0'$ in a 4-disk RAID 5 stripe without reading the whole stripe:
1. Read old $D_0$ and old $P$ (**2 reads**).
2. Compute $P' = P \oplus D_0 \oplus D_0'$.
3. Write new $D_0'$ and new $P'$ (**2 writes**).
Total: **4 physical I/Os per 1 logical random write**!

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Stripe Unit (Chunk Size)** | Contiguous block size (e.g., 64 KiB) written to one disk before moving to the next disk in the stripe. |
| **Parity ($P, Q$)** | Redundant error-recovery blocks computed from data blocks to rebuild a failed drive. |
| **Small-Write Penalty** | The extra read-modify-write I/Os required for random small writes in parity RAID (4 I/Os in RAID 5, 6 I/Os in RAID 6). |
| **Write Hole** | Silent parity corruption if power fails after writing data $D'$ but before writing updated parity $P'$ (or vice versa). |
| **Rebuild / Resilvering** | Reconstructing all data onto a replacement drive after a disk failure by reading surviving drives. |
| **URE (Unrecoverable Read Error)** | A latent sector read failure during a RAID rebuild that can abort reconstruction of a degraded array. |

## 6. Worked Example / Numerical
Suppose you have **$N = 4$ disks**, each **4 TB**, with **100 MB/s** sequential read/write and **150 random IOPS** per disk:

| Metric | RAID 0 | RAID 1 (2 disks) | RAID 5 (4 disks) | RAID 6 (4 disks) | RAID 10 (4 disks) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Usable Capacity** | $4 \times 4 = 16\text{ TB}$ | $1 \times 4 = 4\text{ TB}$ | $(4-1)\times 4 = 12\text{ TB}$ | $(4-2)\times 4 = 8\text{ TB}$ | $(4/2)\times 4 = 8\text{ TB}$ |
| **Fault Tolerance** | 0 disks | 1 disk (per pair) | 1 disk | 2 disks | 1 disk per mirror pair (up to 2 total) |
| **Seq. Read** | $4\times = 400\text{ MB/s}$ | $2\times = 200\text{ MB/s}$ | $3\times = 300\text{ MB/s}$ | $2\times = 200\text{ MB/s}$ | $4\times = 400\text{ MB/s}$ |
| **Seq. Write** | $4\times = 400\text{ MB/s}$ | $1\times = 100\text{ MB/s}$ | $3\times = 300\text{ MB/s}$ | $2\times = 200\text{ MB/s}$ | $2\times = 200\text{ MB/s}$ |
| **Random Write IOPS** | $4 \times 150 = 600$ | $1 \times 150 = 150$ | $\frac{4 \times 150}{4} = 150$ | $\frac{4 \times 150}{6} = 100$ | $\frac{4 \times 150}{2} = 300$ |

## 7. Advantages, Disadvantages & Trade-Offs
- **RAID 0:** Max capacity ($100\%$) and speed, zero redundancy (failure probability increases $N\times$). Use only for scratch/ephemeral data.
- **RAID 1 / RAID 10:** Fast random writes ($2\times$ penalty vs $4\times$–$6\times$ in RAID 5/6) and super-fast rebuilds (simple copy, no parity math), at the cost of $50\%$ capacity overhead.
- **RAID 5:** Good capacity efficiency ($\frac{N-1}{N}$) and fast reads, but slow random writes ($4\times$ penalty) and risky rebuilds on huge multi-terabyte HDDs (a second drive failure or URE during a multi-day rebuild loses the entire array).
- **RAID 6:** Survives 2 drive failures (safe for large HDD arrays), at the cost of 2 parity drives and a $6\times$ random-write penalty.

## 8. Comparison Table
| Level | Min Disks | Usable Capacity | Max Failures Survived | Random Read | Random Write Penalty | Best Use Case |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **RAID 0** | 2 | $N$ | 0 | $N\times$ | $1\times$ (no penalty) | Temp scratch, swap, video cache |
| **RAID 1** | 2 | $1$ (or $N/2$) | $N-1$ (in 1-way mirror) | $2\times$ | $2\times$ | Boot volumes, small critical DBs |
| **RAID 4** | 3 | $N-1$ | 1 | $(N-1)\times$ | $4\times$ (parity disk bottleneck) | Mostly obsolete (NetApp WAFL variant) |
| **RAID 5** | 3 | $N-1$ | 1 | $N\times$ | $4\times$ | Read-heavy file/media servers (small drives) |
| **RAID 6** | 4 | $N-2$ | 2 | $N\times$ | $6\times$ | Large-capacity archival / NAS arrays |
| **RAID 10** | 4 | $N/2$ | 1 per pair (up to $N/2$) | $N\times$ | $2\times$ | High-IOPS OLTP databases |

## 9. Real-World Usage
- **OLTP Databases (PostgreSQL / MySQL):** Strongly prefer **RAID 10** (or cloud NVMe replication) to avoid RAID 5/6's $4\times$–$6\times$ small-write penalty.
- **Software RAID & CoW Pools (`mdadm`, ZFS RAID-Z / RAID-Z2):** Modern servers often favor software RAID or ZFS `RAID-Z1/Z2` (which eliminates the RAID 5 write hole via Copy-on-Write variable-width stripes and end-to-end checksums) over hardware RAID cards.
- **Enterprise SANs / NAS:** Use **RAID 6** for multi-terabyte SATA/SAS HDD pools where rebuild times can exceed 24 hours.

## 10. Common Misconceptions
- **"RAID is a backup."** -> **False!** RAID only protects against *hardware disk failure*. If you accidentally run `rm -rf /`, suffer ransomware, or hit a database bug, RAID faithfully mirrors or computes parity for the deletion/corruption across every disk instantly.
- **"RAID 5 always survives 1 failure safely on 20 TB HDDs."** -> Risky! Rebuilding a 20 TB array stresses all surviving drives for days; hitting a single Unrecoverable Read Error (URE) or second drive failure during rebuild destroys the array—which is why RAID 6 or RAID 10 is recommended for large HDDs.
- **"RAID 10 can survive any 2 disk failures."** -> False. RAID 10 survives 2 failures *only if they are in different mirror pairs*. If both disks in the *same* mirror pair fail, the whole striped array is lost.

## 11. Quick Revision
- **RAID 0:** Striping ($N$ capacity, $0$ redundancy).
- **RAID 1:** Mirroring ($50\%$ capacity, survives 1 failure, fast reads/rebuilds).
- **RAID 5:** Distributed single parity ($N-1$ capacity, survives 1 failure, **$4\times$ random write penalty**).
- **RAID 6:** Dual distributed parity ($N-2$ capacity, survives 2 failures, **$6\times$ random write penalty**).
- **RAID 10:** Stripe of mirrors ($N/2$ capacity, **$2\times$ write cost**, best for random-write DBs).
- **RAID $\neq$ Backup:** RAID protects availability/hardware; backups protect against deletion, corruption, and disasters.
- **1-Minute Spoken Interview Answer:** "RAID combines multiple disks for performance, redundancy, or both. RAID 0 stripes data for maximum speed and capacity with zero fault tolerance. RAID 1 mirrors data across pairs for redundancy. RAID 5 distributes single XOR parity across $N$ disks, giving $N-1$ usable capacity and surviving one failure, though small random writes pay a 4-I/O read-modify-write penalty. RAID 6 adds a second parity block to survive two simultaneous failures—crucial for large HDDs with long rebuilds. RAID 10 stripes across mirrored pairs, trading 50% capacity for fast rebuilds and only a 2x write cost, making it ideal for databases. Crucially, RAID is for hardware availability, never a substitute for backups."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is RAID not a backup?</summary>

- **Concise Answer (2–5 sentences):** RAID protects against physical *drive failure* by maintaining redundant copies or parity in real time. However, accidental deletions (`rm -rf`), software bugs, filesystem corruption, ransomware, or fire/theft affect all drives in the array simultaneously. A true backup requires an independent, offline/immutable copy separated in time and failure domain.
- **Go Deeper:** Snapshots (like ZFS/LVM) help with accidental deletions, while off-site backups (3-2-1 rule) protect against site disasters.
- **Likely Follow-Up:** What is the 3-2-1 backup rule? (3 copies, 2 different media types, 1 off-site/air-gapped.)
- **Common Trap:** Relying on RAID 1 or RAID 5 alone for production data safety.
</details>

<details>
<summary>2. [Basic] Compare RAID 0, RAID 1, RAID 5, and RAID 10.</summary>

- **Concise Answer (2–5 sentences):** RAID 0 stripes for speed ($100\%$ capacity, 0 redundancy). RAID 1 mirrors for redundancy ($50\%$ capacity, 1-disk tolerance). RAID 5 stripes with distributed parity ($N-1$ capacity, 1-disk tolerance, slow random writes). RAID 10 stripes across mirrors ($50\%$ capacity, fast random writes and rebuilds, tolerates 1 failure per pair).
- **Go Deeper:** Minimum disk counts: RAID 0 (2), RAID 1 (2), RAID 5 (3), RAID 6 (4), RAID 10 (4).
- **Likely Follow-Up:** Why did RAID 5 replace RAID 4? (RAID 4 puts all parity on one dedicated disk, creating a severe write bottleneck on that single drive.)
- **Common Trap:** Saying RAID 5 needs at least 4 disks (minimum is 3).
</details>

<details>
<summary>3. [Intermediate] Explain the RAID 5 "small-write penalty" (4 I/Os).</summary>

- **Concise Answer (2–5 sentences):** When updating a single block $D_0$ in a RAID 5 stripe, the controller cannot compute the new parity $P'$ without knowing the other blocks—or the delta. Using read-modify-write, it reads old $D_0$ and old $P$ (2 reads), computes $P' = P \oplus D_0 \oplus D_0'$, and writes new $D_0'$ and new $P'$ (2 writes)—totaling 4 disk I/Os for 1 logical write.
- **Go Deeper:** If you write a *full stripe* sequentially, no old reads are needed—the controller computes $P'$ directly from the new data blocks in RAM and writes $N$ blocks at full speed.
- **Likely Follow-Up:** What is the small-write penalty in RAID 6? (6 I/Os: read $D_0, P, Q$, then write $D_0', P', Q'$.)
- **Common Trap:** Thinking every write in RAID 5 reads *all* $N-1$ data disks (only needed if the stripe is very narrow, e.g., 3 disks, where reading $D_1$ is cheaper than reading $D_0 + P$).
</details>

<details>
<summary>4. [Intermediate] Why is RAID 5 discouraged for large-capacity HDD arrays in favor of RAID 6 or RAID 10?</summary>

- **Concise Answer (2–5 sentences):** Rebuilding a failed 16–20 TB HDD in RAID 5 requires reading every sector of every surviving drive, which can take 24–48+ hours under heavy I/O stress. During that window, the array has zero redundancy: either a second drive failing or hitting a single Unrecoverable Read Error (URE) on a surviving drive causes permanent data loss. RAID 6 (survives 2 failures) or RAID 10 (fast mirror copy, no parity math) mitigates this risk.
- **Go Deeper:** Consumer SATA drives are often rated at 1 URE per $10^{14}$ bits read (~12.5 TB), meaning a full 4-drive 16 TB rebuild has a significant statistical chance of encountering a bad sector.
- **Likely Follow-Up:** Does this apply equally to enterprise NVMe SSDs? (SSDs rebuild much faster—minutes instead of days—reducing the vulnerability window, though RAID 6/10 is still preferred for critical data.)
- **Common Trap:** Thinking RAID 5 rebuild time is negligible regardless of drive size.
</details>

<details>
<summary>5. [Intermediate] What is the "RAID 5 write hole," and how is it prevented?</summary>

- **Concise Answer (2–5 sentences):** In hardware/mdadm RAID 5, updating data $D$ and parity $P$ requires two separate disk writes. If power fails after $D'$ is written but before $P'$ is written, the stripe's parity is now out of sync with its data—silently corrupting reconstruction if a disk later fails. It is prevented using battery-backed write-back cache (BBU), write-intent bitmaps/journals, or Copy-on-Write RAID like ZFS RAID-Z.
- **Go Deeper:** ZFS RAID-Z never overwrites a live stripe in place; it writes a brand-new full stripe to free space and atomically updates the tree pointer, eliminating the write hole completely.
- **Likely Follow-Up:** Why don't hardware RAID controllers just make $D'$ and $P'$ atomic? (Individual disks have no cross-device atomic multi-disk commit primitive.)
- **Common Trap:** Confusing the write hole with the small-write penalty.
</details>

<details>
<summary>6. [Intermediate] Why do OLTP databases prefer RAID 10 over RAID 5 or RAID 6?</summary>

- **Concise Answer (2–5 sentences):** OLTP databases perform heavy small random writes (8 KiB/16 KiB page flushes and WAL writes). RAID 10 incurs only a $2\times$ write penalty (writing to both disks in a mirror pair) vs. $4\times$ in RAID 5 and $6\times$ in RAID 6, delivering double to triple the random write IOPS and much faster, lower-impact rebuilds.
- **Go Deeper:** Also, during a degraded-mode rebuild, RAID 5 must read all $N-1$ disks to serve a read to the missing disk, hammering database latency, whereas RAID 10 simply reads from the surviving mirror twin.
- **Likely Follow-Up:** When is RAID 5/6 acceptable for a database? (Read-mostly analytics/data-warehousing or archival tiers.)
- **Common Trap:** Assuming RAID 5's $N-1$ capacity advantage outweighs its $4\times$ write latency in write-heavy workloads.
</details>

<details>
<summary>7. [Advanced] In a 6-disk RAID 10 array, what is the best-case and worst-case number of disk failures it can survive?</summary>

- **Concise Answer (2–5 sentences):** A 6-disk RAID 10 array consists of 3 mirrored pairs striped together. **Worst case:** if **2 disks in the same mirror pair** fail, the array fails immediately (tolerates only 1 failure in that pair). **Best case:** it can survive **3 simultaneous failures** as long as each failure occurs in a different mirror pair.
- **Go Deeper:** Compare RAID 1+0 (stripe of mirrors) vs. RAID 0+1 (mirror of stripes): in RAID 0+1, losing 1 disk in Stripe A invalidates the whole Stripe A, so losing *any* disk in Stripe B destroys the array—making RAID 1+0 strictly more fault-tolerant!
- **Likely Follow-Up:** Why is RAID 1+0 always preferred over RAID 0+1? (Higher multi-disk failure tolerance and faster rebuilds—only 1 disk needs copying, not an entire stripe.)
- **Common Trap:** Saying RAID 10 always survives 2 disk failures.
</details>

<details>
<summary>8. [Basic] What is the difference between Hardware RAID and Software RAID (`mdadm`, ZFS)?</summary>

- **Concise Answer (2–5 sentences):** Hardware RAID uses a dedicated PCIe controller card with its own CPU and battery-backed cache to present a virtual disk to the OS. Software RAID (`mdadm`, ZFS, Storage Spaces) runs on the host CPU using standard HBAs. Software RAID is cheaper, avoids proprietary controller lock-in (if the card dies, any Linux box can mount `mdadm`/ZFS), and integrates with end-to-end checksums in ZFS/Btrfs.
- **Go Deeper:** Modern multi-core CPUs compute XOR/Reed-Solomon parity in SIMD registers (`AVX2`/`AVX-512`) faster than mid-range hardware RAID ASICs.
- **Likely Follow-Up:** What is "fake RAID" (BIOS/motherboard RAID)? (Driver-assisted software RAID tied to motherboard firmware—usually worse than pure OS software RAID like `mdadm`.)
- **Common Trap:** Assuming hardware RAID is always faster than modern software RAID.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You have **6 drives of 8 TB each**. Calculate the usable capacity and maximum number of guaranteed surviving disk failures for **RAID 0**, **RAID 5**, **RAID 6**, and **RAID 10**.
- **Solution:**
  - **RAID 0:** $6 \times 8 = 48\text{ TB}$ usable; **0** guaranteed failures.
  - **RAID 5:** $(6 - 1) \times 8 = 40\text{ TB}$ usable; **1** guaranteed failure.
  - **RAID 6:** $(6 - 2) \times 8 = 32\text{ TB}$ usable; **2** guaranteed failures.
  - **RAID 10:** $(6 / 2) \times 8 = 24\text{ TB}$ usable; **1** guaranteed failure (up to 3 if in separate pairs).

**Problem 2:** Three 4-byte data blocks in a RAID 5 stripe are `D0 = 0x1A`, `D1 = 0x2F`, `D2 = 0x45`. Compute parity `P`, and show how `D1` is recovered if Disk 1 fails.
- **Solution:**
  - $P = \text{0x1A} \oplus \text{0x2F} \oplus \text{0x45}$:
    - `0x1A` = `0001 1010`
    - `0x2F` = `0010 1111` -> `0x1A ^ 0x2F` = `0011 0101` (`0x35`)
    - `0x45` = `0100 0101` -> `0x35 ^ 0x45` = `0111 0000` (`0x70`)
  - So $P = \text{0x70}$.
  - Recover $D_1 = D_0 \oplus D_2 \oplus P = \text{0x1A} \oplus \text{0x45} \oplus \text{0x70} = \text{0x5F} \oplus \text{0x70} = \text{0x2F}$ (exact match!).

## 14. Further Reading
- [OSTEP Chapter 38: Redundant Arrays of Inexpensive Disks (RAIDs)](https://pages.cs.wisc.edu/~remzi/OSTEP/file-raid.pdf)
- [Linux `mdadm` / Software RAID Wiki](https://raid.wiki.kernel.org/index.php/Linux_Raid)

---
**Navigation:** [Previous: Disk Scheduling Algorithms](./05-disk-scheduling.md) | [Module Index](./README.md) | [Next: SSD vs. HDD](./07-ssd-vs-hdd.md)
