# Inodes, ext4, FAT, and NTFS

> **Summary:** An **inode** is the on-disk metadata structure representing a file in POSIX systems, while **ext4**, **FAT**, and **NTFS** represent three distinct file system architectures differing in allocation, journaling, scalability, and feature sets.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Free Space Management](./02-free-space-management.md) |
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
An **inode** (index node) is a fixed-size on-disk record (typically 128 B or 256 B in ext4) that stores all metadata for a file or directory—ownership (`uid`/`gid`), permissions (`mode`), size, timestamps (`atime`/`mtime`/`ctime`), link count (`nlink`), and pointers/extents to data blocks—**except the file's name**. Real-world file systems organize these structures differently:
- **ext4 (Fourth Extended File System):** Linux's default general-purpose journaling file system using block groups, inodes, and extent trees.
- **FAT (FAT12/FAT16/FAT32/exFAT):** A lightweight, non-journaled cluster-table file system originally from DOS, universal across removable media.
- **NTFS (New Technology File System):** Windows's enterprise journaling file system centered around a **Master File Table (MFT)** where even file system metadata is stored as files.

## 2. Why It Exists
Different eras and workloads demanded different trade-offs:
- **FAT** prioritized tiny code footprint and simplicity for floppy disks and embedded/removable devices.
- **ext4** evolved from ext2/ext3 to support massive volumes (up to 1 EiB), fast crash recovery (journaling), and minimal fragmentation (extents + delayed allocation) on Linux.
- **NTFS** was engineered for Windows NT servers needing ACLs, journaling, compression, encryption (EFS), and B-tree directories for millions of files.

## 3. Intuition & Analogy
Think of three ways to run a **warehouse**:
- **FAT:** A single giant ledger at the front desk listing every bin's "next bin" pointer. Simple, anyone can read it, but no locks, no security badges, and no undo log if the power fails mid-update.
- **ext4:** A warehouse divided into numbered **zones (block groups)**. Every item has a fixed **manifest card (inode)** in its zone's filing cabinet, and large shipments are listed as **aisle ranges (extents)** with a **crash log (journal)** at the entrance.
- **NTFS:** Everything in the warehouse—including the warehouse map and the manifest cabinet itself—is just another **record in a Master File Table (MFT)**, where tiny items can even be tucked directly inside their manifest card!

## 4. How It Works

```mermaid
flowchart TD
    subgraph ext4 Layout
        SB["Superblock"] --> BG0["Block Group 0: Group Desc | Block Bitmap | Inode Bitmap | Inode Table | Data"]
        BG0 --> BG1["Block Group 1: ..."]
    end
    subgraph NTFS Layout
        VBR["Volume Boot Record"] --> MFT["Master File Table (MFT): $MFT, $LogFile, $Bitmap, File Records (1 KiB each)"]
        MFT --> Small["Tiny File: Resident inside MFT record"]
        MFT --> Large["Large File: Non-resident Extent Runs"]
    end
```

### Inside an ext4 Inode (256 bytes)
1. **Metadata fields:** File type & permissions (`i_mode`), owner/group (`i_uid`, `i_gid`), size (`i_size`), link count (`i_links_count`), timestamps (`atime`, `mtime`, `ctime`, `crtime`).
2. **Block/Extent mapping (`i_block`, 60 bytes):** Stores either 4 extent descriptors directly inside the inode (covering up to $4 \times 128\text{ MiB} = 512\text{ MiB}$ if contiguous) or the root of an extent B+ tree for larger/fragmented files.

