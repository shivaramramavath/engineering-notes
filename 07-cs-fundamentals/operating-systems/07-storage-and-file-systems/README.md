# Module 07: Storage and File Systems (`07-storage-and-file-systems/`)

> **Scope:** File and directory abstractions, allocation methods (contiguous, linked/FAT, indexed, extents), free space management, inodes & real-world file systems (ext4, FAT, NTFS), journaling & crash consistency, disk scheduling numericals (FCFS, SSTF, SCAN, C-SCAN, LOOK), RAID levels, SSD vs. HDD & FTL internals, I/O & DMA, and the OS page cache.

## Contents
| # | Note | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [Files and Directories](./00-files-and-directories.md) | File/directory abstractions, VFS, open file tables, hard vs. symbolic links | Complete |
| 01 | [File Allocation Methods](./01-allocation-methods.md) | Contiguous, linked, FAT, multi-level indexed, extent trees, sparse files | Complete |
| 02 | [Free Space Management](./02-free-space-management.md) | Bitmaps, linked free lists, grouping, counting/B+ trees, block groups, TRIM | Complete |
| 03 | [Inodes, ext4, FAT, and NTFS](./03-inodes-and-ext4-fat-ntfs.md) | Inode layout, superblocks, MFT resident files, HTree, inode exhaustion | Complete |
| 04 | [File System Journaling](./04-journaling.md) | WAL in file systems, `data=journal`/`ordered`/`writeback`, barriers, CoW | Complete |
| 05 | [Disk Scheduling Algorithms](./05-disk-scheduling.md) | FCFS, SSTF, SCAN, C-SCAN, LOOK numericals, `blk-mq`/`mq-deadline`, NCQ | Complete |
| 06 | [RAID Levels](./06-raid-levels.md) | RAID 0/1/5/6/10, XOR parity, small-write penalty, write hole, URE rebuilds | Complete |
| 07 | [SSD vs. HDD](./07-ssd-vs-hdd.md) | Mechanical seek/rotation vs. NAND flash, FTL, GC, wear leveling, NVMe | Complete |
| 08 | [I/O, DMA, and Device Drivers](./08-io-dma-and-drivers.md) | MMIO, PIO vs. DMA, scatter-gather, interrupts vs. polling, IOMMU | Complete |
| 09 | [Page Cache and Buffering](./09-page-cache-and-buffering.md) | Unified page cache, write-back, `fsync`/`fdatasync`, `O_DIRECT`, `sendfile` | Complete |

## Learning Outcomes
- Trace how `open()`, `read()`, `write()`, `fork()`, and `unlink()` interact with VFS, directory entries, inodes, and open file tables.
- Calculate maximum file sizes for multi-level indexed inodes and contrast contiguous, FAT, indexed, and extent-based allocation.
- Explain how journaling (`data=ordered` vs. `data=journal`) prevents structural corruption on crash and why `fsync()` is still required.
- Solve disk-scheduling head-movement numericals for **FCFS, SSTF, SCAN, C-SCAN, and LOOK** and explain why SSDs use `none`/`mq-deadline`.
- Evaluate **RAID 0/1/5/6/10** trade-offs (capacity, small-write penalty, rebuild risk) and explain SSD **FTL, garbage collection, and write amplification**.
- Distinguish **PIO vs. DMA**, **interrupts vs. polling**, and **buffered I/O vs. `O_DIRECT` vs. `sendfile()`**.

## Prerequisites
- [Module 00: Foundations](../00-foundations/README.md)
- [Module 06: Memory Management](../06-memory-management/README.md)

---
**Next Module:** [Module 08: Protection and Security](../08-protection-and-security/README.md)
