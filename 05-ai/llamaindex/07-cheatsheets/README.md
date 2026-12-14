# 07 — Cheatsheets, Parity & Decision Choosers (`07-cheatsheets/`)

> **Scope:** High-density, dual-language (**Python & TypeScript**) quick-reference cheatsheets for LlamaIndex core APIs (`Settings`, `Document`/`TextNode`, `VectorStoreIndex`, `StorageContext`, `Workflow`/`@step`, `FunctionTool`/`tool()`, `instrumentation`), honest Python-vs-TS parity, index/retriever/workflow choosers, evaluation recipes, and `ServiceContext` -> `Settings` migration.

---

## Contents

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-llamaindex-api-cheatsheet.md`](./00-llamaindex-api-cheatsheet.md) | Side-by-side Python & TypeScript API quick reference (`Settings` through `instrumentation`) | Complete |
| 01 | [`01-parity-choosers-and-recipes.md`](./01-parity-choosers-and-recipes.md) | Python-vs-TS parity matrix, index/retriever/workflow choosers, evaluation & `ServiceContext` migration | Complete |

---

## Prerequisites
- Shared setup & offline fake providers: [`00-setup/03-setup-python.md`](../00-setup/03-setup-python.md), [`00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md), [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

## Learning Outcomes
After reviewing this module, you will be able to:
1. Map any core LlamaIndex Python API (`llama-index-core 0.14.26`, `llama-index-workflows 2.26.1`) to its exact TypeScript counterpart (`llamaindex ^0.12.1`, `@llamaindex/workflow ^1.1.24`) or hybrid FastAPI boundary.
2. Select the right index, retriever, workflow pattern, and evaluation recipe for a given latency, accuracy, and language constraint.
3. Migrate legacy `ServiceContext` codebases cleanly to `Settings` or explicit dependency injection.

---

**Navigation:** [Prev: Interview Prep](../06-interview/README.md) | [Track Index](../README.md) | [Next: LlamaIndex Track](../README.md)