### FAT vs. NTFS Internals
- **FAT32:** Directory entries (32 bytes each) store the filename, attributes, size, and **starting cluster number** directly—there are no separate inodes. The File Allocation Table maps `cluster -> next_cluster` or `EOF`.
- **NTFS:** Every file has a 1 KiB **MFT record** containing attributes (`$STANDARD_INFORMATION`, `$FILE_NAME`, `$DATA`). If a file is small enough (~700 B), `$DATA` is **resident** right inside the MFT record (zero extra disk seeks!). Larger files store non-resident **data runs** (extents). Directories use B-trees (`$INDEX_ROOT` / `$INDEX_ALLOCATION`) for fast filename lookup.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Inode** | On-disk metadata structure identifying a file by number rather than name. |
| **Superblock** | Master header of an ext-family filesystem storing block size, total blocks/inodes, mount count, and state flags. |
| **MFT (Master File Table)** | NTFS's central relational-like table of 1 KiB records representing every file and metadata file on the volume. |
| **Resident Data** | An NTFS optimization storing very small files directly inside their MFT record without allocating external clusters. |
| **HTree** | ext3/ext4's hashed B-tree directory index enabling $O(\log N)$ filename lookup in huge directories. |
| **exFAT** | Extended FAT removing FAT32's 4 GiB file-size limit and 32 GiB/2 TiB practical constraints for large flash media. |

## 6. Worked Example / Numerical
**1. Running Out of Inodes (`ENOSPC` with free disk space):**
Suppose you format a **10 GiB** ext4 partition with **1 inode per 16 KiB** (typical default):
- Total inodes created at `mkfs.ext4` time = $\frac{10 \times 2^{30}}{16 \times 2^{10}} = 655,360\text{ inodes}$.
- Suppose an application writes `655,360` tiny **1 KiB** files:
  - Disk space used (with 4 KiB blocks) = $655,360 \times 4\text{ KiB} = 2.5\text{ GiB}$ (**25% full**!).
  - Inodes used = $655,360 / 655,360$ (**100% full**!).
- The next `touch newfile.txt` fails with `No space left on device` (`ENOSPC`) even though `df -h` shows **7.5 GiB free**! (`df -i` reveals `IUse% = 100%`.)

**2. FAT32 4 GiB File Limit:**
- FAT32 directory entries store file size as a **32-bit unsigned integer**.
- Maximum representable byte size = $2^{32} - 1 = 4,294,967,295\text{ B} = 4\text{ GiB} - 1\text{ B}$.
- Trying to copy a 4.5 GiB `.iso` file onto a FAT32 USB drive fails immediately, even if the drive has 50 GiB free.

## 7. Advantages, Disadvantages & Trade-Offs
- **ext4:** Mature, rock-solid POSIX semantics, fast `fsck`, extents, and HTree directories; **trade-off:** fixed inode count at `mkfs` time (unlike XFS/Btrfs which allocate inodes dynamically) and lacks built-in checksums on data/snapshots (unlike ZFS/Btrfs).
- **FAT32 / exFAT:** Zero-hassle cross-OS compatibility (Windows, macOS, Linux, cameras, consoles); **trade-off:** no POSIX permissions, no journaling (prone to corruption on unsafe removal), and severe fragmentation without defragmentation.
- **NTFS:** Rich features (fine-grained ACLs, journaling via `$LogFile`, resident small files, compression, sparse files, B-tree directories); **trade-off:** complex on-disk format, historically slower/limited support outside Windows (though Linux kernel 5.15+ includes `ntfs3`).

## 8. Comparison Table
| Feature | FAT32 | exFAT | ext4 | NTFS |
| :--- | :--- | :--- | :--- | :--- |
| **Metadata Structure** | Directory entry + FAT | Directory entry + FAT | Fixed Inode Table + Extents | Master File Table (MFT) |
| **Max File Size** | $4\text{ GiB} - 1\text{ B}$ | 16 EiB (theoretical) | 16 TiB (with 4 KiB blocks) | 16 TiB+ (up to 8 PiB on Win10+) |
| **Max Volume Size** | 2 TiB (512 B sectors) | 128 PiB | 1 EiB | 8 PiB |
| **Journaling** | No | No (optional TexFAT) | Yes (`jbd2`) | Yes (`$LogFile` metadata) |
| **Permissions / ACLs** | None | None | POSIX `rwx` + POSIX ACLs | Rich Windows ACLs |
| **Directory Lookup** | Linear scan | Linear scan | Hashed B-tree (`HTree`) | B-tree (`$INDEX`) |
| **Small-File Optimization** | None | None | Inline data (optional) | Resident `$DATA` in MFT |

