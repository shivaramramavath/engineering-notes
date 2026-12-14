# Contributing to `05-ai/langchain/` (`CONTRIBUTING.md`)

> Authoring, dual-language parity, and verification rules for the LangChain v1.x track. Every note must follow [`LC_CONVENTIONS.md`](./LC_CONVENTIONS.md) and [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md).

---

## 1. Core Authoring Rules

1. **Markdown-Only Inside Repo:**
   - Never create `.py`, `.ts`, `.js`, `.json`, or lockfiles inside `05-ai/langchain/`. All code examples live inside fenced Markdown blocks.
2. **Dual-Language Parity (Python AND TypeScript):**
   - Every topic note must include both **Python Implementation** and **TypeScript Implementation** sections, plus a **Python vs TypeScript Differences & Parity** comparison table.
   - Use [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md) for all topic notes:
     - Concept & Mental Model (language-neutral)
     - Architecture & Flow (Mermaid)
     - Python Implementation & Observed Output
     - TypeScript Implementation & Observed Output
     - Python vs TypeScript Differences & Parity
     - Interfaces, Swappability & Caching (`Protocol` in Python, `interface` in TypeScript, Redis caching & queues)
     - Pitfalls & Best Practices table
     - When to Use (and When NOT to Use)
     - Interview Questions (`<details>`)
     - Further Reading (verified URLs from [`LC_FACTS.md`](./LC_FACTS.md))
3. **Setup Once, Link Everywhere:**
   - Never repeat `pip install`, `npm install`, or `.env` loading boilerplate outside [`00-setup/`](./00-setup/README.md).
   - Reference [`00-setup/02-setup-python.md`](./00-setup/02-setup-python.md), [`00-setup/03-setup-typescript.md`](./00-setup/03-setup-typescript.md), and [`00-setup/04-provider-interface-and-fake-model.md`](./00-setup/04-provider-interface-and-fake-model.md).
4. **No Hard-Coded Model IDs (`MODEL_NAME` Rule):**
   - Always read `MODEL_NAME` from environment/config (`os.environ["MODEL_NAME"]` / `process.env.MODEL_NAME`) or use the shared fake/mock chat models in offline verified examples. Never hard-code vendor model IDs in prose or snippets.
5. **LangChain v1.x Current Patterns Only:**
   - Teach `create_agent` / `createAgent`, `AgentMiddleware`, LangGraph checkpointers, `content_blocks`, and `Runnable` composition.
   - Never teach deprecated v0.x APIs (`AgentExecutor`, `initialize_agent`, `LLMChain`, `RetrievalQA`, `ConversationBufferMemory`) as current patterns; mention them only in migration or pitfall notes (`langchain-classic`).
6. **Hygiene & Navigation:**
   - Every folder must have a `README.md`.
   - Every note must end with a `**Navigation:**` footer using valid relative `.md` links.
   - Zero unfinished placeholder markers or stub sections.

---

## 2. Verification Workflow (`E:\Learning\LC-scratch\`)

All runnable Python and TypeScript examples must be verified in the external scratch workspace `E:\Learning\LC-scratch\` before pasting outputs into notes:

- **Python Verification:**
  - Run scripts using `E:\Learning\LC-scratch\py\.venv\Scripts\python.exe`.
  - Paste exact observed output under `**Observed Output (Python, scratch-verified):**`.
- **TypeScript Verification:**
  - Run type checks (`npx tsc --noEmit`), scripts (`node`), or tests (`npx vitest run`) in `E:\Learning\LC-scratch\ts\`.
  - Paste exact observed output under `**Observed Output (TypeScript, scratch-verified):**`.
- **External Services:**
  - Any example requiring live vendor API keys, Docker/Redis, or LangSmith cloud calls must be explicitly labeled `"unverified (needs API key / external service)"` unless actually executed against a running service.

---

## 3. Pre-Commit Checklist

- [ ] Note follows [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md)
- [ ] Both Python and TypeScript snippets are minimal, idiomatic, and free of repeated install/setup boilerplate
- [ ] No hard-coded model IDs (`MODEL_NAME` or fake model used)
- [ ] No `.py`, `.ts`, `.js`, or `.json` files created inside `05-ai/langchain/`
- [ ] All relative `.md` links resolve cleanly and no unfinished placeholder markers remain

---

**Navigation:** [Track README](./README.md) | [Track Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Glossary](./GLOSSARY.md) | [LC Conventions](./LC_CONVENTIONS.md)
