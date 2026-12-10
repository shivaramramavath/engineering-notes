# Module 02: Threads (`02-threads/`)

> **Scope:** Threads vs. processes (shared vs. private state), threading models (`M:1`, `1:1`, `M:N`), user-level vs. kernel-level threads, multi-core & Hyper-Threading (SMT), and thread-safety fundamentals.

## Contents
| # | Topic | Level | Importance | Status |
| :-: | :--- | :---: | :---: | :---: |
| 00 | [Threads vs. Processes](./00-threads-vs-processes.md) | Beginner | Core | Complete |
| 01 | [Threading Models (`M:1`, `1:1`, `M:N`)](./01-threading-models.md) | Intermediate | Core | Complete |
| 02 | [User-Level vs. Kernel-Level Threads](./02-user-vs-kernel-threads.md) | Intermediate | Core | Complete |
| 03 | [Multi-Core & Hyper-Threading (SMT)](./03-multicore-and-hyper-threading.md) | Intermediate | Core | Complete |
| 04 | [Thread Safety Basics](./04-thread-safety-basics.md) | Intermediate | Core | Complete |

## Learning Outcomes
After completing this module, you will be able to:
- Identify what threads **share** (code, data, heap, FDs, `CR3`) versus what each thread keeps **private** (stack, registers, `RIP`, TLS).
- Compare **`M:1`**, **`1:1`**, and **`M:N`** threading models and explain how runtimes like Go and Java Virtual Threads achieve high concurrency.
- Contrast **user-level threads** and **kernel-level threads** in switch cost, blocking behavior, and multi-core scheduling.
- Distinguish **multi-core parallelism** from **Hyper-Threading (SMT)** and explain **Amdahl's Law**, **false sharing**, and **NUMA**.
- Diagnose **data races**, **check-then-act races**, and **reentrancy** issues, and apply immutability, confinement, atomics, and locks.

## Prerequisites
- [Module 01: Processes](../01-processes/README.md)
- For hands-on Linux thread inspection (`ps -eLf`, `lscpu`, `taskset`), see [Linux](../../../04-devops/linux/README.md).

---
**Next Module:** [`03-cpu-scheduling`](../03-cpu-scheduling/README.md)
