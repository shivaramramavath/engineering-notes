# Contributing to `05-ai/langgraph/` (`CONTRIBUTING.md`)

> Authoring, dual-language parity, interrupt/idempotency, and verification rules for the LangGraph v1.x track. Every note must follow [`LG_CONVENTIONS.md`](./LG_CONVENTIONS.md) and [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md).

---

## 1. Core Authoring Rules

1. **Markdown-Only Inside Repo:**
   - Never create `.py`, `.ts`, `.js`, `.json`, or lockfiles inside `05-ai/langgraph/`. All code examples live inside fenced Markdown code blocks.
2. **Dual-Language Parity (Python AND TypeScript):**
   - Every topic note must include both **Python Implementation** and **TypeScript Implementation** sections demonstrating equivalent scenarios, plus a **Python vs TypeScript Differences & Parity** comparison table.
   - Follow [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md):
     - Concept & Mental Model (language-neutral)
     - Architecture & Flow (Mermaid)
     - Python Implementation & Observed Output
     - TypeScript Implementation & Observed Output
     - Python vs TypeScript Differences & Parity
     - Interfaces, Swappability & Caching (`Protocol` in Python, `interface` in TypeScript, Redis caching & queues)
     - Pitfalls & Best Practices table
     - When to Use (and When NOT to Use)
     - Interview Questions (`<details>`)
     - Further Reading (verified URLs from [`LG_FACTS.md`](./LG_FACTS.md))
3. **Setup Once, Link Everywhere:**
   - Never repeat `pip install`, `npm install`, or `.env` loading boilerplate outside [`00-setup/`](./00-setup/README.md).
   - Reference [`00-setup/02-setup-python.md`](./00-setup/02-setup-python.md), [`00-setup/03-setup-typescript.md`](./00-setup/03-setup-typescript.md), and [`00-setup/04-provider-interface-and-fake-model.md`](./00-setup/04-provider-interface-and-fake-model.md).
4. **No Hard-Coded Model IDs (`MODEL_NAME` Rule):**
   - Always read `MODEL_NAME` from environment/config (`os.environ["MODEL_NAME"]` / `process.env.MODEL_NAME`) or use the shared fake/deterministic models in offline verified examples. Never hard-code vendor model IDs in prose or snippets.
5. **Critical LangGraph Correctness Rules:**
   - **Deprecated Prebuilts:** Never teach `create_react_agent` / `createReactAgent` as current; point to `create_agent` / `createAgent` ([`../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md`](../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md)) or custom `StateGraph`.
   - **Interrupt & Resume Semantics:** Always state accurately that resuming via `Command(resume=...)` **re-executes the interrupted node from its start**. Never place non-idempotent side effects before `interrupt()` without wrapping them in `@task` / `task` or guarding with idempotency keys.
   - **State & Safety:** Always set `recursion_limit` / `recursionLimit` on cyclic graphs, keep state JSON/msgpack-serializable (never store DB connections or secrets in state), and document `LANGGRAPH_STRICT_MSGPACK=true` for production deserialization.
6. **Hygiene & Navigation:**
   - Every folder must have a `README.md`.
   - Every note must end with a `**Navigation:**` footer using valid relative `.md` links.
   - Zero unfinished placeholder markers or stub sections. Do not edit `LG_PROGRESS.md`, `LG_SCORES.md`, or `LG_FINAL_REPORT.md` from topic authoring tasks.

---

## 2. Verification Workflow (`E:\Learning\LG-scratch\`)

All runnable Python and TypeScript examples must be verified in the external scratch workspace `E:\Learning\LG-scratch\` before pasting outputs into notes:

- **Python Verification:**
  - Run scripts using `E:\Learning\LG-scratch\py\.venv\Scripts\python.exe`.
  - Paste exact observed output under `**Observed Output (Python, scratch-verified):**`.
- **TypeScript Verification:**
  - Run type checks (`npx tsc --noEmit`), scripts (`node --experimental-strip-types`), or tests (`npx vitest run`) in `E:\Learning\LG-scratch\ts\`.
  - Paste exact observed output under `**Observed Output (TypeScript, scratch-verified):**`.
- **External Services:**
  - Examples requiring Postgres, Redis, LangGraph Platform (`langgraph-api`), or live vendor API keys must be explicitly labeled `"unverified (requires external service)"` unless executed against a running service.

---

## 3. Pre-Commit Checklist

- [ ] Note follows [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md)
- [ ] Both Python and TypeScript snippets are minimal, idiomatic, and free of repeated install/setup boilerplate
- [ ] Interrupt/resume notes accurately explain node re-execution from start and idempotency
- [ ] No hard-coded model IDs (`MODEL_NAME` or fake model used)
- [ ] No `.py`, `.ts`, `.js`, or `.json` files created inside `05-ai/langgraph/`
- [ ] All relative `.md` links resolve cleanly and zero unfinished placeholder markers remain

---

**Navigation:** [Track README](./README.md) | [Full Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Glossary](./GLOSSARY.md)
