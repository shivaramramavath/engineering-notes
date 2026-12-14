# Subject-Wise Priority Guide by Target Role

> **Summary:** `[editorial judgement]` Priority matrix classifying all 11 CS Fundamentals subjects into **Core**, **Common**, and **Role-Specific** tiers across six target roles: Backend, Frontend, Systems/DevOps, ML/Data, Security, and New-Grad.

---

## How to Read This Guide

> **Note (`[editorial judgement]`):** These priority tiers reflect general industry expectations across technical interviews, not guaranteed questions at any specific organisation. Use this guide to allocate your study hours when following the [7-Day Crash Plan](./00-7-day-crash-plan.md), [30-Day Plan](./01-30-day-plan.md), or [8-Week Deep Plan](./02-8-week-deep-plan.md).

### Tier Definitions (`[editorial judgement]`)

| Tier | Meaning | Recommended Time Share |
| :--- | :--- | :--- |
| **Core** | Must-know fundamentals; high probability of direct questioning or design dependency | ~55–65% of study time |
| **Common** | Frequently appears as follow-up depth, debugging scenarios, or architectural context | ~25–30% of study time |
| **Role-Specific** | Essential for specialised roles or deep rounds; skim overview for other roles | ~10–15% of study time |

---

## Role-Based Priority Matrix (`[editorial judgement]`)

| Subject | Backend | Frontend | Systems / DevOps | ML / Data | Security | New-Grad |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| [DBMS](../dbms/README.md) | **Core** | Common | Common | **Core** | Common | **Core** |
| [Operating Systems](../operating-systems/README.md) | **Core** | Role-Specific | **Core** | Common | **Core** | **Core** |
| [Computer Networks](../computer-networks/README.md) | **Core** | **Core** | **Core** | Role-Specific | **Core** | **Core** |
| [OOP](../oop/README.md) | **Core** | Common | Common | Common | Role-Specific | **Core** |
| [DSA Concepts](../dsa-concepts/README.md) | **Core** | **Core** | **Core** | **Core** | Common | **Core** |
| [System Design Fundamentals](../system-design-fundamentals/README.md) | **Core** | Common | **Core** | Common | Common | Common |
| [Cyber Security](../cyber-security/README.md) | Common | **Core** | **Core** | Role-Specific | **Core** | Common |
| [Machine Learning Core](../machine-learning-core/README.md) | Role-Specific | Role-Specific | Role-Specific | **Core** | Role-Specific | Role-Specific |
| [COA](../computer-organization-and-architecture/README.md) | Role-Specific | Role-Specific | **Core** | Common | Role-Specific | Common |
| [Software Engineering](../software-engineering/README.md) | Common | Common | Common | Common | Common | Common |
| [TOC & Compilers](../theory-of-computation-and-compilers/README.md) | Role-Specific | Role-Specific | Role-Specific | Role-Specific | Role-Specific | Common |

---

## Role-by-Role Focus Breakdown

### 1. Backend Engineer
- **Core (`[editorial judgement]`):**
  - [DBMS](../dbms/README.md): SQL joins/3-valued logic, normalisation, ACID, MVCC, isolation levels, B+ tree & composite indexes, sharding/replication.
  - [Operating Systems](../operating-systems/README.md): Processes vs. threads, mutex/semaphore/deadlocks, virtual memory, I/O & epoll/async basics.
  - [Computer Networks](../computer-networks/README.md): TCP handshake/congestion/TIME_WAIT, HTTP/1.1–3, TLS, DNS, reverse proxies & load balancers.
  - [OOP](../oop/README.md): Interfaces vs. abstract classes, composition, equality/hashing, immutability + [SOLID & Design Patterns](../../08-solid-design-patterns/README.md).
  - [System Design Fundamentals](../system-design-fundamentals/README.md): Caching, queues, rate limiting, CAP, estimation + [Project Patterns](../../06-project-patterns/README.md).
  - [DSA Concepts](../dsa-concepts/README.md): Complexity, hashing, trees/heaps, graphs.
- **Common:** [Cyber Security](../cyber-security/README.md) (SQLi, auth/IAM, TLS, secrets), [Software Engineering](../software-engineering/README.md) (testing, CI/CD, Git).

### 2. Frontend Engineer
- **Core (`[editorial judgement]`):**
  - [Computer Networks](../computer-networks/README.md): HTTP methods/status/caching/cookies/CORS, HTTPS/TLS, DNS, WebSockets/SSE, CDNs.
  - [Cyber Security](../cyber-security/README.md): XSS, CSRF, clickjacking, CORS/CSP headers, OAuth/JWT client handling (defensive framing).
  - [DSA Concepts](../dsa-concepts/README.md): Trees (DOM/VDOM), graphs, complexity analysis, hashing, recursion.
