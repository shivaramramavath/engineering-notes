# Module 01: Processes (`01-processes/`)

> **Scope:** Process abstraction and PCB (`task_struct`), 5-state lifecycle and context switching, `fork()`/`exec()`/`wait()` with Copy-on-Write, Inter-Process Communication (pipes, shared memory, message queues, sockets, signals), and zombie vs. orphan processes.

## Contents
| # | Topic | Level | Importance | Status |
| :-: | :--- | :---: | :---: | :---: |
| 00 | [Processes & the Process Control Block (PCB)](./00-process-and-pcb.md) | Beginner | Core | Complete |
| 01 | [Process States & Context Switching](./01-process-states-and-context-switch.md) | Beginner | Core | Complete |
| 02 | [`fork()`, `exec()`, and `wait()`](./02-fork-exec-wait.md) | Intermediate | Core | Complete |
| 03 | [Inter-Process Communication (IPC)](./03-ipc.md) | Intermediate | Core | Complete |
| 04 | [Zombie & Orphan Processes](./04-zombie-and-orphan-processes.md) | Beginner | Core | Complete |

## Learning Outcomes
After completing this module, you will be able to:
- Distinguish a static **program** on disk from an active **process** and map its virtual address space (Text, Data, BSS, Heap, Stack).
- Trace **process state transitions** (`New`, `Ready`, `Running`, `Blocked`, `Terminated`) and explain direct vs. indirect **context-switch** costs.
- Explain how **`fork()`**, **`exec()`**, and **`wait()`** compose in Unix shells and how **Copy-on-Write (CoW)** optimizes `fork()`.
- Select the right **IPC** primitive (pipes, shared memory, message queues, Unix/TCP sockets, signals) for a given throughput, latency, and isolation requirement.
- Diagnose and fix **zombie** and **orphan** process behavior, including container `PID 1` reaping.

## Prerequisites
- [Module 00: OS Foundations](../00-foundations/README.md)
- For hands-on Linux process commands (`ps`, `top`, `kill`, `strace`), see [Linux](../../../04-devops/linux/README.md).

---
**Next Module:** [`02-threads`](../02-threads/README.md)
