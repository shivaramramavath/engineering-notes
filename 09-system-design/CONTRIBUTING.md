# Contributing to `09-system-design/`

> Authoring standards, source discipline, verification rules, and hygiene checks for maintaining the System Design track.

---

## 1. Core Authoring Rules

1. **Markdown-Only Deliverable:**
   - Never create `.py`, `.js`, `.ts`, `.java`, or other non-`.md` source files inside `09-system-design/`.
   - All capacity calculations, probabilistic bounds (Bloom filters, HyperLogLog, consistent hashing), and traffic-spike simulations must be executed in `E:\Learning\SD-scratch\` using Python, with exact outputs pasted into the note.
2. **No Application Code:**
   - Focus on first-principles reasoning, trade-offs, worked capacity math, Mermaid/ASCII diagrams, and concise interface or pseudocode sketches (except in `12-low-level-design/`, which uses short Java interface sketches alongside Mermaid class/sequence diagrams).
3. **Mandatory Unexpected-Traffic Focus:**
   - Every component, pattern, design problem, and case study must explicitly analyze behavior under **10x and 100x load** and unexpected traffic patterns (flash crowds, viral spikes, cache stampedes, retry storms, thundering herds, live events).
4. **Do Not Duplicate Companion Tracks:**
   - Link to existing repository tracks instead of rewriting language syntax, Dockerfiles, or basic GoF pattern tutorials:
     - CS fundamentals summary: [`../07-cs-fundamentals/system-design-fundamentals/README.md`](../07-cs-fundamentals/system-design-fundamentals/README.md)
     - Implementation recipes: [`../06-project-patterns/README.md`](../06-project-patterns/README.md)
     - SOLID & GoF patterns: [`../08-solid-design-patterns/README.md`](../08-solid-design-patterns/README.md)
     - DevOps & containers: [`../04-devops/docker/README.md`](../04-devops/docker/README.md)
     - Backend integration: [`../03-backend/nodejs/README.md`](../03-backend/nodejs/README.md)
     - AI/RAG applications: [`../05-ai/ai-in-applications/README.md`](../05-ai/ai-in-applications/README.md)
     - SQL fundamentals: [`../01-languages/sql/README.md`](../01-languages/sql/README.md)

---

## 2. Source Discipline (`DOCUMENTED` / `INFERRED` / `OUR DESIGN`)

Every real-world case study in [`09-case-studies-famous-applications/`](./09-case-studies-famous-applications/README.md) must visibly separate claims into three categories:

| Label | Standard |
| :--- | :--- |
| **`DOCUMENTED`** | Directly verified from public engineering blogs, peer-reviewed papers, official documentation, or conference talks—always cite the **source and year** (with URL when available). |
| **`INFERRED`** | Explicit engineering deduction connecting documented components where internal details are not publicly disclosed. |
| **`OUR DESIGN`** | First-principles reference architecture and illustrative math designed to satisfy the stated scale and SLOs. |

- **Never fabricate company metrics:** Do not invent QPS, DAU, storage volumes, or internal architecture for any company. When public figures are unavailable, use clearly labeled **illustrative** assumptions.
- **Paraphrase everything:** Write explanations and diagrams from first principles in your own words; never copy prose or diagrams from external books or courses.

---

## 3. Estimation & Simulation Verification

- **Capacity Math:** State every assumption explicitly (DAU, peak-to-average multiplier such as 3x–10x, read:write ratio, payload size, retention period). Show units at every step and round sensibly (powers of 10).
- **Simulations:** Run spike, queuing, rate-limiter, or hashing simulations in `E:\Learning\SD-scratch\`. Paste exact numerical results into the note and label every simulated output as **`"simulation, illustrative"`**.

---

## 4. Diagram Standards

- Use **Mermaid** (`flowchart`, `sequenceDiagram`, `classDiagram`, `stateDiagram-v2`) or clean ASCII diagrams.
- Keep each Mermaid diagram focused and readable (**`<= ~15` nodes** per diagram). Split large end-to-end systems into smaller, focused sub-diagrams (e.g., write path vs. read path vs. failure path).
- Always include a brief **legend** explaining abbreviations, async vs. sync edges, or critical-path highlights.
- Quote node labels containing parentheses or brackets (e.g., `api["API Gateway (L7)"]`).

---

## 5. Templates (`_templates/`)

Use the matching template when adding or updating a note:

| Template | Use Case |
| :--- | :--- |
| [`_templates/concept-template.md`](./_templates/concept-template.md) | Core theory, foundational principles, and distributed systems concepts (`00`, `04`, `08`) |
| [`_templates/component-template.md`](./_templates/component-template.md) | Infrastructure building blocks and technology deep dives (`01`, `02`, `03`, `05`, `11`) |
| [`_templates/pattern-template.md`](./_templates/pattern-template.md) | Architectural and reliability patterns (`06`, `07`) |
| [`_templates/problem-template.md`](./_templates/problem-template.md) | Classic system design interview problems with worked capacity math and curveball Q&As (`10`) |
| [`_templates/case-study-template.md`](./_templates/case-study-template.md) | Real-world production system case studies with `DOCUMENTED` / `INFERRED` / `OUR DESIGN` separation (`09`) |
| [`_templates/lld-template.md`](./_templates/lld-template.md) | Object-oriented low-level design with SOLID mapping, concurrency notes, and class/sequence diagrams (`12`) |

---

## 6. Hygiene Checklist Before Submitting

- [ ] **File type:** Only `.md` files created inside `09-system-design/`.
- [ ] **No placeholders:** Zero `placeholder`, `unfilled`, or empty sections.
- [ ] **Valid links:** All relative links resolve to real files on disk; module `README.md` and `INDEX.md` are updated if a new note is added.
- [ ] **Navigation footer:** Every note ends with a `**Navigation:**` footer linking to Previous / Module `README.md` / Next.
- [ ] **Unexpected traffic & curveballs:** Component, pattern, problem, and case-study notes cover 10x/100x spikes; problems and case studies include 5–10 `<details>` curveball Q&As.
- [ ] **Clean metadata:** Do not manually edit progress-tracking meta-files unless explicitly maintaining track-wide audits.

---

**Navigation:** [Track Home](./README.md) | [Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Glossary](./GLOSSARY.md)
