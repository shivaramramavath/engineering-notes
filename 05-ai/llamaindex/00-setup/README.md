# 00 — Setup, Architecture & Parity (`00-setup/`)

> **Scope:** Shared Python (`3.14`) and TypeScript (`Node 24`, ESM) setup written once, LlamaIndex's data-centric mental model vs LangChain/LangGraph, honest Python vs TypeScript parity (`LlamaIndexTS` archived at `0.12.x`), `Settings` vs legacy `ServiceContext`, and offline `MockLLM` / `FakeLLM` provider interfaces.

---

## Contents

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-llamaindex-overview-and-how-it-differs-from-langchain.md`](./00-llamaindex-overview-and-how-it-differs-from-langchain.md) | Data-to-LLM mental model; LlamaIndex vs LangChain & LangGraph | Complete |
| 01 | [`01-python-vs-typescript-feature-parity-table.md`](./01-python-vs-typescript-feature-parity-table.md) | Honest parity matrix (`LlamaIndexTS` `0.12.x` archived); FastAPI bridge pattern | Complete |
| 02 | [`02-versions-and-migration-guide.md`](./02-versions-and-migration-guide.md) | `ServiceContext` -> `Settings`, `Workflow` & `AgentWorkflow`, `instrumentation` | Complete |
| 03 | [`03-setup-python.md`](./03-setup-python.md) | Python `3.14`, `llama-index-core`, `llama-index-workflows`, `ruff`, `mypy`, `pytest` | Complete |
| 04 | [`04-setup-typescript.md`](./04-setup-typescript.md) | Node `24` ESM, `llamaindex`, `@llamaindex/core`, `@llamaindex/workflow`, `zod`, `tsc`, `vitest` | Complete |
| 05 | [`05-provider-interface-and-fake-llm-and-embedder.md`](./05-provider-interface-and-fake-llm-and-embedder.md) | `LlmProvider` / `EmbedderProvider` boundaries; verified `MockLLM` / `FakeLLM` | Complete |
| 06 | [`06-settings-and-global-configuration.md`](./06-settings-and-global-configuration.md) | `Settings.llm`, `Settings.embed_model`, `chunk_size`, `MODEL_NAME` vs explicit DI | Complete |

---

## Prerequisites
- Basic Python (`3.12+`, verified on `3.14.0`) and/or TypeScript (`Node 22+`, verified on `Node 24.11.1`).
- Optional background: [`langchain/`](../../langchain/README.md) and [`langgraph/`](../../langgraph/README.md).

## Learning Outcomes
After completing this module, you will be able to:
1. Explain when to choose LlamaIndex (data indexing/retrieval-first) vs LangChain or LangGraph.
2. Navigate Python-first vs TypeScript-supported LlamaIndex features honestly and bridge gaps with a FastAPI service.
3. Run offline, deterministic LlamaIndex pipelines in both Python and TypeScript using `Settings` or explicit dependency injection.

---

**Navigation:** [Prev: LlamaIndex Track](../README.md) | [Track Index](../README.md) | [Next: Overview & Comparison](./00-llamaindex-overview-and-how-it-differs-from-langchain.md)
