# LangChain (`langchain/`)

> **Scope:** Dual-language (**Python & TypeScript**) LLM application engineering with LangChain: shared setup & swappable provider interfaces written once, followed by concept-first notes covering runnables/LCEL, prompts, chat models, structured output, tool calling, retrieval, memory/caching, middleware, and callbacks (`_templates/framework-note-template.md`).
> **Status:** Not started

---

## Contents (Planned)

| # | Module / Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | `00-setup/` | Shared Python & TypeScript setup, provider interfaces (`Protocol`/`interface`), fake/mock chat models, Redis cache helper | Not started |
| 01 | `01-core-runnables/` | Runnables/LCEL, prompts, chat models, streaming, batching, retries & fallbacks | Not started |
| 02 | `02-structured-and-tools/` | Structured outputs (Pydantic v2 / Zod), tool calling, tool error handling | Not started |
| 03 | `03-retrieval-and-memory/` | Document loaders, splitters, embeddings, vector store interfaces, chat history | Not started |
| 04 | `04-observability-and-recipes/` | Callbacks, tracing, Redis semantic/response caching, production recipes | Not started |

---

## Prerequisites
- [`01-languages/python/`](../../01-languages/python/00-setup/README.md) or [`01-languages/typescript/`](../../01-languages/typescript/README.md)

## Learning Outcomes
After completing this track, you will be able to:
1. Build composable LLM pipelines in both Python and TypeScript without duplicating setup or provider wiring.
2. Enforce typed structured outputs (Pydantic v2 / Zod) and deterministic tool-calling contracts.
3. Swap LLM providers, vector stores, and Redis caches cleanly behind interfaces.

---

**Navigation:** [Prev Track: Machine Learning](../machine-learning/README.md) | [05-ai Index](../INDEX.md) | [Next Track: LangGraph](../langgraph/README.md)