## 9. Real-World Usage
- **Linux Servers & Root Partitions:** `ext4` remains the default on Debian, Ubuntu, and many cloud VM images due to predictable performance and low memory overhead.
- **USB Drives & SD Cards:** `FAT32` (for UEFI `/boot/efi` partitions and legacy devices) and `exFAT` (for >4 GiB media files on SDXC cards).
- **Windows System Drives:** `NTFS` powers Windows boot and data volumes, leveraging `$LogFile` journaling, ACLs, and Volume Shadow Copy (VSS).

## 10. Common Misconceptions
- **"FAT has inodes."** -> False. FAT stores file metadata (start cluster, size, timestamps) directly inside the parent directory entry; there is no separate inode number.
- **"ext4 can create unlimited files as long as disk space remains."** -> False. Inode tables in ext4 are pre-allocated at format time (`mkfs.ext4`), so millions of tiny files can exhaust inodes before disk blocks run out.
- **"NTFS does not fragment."** -> False. NTFS allocates contiguous runs when possible, but heavy random writes or nearly full disks still fragment files into many non-resident runs.

## 11. Quick Revision
- **Inode:** Stores permissions, owner, size, timestamps, `nlink`, and block/extent pointers—**never** the filename.
- **ext4:** Block groups + fixed inode table + extent B+ trees + `HTree` directories + `jbd2` journal.
- **FAT32:** Simple cluster chain in a global FAT; no journaling, no permissions, **4 GiB - 1 B** max file size.
- **exFAT:** Lifts FAT32's 4 GiB limit for flash storage while keeping simplicity.
- **NTFS:** Everything is a file in the **MFT**; supports resident tiny files, B-tree directories, ACLs, and `$LogFile` metadata journaling.
- **`df -i` vs `df -h`:** Always check inode exhaustion (`df -i`) when `ENOSPC` occurs with free space remaining.
- **1-Minute Spoken Interview Answer:** "An inode is the POSIX metadata record for a file—storing permissions, ownership, size, timestamps, link count, and block or extent pointers, while directory entries map filenames to inode numbers. Comparing real file systems: FAT32 is a simple, non-journaled cluster table with universal compatibility but no permissions and a 4 GiB minus 1 byte file limit. Linux ext4 uses block groups, fixed inode tables, extent trees, and a `jbd2` journal for crash safety and 1 EiB scalability. Windows NTFS centers around a Master File Table where every file—even metadata—is a 1 KiB record, allowing tiny files to live directly inside the MFT while supporting ACLs, B-tree directories, and metadata journaling."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What information is stored in an inode, and what is NOT stored in it?</summary>

- **Concise Answer (2–5 sentences):** An inode stores file type, permissions (`rwx`/mode), owner UID and group GID, file size, timestamps (`atime`, `mtime`, `ctime`), hard-link count, and pointers/extents to data blocks. It does **not** store the file's name or its path; those live in directory entries.
- **Go Deeper:** Because the inode doesn't store the name, two directory entries can point to the same inode number (hard links) with equal status.
- **Likely Follow-Up:** What are `atime`, `mtime`, and `ctime`? (`atime` = last data access, `mtime` = last data modification, `ctime` = last inode metadata/status change.)
- **Common Trap:** Saying `ctime` stands for "creation time" in POSIX (it is *change* time of inode metadata; creation/birth time is `crtime`/`btime`).
</details>

<details>
<summary>2. [Basic] Why can't you copy a 5 GiB file onto a FAT32-formatted 64 GiB USB drive?</summary>

