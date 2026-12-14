# Contributing to `05-ai/llamaindex/` (`CONTRIBUTING.md`)

> Authoring, honest TypeScript parity, `Settings` configuration, and scratch-verification rules for the LlamaIndex track. Every note must follow [`LI_CONVENTIONS.md`](./LI_CONVENTIONS.md) and [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md).

---

## 1. Core Authoring Rules

1. **Markdown-Only Inside Repo:**
   - Never create `.py`, `.ts`, `.js`, `.json`, or lockfiles inside `05-ai/llamaindex/`. All code examples live inside fenced Markdown code blocks.
2. **Dual-Language Parity (Python AND TypeScript):**
   - Every topic note must include both **Python Implementation** and **TypeScript Implementation** sections, plus a **Python vs TypeScript Differences & Parity** comparison table.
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
     - Further Reading (verified official URLs from [`LI_FACTS.md`](./LI_FACTS.md))
3. **Honest TypeScript Parity Rule:**
   - LlamaIndex Python (`llama-index-core`) is the reference implementation.
   - `run-llama/LlamaIndexTS` (`llamaindex@0.12.x`, `@llamaindex/core@0.6.x`) is **archived/deprecated upstream** and lacks features such as `PropertyGraphIndex`, native `BM25Retriever`, `SubQuestionQueryEngine`, `RetrieverEvaluator`, and `AgentWorkflow`.
   - Every note must document TS status **honestly** in its parity table. Where TS lacks native support, provide either a clean `interface`-backed TS equivalent or a **hybrid TypeScript edge + Python FastAPI service** adapter.
4. **Setup Once, Link Everywhere:**
   - Never repeat `pip install`, `npm install`, or `.env` loading boilerplate outside [`00-setup/`](./00-setup/README.md).
   - Reference [`00-setup/03-setup-python.md`](./00-setup/03-setup-python.md), [`00-setup/04-setup-typescript.md`](./00-setup/04-setup-typescript.md), [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](./00-setup/05-provider-interface-and-fake-llm-and-embedder.md), and [`00-setup/06-settings-and-global-configuration.md`](./00-setup/06-settings-and-global-configuration.md).
5. **No `ServiceContext` as Current:**
   - Never teach `ServiceContext` or `set_global_service_context()` as current; always use `Settings` (`Settings.llm`, `Settings.embed_model`, `Settings.chunk_size`) or explicit dependency injection.
6. **No Hard-Coded Model IDs (`MODEL_NAME` Rule):**
   - Always read `MODEL_NAME` from environment/config (`os.environ["MODEL_NAME"]` / `process.env.MODEL_NAME`) or use the shared `MockLLM` / `FakeLLM` in offline verified examples. Never hard-code vendor model IDs in prose or snippets.
7. **Hygiene & Navigation:**
   - Every folder must have a `README.md`.
   - Every note must end with a `**Navigation:**` footer using valid relative `.md` links.
   - References to planned tracks (such as `` `05-ai/rag/` (planned) ``) must remain plain text so relative link checks stay at `0` errors.
   - Zero unfinished placeholder placeholders. Do not edit `LI_PROGRESS.md`, `LI_SCORES.md`, or `LI_FINAL_REPORT.md` from topic authoring tasks.

---

## 2. Verification Workflow (`E:\Learning\LI-scratch\`)

All runnable Python and TypeScript examples must be verified in the external scratch workspace `E:\Learning\LI-scratch\` before pasting outputs into notes:

- **Python Verification:**
  - Run scripts using `E:\Learning\LI-scratch\py\.venv\Scripts\python.exe`.
  - Paste exact observed output under `**Observed Output (Python, scratch-verified):**`.
- **TypeScript Verification:**
  - Run type checks (`npx tsc --noEmit`), scripts (`node --experimental-strip-types`), or tests (`npx vitest run`) in `E:\Learning\LI-scratch\ts\`.
  - Paste exact observed output under `**Observed Output (TypeScript, scratch-verified):**`.
- **External Services:**
  - Examples requiring `LlamaParse` / LlamaCloud keys, Docker vector DBs, Redis, or live LLM judges must be explicitly labeled `"unverified (requires API key / external service)"` unless executed against a running service.

---

## 3. Pre-Commit Checklist

- [ ] Note follows [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md)
- [ ] Both Python and TypeScript snippets are minimal, idiomatic, and free of repeated install/setup boilerplate
- [ ] TS parity is documented honestly (with `interface`-backed TS equivalent or FastAPI bridge where TS lacks native support)
- [ ] `Settings` (or explicit DI) used — zero `ServiceContext` taught as current
- [ ] No hard-coded model IDs (`MODEL_NAME` or `MockLLM`/`FakeLLM` used)
- [ ] No `.py`, `.ts`, `.js`, or `.json` files created inside `05-ai/llamaindex/`
- [ ] All relative `.md` links resolve cleanly and zero unfinished placeholder markers remain

---

**Navigation:** [Track README](./README.md) | [Full Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Glossary](./GLOSSARY.md)