- **Common:** [OOP](../oop/README.md) (prototypal/class OOP, immutability, equality), [System Design Fundamentals](../system-design-fundamentals/README.md) (API design, caching, rate limiting), [DBMS](../dbms/README.md) (basic SQL & data modelling), [Software Engineering](../software-engineering/README.md) (testing, CI/CD).

### 3. Systems / Infrastructure / DevOps Engineer
- **Core (`[editorial judgement]`):**
  - [Operating Systems](../operating-systems/README.md): Kernel/user mode, system calls, scheduling, synchronisation, virtual memory, file systems/inodes, containers/cgroups/namespaces, Linux in practice.
  - [Computer Networks](../computer-networks/README.md): Subnetting/VLSM, CIDR, NAT, ARP, routing (OSPF/BGP), TCP states, DNS, TLS, load balancers.
  - [COA](../computer-organization-and-architecture/README.md): CPU cycle, pipelining, cache hierarchy, DMA, Amdahl's law, multicore.
  - [Cyber Security](../cyber-security/README.md): Network security, IAM, container & cloud security, hardening, logging/SIEM.
  - [System Design Fundamentals](../system-design-fundamentals/README.md) & [DSA Concepts](../dsa-concepts/README.md).
- **Common:** [DBMS](../dbms/README.md) (replication, sharding, storage engines), [OOP](../oop/README.md), [Software Engineering](../software-engineering/README.md) (CI/CD, Git).

### 4. ML / Data Engineer
- **Core (`[editorial judgement]`):**
  - [Machine Learning Core](../machine-learning-core/README.md): Bias-variance, feature engineering, supervised/unsupervised algorithms, confusion matrix/ROC-AUC, gradient descent, regularisation, DL/Transformer basics, MLOps & drift.
  - [DBMS](../dbms/README.md): SQL aggregations/window concepts, indexing, OLTP vs. OLAP, partitioning/sharding, CAP.
  - [DSA Concepts](../dsa-concepts/README.md): Complexity, matrices/arrays, trees, graphs, DP.
- **Common:** [Operating Systems](../operating-systems/README.md) (threads/GIL/multiprocessing, memory), [COA](../computer-organization-and-architecture/README.md) (cache locality, SIMD/GPU parallelism), [System Design Fundamentals](../system-design-fundamentals/README.md) (queues, batch/streaming, estimation), [OOP](../oop/README.md), [Software Engineering](../software-engineering/README.md).

### 5. Security Engineer (Defensive / AppSec / CloudSec)
- **Core (`[editorial judgement]`):**
  - [Cyber Security](../cyber-security/README.md): Full coverage—CIA triad, cryptography (AES, RSA/ECC, hashing, HMAC, PKI, password storage), IAM, OWASP Top 10, network security, AppSec/SDLC, cloud security, incident response, governance.
  - [Computer Networks](../computer-networks/README.md): Packet flow, ARP, DNS, TCP/UDP, TLS handshake, HTTP headers, VPNs, firewalls.
  - [Operating Systems](../operating-systems/README.md): Privilege rings, system calls, processes/memory isolation, file permissions, protection & security.
- **Common:** [DBMS](../dbms/README.md) (SQLi prevention, access control), [System Design Fundamentals](../system-design-fundamentals/README.md) (rate limiting, API gateways), [Software Engineering](../software-engineering/README.md) (CI/CD security gates).

### 6. New-Grad / Campus Generalist
- **Core (`[editorial judgement]`):**
  - [DSA Concepts](../dsa-concepts/README.md), [OOP](../oop/README.md), [DBMS](../dbms/README.md), [Operating Systems](../operating-systems/README.md), [Computer Networks](../computer-networks/README.md).
- **Common:** [System Design Fundamentals](../system-design-fundamentals/README.md) (basics), [COA](../computer-organization-and-architecture/README.md), [Cyber Security](../cyber-security/README.md) (web & crypto basics), [Software Engineering](../software-engineering/README.md), [TOC & Compilers](../theory-of-computation-and-compilers/README.md) (automata, P vs. NP, compiler phases).

---

## Cross-Subject Practice Hubs

Once you identify your **Core** subjects above, pair them with:
- [Cross-Subject Cheatsheets](../cheatsheets/README.md)
- [Cross-Subject Interview Bank](../interview-bank/README.md)
- [Last-Day Revision Checklist](./03-last-day-revision-checklist.md)

---

**Navigation:** [Previous: Last-Day Revision Checklist](./03-last-day-revision-checklist.md) | [Module Index](./README.md) | [CS Fundamentals Root](../README.md)
