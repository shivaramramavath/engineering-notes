# Computer Organization and Architecture (COA)

> **Scope:** Complete hardware-level computer organization and architecture from binary representation, digital logic, CPU datapaths, and ISA design to pipelining, cache hierarchies, MMU/TLB virtual memory, DMA I/O, performance laws, and multicore cache coherence.

---

## Module Contents

| # | Topic | Level | Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | [Number Systems and Data Representation](./00-number-systems-and-representation.md) | Beginner | Core | Complete |
| 01 | [Boolean Algebra and Logic Gates](./01-boolean-algebra-and-logic-gates.md) | Beginner | Core | Complete |
| 02 | [Combinational and Sequential Circuits Overview](./02-combinational-and-sequential-circuits-overview.md) | Beginner | Core | Complete |
| 03 | [CPU Organisation and Instruction Cycle](./03-cpu-organisation-and-instruction-cycle.md) | Beginner | Core | Complete |
| 04 | [Instruction Formats and Addressing Modes](./04-instruction-formats-and-addressing-modes.md) | Intermediate | Core | Complete |
| 05 | [RISC vs CISC](./05-risc-vs-cisc.md) | Intermediate | Core | Complete |
| 06 | [Pipelining and Hazards](./06-pipelining-and-hazards.md) | Intermediate | Core | Complete |
| 07 | [Memory Hierarchy and Cache](./07-memory-hierarchy-and-cache.md) | Intermediate | Core | Complete |
| 08 | [Virtual Memory (Hardware–OS Interface)](./08-virtual-memory-link-os.md) | Intermediate | Core | Complete |
| 09 | [I/O Organisation and DMA](./09-io-organisation-and-dma.md) | Intermediate | Common | Complete |
| 10 | [Performance Metrics and Amdahl's Law](./10-performance-metrics-and-amdahl.md) | Intermediate | Core | Complete |
| 11 | [Parallelism and Multicore Architecture](./11-parallelism-and-multicore.md) | Advanced | Core | Complete |
| 12 | [COA Interview Question Bank](./12-interview-bank/README.md) | All | Core | Complete |
| 13 | [COA Cheatsheets](./13-cheatsheets/README.md) | All | Core | Complete |

---

## Learning Outcomes
After completing this module, you will be able to:
1. Convert and perform arithmetic in two's complement and IEEE 754 single/double-precision floating point.
2. Simplify Boolean expressions, analyze timing (`setup`/`hold`/$f_{\max}$), and trace CPU micro-operations across the fetch–decode–execute cycle.
3. Compare RISC and CISC ISAs, instruction formats, and addressing modes using the Iron Law of Processor Performance.
4. Detect and resolve structural, data (RAW/WAR/WAW), and control pipeline hazards, and compute effective CPI and pipeline speedup.
5. Design direct-mapped, set-associative, and fully associative caches, compute Tag/Index/Offset bits, and calculate multi-level AMAT.
6. Explain the MMU/TLB hardware–OS virtual memory boundary, DMA/IOMMU I/O transfers, Amdahl's Law, MESI cache coherence, and false sharing.

## Prerequisites
- Basic familiarity with programming in any high-level language (C, Python, Java, or Rust).
- For OS-level paging algorithms and page replacement, see [OS Memory Management](../operating-systems/06-memory-management/README.md).

---
**Next Module:** [Operating Systems](../operating-systems/README.md)
