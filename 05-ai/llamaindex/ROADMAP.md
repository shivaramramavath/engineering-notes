# LlamaIndex Learning Roadmap (`ROADMAP.md`)

> Role-based learning paths through `05-ai/llamaindex/` with realistic time estimates. Every path starts from [`00-setup/`](./00-setup/README.md) so you never repeat boilerplate.

---

## Path Overview

| Role Path | Target Audience | Estimated Time | Primary Focus |
| :--- | :--- | :---: | :--- |
| **1. Python RAG Engineer** | Python engineers building ingestion, hybrid retrieval, and evaluated RAG pipelines | **14–18 hours** | `00-setup`, `01-core`, `02-rag`, `04-production/01–03` |
| **2. Event-Driven Workflow Builder** | Engineers orchestrating multi-step agents, HITL pauses, and MCP tools with `Workflow` | **10–14 hours** | `00-setup`, `01-core/05–07`, `03-agents-and-workflows`, `04-production/00, 05` |
| **3. Hybrid TS+FastAPI Architect** | TypeScript/Next.js teams pairing a TS edge with a Python LlamaIndex service | **12–16 hours** | `00-setup/01, 04–06`, `02-rag/02, 04, 11, 13`, `03-agents-and-workflows/02–03`, `04-production/03–07`, `05-recipes` |
| **4. Interview Prep** | Candidates preparing for AI/RAG/Agentic Systems interviews | **6–8 hours** | `00-setup/00–02`, `01-core/00–05`, `02-rag/01, 04, 08, 10–11`, `03-agents-and-workflows/02–04`, `06-interview`, `07-cheatsheets` |

---

## Path 1: Python RAG Engineer (14–18 hours)

1. **Stage 1 — Setup, `Settings` & Core Primitives (4–5 hours):**
   - [`00-setup/00-llamaindex-overview-and-how-it-differs-from-langchain.md`](./00-setup/00-llamaindex-overview-and-how-it-differs-from-langchain.md)
   - [`00-setup/02-versions-and-migration-guide.md`](./00-setup/02-versions-and-migration-guide.md) & [`00-setup/03-setup-python.md`](./00-setup/03-setup-python.md)
   - [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](./00-setup/05-provider-interface-and-fake-llm-and-embedder.md) & [`00-setup/06-settings-and-global-configuration.md`](./00-setup/06-settings-and-global-configuration.md)
   - [`01-core/00-documents-nodes-and-metadata.md`](./01-core/00-documents-nodes-and-metadata.md) & [`01-core/01-node-parsers-and-chunking.md`](./01-core/01-node-parsers-and-chunking.md)
   - [`01-core/02-index-types-compared.md`](./01-core/02-index-types-compared.md) & [`01-core/03-storage-contexts-and-persistence.md`](./01-core/03-storage-contexts-and-persistence.md)
   - [`01-core/04-response-synthesizers-and-modes.md`](./01-core/04-response-synthesizers-and-modes.md) & [`01-core/05-query-engines-vs-chat-engines.md`](./01-core/05-query-engines-vs-chat-engines.md)
2. **Stage 2 — Ingestion, Hybrid Retrieval & GraphRAG (7–9 hours):**
   - [`02-rag/00-readers-and-parsing.md`](./02-rag/00-readers-and-parsing.md) & [`02-rag/01-ingestion-pipelines.md`](./02-rag/01-ingestion-pipelines.md)
   - [`02-rag/02-vector-store-integrations-behind-an-interface.md`](./02-rag/02-vector-store-integrations-behind-an-interface.md) & [`02-rag/03-retrievers-and-postprocessors.md`](./02-rag/03-retrievers-and-postprocessors.md)
   - [`02-rag/04-bm25-and-hybrid-search.md`](./02-rag/04-bm25-and-hybrid-search.md) & [`02-rag/05-query-fusion.md`](./02-rag/05-query-fusion.md)
   - [`02-rag/06-query-transforms-and-routing.md`](./02-rag/06-query-transforms-and-routing.md) & [`02-rag/07-metadata-filtering-and-auto-retrieval.md`](./02-rag/07-metadata-filtering-and-auto-retrieval.md)
   - [`02-rag/08-sub-question-and-multi-document-agents.md`](./02-rag/08-sub-question-and-multi-document-agents.md) & [`02-rag/11-graph-and-property-graph-indexes.md`](./02-rag/11-graph-and-property-graph-indexes.md)
   - [`02-rag/13-caching-and-incremental-indexing.md`](./02-rag/13-caching-and-incremental-indexing.md)
