# System Design Track Conventions (`SD_CONVENTIONS.md`)

> Authoring standard for `09-system-design/`, extending repository conventions from `07-cs-fundamentals/` and `08-solid-design-patterns/`.

---

## 1. Core Principles

1. **Markdown-Only Deliverable:** Zero `.py`, `.js`, `.ts`, `.java`, or non-`.md` files inside `09-system-design/` (except `LICENSE`). Estimation scripts and traffic-spike simulations run in `E:\Learning\SD-scratch\` and exact results are pasted into notes.
2. **No Application Code:** Concepts, Mermaid/ASCII diagrams, reasoning, worked estimations, and short interface/pseudocode sketches only.
3. **Mandatory Unexpected-Traffic Focus:** Every component, pattern, problem, and case-study note explicitly explains how it behaves under **10x and 100x load** and unexpected spikes (flash crowds, viral content, retry storms, thundering herds, live events).
4. **Source Discipline (`DOCUMENTED` / `INFERRED` / `OUR DESIGN`):**
   - Every real-world case study (`09-case-studies-famous-applications/`) visibly separates **DOCUMENTED** (cited public paper/blog/talk with year and URL), **INFERRED** (explicit engineering deduction), and **OUR DESIGN** (first-principles design).
   - Never fabricate company QPS, user counts, or internal architectures. When public figures are unavailable, use clearly labeled **illustrative** numbers.
   - Paraphrase in own words; never copy text or diagrams from courses/books.
5. **Estimation & Simulation Standards:**
   - State assumptions explicitly (DAU, peak factor e.g. 3x–10x, read:write ratio, payload size).
   - Show units at every step and round sensibly (powers of 10).
   - Label all spike-simulation outputs `"simulation, illustrative"`.
6. **Mermaid Diagrams:** Keep diagrams readable (`<= ~15` nodes per diagram; split large architectures into focused flows) and include a brief legend.
7. **Cross-Linking (Do Not Duplicate):**
   - Summary CS concepts -> `../../07-cs-fundamentals/system-design-fundamentals/README.md`
   - Idempotency, queues, caching, auth recipes -> `../../06-project-patterns/README.md`
   - Nginx/Docker/AWS/Linux -> `../../04-devops/`
   - SQL -> `../../01-languages/sql/README.md`
   - Redis & MongoDB integration -> `../../03-backend/nodejs/README.md`
   - LLM serving & RAG -> `../../05-ai/ai-in-applications/README.md`
   - SOLID & GoF for LLD -> `../../08-solid-design-patterns/README.md`
