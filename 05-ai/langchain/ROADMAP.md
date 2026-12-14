# LangChain Learning Roadmap (`ROADMAP.md`)

> Role-based learning paths through `05-ai/langchain/` with realistic time estimates. Every path starts with the shared `00-setup/` foundation so you never repeat boilerplate.

---

## Path Overview

| Role Path | Target Audience | Estimated Time | Primary Focus |
| :--- | :--- | :---: | :--- |
| **1. Python LLM Builder** | Backend / ML engineers using Python 3.12+ & FastAPI | **12–16 hours** | `00-setup`, `01-core`, `04-memory`, `05-production`, `07-recipes` |
| **2. TypeScript LLM Builder** | Full-stack / Node.js / NestJS engineers | **12–16 hours** | `00-setup`, `01-core`, `03-agents-and-tools`, `05-production`, `07-recipes` |
| **3. RAG & Agent Engineer** | Engineers building knowledge assistants & tool-using agents | **18–24 hours** | `00-setup` → `04-memory` + `06-integrations-guide` + `07-recipes` |
| **4. Interview Prep** | Candidates preparing for AI/LLM engineering interviews | **6–8 hours** | `00-setup/06`, `01-core/04–08`, `03-agents-and-tools/01–03`, `08-interview`, `09-cheatsheets` |

---

## Path 1: Python LLM Builder (12–16 hours)

1. **Stage 1 — Shared Setup & Interfaces (1.5 hours):**
   - [`00-setup/00-langchain-ecosystem-map.md`](./00-setup/00-langchain-ecosystem-map.md)
   - [`00-setup/02-setup-python.md`](./00-setup/02-setup-python.md)
   - [`00-setup/04-provider-interface-and-fake-model.md`](./00-setup/04-provider-interface-and-fake-model.md)
   - [`00-setup/05-environment-and-secrets.md`](./00-setup/05-environment-and-secrets.md)
2. **Stage 2 — Core Primitives & Typed Outputs (4–5 hours):**
   - [`01-core/00-messages-and-content-blocks.md`](./01-core/00-messages-and-content-blocks.md) → [`01-core/08-streaming-and-events.md`](./01-core/08-streaming-and-events.md)
   - Focus on [`01-core/04-runnables-and-lcel-and-where-it-fits.md`](./01-core/04-runnables-and-lcel-and-where-it-fits.md), [`01-core/05-structured-output.md`](./01-core/05-structured-output.md) (Pydantic v2), and [`01-core/15-errors-and-fallbacks.md`](./01-core/15-errors-and-fallbacks.md)
3. **Stage 3 — Agents, Memory & Production Serving (4–5 hours):**
   - [`03-agents-and-tools/01-agents-with-the-current-constructor.md`](./03-agents-and-tools/01-agents-with-the-current-constructor.md) (`create_agent`)
   - [`04-memory/00-chat-history-stores.md`](./04-memory/00-chat-history-stores.md) & [`04-memory/02-session-management.md`](./04-memory/02-session-management.md)
   - [`05-production/02-testing-with-fakes.md`](./05-production/02-testing-with-fakes.md), [`05-production/03-cost-latency-and-caching-with-redis.md`](./05-production/03-cost-latency-and-caching-with-redis.md), [`05-production/06-serving.md`](./05-production/06-serving.md)
   - Cross-link: [`03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
4. **Stage 4 — Applied Recipes (2.5–4.5 hours):**
   - [`07-recipes/04-structured-extraction-pipeline.md`](./07-recipes/04-structured-extraction-pipeline.md)
   - [`07-recipes/05-streaming-chat-api.md`](./07-recipes/05-streaming-chat-api.md)

---

## Path 2: TypeScript LLM Builder (12–16 hours)

1. **Stage 1 — Shared Setup & Interfaces (1.5 hours):**
   - [`00-setup/00-langchain-ecosystem-map.md`](./00-setup/00-langchain-ecosystem-map.md)
   - [`00-setup/03-setup-typescript.md`](./00-setup/03-setup-typescript.md)
   - [`00-setup/04-provider-interface-and-fake-model.md`](./00-setup/04-provider-interface-and-fake-model.md)
   - [`00-setup/06-python-vs-typescript-parity-table.md`](./00-setup/06-python-vs-typescript-parity-table.md)
2. **Stage 2 — Core Primitives & Zod Schemas (4–5 hours):**
   - [`01-core/01-chat-models-and-providers.md`](./01-core/01-chat-models-and-providers.md) → [`01-core/08-streaming-and-events.md`](./01-core/08-streaming-and-events.md)
   - [`01-core/14-async-patterns.md`](./01-core/14-async-patterns.md) & [`01-core/15-errors-and-fallbacks.md`](./01-core/15-errors-and-fallbacks.md)
3. **Stage 3 — `createAgent`, Middleware & MCP (4–5 hours):**
   - [`03-agents-and-tools/01-agents-with-the-current-constructor.md`](./03-agents-and-tools/01-agents-with-the-current-constructor.md) (`createAgent`)
   - [`03-agents-and-tools/02-middleware-and-guardrails.md`](./03-agents-and-tools/02-middleware-and-guardrails.md)
   - [`03-agents-and-tools/04-mcp-tools-via-adapters.md`](./03-agents-and-tools/04-mcp-tools-via-adapters.md) (`@langchain/mcp-adapters` v2.x)
   - Cross-links: [`03-backend/nestjs/05-advanced/08-ai-and-llm/README.md`](../../03-backend/nestjs/05-advanced/08-ai-and-llm/README.md), [`03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)