3. **Stage 3 — Evaluation, Testing & Caching (3–4 hours):**
   - [`02-rag/10-evaluation-modules.md`](./02-rag/10-evaluation-modules.md)
   - [`04-production/01-testing-with-mock-llms.md`](./04-production/01-testing-with-mock-llms.md) & [`04-production/02-evaluation-in-ci.md`](./04-production/02-evaluation-in-ci.md)
   - [`04-production/03-cost-latency-and-caching-with-redis.md`](./04-production/03-cost-latency-and-caching-with-redis.md)

---

## Path 2: Event-Driven Workflow Builder (10–14 hours)

1. **Stage 1 — Core Engines, Memory & Instrumentation (2.5–3.5 hours):**
   - [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](./00-setup/05-provider-interface-and-fake-llm-and-embedder.md)
   - [`01-core/05-query-engines-vs-chat-engines.md`](./01-core/05-query-engines-vs-chat-engines.md)
   - [`01-core/06-memory.md`](./01-core/06-memory.md) & [`01-core/07-callbacks-and-instrumentation.md`](./01-core/07-callbacks-and-instrumentation.md)
2. **Stage 2 — Tools, `Workflow` & Multi-Agent Handoffs (5–7 hours):**
   - [`03-agents-and-workflows/00-tools-and-function-tools.md`](./03-agents-and-workflows/00-tools-and-function-tools.md) & [`03-agents-and-workflows/01-query-engine-tools.md`](./03-agents-and-workflows/01-query-engine-tools.md)
   - [`03-agents-and-workflows/02-workflows-events-and-steps.md`](./03-agents-and-workflows/02-workflows-events-and-steps.md)
   - [`03-agents-and-workflows/03-agent-workflows-and-multi-agent-handoff.md`](./03-agents-and-workflows/03-agent-workflows-and-multi-agent-handoff.md)
   - [`03-agents-and-workflows/04-human-in-the-loop-workflows.md`](./03-agents-and-workflows/04-human-in-the-loop-workflows.md)
   - [`03-agents-and-workflows/05-mcp-integration.md`](./03-agents-and-workflows/05-mcp-integration.md)
   - [`03-agents-and-workflows/06-agent-memory-and-state.md`](./03-agents-and-workflows/06-agent-memory-and-state.md) & [`03-agents-and-workflows/07-error-handling-and-retries.md`](./03-agents-and-workflows/07-error-handling-and-retries.md)
3. **Stage 3 — Observability & Serving (2.5–3.5 hours):**
   - [`04-production/00-tracing-and-observability.md`](./04-production/00-tracing-and-observability.md)
   - [`04-production/05-serving.md`](./04-production/05-serving.md)

---

## Path 3: Hybrid TS+FastAPI Architect (12–16 hours)

1. **Stage 1 — Honest Parity & Dual-Language Setup (2.5–3 hours):**
   - [`00-setup/01-python-vs-typescript-feature-parity-table.md`](./00-setup/01-python-vs-typescript-feature-parity-table.md)
   - [`00-setup/03-setup-python.md`](./00-setup/03-setup-python.md) & [`00-setup/04-setup-typescript.md`](./00-setup/04-setup-typescript.md)
   - [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](./00-setup/05-provider-interface-and-fake-llm-and-embedder.md)
