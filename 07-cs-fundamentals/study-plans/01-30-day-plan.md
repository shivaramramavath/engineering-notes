# 30-Day Balanced Interview Prep Plan

> **Summary:** Balanced 30-day (~2 hours/day, ~60 hours total) interview preparation roadmap covering all 11 CS Fundamentals subjects, subject-level interview banks, cross-subject cheatsheets, and timed mock sets.

---

## Who This Plan Is For

- You have **~4 weeks** before interviews and can dedicate **2 hours per day** (60–75 mins reading/numericals + 45–60 mins active-recall Q&A).
- Want full coverage of all 11 subjects without burning out.
- Adjust depth on Days 21–27 using the [Subject-Wise Priority Guide](./04-subject-wise-priority-guide.md) if you are targeting a specific role.

---

## Weekly Overview

```mermaid
flowchart LR
    W1["Week 1: DBMS & OS Core"] --> W2["Week 2: CN, OOP & DSA Concepts"]
    W2 --> W3["Week 3: System Design, Security & COA"]
    W3 --> W4["Week 4: ML Core, SE, TOC & Mock Sets"]
```

---

## Week 1 — DBMS & Operating Systems (Days 1–7)

| Day | Focus | Modules / Notes | Practice & Recall |
| :--- | :--- | :--- | :--- |
| **Day 1** | DBMS Foundations & Relational Model | [DBMS Index](../dbms/README.md), [00-foundations](../dbms/00-foundations/README.md), [01-er-and-relational-model](../dbms/01-er-and-relational-model/README.md) | Answer 10 Qs from [DBMS Interview Bank](../dbms/09-interview-bank/README.md) |
| **Day 2** | SQL Essentials & Normalisation | [02-sql-essentials](../dbms/02-sql-essentials/README.md), [03-normalisation](../dbms/03-normalisation/README.md) | Solve 2 FD closure / candidate key numericals |
| **Day 3** | Transactions, Concurrency & Recovery | [04-transactions-and-concurrency](../dbms/04-transactions-and-concurrency/README.md), [05-recovery](../dbms/05-recovery/README.md) | Compare 2PL vs. MVCC; trace WAL undo/redo |
| **Day 4** | Storage, Indexing, Query Processing & NoSQL | [06-storage-and-indexing](../dbms/06-storage-and-indexing/README.md), [07-query-processing](../dbms/07-query-processing/README.md), [08-distributed-and-nosql](../dbms/08-distributed-and-nosql/README.md) | Review [DBMS Cheatsheets](../dbms/10-cheatsheets/README.md) |
| **Day 5** | OS Foundations, Processes & Threads | [OS Index](../operating-systems/README.md), [00-foundations](../operating-systems/00-foundations/README.md), [01-processes](../operating-systems/01-processes/README.md), [02-threads](../operating-systems/02-threads/README.md) | Trace `fork()`/`exec()`/`wait()` & context switch |
| **Day 6** | CPU Scheduling, Sync & Deadlocks | [03-cpu-scheduling](../operating-systems/03-cpu-scheduling/README.md), [04-synchronisation](../operating-systems/04-synchronisation/README.md), [05-deadlocks](../operating-systems/05-deadlocks/README.md) | Work 2 Gantt charts + 1 Banker's algorithm |
| **Day 7** | Memory, Storage, Virtualisation & Linux | [06-memory-management](../operating-systems/06-memory-management/README.md), [07-storage-and-file-systems](../operating-systems/07-storage-and-file-systems/README.md), [09-virtualisation-and-containers](../operating-systems/09-virtualisation-and-containers/README.md), [10-linux-in-practice](../operating-systems/10-linux-in-practice/README.md) | Drill [OS Interview Bank](../operating-systems/11-interview-bank/README.md) + [OS Cheatsheets](../operating-systems/12-cheatsheets/README.md) |

---

## Week 2 — Computer Networks, OOP & DSA Concepts (Days 8–14)