- **Concise Answer (2–5 sentences):** FAT32 stores each file's byte size as an unsigned 32-bit integer inside its 32-byte directory entry, which caps the maximum single file size at $2^{32} - 1$ bytes (4 GiB minus 1 byte). Even with 64 GiB of free space, any file $\ge 4\text{ GiB}$ cannot be represented.
- **Go Deeper:** Reformatting the USB drive to **exFAT** (64-bit file size field), **NTFS**, or **ext4** solves this immediately.
- **Likely Follow-Up:** Why do UEFI firmware partitions still require FAT32? (UEFI specification mandates FAT12/16/32 so firmware drivers stay tiny and license-free.)
- **Common Trap:** Blaming the USB drive's cluster size rather than the 32-bit file size field in the FAT32 directory entry.
</details>

<details>
<summary>3. [Intermediate] How can a Linux server report "No space left on device" (`ENOSPC`) when `df -h` shows 40% free disk space?</summary>

- **Concise Answer (2–5 sentences):** In ext4, the total number of inodes is fixed when the filesystem is formatted. If a workload creates millions of tiny or empty files (e.g., session files, mail queues, or cache entries), all available inodes can be exhausted (`df -i` shows 100%) even though plenty of data blocks remain free.
- **Go Deeper:** A second cause of `ENOSPC` with apparent free space is unlinked-but-open files (deleted while held open by a daemon), though in that case `df -h` shows 100% used while `du` shows less.
- **Likely Follow-Up:** How do XFS and Btrfs avoid running out of inodes? (They allocate inode chunks dynamically from free disk space as needed.)
- **Common Trap:** Only checking `df -h` and assuming disk blocks are the only finite resource.
</details>

<details>
<summary>4. [Intermediate] What is NTFS's "resident file" optimization, and why is it fast?</summary>

- **Concise Answer (2–5 sentences):** In NTFS, each file has a 1 KiB Master File Table (MFT) record. If a file is very small (roughly $\le 700$ bytes), NTFS stores its `$DATA` attribute directly inside the MFT record instead of allocating a separate 4 KiB cluster. Reading the file requires zero extra disk seeks beyond reading the MFT entry, and zero cluster internal fragmentation occurs.
- **Go Deeper:** If the file later grows past the MFT record's capacity, NTFS automatically converts `$DATA` to a non-resident attribute pointing to external cluster runs.
- **Likely Follow-Up:** Does ext4 have an equivalent? (Yes, ext4 supports the optional `inline_data` feature, storing up to ~60–156 bytes inside the inode, though it is not always enabled by default.)
- **Common Trap:** Thinking MFT records only hold pointers and never actual file bytes.
</details>

<details>
<summary>5. [Intermediate] Why are directory lookups in ext4 fast even with 100,000 files in one directory?</summary>

- **Concise Answer (2–5 sentences):** Classic ext2 stored directory entries in an unsorted linked list, making lookups $O(N)$ linear scans. Ext4 uses **HTree** (`dir_index`), a specialized constant-depth B-tree keyed by a hash of the filename, reducing lookups to $O(\log N)$—typically 2–3 block reads even for millions of entries.
- **Go Deeper:** NTFS similarly uses B-trees (`$INDEX_ROOT` and `$INDEX_ALLOCATION`) sorted lexicographically by filename.
- **Likely Follow-Up:** What happens to `ls` output order with HTree? (`readdir()` returns entries in hash order rather than creation order unless sorted by `ls`.)
- **Common Trap:** Assuming all directories are always scanned linearly.
</details>

<details>
<summary>6. [Intermediate] What happens when you move a file (`mv`) within the same ext4 partition vs. across two different partitions?</summary>

