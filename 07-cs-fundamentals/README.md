# CS Fundamentals (`07-cs-fundamentals/`)

> **Summary:** A comprehensive, interview-ready computer science knowledge base covering 11 core subjects—combining rigorous two-part theory + worked numericals with graded interview Q&A, cheatsheets, and structured study plans.

---

## Table of Contents

- [1. Section Overview](#1-section-overview)
- [2. How to Use These Notes](#2-how-to-use-these-notes)
- [3. Map of All 11 Subjects](#3-map-of-all-11-subjects)
- [4. Cross-Subject Modules](#4-cross-subject-modules)
- [5. Cross-Links to Sibling Tracks](#5-cross-links-to-sibling-tracks)
- [6. Quick-Start Links](#6-quick-start-links)

---

## 1. Section Overview

`07-cs-fundamentals/` is a **Markdown-only** conceptual, theoretical, and interview-preparation repository. Every topic note is designed to bridge the gap between textbook theory and real-world engineering interviews:

- **No filler or long application projects:** Focuses strictly on mental models, internal mechanics, mathematical/numerical verification, trade-offs, and spoken interview answers.
- **Verified baseline facts:** Standards and defaults (e.g., TCP RFC 9293, TLS 1.3 RFC 8446, HTTP/2 & HTTP/3, OWASP Top 10:2025, NIST CSF 2.0 / SP 800-63B Rev. 4 / PQC FIPS 203–205, PostgreSQL vs. MySQL InnoDB isolation defaults) are tracked in [`CS_FACTS.md`](./CS_FACTS.md).
- **Verified numericals:** All quantitative problems (CPU scheduling, page replacement, Effective Access Time, cache mapping, subnetting/VLSM, CRC, TCP throughput, FD closure, B+ tree height, Amdahl's Law, confusion matrices) are verified step by step.

---

## 2. How to Use These Notes

Every topic note follows a consistent **two-part structure** ([`_templates/cs-concept-template.md`](./_templates/cs-concept-template.md)):

1. **Part I — Theory & Intuition (Sections 1–11):**
   - **Sections 1–3:** One-line definition, why the concept exists, and an intuitive analogy.
   - **Sections 4–6:** Step-by-step internal mechanics (with Mermaid/ASCII diagrams), key terms table, and a worked example or verified numerical.
   - **Sections 7–11:** Trade-offs, comparison tables, real-world usage, common misconceptions, quick-revision bullets, and a **1-Minute Spoken Interview Answer**.
2. **Part II — Interview Readiness & Practice (Sections 12–14):**
   - **Section 12:** 8–12+ graded interview questions (`[Basic]`, `[Intermediate]`, `[Advanced]`) inside collapsible `<details>` blocks—each with a **Concise Answer**, **Go Deeper**, **Likely Follow-Up**, and **Common Trap**.
   - **Section 13:** Practice problems with worked solutions.
   - **Section 14:** Authoritative further reading (RFCs, official docs, standard textbooks).

> **Tip:** For rapid review before an interview, read the **Summary**, **Section 11 (Quick Revision + 1-Minute Spoken Answer)**, and test yourself on **Section 12** before expanding the `<details>` blocks.

---

## 3. Map of All 11 Subjects

| # | Subject | Focus Areas | Modules / Notes | Interview Bank | Cheatsheets |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | **DBMS** | ER & Relational Model, SQL, Normalisation, ACID & MVCC, Recovery, B+ Trees, Query Processing, NoSQL | [`dbms/`](./dbms/README.md) | [DBMS Qs](./dbms/09-interview-bank/README.md) | [DBMS Cheatsheets](./dbms/10-cheatsheets/README.md) |
| 2 | **Operating Systems** | Processes, Threads, CPU Scheduling, Synchronisation, Deadlocks, Virtual Memory, File Systems, Containers, Linux | [`operating-systems/`](./operating-systems/README.md) | [OS Qs](./operating-systems/11-interview-bank/README.md) | [OS Cheatsheets](./operating-systems/12-cheatsheets/README.md) |
| 3 | **Computer Networks** | OSI/TCP-IP, Data Link & ARP, IPv4/VLSM/IPv6, Routing (OSPF/BGP), TCP/UDP/QUIC, HTTP/DNS/TLS, Scenarios | [`computer-networks/`](./computer-networks/README.md) | [CN Qs](./computer-networks/08-interview-bank/README.md) | [CN Cheatsheets](./computer-networks/09-cheatsheets/README.md) |
| 4 | **Cyber Security** | CIA Triad, Cryptography & PQC, IAM/OAuth2/OIDC, OWASP Top 10:2025, Network & Cloud Sec, AppSec, Governance | [`cyber-security/`](./cyber-security/README.md) | [Security Qs](./cyber-security/10-interview-bank/README.md) | [Security Cheatsheets](./cyber-security/11-cheatsheets/README.md) |
| 5 | **Object-Oriented Programming** | Classes, Encapsulation, Polymorphism, Abstract vs. Interface, Diamond Problem, Composition, Lifecycle, Generics | [`oop/`](./oop/README.md) | [OOP Qs](./oop/15-interview-bank/README.md) | [OOP Cheatsheets](./oop/16-cheatsheets/README.md) |
| 6 | **Machine Learning Core** | Bias-Variance, Feature Engineering, Supervised/Unsupervised, Metrics, Optimisation, Deep Learning, GenAI, RL, MLOps | [`machine-learning-core/`](./machine-learning-core/README.md) | [ML Qs](./machine-learning-core/10-interview-bank/README.md) | [ML Cheatsheets](./machine-learning-core/11-cheatsheets/README.md) |
| 7 | **Computer Org & Architecture** | Number Systems, Logic Gates, CPU Cycle, Addressing Modes, RISC vs. CISC, Pipelining, Cache Hierarchy, DMA, Amdahl's Law | [`computer-organization-and-architecture/`](./computer-organization-and-architecture/README.md) | [COA Qs](./computer-organization-and-architecture/12-interview-bank/README.md) | [COA Cheatsheets](./computer-organization-and-architecture/13-cheatsheets/README.md) |
| 8 | **Software Engineering** | SDLC, Agile/Scrum/Kanban, Requirements, UML, Testing Levels, Git Concepts, CI/CD, Estimation, Tech Debt | [`software-engineering/`](./software-engineering/README.md) | [SE Qs](./software-engineering/10-interview-bank/README.md) | [SE Cheatsheets](./software-engineering/11-cheatsheets/README.md) |
| 9 | **Theory of Computation & Compilers** | DFA/NFA/Regex, CFG/PDA, Turing Machines, P vs. NP, Compiler Phases, Lexing, Parsing, Semantic Analysis, IR & Codegen | [`theory-of-computation-and-compilers/`](./theory-of-computation-and-compilers/README.md) | [TOC/Compilers Qs](./theory-of-computation-and-compilers/10-interview-bank/README.md) | [TOC/Compilers Cheatsheets](./theory-of-computation-and-compilers/11-cheatsheets/README.md) |
| 10 | **DSA Concepts** | Asymptotic Complexity, Arrays/Linked Lists, Stacks/Queues/Hashing, Trees/Heaps, Graphs, Sorting/Searching, DP/Greedy | [`dsa-concepts/`](./dsa-concepts/README.md) | [DSA Qs](./dsa-concepts/07-interview-bank/README.md) | — |
| 11 | **System Design Fundamentals** | Scalability, Load Balancing, Caching, Sharding, CAP/Consistency, Queues, API Design, Rate Limiting, Estimation | [`system-design-fundamentals/`](./system-design-fundamentals/README.md) | [System Design Qs](./system-design-fundamentals/11-interview-bank/README.md) | — |

---

## 4. Cross-Subject Modules

| Module | Purpose | Entry Point |
| :--- | :--- | :--- |
| **Cross-Subject Interview Bank** | Editorial Top 100 CS questions, rapid-fire drills, cross-domain scenarios, answer frameworks, mock sets | [`interview-bank/`](./interview-bank/README.md) |
| **Master Cheatsheets** | Consolidated quick-reference sheets, formula tables, and side-by-side comparisons across subjects | [`cheatsheets/`](./cheatsheets/README.md) |
| **Study Plans** | Structured schedules (7-day crash, 30-day, 8-week deep, and role-specific prep tracks) | [`study-plans/`](./study-plans/README.md) |

---

## 5. Cross-Links to Sibling Tracks

To avoid duplication, hands-on implementation, language syntax, and operational tooling live in sibling tracks across `engineering-notes`:

| Topic | Sibling Track | What Lives There |
| :--- | :--- | :--- |
| **SQL Practice & Queries** | [`01-languages/sql/`](../01-languages/sql/) | Hands-on SQL syntax, window functions, CTEs, and query drills |
| **SOLID & Design Patterns** | [`08-solid-design-patterns/`](../08-solid-design-patterns/) | SOLID principles, GoF patterns, concurrency/enterprise patterns, refactoring |
| **Auth & Project Patterns** | [`06-project-patterns/`](../06-project-patterns/) | End-to-end auth flows, API patterns, caching, consistency, anti-patterns |
| **Linux Administration** | [`04-devops/linux/`](../04-devops/linux/) | Practical shell, systemd, permissions, networking commands, troubleshooting |
| **Containers & Docker** | [`04-devops/docker/`](../04-devops/docker/) | Dockerfiles, compose, image layering, container networking |
| **Nginx & Reverse Proxying** | [`04-devops/nginx/`](../04-devops/nginx/) | Reverse proxy config, TLS termination, load balancing in practice |

> **Note on Machine Learning:** Core ML theory, algorithms, optimisation, and MLOps concepts are self-contained inside [`machine-learning-core/`](./machine-learning-core/README.md).

---

## 6. Quick-Start Links

- **Browse everything:** [`INDEX.md`](./INDEX.md) — Complete directory and topic index across all 11 subjects.
- **Plan your prep:** [`ROADMAP.md`](./ROADMAP.md) — Visual learning roadmap and role-based study tracks.
- **Look up terms:** [`GLOSSARY.md`](./GLOSSARY.md) — A–Z glossary of 80+ core CS terms with direct links.
- **Contribute or extend:** [`CONTRIBUTING.md`](./CONTRIBUTING.md) — Templates, conventions, and verification workflow.
- **Core governance docs:** [`CS_CONVENTIONS.md`](./CS_CONVENTIONS.md) | [`CS_FACTS.md`](./CS_FACTS.md) | [`LICENSE`](./LICENSE)