4. **Stage 4 — Applied Recipes (2.5–4.5 hours):**
   - [`07-recipes/05-streaming-chat-api.md`](./07-recipes/05-streaming-chat-api.md)
   - [`07-recipes/06-mcp-tool-client.md`](./07-recipes/06-mcp-tool-client.md)

---

## Path 3: RAG & Agent Engineer (18–24 hours)

1. **Stage 1 — Foundation (`00-setup/` + `01-core/`, 5–6 hours):**
   - Complete [`00-setup/README.md`](./00-setup/README.md) and core notes `00`–`08`, `10`, `11`, `15` in [`01-core/README.md`](./01-core/README.md).
2. **Stage 2 — Retrieval & Grounded RAG (`02-retrieval/`, 5–6 hours):**
   - Complete all 8 notes in [`02-retrieval/README.md`](./02-retrieval/README.md), from loaders and splitters to citations and offline RAG evaluation.
3. **Stage 3 — Agents, Middleware & Memory (`03-agents-and-tools/` + `04-memory/`, 5–7 hours):**
   - Complete [`03-agents-and-tools/README.md`](./03-agents-and-tools/README.md) and [`04-memory/README.md`](./04-memory/README.md).
   - Deepen stateful orchestration with [`../langgraph/README.md`](../langgraph/README.md).
4. **Stage 4 — Component Selection & End-to-End Recipes (`06-integrations-guide/` + `07-recipes/`, 3–5 hours):**
   - Review [`06-integrations-guide/03-choosing-components.md`](./06-integrations-guide/03-choosing-components.md).
   - Build [`07-recipes/00-document-qa-with-citations.md`](./07-recipes/00-document-qa-with-citations.md), [`07-recipes/01-sql-analytics-agent.md`](./07-recipes/01-sql-analytics-agent.md), and [`07-recipes/03-research-assistant.md`](./07-recipes/03-research-assistant.md).

---

## Path 4: Interview Prep (6–8 hours)

1. **Hour 1 — Architecture & Parity:**
   - [`00-setup/01-versions-and-migration-guide.md`](./00-setup/01-versions-and-migration-guide.md) (know why `create_agent` replaced `AgentExecutor`)
   - [`00-setup/06-python-vs-typescript-parity-table.md`](./00-setup/06-python-vs-typescript-parity-table.md)
2. **Hours 2–3 — Core & RAG Tradeoffs:**
   - [`01-core/04-runnables-and-lcel-and-where-it-fits.md`](./01-core/04-runnables-and-lcel-and-where-it-fits.md)
   - [`01-core/05-structured-output.md`](./01-core/05-structured-output.md)
   - [`02-retrieval/05-rag-chain-vs-agentic-rag.md`](./02-retrieval/05-rag-chain-vs-agentic-rag.md)
   - [`02-retrieval/07-evaluating-rag.md`](./02-retrieval/07-evaluating-rag.md)
3. **Hours 4–5 — Agents, Middleware & Production:**
   - [`03-agents-and-tools/02-middleware-and-guardrails.md`](./03-agents-and-tools/02-middleware-and-guardrails.md)
   - [`03-agents-and-tools/03-human-in-the-loop-basics.md`](./03-agents-and-tools/03-human-in-the-loop-basics.md)
   - [`05-production/03-cost-latency-and-caching-with-redis.md`](./05-production/03-cost-latency-and-caching-with-redis.md)
   - [`05-production/05-security-and-prompt-injection.md`](./05-production/05-security-and-prompt-injection.md)
4. **Hours 6–8 — Drills & Cheatsheets:**
   - [`08-interview/00-langchain-interview-bank.md`](./08-interview/00-langchain-interview-bank.md)
   - [`09-cheatsheets/00-langchain-api-cheatsheet.md`](./09-cheatsheets/00-langchain-api-cheatsheet.md)
   - [`09-cheatsheets/01-streaming-events-and-migration.md`](./09-cheatsheets/01-streaming-events-and-migration.md)

---

**Navigation:** [Track README](./README.md) | [Track Index](./INDEX.md) | [Glossary](./GLOSSARY.md) | [Contributing](./CONTRIBUTING.md)
