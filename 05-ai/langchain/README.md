# LangChain (`langchain/`)

> **Scope:** Dual-language (**Python & TypeScript**) LLM application engineering with **LangChain v1.x**: shared setup & swappable provider interfaces written once, followed by concept-first notes covering messages, runnables/LCEL, structured outputs, tool calling, retrieval/RAG, `create_agent` / `createAgent` middleware, LangGraph-backed memory, production observability, and end-to-end recipes.

---

## Verified Baseline (`E:\Learning\LC-scratch\`)

| Runtime | Core Packages | Supporting Packages |
| :--- | :--- | :--- |
| **Python `3.14.0`** | `langchain 1.6.0`, `langchain-core 1.9.4` | `langgraph 1.3.3`, `pydantic 2.14.4` |
| **Node `v24.11.1`** | `langchain ^1.6.11`, `@langchain/core ^1.5.4` | `@langchain/langgraph ^1.8.0`, `zod ^4.6.7`, `typescript ^7.0.2`, `vitest ^5.1.2` |

- **Current v1.x Paradigm:** Agents use `create_agent` (Python) / `createAgent` (TypeScript) with `AgentMiddleware` hooks (`before_model`, `modify_model_request` / `modifyModelRequest`, `after_model`, `wrap_tool_call`). Legacy `AgentExecutor`, `LLMChain`, `RetrievalQA`, and `ConversationBufferMemory` are deprecated (`langchain-classic` in Python) and covered only in migration/pitfall notes.
- **Setup Once, Link Everywhere Rule:** Package installation, `.env` loading (`MODEL_NAME` — never hard-coded model IDs), provider interfaces (`Protocol` in Python, `interface` in TypeScript), and deterministic fake/mock chat models + embeddings live **once** in [`00-setup/`](./00-setup/README.md). Every topic note imports or references those shared helpers without repeating boilerplate.

---

## Module Map (`00`–`09`)

| # | Module | Focus | Link |
| :-: | :--- | :--- | :--- |
| **00** | `00-setup/` | Ecosystem map, v1.x migration, Python & TS setup, provider `Protocol`/`interface` & fake models, `.env` (`MODEL_NAME`), parity table | [`00-setup/README.md`](./00-setup/README.md) |
| **01** | `01-core/` | Messages & `content_blocks`, chat models, prompts, Runnables/LCEL, structured output (Pydantic v2 / Zod), tools, streaming, caching, fallbacks | [`01-core/README.md`](./01-core/README.md) |
| **02** | `02-retrieval/` | Document loaders, text splitters, embeddings, vector store interfaces, retrievers, RAG chains vs agentic RAG, citations, RAG evaluation | [`02-retrieval/README.md`](./02-retrieval/README.md) |
| **03** | `03-agents-and-tools/` | Tool schemas, `create_agent` / `createAgent`, middleware & guardrails, human-in-the-loop (`interrupt` / `Command`), MCP adapters, SQL/API/sandboxed tools, loop limits | [`03-agents-and-tools/README.md`](./03-agents-and-tools/README.md) |
| **04** | `04-memory/` | Chat history stores, summarization middleware, session/thread management (`thread_id`), long-term memory pointers | [`04-memory/README.md`](./04-memory/README.md) |
| **05** | `05-production/` | LangSmith tracing & datasets, offline evals, testing with fakes, Redis caching & queues, prompt-injection defense, serving, OpenTelemetry, resilience, version pinning | [`05-production/README.md`](./05-production/README.md) |
| **06** | `06-integrations-guide/` | Quick comparison tables for model providers, vector stores, tools/toolkits, and component selection criteria | [`06-integrations-guide/README.md`](./06-integrations-guide/README.md) |
| **07** | `07-recipes/` | End-to-end recipes: Document QA with citations, SQL analytics agent, support ticket triage, research assistant, structured extraction, streaming chat API, MCP tool client | [`07-recipes/README.md`](./07-recipes/README.md) |
| **08** | `08-interview/` | Dual-language LangChain v1.x interview question bank (fundamentals, agents, RAG, production, system design) | [`08-interview/README.md`](./08-interview/README.md) |
| **09** | `09-cheatsheets/` | LangChain v1.x API quick-reference cheatsheet & streaming events / v0.x-to-v1.x migration guide | [`09-cheatsheets/README.md`](./09-cheatsheets/README.md) |

---

## Track Navigation & Guides

- **Full Topic Index:** [`INDEX.md`](./INDEX.md)
- **Role-Based Learning Paths:** [`ROADMAP.md`](./ROADMAP.md)
- **A–Z Terminology:** [`GLOSSARY.md`](./GLOSSARY.md)
- **Authoring & Verification Rules:** [`CONTRIBUTING.md`](./CONTRIBUTING.md)

---

## Prerequisites & Cross-Track Links

### Language & AI Foundations
- **Python Setup:** [`01-languages/python/00-setup/README.md`](../../01-languages/python/00-setup/README.md)
- **TypeScript Track:** [`01-languages/typescript/README.md`](../../01-languages/typescript/README.md)
- **Machine Learning Foundations:** [`05-ai/machine-learning/README.md`](../machine-learning/README.md)
- **Stateful Workflows & Multi-Agent Graphs:** [`05-ai/langgraph/README.md`](../langgraph/README.md)
- **Data Ingestion & Advanced Indexing:** [`05-ai/llamaindex/README.md`](../llamaindex/README.md)

### Backend Serving & Infrastructure
- **FastAPI AI & ML Serving (Python):** [`03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
- **NestJS AI & LLM Integration (TypeScript):** [`03-backend/nestjs/05-advanced/08-ai-and-llm/README.md`](../../03-backend/nestjs/05-advanced/08-ai-and-llm/README.md)
- **Node.js Redis Service (Caching & Queues):** [`03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)

---

## Learning Outcomes

After completing this track, you will be able to:
1. Build composable LLM pipelines and `create_agent` / `createAgent` workflows in both Python and TypeScript without duplicating setup or provider wiring.
2. Enforce typed structured outputs (Pydantic v2 / Zod) and deterministic tool-calling contracts with middleware guardrails.
3. Implement retrieval-augmented generation (RAG) with citations, swappable vector stores, and offline evaluation suites using fake models.
4. Deploy resilient, observable LLM services with LangSmith/OpenTelemetry tracing, Redis response caching, and Redis-backed async queues.

---

**Navigation:** [Prev Track: Machine Learning](../machine-learning/README.md) | [05-ai Index](../INDEX.md) | [Track Index](./INDEX.md) | [Next Track: LangGraph](../langgraph/README.md)
