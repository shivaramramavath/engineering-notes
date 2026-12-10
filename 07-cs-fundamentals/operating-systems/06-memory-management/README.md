# Module 06: Memory Management (`06-memory-management/`)

> **Scope:** Address binding & MMU, contiguous allocation & fragmentation, paging & page tables, multilevel/hashed/inverted page tables, TLB & EAT numericals, segmentation, virtual memory & demand paging, page replacement (FIFO, LRU, Optimal, Clock), Belady's anomaly, thrashing & working set, Copy-on-Write & `mmap`, and stack vs. heap allocators.

---

## Contents

| # | Topic | Level | Interview Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | [Address Binding & MMU](./00-address-binding-and-mmu.md) | Beginner | Editorial judgement: Core | Complete |
| 01 | [Contiguous Allocation & Fragmentation](./01-contiguous-allocation-and-fragmentation.md) | Beginner | Editorial judgement: Core | Complete |
| 02 | [Paging & Page Tables](./02-paging-and-page-tables.md) | Intermediate | Editorial judgement: Core | Complete |
| 03 | [Multilevel, Hashed & Inverted Page Tables](./03-multilevel-hashed-and-inverted-page-tables.md) | Intermediate | Editorial judgement: Common | Complete |
| 04 | [TLB & Effective Access Time](./04-tlb-and-effective-access-time.md) | Intermediate | Editorial judgement: Core | Complete |
| 05 | [Segmentation](./05-segmentation.md) | Intermediate | Editorial judgement: Common | Complete |
| 06 | [Virtual Memory & Demand Paging](./06-virtual-memory-and-demand-paging.md) | Intermediate | Editorial judgement: Core | Complete |
| 07 | [Page Replacement (FIFO, LRU, Optimal, Clock)](./07-page-replacement.md) | Intermediate | Editorial judgement: Core | Complete |
| 08 | [Belady's Anomaly](./08-beladys-anomaly.md) | Intermediate | Editorial judgement: Common | Complete |
| 09 | [Thrashing & Working Set](./09-thrashing-and-working-set.md) | Intermediate | Editorial judgement: Core | Complete |
| 10 | [Copy-on-Write & `mmap`](./10-copy-on-write-and-mmap.md) | Intermediate | Editorial judgement: Core | Complete |
| 11 | [Stack vs. Heap & Allocators](./11-stack-vs-heap-and-allocators.md) | Intermediate | Editorial judgement: Core | Complete |

---

## Learning Outcomes
- Distinguish logical (virtual) vs. physical addresses, compile/load/execution-time binding, and the role of the **MMU**.
- Explain internal vs. external fragmentation and compare First Fit, Best Fit, and Worst Fit allocation strategies.
- Compute page numbers, offsets, page-table sizes, multilevel splits, and inverted page table sizes for 32-bit and 64-bit architectures.
- Calculate **Effective Access Time (EAT)** for both TLB hit/miss scenarios and demand-paging page-fault rates.
- Understand that a **page fault is NOT an error**—it is a normal hardware-trap/OS-service mechanism for demand paging and Copy-on-Write.
- Trace **FIFO, LRU, Optimal, and Clock** page replacement algorithms step-by-step and explain **Belady's anomaly** and **thrashing**.
- Explain how **Copy-on-Write (CoW)** makes `fork()` fast, how `mmap` maps files/devices into virtual memory, and how user-space allocators (`malloc`/`free`) manage the heap.

## Prerequisites
- [Module 00: Foundations](../00-foundations/README.md)
- [Module 01: Processes](../01-processes/README.md)

## Next Module
- [Module 07: Storage & File Systems](../07-storage-and-file-systems/README.md)
