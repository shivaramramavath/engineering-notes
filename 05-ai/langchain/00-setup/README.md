# `00-setup/` — Shared Setup, Ecosystem & Provider Interfaces

> **Scope:** Everything you need to configure **once** before writing LangChain v1.x applications in **Python** and **TypeScript**: ecosystem architecture, v1.x migration boundaries, reproducible project setup, swappable provider interfaces (`Protocol` / `interface`) with verified fake models, environment/secret hygiene, and a Python-vs-TypeScript parity matrix.
> **Rule:** Later modules import and reference these shared patterns without repeating install commands, `.env` loading, or provider boilerplate.

---

## Module Contents

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [00-langchain-ecosystem-map.md](./00-langchain-ecosystem-map.md) | `langchain`, `langchain-core`, `langgraph`, `langsmith`, integrations, MCP adapters, Mermaid map | Complete |
| 01 | [01-versions-and-migration-guide.md](./01-versions-and-migration-guide.md) | `create_agent` / `createAgent` vs `AgentExecutor`, `langchain-classic`, LCEL `Runnable` role, memory deprecation | Complete |
| 02 | [02-setup-python.md](./02-setup-python.md) | Python 3.14, `uv` / venv, `pyproject.toml`, `ruff`, `mypy`, `pytest` (written once) | Complete |
| 03 | [03-setup-typescript.md](./03-setup-typescript.md) | Node 24 LTS, ESM, `tsconfig.json` strict, `zod`, `vitest` (written once) | Complete |
| 04 | [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md) | `ChatProvider` & `EmbeddingProvider` (`Protocol` / `interface`), verified fake models & embeddings | Complete |
| 05 | [05-environment-and-secrets.md](./05-environment-and-secrets.md) | `.env.example`, `MODEL_NAME` env var, never hard-coding model IDs, secret hygiene | Complete |
| 06 | [06-python-vs-typescript-parity-table.md](./06-python-vs-typescript-parity-table.md) | Feature-by-feature Python vs TypeScript parity, gaps, and workarounds | Complete |

---

## Prerequisites
- [`01-languages/python/`](../../../01-languages/python/00-setup/README.md) or [`01-languages/typescript/`](../../../01-languages/typescript/README.md)
- Verified local runtimes: Python `3.14+` and Node.js `24 LTS` (`22+` supported).

## Learning Outcomes
After completing `00-setup/`, you will be able to:
1. Map every LangChain package (`core`, `langchain`, `langgraph`, `langsmith`, provider integrations) to its exact responsibility.
2. Distinguish LangChain v1.x patterns (`create_agent` / `createAgent`, `AgentMiddleware`, LangGraph checkpointers) from deprecated `langchain-classic` patterns.
3. Bootstrap strict, testable Python and TypeScript workspaces once and run offline tests with swappable fake chat and embedding providers.

---

**Navigation:** [Track Index](../README.md) | [Module Index](./README.md) | [Next: Ecosystem Map](./00-langchain-ecosystem-map.md)
