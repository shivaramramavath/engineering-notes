# Contributing to CS Fundamentals (`CONTRIBUTING.md`)

> **Summary:** Guidelines, templates, and verification rules for adding or updating notes in `07-cs-fundamentals/`.

---

## Table of Contents

- [1. Core Rules](#1-core-rules)
- [2. Templates](#2-templates)
- [3. Numerical Verification Workflow](#3-numerical-verification-workflow)
- [4. Authoritative Citation & Fact-Checking Rule](#4-authoritative-citation--fact-checking-rule)
- [5. Quality Checklist Before Submitting](#5-quality-checklist-before-submitting)

---

## 1. Core Rules

All contributions must follow [`CS_CONVENTIONS.md`](./CS_CONVENTIONS.md):

1. **Strict Markdown-Only Repository:**
   - Only `.md` files (plus `LICENSE`) may exist inside `07-cs-fundamentals/`.
   - **Never** commit `.py`, `.js`, `.sql`, `.c`, `.json`, or binary files inside `07-cs-fundamentals/`.
   - Short illustrative snippets (SQL, pseudocode, packet layouts, formulas, shell commands) belong inside fenced code blocks with an explicit language tag (`sql`, `pseudo`, `text`, `mermaid`, `bash`).
2. **No Duplication Across Sibling Tracks:**
   - Link to sibling tracks rather than duplicating hands-on tutorials:
     - SQL drills $\rightarrow$ [`01-languages/sql/`](../01-languages/sql/)
     - SOLID & Design Patterns $\rightarrow$ [`08-solid-design-patterns/`](../08-solid-design-patterns/)
     - Auth & Project Patterns $\rightarrow$ [`06-project-patterns/`](../06-project-patterns/)
     - Linux / Docker / Nginx $\rightarrow$ [`04-devops/linux/`](../04-devops/linux/), [`04-devops/docker/`](../04-devops/docker/), [`04-devops/nginx/`](../04-devops/nginx/)
3. **Defensive Cyber Security Framing:**
   - Security notes must use defensive and educational framing only. Explain vulnerabilities conceptually with minimal harmless illustrations paired with mitigations—never working exploit chains, malware, or credential-theft instructions.
4. **Editorial Judgement Transparency:**
   - Label any interview-importance rating (`Core` / `Common` / `Advanced`) or "Top 100" list as `[Editorial judgement]`. Never fabricate "asked at company X" claims.

---

## 2. Templates

Use the templates in `_templates/` for all new content:

| Template | When to Use | Link |
| :--- | :--- | :--- |
| **Concept Note** | Any new theory + interview Q&A topic note (14 required sections, 8–15 graded Qs) | [`_templates/cs-concept-template.md`](./_templates/cs-concept-template.md) |
| **Interview Bank** | Subject or cross-subject interview question banks with rapid-fire tables & `<details>` Q&A | [`_templates/interview-bank-template.md`](./_templates/interview-bank-template.md) |
| **Worked Numericals** | Dedicated numerical formula sheets and step-by-step worked problems | [`_templates/numericals-template.md`](./_templates/numericals-template.md) |

Every module folder must also include a `README.md` containing:
- Title & scope
- Contents table with `Complete` status
- Learning outcomes, prerequisites, and next module link

---

## 3. Numerical Verification Workflow

Every quantitative problem (CPU scheduling, page replacement, Effective Access Time, Banker's algorithm, cache mapping, subnetting/VLSM, CRC, TCP throughput, FD closure, B+ tree height, Amdahl's Law, confusion matrix) must be verified before publishing:

1. **Run a throwaway script outside the repo:** Place verification scripts in `E:\Learning\cs-scratch\` (outside `07-cs-fundamentals/`).
2. **Double-check edge cases:** Verify units (bits vs. bytes, ms vs. ns, base-2 vs. base-10), rounding, and boundary conditions.
3. **Paste worked steps into Markdown:** Transcribe the verified step-by-step derivation and final answer into Section 6 or Section 13 of the `.md` note.

---

## 4. Authoritative Citation & Fact-Checking Rule

- **Only cite authoritative sources** in Section 14 (*Further Reading*) and technical claims:
  - **Networking:** IETF RFCs (e.g., RFC 9293, RFC 8446, RFC 9000, RFC 9110–9114, RFC 1034/1035, RFC 4271).
  - **Security:** OWASP (`owasp.org`), NIST standards (CSF 2.0, SP 800-61 Rev. 3, SP 800-63B Rev. 4, FIPS 203–205).
  - **Databases & OS:** Official PostgreSQL/MySQL documentation, Linux kernel `man-pages`, POSIX specifications, and standard university textbooks.
- Check [`CS_FACTS.md`](./CS_FACTS.md) before writing version- or standard-sensitive claims so all notes remain consistent.

---

## 5. Quality Checklist Before Submitting

- [ ] File is `.md` only, placed in the correct subject/module directory.
- [ ] Follows `_templates/cs-concept-template.md` (all 14 numbered headings in exact order) or the appropriate `_templates/` file.
- [ ] Every code fence has a language tag (`sql`, `pseudo`, `text`, `mermaid`, `bash`).
- [ ] No unfinished placeholders or incomplete sections.
- [ ] All relative `.md` links resolve to existing files.
- [ ] Numericals verified in `E:\Learning\cs-scratch\` and shown step-by-step.
- [ ] Navigation footer (`Previous | Module Index | Next`) is accurate.
- [ ] Update the parent module's `README.md` contents table and [`INDEX.md`](./INDEX.md) if adding a new module or note.
