# Module 05: Deadlocks (`05-deadlocks/`)

> **Scope:** Coffman conditions, Resource Allocation Graphs (RAG), deadlock prevention, deadlock avoidance & Banker's algorithm, deadlock detection & recovery, and livelock vs. starvation vs. deadlock.

---

## Contents

| # | Topic | Level | Interview Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | [Four Conditions & Resource Allocation Graph](./00-four-conditions-and-resource-allocation-graph.md) | Beginner | Editorial judgement: Core | Complete |
| 01 | [Deadlock Prevention](./01-prevention.md) | Intermediate | Editorial judgement: Core | Complete |
| 02 | [Deadlock Avoidance & Banker's Algorithm](./02-avoidance-and-bankers-algorithm.md) | Intermediate | Editorial judgement: Core | Complete |
| 03 | [Deadlock Detection & Recovery](./03-detection-and-recovery.md) | Intermediate | Editorial judgement: Common | Complete |
| 04 | [Livelock vs. Starvation vs. Deadlock](./04-livelock-vs-starvation-vs-deadlock.md) | Beginner | Editorial judgement: Core | Complete |

---

## Learning Outcomes
- Explain why **all four Coffman conditions** must hold simultaneously for a deadlock to occur, and distinguish necessary vs. sufficient conditions in a Resource Allocation Graph (RAG).
- Design deadlock-free locking protocols by systematically breaking one of the four Coffman conditions (most commonly **Circular Wait** via lock ordering).
- Trace **Banker's Algorithm** step-by-step to determine safe states, safe sequences, and whether a resource request can be granted safely.
- Contrast deadlock detection algorithms for single-instance vs. multi-instance resource systems and evaluate recovery trade-offs (process termination vs. resource preemption).
- Clearly differentiate **deadlock**, **livelock**, and **starvation** in interviews and real-world concurrent systems.

## Prerequisites
- [Module 01: Processes](../01-processes/README.md)
- [Module 04: Synchronisation](../04-synchronisation/README.md)

## Next Module
- [Module 06: Memory Management](../06-memory-management/README.md)
