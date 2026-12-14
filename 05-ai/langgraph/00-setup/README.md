# 00 — Setup, Ecosystem & Parity (`00-setup/`)

> **Scope:** Single source of truth for LangGraph v1.x setup (Python 3.14 & Node 24 TypeScript), ecosystem boundaries, v0-to-v1 agent migration, swappable `ChatProvider` + fake models, graph visualization, and Python/TypeScript parity.

---

## Module Contents

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [00-langgraph-ecosystem-and-when-to-use-it.md](./00-langgraph-ecosystem-and-when-to-use-it.md) | When to use LangGraph vs `create_agent` vs plain SDK; MIT core vs Platform license; Mermaid decision map | Complete |
| 01 | [01-versions-and-migration-guide.md](./01-versions-and-migration-guide.md) | Migrating deprecated `create_react_agent` / `createReactAgent` to `create_agent` / `createAgent` or custom `StateGraph` | Complete |
| 02 | [02-setup-python.md](./02-setup-python.md) | Python `3.14` workspace, `langgraph`, `langgraph-checkpoint-sqlite`, `ruff`, `mypy`, `pytest` (written once) | Complete |
| 03 | [03-setup-typescript.md](./03-setup-typescript.md) | Node `24` ESM workspace, `@langchain/langgraph`, `@langchain/langgraph-checkpoint-sqlite`, `zod`, `tsc`, `vitest` (written once) | Complete |
| 04 | [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md) | Graph-ready `ChatProvider` + deterministic `FakeChatProvider` wired into `StateGraph` (scratch-verified) | Complete |
| 05 | [05-dev-tooling-and-visualisation.md](./05-dev-tooling-and-visualisation.md) | `draw_mermaid()`, `draw_ascii()` (`grandalf`), `getGraphAsync().drawMermaid()`, and `langgraph dev` CLI | Complete |
| 06 | [06-python-vs-typescript-parity-table.md](./06-python-vs-typescript-parity-table.md) | Full Python vs TypeScript parity: `StateGraph`, `Command`, `Send`, `interrupt`, Functional API, `CachePolicy`, deferred nodes, checkpointers | Complete |

---

## Shared Rules for All Subsequent Modules
1. **No Repeated Setup:** Never repeat `pip install`, `npm install`, or `.env` loading outside `02-setup-python.md` and `03-setup-typescript.md`.
2. **Swappable Models:** All runnable examples inject `ChatProvider` (`04-provider-interface-and-fake-model.md`) and use `FakeChatProvider` offline or `MODEL_NAME` in live runs—never hard-code model IDs.
3. **Interrupt & Serialization Discipline:** Resuming via `Command(resume=...)` re-executes the interrupted node from its start; keep state JSON/msgpack-serializable and enable `LANGGRAPH_STRICT_MSGPACK=true` in production.

---

**Navigation:** [Prev: LangGraph Track](../README.md) | [Track Index](../README.md) | [Next: 00 Ecosystem & When to Use](./00-langgraph-ecosystem-and-when-to-use-it.md)
