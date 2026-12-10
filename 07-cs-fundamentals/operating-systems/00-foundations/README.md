# Module 00: OS Foundations (`00-foundations/`)

> **Scope:** Core operating system responsibilities, OS taxonomy, dual-mode execution & system calls, kernel architectures, the boot sequence, and hardware interrupts, traps, and exceptions.

## Contents
| # | Topic | Level | Importance | Status |
| :-: | :--- | :---: | :---: | :---: |
| 00 | [What Is an Operating System?](./00-what-is-an-os.md) | Beginner | Core | Complete |
| 01 | [Types of Operating Systems](./01-os-types.md) | Beginner | Core | Complete |
| 02 | [Kernel vs. User Mode & System Calls](./02-kernel-vs-user-mode-and-system-calls.md) | Beginner | Core | Complete |
| 03 | [Monolithic vs. Microkernel vs. Hybrid Kernels](./03-monolithic-vs-microkernel-vs-hybrid.md) | Intermediate | Core | Complete |
| 04 | [The Boot Process](./04-boot-process.md) | Intermediate | Common | Complete |
| 05 | [Interrupts, Traps & Exceptions](./05-interrupts-traps-and-exceptions.md) | Intermediate | Core | Complete |

## Learning Outcomes
After completing this module, you will be able to:
- Explain the OS's dual role as **resource manager** (time/space multiplexing) and **extended machine** (abstractions).
- Distinguish **batch**, **multiprogrammed**, **time-sharing**, **hard/soft real-time**, and **distributed** OSes.
- Trace a **system call** across Ring 3 <-> Ring 0 and explain why mode switches differ from context switches.
- Compare **monolithic**, **microkernel**, and **hybrid** kernel trade-offs (performance vs. fault isolation and TCB size).
- Walk through the **UEFI/BIOS -> Bootloader -> Kernel/`initramfs` -> `PID 1`** boot chain.
- Differentiate **asynchronous hardware interrupts**, **synchronous traps**, and **exceptions/faults**.

## Prerequisites
- Basic computer organization (CPU registers, RAM, I/O devices).
- For hands-on Linux tools (`strace`, `/proc`, `systemd`), see [Linux](../../../04-devops/linux/README.md).

---
**Next Module:** [`01-processes`](../01-processes/README.md)
