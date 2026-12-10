# Module 04: Synchronisation (`04-synchronisation/`)

> **Scope:** Race conditions & critical-section requirements, Peterson's algorithm & hardware atomics (`TAS`, `CAS`, `LL/SC`), mutexes/spinlocks/semaphores (`futex`), monitors & condition variables, classical synchronisation problems (Producer-Consumer, Readers-Writers, Dining Philosophers), priority inversion (PIP/PCP), and lock-free/wait-free concepts (RCU, ABA, hazard pointers).

## Contents
| # | Topic | Level | Interview Importance | Status |
| :-: | :--- | :---: | :---: | :---: |
| 00 | [Race Conditions and Critical Sections](./00-race-conditions-and-critical-sections.md) | Beginner | Core | Complete |
| 01 | [Peterson's Algorithm and Hardware Atomics](./01-peterson-and-hardware-atomics.md) | Intermediate | Common | Complete |
| 02 | [Mutex, Spinlock, and Semaphore](./02-mutex-spinlock-semaphore.md) | Beginner | Core | Complete |
| 03 | [Monitors and Condition Variables](./03-monitors-and-condition-variables.md) | Intermediate | Core | Complete |
| 04 | [Classical Synchronisation Problems](./04-classical-problems.md) | Intermediate | Core | Complete |
| 05 | [Priority Inversion](./05-priority-inversion.md) | Intermediate | Common | Complete |
| 06 | [Lock-Free and Wait-Free Synchronisation Overview](./06-lock-free-overview.md) | Advanced | Advanced | Complete |

## Learning Outcomes
- Identify data races, check-then-act (TOCTOU) races, and verify the 3 critical-section requirements (Mutual Exclusion, Progress, Bounded Waiting).
- Explain why Peterson's algorithm needs memory fences on modern CPUs and how hardware atomics (`TAS`, `CAS`, `LL/SC`) power real locks.
- Choose cleanly among spinlocks, mutexes (`futex`), semaphores, and monitors/condition variables (`while` vs `if`, Mesa semantics).
- Solve Producer-Consumer, Readers-Writers (fair/turnstile), and Dining Philosophers without deadlock or starvation.
- Diagnose unbounded priority inversion and explain Priority Inheritance (PIP), Priority Ceiling (PCP), and lock-free/wait-free progress guarantees.

## Prerequisites
- [Module 02: Threads](../02-threads/README.md)
- [Module 03: CPU Scheduling](../03-cpu-scheduling/README.md)

---
**Next Module:** [Module 05: Deadlocks](../05-deadlocks/README.md)