| Day | Focus | Modules / Notes | Practice & Recall |
| :--- | :--- | :--- | :--- |
| **Day 8** | CN Foundations, Physical & Data Link | [CN Index](../computer-networks/README.md), [00-foundations](../computer-networks/00-foundations/README.md), [01-physical-and-data-link](../computer-networks/01-physical-and-data-link/README.md) | Compute propagation vs. transmission delay + CRC |
| **Day 9** | Network Layer: IPv4, CIDR, Subnetting & Routing | [02-network-layer](../computer-networks/02-network-layer/README.md) | Solve 3 VLSM / subnetting problems |
| **Day 10** | Transport Layer: TCP, UDP, Congestion & QUIC | [03-transport-layer](../computer-networks/03-transport-layer/README.md) | Trace 3-way handshake, 4-way teardown, AIMD |
| **Day 11** | Application Layer, NetSec & Scenarios | [04-application-layer](../computer-networks/04-application-layer/README.md), [05-network-security](../computer-networks/05-network-security/README.md), [07-scenarios](../computer-networks/07-scenarios/README.md) | Drill [CN Interview Bank](../computer-networks/08-interview-bank/README.md) + [CN Cheatsheets](../computer-networks/09-cheatsheets/README.md) |
| **Day 12** | OOP Core & Design Principles | [OOP Index](../oop/README.md), [02-pillars](../oop/02-encapsulation-abstraction-inheritance-polymorphism.md), [03-abstract-vs-interface](../oop/03-abstract-class-vs-interface.md), [07-composition-vs-inheritance](../oop/07-composition-vs-inheritance.md), [12-equality-and-hashing](../oop/12-equality-and-hashing-concept.md) | Drill [OOP Interview Bank](../oop/15-interview-bank/README.md) + [OOP Cheatsheets](../oop/16-cheatsheets/README.md) |
| **Day 13** | DSA Concepts: Complexity, Linear, Hashing, Trees | [DSA Concepts Index](../dsa-concepts/README.md), [00-complexity](../dsa-concepts/00-complexity-analysis.md), [01-arrays-strings-lists](../dsa-concepts/01-arrays-strings-linked-lists.md), [02-stacks-queues-hashing](../dsa-concepts/02-stacks-queues-hashing.md), [03-trees-and-heaps](../dsa-concepts/03-trees-and-heaps.md) | Explain amortized O(1) & heapify O(n) |
| **Day 14** | DSA Concepts: Graphs, Sorting & Paradigms | [04-graphs](../dsa-concepts/04-graphs-and-traversals.md), [05-sorting-searching](../dsa-concepts/05-sorting-and-searching.md), [06-recursion-dp-greedy](../dsa-concepts/06-recursion-dp-greedy-backtracking.md) | Drill [DSA Interview Bank](../dsa-concepts/07-interview-bank/00-dsa-concepts-interview-bank.md) |

---

## Week 3 — System Design, Cyber Security & COA (Days 15–21)

| Day | Focus | Modules / Notes | Practice & Recall |
| :--- | :--- | :--- | :--- |
| **Day 15** | System Design: Scaling, LB, Caching & DBs | [System Design Index](../system-design-fundamentals/README.md), [00-scalability](../system-design-fundamentals/00-scalability-basics.md), [01-load-balancing](../system-design-fundamentals/01-load-balancing.md), [02-caching](../system-design-fundamentals/02-caching.md), [03-databases-at-scale](../system-design-fundamentals/03-databases-at-scale.md) | Compare read replicas vs. sharding |
| **Day 16** | System Design: CAP, Queues, APIs & Estimation | [04-cap](../system-design-fundamentals/04-cap-and-consistency.md), [05-queues](../system-design-fundamentals/05-message-queues.md), [06-api-design](../system-design-fundamentals/06-api-design-basics.md), [07-rate-limiting](../system-design-fundamentals/07-rate-limiting.md), [08-estimation](../system-design-fundamentals/08-back-of-the-envelope-estimation.md) | Do 2 QPS/storage estimations |
| **Day 17** | System Design: Reliability & Outlines | [09-reliability](../system-design-fundamentals/09-reliability-and-observability.md), [10-common-design-questions-outlines](../system-design-fundamentals/10-common-design-questions-outlines.md) | Drill [System Design Interview Bank](../system-design-fundamentals/11-interview-bank/00-system-design-interview-bank.md) |
| **Day 18** | Security: Foundations, Crypto & IAM | [Cyber Security Index](../cyber-security/README.md), [00-foundations](../cyber-security/00-foundations/README.md), [01-cryptography](../cyber-security/01-cryptography/README.md), [02-identity-and-access](../cyber-security/02-identity-and-access/README.md) | Compare symmetric vs. asymmetric vs. HMAC |
| **Day 19** | Security: Web (OWASP), AppSec & Cloud | [03-web-security](../cyber-security/03-web-security/README.md), [06-appsec-sdlc](../cyber-security/06-application-security-and-sdlc/README.md), [07-cloud-security](../cyber-security/07-cloud-and-infrastructure-security/README.md) | Drill [Security Interview Bank](../cyber-security/10-interview-bank/00-cyber-security-interview-bank.md) + [Security Cheatsheets](../cyber-security/11-cheatsheets/00-cyber-security-cheatsheets.md) |
| **Day 20** | COA: Number Systems, CPU, Pipelining | [COA Index](../computer-organization-and-architecture/README.md), [00-number-systems](../computer-organization-and-architecture/00-number-systems-and-representation.md), [03-cpu](../computer-organization-and-architecture/03-cpu-organisation-and-instruction-cycle.md), [05-risc-vs-cisc](../computer-organization-and-architecture/05-risc-vs-cisc.md), [06-pipelining](../computer-organization-and-architecture/06-pipelining-and-hazards.md) | Trace pipeline hazards & forwarding |
| **Day 21** | COA: Cache, I/O, Amdahl & Multicore | [07-cache](../computer-organization-and-architecture/07-memory-hierarchy-and-cache.md), [09-io-dma](../computer-organization-and-architecture/09-io-organisation-and-dma.md), [10-amdahl](../computer-organization-and-architecture/10-performance-metrics-and-amdahl.md), [11-multicore](../computer-organization-and-architecture/11-parallelism-and-multicore.md) | Solve 2 cache mapping + 2 Amdahl's law problems; review [COA Bank](../computer-organization-and-architecture/12-interview-bank/README.md) |