- **Concise Answer (2–5 sentences):** Within the same partition, `mv` calls `rename()`, which simply moves the directory entry `(filename, inode#)` from the source directory to the destination directory without touching the inode's data blocks—completing in $O(1)$ time. Across two different partitions (e.g., ext4 to another ext4 or FAT32), inode numbers are independent, so `mv` must copy all data blocks, create a new inode on the target, and unlink the source.
- **Go Deeper:** On NTFS or ext4, moving a 50 GiB file within the same volume is instantaneous, whereas moving it across mount points takes minutes.
- **Likely Follow-Up:** Does `rename()` within the same partition preserve the inode number? (Yes!)
- **Common Trap:** Thinking `mv` copies and deletes data even within the same filesystem.
</details>

<details>
<summary>7. [Advanced] Why does ext4 keep backup copies of the Superblock in multiple block groups?</summary>

- **Concise Answer (2–5 sentences):** The Superblock holds critical filesystem parameters (block size, block count, inode count, journal inode); if block group 0's primary superblock is corrupted by a bad sector or errant write, the volume cannot be mounted. Storing sparse backup copies across selected block groups (powers of 3, 5, and 7) allows `fsck.ext4 -b <backup>` to recover the entire filesystem.
- **Go Deeper:** Using `sparse_super` avoids wasting space by placing backups only in powers-of-3/5/7 block groups rather than every single group.
- **Likely Follow-Up:** How does NTFS protect its MFT against corruption? (NTFS maintains `$MFTMirr`, a mirror of the first four critical MFT records.)
- **Common Trap:** Thinking the primary superblock is the only copy on disk.
</details>

<details>
<summary>8. [Basic] What is the difference between `ext2`, `ext3`, and `ext4`?</summary>

- **Concise Answer (2–5 sentences):** `ext2` is a classic non-journaled Linux filesystem using indirect block pointers. `ext3` added **journaling** on top of `ext2` (backward/forward compatible) to eliminate lengthy `fsck` scans after crashes. `ext4` replaced indirect block maps with **extents**, added **delayed allocation**, **multiblock allocation**, larger volume/file limits (1 EiB / 16 TiB), and nanosecond timestamps.
- **Go Deeper:** `ext4` also introduced journal checksums so corrupted journal transactions don't get replayed during recovery.
- **Likely Follow-Up:** Which one should you use on an SD card if you want minimal writes? (Historically `ext2` or `ext4` with journaling disabled, though modern wear-leveled SSDs handle `ext4` journaling easily.)
- **Common Trap:** Thinking `ext4` is a copy-on-write filesystem like ZFS or Btrfs (it is an in-place update + journal filesystem).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** An ext4 filesystem has a **4 KiB block size** and is formatted with **16 GiB** capacity and an inode ratio of **1 inode per 16 KiB**. What is the maximum number of empty files that can be created?
- **Solution:**
  - Total capacity = $16\text{ GiB} = 16 \times 1,024 \times 1,024\text{ KiB} = 16,777,216\text{ KiB}$.
  - Total inodes = $\frac{16,777,216\text{ KiB}}{16\text{ KiB/inode}} = 1,048,576\text{ inodes}$.
  - Accounting for reserved root/lost+found/journal inodes (~11 inodes), roughly **$1,048,565$** empty files can be created.

**Problem 2:** You have a **64 GiB** SD card formatted as **FAT32** with **32 KiB clusters**. You want to store a **3.8 GiB** video and a **4.2 GiB** VM image. Which succeeds and why?
- **Solution:** The **3.8 GiB** video succeeds ($3.8\text{ GiB} < 4\text{ GiB} - 1\text{ B}$). The **4.2 GiB** VM image fails because FAT32's 32-bit unsigned file-size field caps any single file at $4\text{ GiB} - 1\text{ B}$.

## 14. Further Reading
- [Linux Kernel Ext4 On-Disk Format Documentation](https://docs.kernel.org/filesystems/ext4/ondisk/index.html)
- [OSTEP Chapter 40: File System Implementation](https://pages.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf)
- [Microsoft Learn: NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview)

---
**Navigation:** [Previous: Free Space Management](./02-free-space-management.md) | [Module Index](./README.md) | [Next: Journaling](./04-journaling.md)