2. **Stage 2 — Swappable Boundaries & Python-Heavy Features (4.5–6 hours):**
   - [`02-rag/02-vector-store-integrations-behind-an-interface.md`](./02-rag/02-vector-store-integrations-behind-an-interface.md)
   - [`02-rag/04-bm25-and-hybrid-search.md`](./02-rag/04-bm25-and-hybrid-search.md) & [`02-rag/11-graph-and-property-graph-indexes.md`](./02-rag/11-graph-and-property-graph-indexes.md)
   - [`02-rag/13-caching-and-incremental-indexing.md`](./02-rag/13-caching-and-incremental-indexing.md)
   - [`03-agents-and-workflows/02-workflows-events-and-steps.md`](./03-agents-and-workflows/02-workflows-events-and-steps.md) & [`03-agents-and-workflows/03-agent-workflows-and-multi-agent-handoff.md`](./03-agents-and-workflows/03-agent-workflows-and-multi-agent-handoff.md)
3. **Stage 3 — Production Serving, Redis & Recipes (5–7 hours):**
   - [`04-production/03-cost-latency-and-caching-with-redis.md`](./04-production/03-cost-latency-and-caching-with-redis.md) & [`04-production/04-security.md`](./04-production/04-security.md)
   - [`04-production/05-serving.md`](./04-production/05-serving.md) & [`04-production/06-ingestion-workers-with-redis-queues.md`](./04-production/06-ingestion-workers-with-redis-queues.md)
   - [`04-production/07-deployment-options.md`](./04-production/07-deployment-options.md)
   - [`05-recipes/README.md`](./05-recipes/README.md)

---

## Path 4: Interview Prep (6–8 hours)

1. **Architecture, Parity & Migration (1.5 hours):**
   - [`00-setup/00-llamaindex-overview-and-how-it-differs-from-langchain.md`](./00-setup/00-llamaindex-overview-and-how-it-differs-from-langchain.md)
   - [`00-setup/01-python-vs-typescript-feature-parity-table.md`](./00-setup/01-python-vs-typescript-feature-parity-table.md) & [`00-setup/02-versions-and-migration-guide.md`](./00-setup/02-versions-and-migration-guide.md)
2. **Core, RAG & Workflows High-Yield Topics (3 hours):**
   - [`01-core/00-documents-nodes-and-metadata.md`](./01-core/00-documents-nodes-and-metadata.md), [`01-core/02-index-types-compared.md`](./01-core/02-index-types-compared.md), [`01-core/04-response-synthesizers-and-modes.md`](./01-core/04-response-synthesizers-and-modes.md), [`01-core/05-query-engines-vs-chat-engines.md`](./01-core/05-query-engines-vs-chat-engines.md)
   - [`02-rag/01-ingestion-pipelines.md`](./02-rag/01-ingestion-pipelines.md), [`02-rag/04-bm25-and-hybrid-search.md`](./02-rag/04-bm25-and-hybrid-search.md), [`02-rag/10-evaluation-modules.md`](./02-rag/10-evaluation-modules.md), [`02-rag/11-graph-and-property-graph-indexes.md`](./02-rag/11-graph-and-property-graph-indexes.md)
   - [`03-agents-and-workflows/02-workflows-events-and-steps.md`](./03-agents-and-workflows/02-workflows-events-and-steps.md) & [`03-agents-and-workflows/04-human-in-the-loop-workflows.md`](./03-agents-and-workflows/04-human-in-the-loop-workflows.md)
3. **Question Bank & Cheatsheets (1.5–3.5 hours):**
   - [`06-interview/00-llamaindex-interview-bank.md`](./06-interview/00-llamaindex-interview-bank.md)
   - [`07-cheatsheets/00-llamaindex-api-cheatsheet.md`](./07-cheatsheets/00-llamaindex-api-cheatsheet.md) & [`07-cheatsheets/01-parity-choosers-and-recipes.md`](./07-cheatsheets/01-parity-choosers-and-recipes.md)

---

**Navigation:** [Track README](./README.md) | [Full Index](./INDEX.md) | [Glossary](./GLOSSARY.md) | [Contributing](./CONTRIBUTING.md)