---

## Week 4 — ML Core, Software Engineering, TOC & Mock Sets (Days 22–30)

| Day | Focus | Modules / Notes | Practice & Recall |
| :--- | :--- | :--- | :--- |
| **Day 22** | ML Core: Foundations, Data & Supervised | [ML Core Index](../machine-learning-core/README.md), [00-foundations](../machine-learning-core/00-foundations/README.md), [01-data-and-features](../machine-learning-core/01-data-and-features/README.md), [02-supervised-algorithms](../machine-learning-core/02-supervised-algorithms/README.md) | Explain bias-variance trade-off & data leakage |
| **Day 23** | ML Core: Evaluation, Optimisation & DL/LLM | [04-evaluation](../machine-learning-core/04-evaluation/README.md), [05-optimisation](../machine-learning-core/05-optimisation/README.md), [06-deep-learning-basics](../machine-learning-core/06-deep-learning-basics/README.md), [07-nlp-cv-genai](../machine-learning-core/07-nlp-cv-genai-overview/README.md) | Compute precision/recall/F1; drill [ML Bank](../machine-learning-core/10-interview-bank/README.md) |
| **Day 24** | Software Engineering: SDLC, Agile, Testing, Git, CI/CD | [SE Index](../software-engineering/README.md), [01-agile](../software-engineering/01-agile-scrum-and-kanban.md), [04-testing](../software-engineering/04-software-testing-levels-and-techniques.md), [05-vcs](../software-engineering/05-version-control-concepts.md), [06-cicd](../software-engineering/06-ci-cd-concepts.md), [08-code-quality](../software-engineering/08-code-quality-and-reviews.md) | Drill [SE Bank](../software-engineering/10-interview-bank/00-se-interview-bank.md) + [SE Cheatsheets](../software-engineering/11-cheatsheets/00-se-cheatsheets.md) |
| **Day 25** | TOC & Compilers: Automata, CFG, Turing, P vs NP | [TOC & Compilers Index](../theory-of-computation-and-compilers/README.md), [00-fa-regex](../theory-of-computation-and-compilers/00-finite-automata-and-regular-expressions.md), [01-cfg-pda](../theory-of-computation-and-compilers/01-context-free-grammars-and-pda.md), [02-turing](../theory-of-computation-and-compilers/02-turing-machines-and-decidability.md), [03-p-np](../theory-of-computation-and-compilers/03-complexity-classes-p-np.md) | Classify languages in Chomsky hierarchy |
| **Day 26** | TOC & Compilers: Compiler Phases & Parsing | [04-compiler-phases](../theory-of-computation-and-compilers/04-compiler-phases.md), [05-lexer](../theory-of-computation-and-compilers/05-lexical-analysis.md), [06-parsing](../theory-of-computation-and-compilers/06-parsing-top-down-bottom-up.md), [08-ir-opt](../theory-of-computation-and-compilers/08-intermediate-code-and-optimisation.md) | Drill [TOC/Compilers Bank](../theory-of-computation-and-compilers/10-interview-bank/00-toc-compilers-interview-bank.md) |
| **Day 27** | Cross-Subject Top 100 & Rapid-Fire | [Cross-Subject Interview Bank](../interview-bank/README.md) | Answer 30 rapid-fire questions aloud (60s cap each) |
| **Day 28** | Timed Mock Set 1 (Core CS: DBMS + OS + CN) | [Cross-Subject Interview Bank](../interview-bank/README.md) | Simulate 45-min oral interview + score weak areas |
| **Day 29** | Timed Mock Set 2 (Design + OOP + Security + DSA) | [Cross-Subject Interview Bank](../interview-bank/README.md) | Simulate 45-min oral interview + review traps |
| **Day 30** | Cheatsheet Sweep & Weak-Spot Repair | [Cross-Subject Cheatsheets](../cheatsheets/README.md), [Last-Day Checklist](./03-last-day-revision-checklist.md) | Re-solve missed numericals; light review only |

---

**Navigation:** [Previous: 7-Day Crash Plan](./00-7-day-crash-plan.md) | [Module Index](./README.md) | [Next: 8-Week Deep Mastery Plan](./02-8-week-deep-plan.md)
