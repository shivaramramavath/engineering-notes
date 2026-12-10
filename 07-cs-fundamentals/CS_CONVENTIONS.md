# CS Fundamentals Conventions (`CS_CONVENTIONS.md`)

> **Scope:** Concept, theory, interview questions & answers, and worked numericals only (`07-cs-fundamentals/`). No projects or long application code.

---

## 1. Repository & Markdown-Only Rules
1. **Markdown Only:** Only `.md` files (plus `LICENSE`) may exist under `07-cs-fundamentals/`. Zero `.py`, `.js`, `.sql`, `.c`, or `.json` files in the repo.
2. **Short Illustrative Snippets:** SQL, shell commands, pseudocode, packet diagrams, and formulas belong inside fenced code blocks with an explicit language tag (`sql`, `pseudo`, `text`, `mermaid`, `bash`).
3. **Numerical Verification:** Every numerical problem (CPU scheduling, page replacement, disk scheduling, Banker's algorithm, EAT, cache mapping, subnetting/VLSM, CRC, sliding window, TCP throughput, FD closure/candidate keys, B+ tree height, Amdahl's law, confusion matrix) is verified in `E:\Learning\cs-scratch\` outside the repo and pasted as worked steps.
4. **Cross-Linking (No Duplication):**
   - SQL practice -> `../../01-languages/sql/`
   - ML coding depth -> `../../05-ai/machine-learning/` (or sibling ML notes if present)
   - Linux administration -> `../../04-devops/linux/`
   - Networking in practice / Nginx / Docker -> `../../04-devops/nginx/`, `../../04-devops/docker/`
   - SOLID & Design Patterns -> `../../08-solid-design-patterns/`
   - Auth flows & project patterns -> `../../06-project-patterns/auth/`

---

## 2. Theory & Interview Q&A Standard
1. **Theory Order:** One-line definition -> Why it exists -> Intuition & analogy -> Step-by-step mechanics (Mermaid/ASCII diagram) -> Formal definition/formula -> Worked example/numerical -> Advantages/disadvantages/trade-offs -> Comparison table -> Real-world usage -> Common misconceptions -> Quick revision (bullets + 1-minute spoken answer).
2. **Interview Questions (Section 12):** Every topic note includes **8–15** distinct questions graded `[Basic]`, `[Intermediate]`, or `[Advanced]`, each containing:
   - The question
   - **Concise Answer** (2–5 sentences, spoken aloud)
   - **Go Deeper** (fuller explanation/table/example)
   - **Likely Follow-ups** (short Q&A)
   - **Common Trap / Wrong Answer**
3. **Cyber Security Safety Rule:** Defensive and educational framing only. Explain attacks conceptually with minimal harmless illustrations paired with prevention; no working exploit chains, malware code, credential-theft steps, or operational payload lists.
4. **Editorial Judgement Tag:** Any interview-importance rating (`core` / `common` / `advanced`) or "Top 100" selection is labeled `[editorial judgement]`; never invent "asked at company X" claims.
