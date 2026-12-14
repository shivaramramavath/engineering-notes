# CS Fundamentals Master Index (`INDEX.md`)

> **Summary:** Complete directory and topic index for all 11 CS Fundamentals subjects, their modules, interview banks, cheatsheets, and cross-subject study resources.

---

## Table of Contents

- [Cross-Subject Resources](#cross-subject-resources)
- [1. DBMS (`dbms/`)](#1-dbms-dbms)
- [2. Operating Systems (`operating-systems/`)](#2-operating-systems-operating-systems)
- [3. Computer Networks (`computer-networks/`)](#3-computer-networks-computer-networks)
- [4. Cyber Security (`cyber-security/`)](#4-cyber-security-cyber-security)
- [5. Object-Oriented Programming (`oop/`)](#5-object-oriented-programming-oop)
- [6. Machine Learning Core (`machine-learning-core/`)](#6-machine-learning-core-machine-learning-core)
- [7. Computer Organization & Architecture (`computer-organization-and-architecture/`)](#7-computer-organization--architecture-computer-organization-and-architecture)
- [8. Software Engineering (`software-engineering/`)](#8-software-engineering-software-engineering)
- [9. Theory of Computation & Compilers (`theory-of-computation-and-compilers/`)](#9-theory-of-computation--compilers-theory-of-computation-and-compilers)
- [10. DSA Concepts (`dsa-concepts/`)](#10-dsa-concepts-dsa-concepts)
- [11. System Design Fundamentals (`system-design-fundamentals/`)](#11-system-design-fundamentals-system-design-fundamentals)

---

## Cross-Subject Resources

| Resource | Description | Link |
| :--- | :--- | :--- |
| **Root Overview** | Section guide, how to use notes, sibling track links | [`README.md`](./README.md) |
| **Learning Roadmap** | Visual Mermaid roadmap & role-based tracks | [`ROADMAP.md`](./ROADMAP.md) |
| **A–Z Glossary** | 80+ core CS terms with definitions and subject links | [`GLOSSARY.md`](./GLOSSARY.md) |
| **Contributing Guide** | Templates, Markdown-only rules, numerical verification | [`CONTRIBUTING.md`](./CONTRIBUTING.md) |
| **Cross-Subject Interview Bank** | Editorial Top 100, rapid-fire drills, scenarios, mock sets | [`interview-bank/README.md`](./interview-bank/README.md) |
| **Master Cheatsheets** | Consolidated quick-reference sheets across subjects | [`cheatsheets/README.md`](./cheatsheets/README.md) |
| **Study Plans** | 7-day, 30-day, 8-week, and role-specific study schedules | [`study-plans/README.md`](./study-plans/README.md) |

---

## 1. DBMS (`dbms/`)

> **Entry Point:** [`dbms/README.md`](./dbms/README.md)

| Module | Focus | Link |
| :--- | :--- | :--- |
| `00-foundations` | File systems vs. DBMS, data models, schemas, three-schema architecture | [`dbms/00-foundations/README.md`](./dbms/00-foundations/README.md) |
| `01-er-and-relational-model` | ER diagrams, keys, relational algebra, integrity constraints | [`dbms/01-er-and-relational-model/README.md`](./dbms/01-er-and-relational-model/README.md) |
| `02-sql-essentials` | Joins, subqueries, views, window functions, CTEs (conceptual) | [`dbms/02-sql-essentials/README.md`](./dbms/02-sql-essentials/README.md) |
| `03-normalisation` | Functional dependencies, 1NF–BCNF, 4NF/5NF, lossless join | [`dbms/03-normalisation/README.md`](./dbms/03-normalisation/README.md) |
| `04-transactions-and-concurrency` | ACID, schedules, serialisability, 2PL, MVCC, isolation levels | [`dbms/04-transactions-and-concurrency/README.md`](./dbms/04-transactions-and-concurrency/README.md) |
| `05-recovery` | Failures, write-ahead logging (WAL), ARIES, checkpoints | [`dbms/05-recovery/README.md`](./dbms/05-recovery/README.md) |
| `06-storage-and-indexing` | Disk/page layout, B-Trees, B+ Trees, hash indexing, bitmap/GIN | [`dbms/06-storage-and-indexing/README.md`](./dbms/06-storage-and-indexing/README.md) |
| `07-query-processing` | Query lifecycle, cost estimation, join algorithms, query plans | [`dbms/07-query-processing/README.md`](./dbms/07-query-processing/README.md) |
| `08-distributed-and-nosql` | Replication, sharding, CAP/PACELC, NoSQL families, NewSQL | [`dbms/08-distributed-and-nosql/README.md`](./dbms/08-distributed-and-nosql/README.md) |
| `09-interview-bank` | 160+ graded DBMS interview questions | [`dbms/09-interview-bank/README.md`](./dbms/09-interview-bank/README.md) |
| `10-cheatsheets` | DBMS quick-reference sheets and formulas | [`dbms/10-cheatsheets/README.md`](./dbms/10-cheatsheets/README.md) |

---

## 2. Operating Systems (`operating-systems/`)

> **Entry Point:** [`operating-systems/README.md`](./operating-systems/README.md)

| Module | Focus | Link |
| :--- | :--- | :--- |
| `00-foundations` | Kernel vs. user mode, system calls, interrupts, OS architectures | [`operating-systems/00-foundations/README.md`](./operating-systems/00-foundations/README.md) |
| `01-processes` | PCB, process states, context switching, `fork`/`exec`, IPC | [`operating-systems/01-processes/README.md`](./operating-systems/01-processes/README.md) |
| `02-threads` | User vs. kernel threads, threading models, thread pools, TLS | [`operating-systems/02-threads/README.md`](./operating-systems/02-threads/README.md) |
| `03-cpu-scheduling` | FCFS, SJF/SRTF, Round Robin, MLFQ, Linux CFS/EEVDF, numericals | [`operating-systems/03-cpu-scheduling/README.md`](./operating-systems/03-cpu-scheduling/README.md) |
| `04-synchronisation` | Race conditions, mutexes, semaphores, monitors, classic problems | [`operating-systems/04-synchronisation/README.md`](./operating-systems/04-synchronisation/README.md) |
| `05-deadlocks` | Coffman conditions, RAG, Banker's algorithm, detection & recovery | [`operating-systems/05-deadlocks/README.md`](./operating-systems/05-deadlocks/README.md) |
| `06-memory-management` | Paging, segmentation, TLB, EAT, page replacement, thrashing | [`operating-systems/06-memory-management/README.md`](./operating-systems/06-memory-management/README.md) |
| `07-storage-and-file-systems` | Disk scheduling, RAID, VFS, inodes, journaling, copy-on-write | [`operating-systems/07-storage-and-file-systems/README.md`](./operating-systems/07-storage-and-file-systems/README.md) |
| `08-protection-and-security` | Access matrix, ACLs vs. capabilities, privilege separation | [`operating-systems/08-protection-and-security/README.md`](./operating-systems/08-protection-and-security/README.md) |
| `09-virtualisation-and-containers` | Hypervisors, namespaces, cgroups, container internals | [`operating-systems/09-virtualisation-and-containers/README.md`](./operating-systems/09-virtualisation-and-containers/README.md) |
| `10-linux-in-practice` | `/proc`, signals, strace/lsof, OOM killer, cgroups in Linux | [`operating-systems/10-linux-in-practice/README.md`](./operating-systems/10-linux-in-practice/README.md) |
| `11-interview-bank` | 156+ graded OS interview questions | [`operating-systems/11-interview-bank/README.md`](./operating-systems/11-interview-bank/README.md) |
| `12-cheatsheets` | OS quick-reference sheets and numerical formulas | [`operating-systems/12-cheatsheets/README.md`](./operating-systems/12-cheatsheets/README.md) |

---

## 3. Computer Networks (`computer-networks/`)

> **Entry Point:** [`computer-networks/README.md`](./computer-networks/README.md)

| Module | Focus | Link |
| :--- | :--- | :--- |
| `00-foundations` | Topologies, OSI vs. TCP/IP, encapsulation, delays & throughput | [`computer-networks/00-foundations/README.md`](./computer-networks/00-foundations/README.md) |
| `01-physical-and-data-link` | Framing, CRC, Hamming, ARQ, CSMA/CD, Ethernet, VLANs, STP, ARP | [`computer-networks/01-physical-and-data-link/README.md`](./computer-networks/01-physical-and-data-link/README.md) |
| `02-network-layer` | IPv4/CIDR, VLSM subnetting, NAT, ICMP, OSPF/BGP, IPv6, DHCP | [`computer-networks/02-network-layer/README.md`](./computer-networks/02-network-layer/README.md) |
| `03-transport-layer` | Ports/sockets, UDP, TCP handshake, flow & congestion control, QUIC | [`computer-networks/03-transport-layer/README.md`](./computer-networks/03-transport-layer/README.md) |
| `04-application-layer` | DNS, HTTP/1.1, HTTP/2, HTTP/3, WebSockets, gRPC, SMTP/IMAP | [`computer-networks/04-application-layer/README.md`](./computer-networks/04-application-layer/README.md) |
| `05-network-security` | TLS 1.3, PKI/X.509, VPN/IPsec/WireGuard, firewalls, DDoS defense | [`computer-networks/05-network-security/README.md`](./computer-networks/05-network-security/README.md) |
| `06-modern-networking` | CDN, anycast, SDN, service mesh, load balancing L4 vs. L7 | [`computer-networks/06-modern-networking/README.md`](./computer-networks/06-modern-networking/README.md) |
| `07-scenarios` | "What happens when you type a URL?", packet-drop debugging | [`computer-networks/07-scenarios/README.md`](./computer-networks/07-scenarios/README.md) |
| `08-interview-bank` | 160+ graded Computer Networks interview questions | [`computer-networks/08-interview-bank/README.md`](./computer-networks/08-interview-bank/README.md) |
| `09-cheatsheets` | Networking ports, headers, subnetting, and protocol cheatsheets | [`computer-networks/09-cheatsheets/README.md`](./computer-networks/09-cheatsheets/README.md) |

---

## 4. Cyber Security (`cyber-security/`)

> **Entry Point:** [`cyber-security/README.md`](./cyber-security/README.md)

| Module | Focus | Link |
| :--- | :--- | :--- |
| `00-foundations` | CIA/AAA, threat modeling (STRIDE), defense in depth, Zero Trust | [`cyber-security/00-foundations/README.md`](./cyber-security/00-foundations/README.md) |
| `01-cryptography` | Symmetric/asymmetric, hashing, MAC/HMAC, PKI, PQC (FIPS 203–205) | [`cyber-security/01-cryptography/README.md`](./cyber-security/01-cryptography/README.md) |
| `02-identity-and-access` | AuthN/AuthZ, MFA, RBAC/ABAC, OAuth 2.0, OIDC, SAML, NIST 800-63B | [`cyber-security/02-identity-and-access/README.md`](./cyber-security/02-identity-and-access/README.md) |
| `03-web-security` | OWASP Top 10:2025, XSS, CSRF, SQLi, SSRF, CORS, CSP | [`cyber-security/03-web-security/README.md`](./cyber-security/03-web-security/README.md) |
| `04-network-security` | IDS/IPS, WAF, segmentation, TLS inspection, DNS security | [`cyber-security/04-network-security/README.md`](./cyber-security/04-network-security/README.md) |
| `05-malware-and-endpoint` | Malware taxonomy, EDR, sandboxing, memory protections (ASLR/DEP) | [`cyber-security/05-malware-and-endpoint/README.md`](./cyber-security/05-malware-and-endpoint/README.md) |
| `06-application-security-and-sdlc` | Secure SDLC, SAST/DAST/SCA, SBOM, supply chain security | [`cyber-security/06-application-security-and-sdlc/README.md`](./cyber-security/06-application-security-and-sdlc/README.md) |
| `07-cloud-and-infrastructure-security` | Shared responsibility, IAM least privilege, secrets, container sec | [`cyber-security/07-cloud-and-infrastructure-security/README.md`](./cyber-security/07-cloud-and-infrastructure-security/README.md) |
| `08-defensive-operations` | SIEM/SOC, NIST SP 800-61 Rev. 3 incident response, forensics | [`cyber-security/08-defensive-operations/README.md`](./cyber-security/08-defensive-operations/README.md) |
| `09-governance-and-law` | NIST CSF 2.0, ISO 27001, SOC 2, GDPR, India DPDP Act | [`cyber-security/09-governance-and-law/README.md`](./cyber-security/09-governance-and-law/README.md) |
| `10-interview-bank` | 162+ graded Cyber Security interview questions | [`cyber-security/10-interview-bank/README.md`](./cyber-security/10-interview-bank/README.md) |
| `11-cheatsheets` | Security standards, OWASP, crypto, and defense cheatsheets | [`cyber-security/11-cheatsheets/README.md`](./cyber-security/11-cheatsheets/README.md) |

---

## 5. Object-Oriented Programming (`oop/`)

> **Entry Point:** [`oop/README.md`](./oop/README.md)

| Note / Module | Focus | Link |
| :--- | :--- | :--- |
| `00-oop-fundamentals` | Paradigm overview, state + behavior, object identity | [`oop/00-oop-fundamentals.md`](./oop/00-oop-fundamentals.md) |
| `01-classes-objects-constructors` | Blueprints, constructors, `this`/`self`, initialization | [`oop/01-classes-objects-constructors.md`](./oop/01-classes-objects-constructors.md) |
| `02-encapsulation-abstraction-inheritance-polymorphism` | Four pillars of OOP with mechanics and trade-offs | [`oop/02-encapsulation-abstraction-inheritance-polymorphism.md`](./oop/02-encapsulation-abstraction-inheritance-polymorphism.md) |
| `03-abstract-class-vs-interface` | Contracts vs. partial implementations, multiple inheritance | [`oop/03-abstract-class-vs-interface.md`](./oop/03-abstract-class-vs-interface.md) |
| `04-access-modifiers-static-final` | Visibility scopes, class-level members, immutability keywords | [`oop/04-access-modifiers-static-final.md`](./oop/04-access-modifiers-static-final.md) |
| `05-method-overloading-vs-overriding` | Compile-time vs. runtime dispatch, vtable mechanics | [`oop/05-method-overloading-vs-overriding.md`](./oop/05-method-overloading-vs-overriding.md) |
| `06-inheritance-types-and-diamond-problem` | MRO, virtual inheritance, interface default method conflicts | [`oop/06-inheritance-types-and-diamond-problem.md`](./oop/06-inheritance-types-and-diamond-problem.md) |
| `07-composition-vs-inheritance` | Has-a vs. is-a, fragile base class problem, delegation | [`oop/07-composition-vs-inheritance.md`](./oop/07-composition-vs-inheritance.md) |
| `08-object-lifecycle-and-memory` | Stack vs. heap, GC roots, destructors, RAII | [`oop/08-object-lifecycle-and-memory.md`](./oop/08-object-lifecycle-and-memory.md) |
| `09-exceptions` | Checked vs. unchecked, stack unwinding, exception safety | [`oop/09-exceptions.md`](./oop/09-exceptions.md) |
| `10-generics-concept` | Parametric polymorphism, type erasure vs. reification, variance | [`oop/10-generics-concept.md`](./oop/10-generics-concept.md) |
| `11-immutability` | Value objects, thread safety, defensive copying | [`oop/11-immutability.md`](./oop/11-immutability.md) |
| `12-equality-and-hashing-concept` | Reference vs. value equality, `equals`/`hashCode` contract | [`oop/12-equality-and-hashing-concept.md`](./oop/12-equality-and-hashing-concept.md) |
| `13-design-principles-link-to-08` | Bridge to SOLID & GoF patterns in `08-solid-design-patterns/` | [`oop/13-design-principles-link-to-08.md`](./oop/13-design-principles-link-to-08.md) |
| `14-language-specific-gotchas` | Java, Python, C++, TypeScript OOP edge cases | [`oop/14-language-specific-gotchas.md`](./oop/14-language-specific-gotchas.md) |
| `15-interview-bank` | 108+ graded OOP interview questions | [`oop/15-interview-bank/README.md`](./oop/15-interview-bank/README.md) |
| `16-cheatsheets` | OOP pillars, dispatch, and lifecycle cheatsheets | [`oop/16-cheatsheets/README.md`](./oop/16-cheatsheets/README.md) |

---

## 6. Machine Learning Core (`machine-learning-core/`)

> **Entry Point:** [`machine-learning-core/README.md`](./machine-learning-core/README.md)

| Module | Focus | Link |
| :--- | :--- | :--- |
| `00-foundations` | ML taxonomy, bias-variance trade-off, overfitting, data leakage | [`machine-learning-core/00-foundations/README.md`](./machine-learning-core/00-foundations/README.md) |
| `01-data-and-features` | Scaling, encoding, imputation, feature selection, dimensionality | [`machine-learning-core/01-data-and-features/README.md`](./machine-learning-core/01-data-and-features/README.md) |
| `02-supervised-algorithms` | Linear/logistic regression, trees, RF, GBDT, SVM, k-NN, Naive Bayes | [`machine-learning-core/02-supervised-algorithms/README.md`](./machine-learning-core/02-supervised-algorithms/README.md) |
| `03-unsupervised` | K-Means, hierarchical, DBSCAN, PCA, t-SNE/UMAP, anomaly detection | [`machine-learning-core/03-unsupervised/README.md`](./machine-learning-core/03-unsupervised/README.md) |
| `04-evaluation` | Confusion matrix, ROC-AUC, PR-AUC, F1, regression metrics, CV | [`machine-learning-core/04-evaluation/README.md`](./machine-learning-core/04-evaluation/README.md) |
| `05-optimisation` | Gradient descent variants, Adam, regularisation (L1/L2), loss funcs | [`machine-learning-core/05-optimisation/README.md`](./machine-learning-core/05-optimisation/README.md) |
| `06-deep-learning-basics` | MLP, backprop, activations, BatchNorm/LayerNorm, CNN, RNN/LSTM | [`machine-learning-core/06-deep-learning-basics/README.md`](./machine-learning-core/06-deep-learning-basics/README.md) |
| `07-nlp-cv-genai-overview` | Tokenisation, embeddings, Transformers, attention, RAG, LLMs | [`machine-learning-core/07-nlp-cv-genai-overview/README.md`](./machine-learning-core/07-nlp-cv-genai-overview/README.md) |
| `08-reinforcement-learning-basics` | MDP, Bellman equation, Q-learning, policy gradients, RLHF | [`machine-learning-core/08-reinforcement-learning-basics/README.md`](./machine-learning-core/08-reinforcement-learning-basics/README.md) |
| `09-mlops-and-ethics` | Model serving, drift monitoring, feature stores, fairness & privacy | [`machine-learning-core/09-mlops-and-ethics/README.md`](./machine-learning-core/09-mlops-and-ethics/README.md) |
| `10-interview-bank` | 128+ graded ML interview questions | [`machine-learning-core/10-interview-bank/README.md`](./machine-learning-core/10-interview-bank/README.md) |
| `11-cheatsheets` | ML algorithms, metrics, and optimisation cheatsheets | [`machine-learning-core/11-cheatsheets/README.md`](./machine-learning-core/11-cheatsheets/README.md) |

---

## 7. Computer Organization & Architecture (`computer-organization-and-architecture/`)

> **Entry Point:** [`computer-organization-and-architecture/README.md`](./computer-organization-and-architecture/README.md)

| Note / Module | Focus | Link |
| :--- | :--- | :--- |
| `00-number-systems-and-representation` | Binary, two's complement, IEEE 754 floating point, endianness | [`00-number-systems-and-representation.md`](./computer-organization-and-architecture/00-number-systems-and-representation.md) |
| `01-boolean-algebra-and-logic-gates` | De Morgan's laws, K-maps, universal gates (NAND/NOR) | [`01-boolean-algebra-and-logic-gates.md`](./computer-organization-and-architecture/01-boolean-algebra-and-logic-gates.md) |
| `02-combinational-and-sequential-circuits-overview` | Adders, muxes, flip-flops, registers, FSMs | [`02-combinational-and-sequential-circuits-overview.md`](./computer-organization-and-architecture/02-combinational-and-sequential-circuits-overview.md) |
| `03-cpu-organisation-and-instruction-cycle` | ALU, control unit, fetch-decode-execute, bus architecture | [`03-cpu-organisation-and-instruction-cycle.md`](./computer-organization-and-architecture/03-cpu-organisation-and-instruction-cycle.md) |
| `04-instruction-formats-and-addressing-modes` | 0/1/2/3-address formats, immediate, direct, indirect, indexed | [`04-instruction-formats-and-addressing-modes.md`](./computer-organization-and-architecture/04-instruction-formats-and-addressing-modes.md) |
| `05-risc-vs-cisc` | Load-store vs. memory-memory, fixed vs. variable length | [`05-risc-vs-cisc.md`](./computer-organization-and-architecture/05-risc-vs-cisc.md) |
| `06-pipelining-and-hazards` | 5-stage pipeline, structural/data/control hazards, forwarding | [`06-pipelining-and-hazards.md`](./computer-organization-and-architecture/06-pipelining-and-hazards.md) |
| `07-memory-hierarchy-and-cache` | Locality, direct/set/fully associative mapping, AMAT, write policies | [`07-memory-hierarchy-and-cache.md`](./computer-organization-and-architecture/07-memory-hierarchy-and-cache.md) |
| `08-virtual-memory-link-os` | Hardware MMU, page tables, TLB integration with OS | [`08-virtual-memory-link-os.md`](./computer-organization-and-architecture/08-virtual-memory-link-os.md) |
| `09-io-organisation-and-dma` | Programmed I/O, interrupt-driven I/O, DMA controller | [`09-io-organisation-and-dma.md`](./computer-organization-and-architecture/09-io-organisation-and-dma.md) |
| `10-performance-metrics-and-amdahl` | CPI, MIPS, Iron Law of CPU performance, Amdahl's Law | [`10-performance-metrics-and-amdahl.md`](./computer-organization-and-architecture/10-performance-metrics-and-amdahl.md) |
| `11-parallelism-and-multicore` | ILP, superscalar, SIMD, SMT, cache coherence (MESI) | [`11-parallelism-and-multicore.md`](./computer-organization-and-architecture/11-parallelism-and-multicore.md) |
| `12-interview-bank` | Graded COA interview questions | [`computer-organization-and-architecture/12-interview-bank/README.md`](./computer-organization-and-architecture/12-interview-bank/README.md) |
| `13-cheatsheets` | COA formulas, cache mapping, and pipeline cheatsheets | [`computer-organization-and-architecture/13-cheatsheets/README.md`](./computer-organization-and-architecture/13-cheatsheets/README.md) |

---

## 8. Software Engineering (`software-engineering/`)

> **Entry Point:** [`software-engineering/README.md`](./software-engineering/README.md)

| Note / Module | Focus | Link |
| :--- | :--- | :--- |
| `00-sdlc-models` | Waterfall, V-Model, Spiral, Iterative, Agile comparison | [`00-sdlc-models.md`](./software-engineering/00-sdlc-models.md) |
| `01-agile-scrum-and-kanban` | Scrum ceremonies, velocity, WIP limits, Kanban flow | [`01-agile-scrum-and-kanban.md`](./software-engineering/01-agile-scrum-and-kanban.md) |
| `02-requirements-engineering` | Functional vs. non-functional, user stories, SRS, MoSCoW | [`02-requirements-engineering.md`](./software-engineering/02-requirements-engineering.md) |
| `03-uml-and-design-basics` | Class, sequence, activity, state, and component diagrams | [`03-uml-and-design-basics.md`](./software-engineering/03-uml-and-design-basics.md) |
| `04-software-testing-levels-and-techniques` | Unit/integration/E2E, black vs. white box, coverage, test pyramid | [`04-software-testing-levels-and-techniques.md`](./software-engineering/04-software-testing-levels-and-techniques.md) |
| `05-version-control-concepts` | DAGs, branching strategies, rebase vs. merge, Gitflow vs. trunk | [`05-version-control-concepts.md`](./software-engineering/05-version-control-concepts.md) |
| `06-ci-cd-concepts` | Continuous integration, delivery vs. deployment, blue-green/canary | [`06-ci-cd-concepts.md`](./software-engineering/06-ci-cd-concepts.md) |
| `07-estimation-and-project-management` | Story points, COCOMO, PERT, critical path method | [`07-estimation-and-project-management.md`](./software-engineering/07-estimation-and-project-management.md) |
| `08-code-quality-and-reviews` | Coupling/cohesion, cyclomatic complexity, PR review practices | [`08-code-quality-and-reviews.md`](./software-engineering/08-code-quality-and-reviews.md) |
| `09-maintenance-and-technical-debt` | Lehman's laws, refactoring, managing technical debt | [`09-maintenance-and-technical-debt.md`](./software-engineering/09-maintenance-and-technical-debt.md) |
| `10-interview-bank` | Graded Software Engineering interview questions | [`software-engineering/10-interview-bank/README.md`](./software-engineering/10-interview-bank/README.md) |
| `11-cheatsheets` | SE models, testing, and Git/CI-CD cheatsheets | [`software-engineering/11-cheatsheets/README.md`](./software-engineering/11-cheatsheets/README.md) |

---

## 9. Theory of Computation & Compilers (`theory-of-computation-and-compilers/`)

> **Entry Point:** [`theory-of-computation-and-compilers/README.md`](./theory-of-computation-and-compilers/README.md)

| Note / Module | Focus | Link |
| :--- | :--- | :--- |
| `00-finite-automata-and-regular-expressions` | DFA, NFA, epsilon-NFA, pumping lemma, regular languages | [`00-finite-automata-and-regular-expressions.md`](./theory-of-computation-and-compilers/00-finite-automata-and-regular-expressions.md) |
| `01-context-free-grammars-and-pda` | CFGs, ambiguity, CNF, Pushdown Automata, Chomsky hierarchy | [`01-context-free-grammars-and-pda.md`](./theory-of-computation-and-compilers/01-context-free-grammars-and-pda.md) |
| `02-turing-machines-and-decidability` | Turing machines, halting problem, decidability, Rice's theorem | [`02-turing-machines-and-decidability.md`](./theory-of-computation-and-compilers/02-turing-machines-and-decidability.md) |
| `03-complexity-classes-p-np` | P, NP, NP-Complete, NP-Hard, polynomial-time reductions | [`03-complexity-classes-p-np.md`](./theory-of-computation-and-compilers/03-complexity-classes-p-np.md) |
| `04-compiler-phases` | Front-end, middle-end, back-end, interpreter vs. compiler vs. JIT | [`04-compiler-phases.md`](./theory-of-computation-and-compilers/04-compiler-phases.md) |
| `05-lexical-analysis` | Tokens, lexemes, patterns, DFA-based scanners | [`05-lexical-analysis.md`](./theory-of-computation-and-compilers/05-lexical-analysis.md) |
| `06-parsing-top-down-bottom-up` | LL(1), FIRST/FOLLOW, LR(0)/SLR/LALR, shift-reduce conflicts | [`06-parsing-top-down-bottom-up.md`](./theory-of-computation-and-compilers/06-parsing-top-down-bottom-up.md) |
| `07-symbol-tables-and-semantic-analysis` | Scope resolution, type checking, syntax-directed translation | [`07-symbol-tables-and-semantic-analysis.md`](./theory-of-computation-and-compilers/07-symbol-tables-and-semantic-analysis.md) |
| `08-intermediate-code-and-optimisation` | Three-address code, SSA, dead code elimination, loop invariants | [`08-intermediate-code-and-optimisation.md`](./theory-of-computation-and-compilers/08-intermediate-code-and-optimisation.md) |
| `09-code-generation-overview` | Instruction selection, register allocation (graph coloring) | [`09-code-generation-overview.md`](./theory-of-computation-and-compilers/09-code-generation-overview.md) |
| `10-interview-bank` | Graded TOC & Compilers interview questions | [`theory-of-computation-and-compilers/10-interview-bank/README.md`](./theory-of-computation-and-compilers/10-interview-bank/README.md) |
| `11-cheatsheets` | Automata, Chomsky hierarchy, and parsing cheatsheets | [`theory-of-computation-and-compilers/11-cheatsheets/README.md`](./theory-of-computation-and-compilers/11-cheatsheets/README.md) |

---

## 10. DSA Concepts (`dsa-concepts/`)

> **Entry Point:** [`dsa-concepts/README.md`](./dsa-concepts/README.md)

| Note / Module | Focus | Link |
| :--- | :--- | :--- |
| `00-complexity-analysis` | Big-O, Omega, Theta, Master Theorem, amortized analysis | [`00-complexity-analysis.md`](./dsa-concepts/00-complexity-analysis.md) |
| `01-arrays-strings-linked-lists` | Contiguous memory, dynamic arrays, singly/doubly linked lists | [`01-arrays-strings-linked-lists.md`](./dsa-concepts/01-arrays-strings-linked-lists.md) |
| `02-stacks-queues-hashing` | LIFO/FIFO, monotonic stacks, hash functions, collision resolution | [`02-stacks-queues-hashing.md`](./dsa-concepts/02-stacks-queues-hashing.md) |
| `03-trees-and-heaps` | Binary trees, BST, AVL/Red-Black, Tries, binary heaps | [`03-trees-and-heaps.md`](./dsa-concepts/03-trees-and-heaps.md) |
| `04-graphs-and-traversals` | BFS, DFS, topological sort, Dijkstra, Bellman-Ford, MST, Union-Find | [`04-graphs-and-traversals.md`](./dsa-concepts/04-graphs-and-traversals.md) |
| `05-sorting-and-searching` | Merge/Quick/Heap/Counting sort, stability, binary search variants | [`05-sorting-and-searching.md`](./dsa-concepts/05-sorting-and-searching.md) |
| `06-recursion-dp-greedy-backtracking` | Memoization vs. tabulation, greedy choice, pruning | [`06-recursion-dp-greedy-backtracking.md`](./dsa-concepts/06-recursion-dp-greedy-backtracking.md) |
| `07-interview-bank` | Graded DSA concepts interview questions | [`dsa-concepts/07-interview-bank/README.md`](./dsa-concepts/07-interview-bank/README.md) |

---

## 11. System Design Fundamentals (`system-design-fundamentals/`)

> **Entry Point:** [`system-design-fundamentals/README.md`](./system-design-fundamentals/README.md)

| Note / Module | Focus | Link |
| :--- | :--- | :--- |
| `00-scalability-basics` | Vertical vs. horizontal scaling, statelessness, bottlenecks | [`00-scalability-basics.md`](./system-design-fundamentals/00-scalability-basics.md) |
| `01-load-balancing` | L4 vs. L7, consistent hashing, health checks, algorithms | [`01-load-balancing.md`](./system-design-fundamentals/01-load-balancing.md) |
| `02-caching` | Cache-aside, write-through/back, eviction (LRU/LFU), stampede | [`02-caching.md`](./system-design-fundamentals/02-caching.md) |
| `03-databases-at-scale` | Read replicas, sharding strategies, hot keys, federation | [`03-databases-at-scale.md`](./system-design-fundamentals/03-databases-at-scale.md) |
| `04-cap-and-consistency` | CAP, PACELC, eventual vs. strong consistency, quorum (W+R>N) | [`04-cap-and-consistency.md`](./system-design-fundamentals/04-cap-and-consistency.md) |
| `05-message-queues` | Pub/sub, point-to-point, at-least-once, DLQs, idempotency | [`05-message-queues.md`](./system-design-fundamentals/05-message-queues.md) |
| `06-api-design-basics` | REST, GraphQL, gRPC, pagination, versioning, idempotency keys | [`06-api-design-basics.md`](./system-design-fundamentals/06-api-design-basics.md) |
| `07-rate-limiting` | Token bucket, leaky bucket, fixed/sliding window, distributed limits | [`07-rate-limiting.md`](./system-design-fundamentals/07-rate-limiting.md) |
| `08-back-of-the-envelope-estimation` | QPS, bandwidth, storage, powers of 2, latency numbers | [`08-back-of-the-envelope-estimation.md`](./system-design-fundamentals/08-back-of-the-envelope-estimation.md) |
| `09-reliability-and-observability` | SLIs/SLOs/SLAs, circuit breakers, logs/metrics/traces | [`09-reliability-and-observability.md`](./system-design-fundamentals/09-reliability-and-observability.md) |
| `10-common-design-questions-outlines` | Structured outlines for URL shortener, feed, chat, rate limiter | [`10-common-design-questions-outlines.md`](./system-design-fundamentals/10-common-design-questions-outlines.md) |
| `11-interview-bank` | Graded System Design interview questions | [`system-design-fundamentals/11-interview-bank/README.md`](./system-design-fundamentals/11-interview-bank/README.md) |
