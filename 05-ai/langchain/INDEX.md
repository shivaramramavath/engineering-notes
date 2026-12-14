# LangChain Track Index (`INDEX.md`)

> Complete map of all modules (`00`–`09`), notes, and root guides in `05-ai/langchain/`.

---

## Root Guides
- [`README.md`](./README.md) — Dual-language LangChain v1.x track overview, verified baseline, and cross-track links
- [`ROADMAP.md`](./ROADMAP.md) — Role-based learning paths with time estimates
- [`GLOSSARY.md`](./GLOSSARY.md) — A–Z LangChain v1.x glossary (50+ terms)
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — Authoring conventions, dual-language parity, and scratch verification workflow

---

## `00-setup/` — Environment, Interfaces & Parity
- **Module Overview:** [`00-setup/README.md`](./00-setup/README.md)
- [`00-langchain-ecosystem-map.md`](./00-setup/00-langchain-ecosystem-map.md) — Packages (`langchain`, `langchain-core`, `langgraph`, `langsmith`, MCP adapters)
- [`01-versions-and-migration-guide.md`](./00-setup/01-versions-and-migration-guide.md) — v1.x baseline and v0.x-to-v1.x replacements (`langchain-classic`)
- [`02-setup-python.md`](./00-setup/02-setup-python.md) — Shared Python environment & `.env` helper
- [`03-setup-typescript.md`](./00-setup/03-setup-typescript.md) — Shared TypeScript/Node 22+ setup & `vitest` harness
- [`04-provider-interface-and-fake-model.md`](./00-setup/04-provider-interface-and-fake-model.md) — Swappable `Protocol`/`interface` boundaries & deterministic fake models
- [`05-environment-and-secrets.md`](./00-setup/05-environment-and-secrets.md) — `MODEL_NAME`, API keys, and secret hygiene
- [`06-python-vs-typescript-parity-table.md`](./00-setup/06-python-vs-typescript-parity-table.md) — Feature-by-feature Python vs TypeScript parity matrix

---

## `01-core/` — Core Primitives & LCEL
- **Module Overview:** [`01-core/README.md`](./01-core/README.md)
- [`00-messages-and-content-blocks.md`](./01-core/00-messages-and-content-blocks.md) — `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`, `content_blocks`
- [`01-chat-models-and-providers.md`](./01-core/01-chat-models-and-providers.md) — Unified chat model interface & provider swapping
- [`02-model-parameters-retries-and-timeouts.md`](./01-core/02-model-parameters-retries-and-timeouts.md) — Temperature, max tokens, `.with_retry()` / `.withRetry()`, timeouts
- [`03-prompt-templates.md`](./01-core/03-prompt-templates.md) — `ChatPromptTemplate`, `MessagesPlaceholder`, partial variables
- [`04-runnables-and-lcel-and-where-it-fits.md`](./01-core/04-runnables-and-lcel-and-where-it-fits.md) — `RunnableSequence`, `RunnableParallel`, pipe `|` / `.pipe()`
- [`05-structured-output.md`](./01-core/05-structured-output.md) — `with_structured_output` / `withStructuredOutput` (Pydantic v2 / Zod)
- [`06-output-parsers.md`](./01-core/06-output-parsers.md) — `StrOutputParser`, `JsonOutputParser`, and when structured output is preferred
- [`07-tool-calling-basics.md`](./01-core/07-tool-calling-basics.md) — `@tool` / `tool()`, `bind_tools` / `bindTools`, tool-call loops
- [`08-streaming-and-events.md`](./01-core/08-streaming-and-events.md) — `.stream()`, `.astream()`, `.astream_events()` / `.streamEvents()`
- [`09-multimodal-inputs.md`](./01-core/09-multimodal-inputs.md) — Image/audio/document content blocks
- [`10-token-counting-and-message-trimming.md`](./01-core/10-token-counting-and-message-trimming.md) — `trim_messages` / `trimMessages`, token budgets
- [`11-caching-llm-calls.md`](./01-core/11-caching-llm-calls.md) — In-memory and Redis-backed LLM response caching
- [`12-rate-limits-and-concurrency.md`](./01-core/12-rate-limits-and-concurrency.md) — `.batch()` / `.abatch()`, `max_concurrency`, rate limiters
- [`13-callbacks-and-tracing-hooks.md`](./01-core/13-callbacks-and-tracing-hooks.md) — Callback handlers, run metadata, tags
- [`14-async-patterns.md`](./01-core/14-async-patterns.md) — `ainvoke`/`astream` in Python vs Promise/async-iterator patterns in TS
- [`15-errors-and-fallbacks.md`](./01-core/15-errors-and-fallbacks.md) — `.with_fallbacks()` / `.withFallbacks()`, error classification

---

## `02-retrieval/` — RAG & Vector Stores
- **Module Overview:** [`02-retrieval/README.md`](./02-retrieval/README.md)
- [`00-document-loaders.md`](./02-retrieval/00-document-loaders.md) — `Document` abstraction, text/PDF/web loaders
- [`01-text-splitters-compared.md`](./02-retrieval/01-text-splitters-compared.md) — Recursive character, markdown, and token-aware chunking
- [`02-embeddings.md`](./02-retrieval/02-embeddings.md) — `Embeddings` interface, fake embeddings, caching
- [`03-vector-store-interface-and-adapters.md`](./02-retrieval/03-vector-store-interface-and-adapters.md) — `VectorStore` port, in-memory & external adapters
- [`04-retrievers.md`](./02-retrieval/04-retrievers.md) — `BaseRetriever`, similarity vs MMR, metadata filtering
- [`05-rag-chain-vs-agentic-rag.md`](./02-retrieval/05-rag-chain-vs-agentic-rag.md) — Fixed two-step RAG vs tool-driven agentic retrieval
- [`06-citations-and-sources.md`](./02-retrieval/06-citations-and-sources.md) — Grounded answers with source IDs and structured citations
- [`07-evaluating-rag.md`](./02-retrieval/07-evaluating-rag.md) — Retrieval precision/recall, faithfulness, offline evals

---

## `03-agents-and-tools/` — Agents, Middleware & MCP
- **Module Overview:** [`03-agents-and-tools/README.md`](./03-agents-and-tools/README.md)
- [`00-tool-design-and-schemas.md`](./03-agents-and-tools/00-tool-design-and-schemas.md) — Deterministic tool contracts, docstrings, Pydantic/Zod schemas
- [`01-agents-with-the-current-constructor.md`](./03-agents-and-tools/01-agents-with-the-current-constructor.md) — `create_agent` (Python) and `createAgent` (TypeScript)
- [`02-middleware-and-guardrails.md`](./03-agents-and-tools/02-middleware-and-guardrails.md) — `AgentMiddleware`, PII redaction, `ToolErrorMiddleware`
- [`03-human-in-the-loop-basics.md`](./03-agents-and-tools/03-human-in-the-loop-basics.md) — `HumanInTheLoopMiddleware`, `interrupt`, `Command(resume=...)`
- [`04-mcp-tools-via-adapters.md`](./03-agents-and-tools/04-mcp-tools-via-adapters.md) — `langchain-mcp-adapters` & `@langchain/mcp-adapters` v2.x
- [`05-sql-and-api-tools.md`](./03-agents-and-tools/05-sql-and-api-tools.md) — Read-only SQL/REST tool wrappers and allowlists
- [`06-safe-code-execution.md`](./03-agents-and-tools/06-safe-code-execution.md) — Sandboxing untrusted code execution tools
- [`07-memory-and-state-link-to-langgraph.md`](./03-agents-and-tools/07-memory-and-state-link-to-langgraph.md) — Checkpointers, custom agent state, when to drop to LangGraph
- [`08-loop-limits-and-agent-errors.md`](./03-agents-and-tools/08-loop-limits-and-agent-errors.md) — `recursion_limit`, max-iteration guards, tool error recovery

---

## `04-memory/` — Conversation & Session Memory
- **Module Overview:** [`04-memory/README.md`](./04-memory/README.md)
- [`00-chat-history-stores.md`](./04-memory/00-chat-history-stores.md) — Checkpointers (`InMemorySaver` / `MemorySaver`) & persistent stores
- [`01-summarisation-memory.md`](./04-memory/01-summarisation-memory.md) — `SummarizationMiddleware` / `summarizationMiddleware`
- [`02-session-management.md`](./04-memory/02-session-management.md) — `thread_id` isolation, multi-tenant session keys
- [`03-long-term-memory-pointer.md`](./04-memory/03-long-term-memory-pointer.md) — Cross-thread `Store` / semantic memory (and LangGraph link)

---

## `05-production/` — Observability, Testing & Serving
- **Module Overview:** [`05-production/README.md`](./05-production/README.md)
- [`00-langsmith-tracing-and-datasets.md`](./05-production/00-langsmith-tracing-and-datasets.md) — Traces, feedback, and evaluation datasets
- [`01-offline-evals-and-regression-tests.md`](./05-production/01-offline-evals-and-regression-tests.md) — Deterministic CI regression suites
- [`02-testing-with-fakes.md`](./05-production/02-testing-with-fakes.md) — Unit/integration testing with fake models and embeddings
- [`03-cost-latency-and-caching-with-redis.md`](./05-production/03-cost-latency-and-caching-with-redis.md) — Redis prompt/embedding caching and token budgeting
- [`04-background-jobs-with-redis-queues.md`](./05-production/04-background-jobs-with-redis-queues.md) — Offloading ingestion, evals, and trace export to Redis queues
- [`05-security-and-prompt-injection.md`](./05-production/05-security-and-prompt-injection.md) — Input/output guardrails, tool authorization, injection defense
- [`06-serving.md`](./05-production/06-serving.md) — FastAPI & NestJS streaming endpoints
- [`07-observability-with-opentelemetry.md`](./05-production/07-observability-with-opentelemetry.md) — OpenTelemetry spans and metrics for LLM calls
- [`08-deployment-options.md`](./05-production/08-deployment-options.md) — Containers, serverless caveats, LangGraph Platform
- [`09-resilience-patterns.md`](./05-production/09-resilience-patterns.md) — Circuit breakers, retries, fallbacks, graceful degradation
- [`10-upgrades-and-version-pinning.md`](./05-production/10-upgrades-and-version-pinning.md) — Pinning `langchain` / `@langchain/core` and upgrade checklists

---

## `06-integrations-guide/` — Component Selection
- **Module Overview:** [`06-integrations-guide/README.md`](./06-integrations-guide/README.md)
- [`00-providers-quick-table.md`](./06-integrations-guide/00-providers-quick-table.md) — Model provider comparison (OpenAI, Anthropic, Google, local)
- [`01-vector-stores-quick-table.md`](./06-integrations-guide/01-vector-stores-quick-table.md) — Vector store tradeoffs (pgvector, Qdrant, Chroma, Redis, Pinecone)
- [`02-tools-and-toolkits-quick-table.md`](./06-integrations-guide/02-tools-and-toolkits-quick-table.md) — Built-in toolkits vs MCP servers vs custom tools
- [`03-choosing-components.md`](./06-integrations-guide/03-choosing-components.md) — Decision matrix: plain SDK vs LangChain vs LangGraph vs LlamaIndex

---

## `07-recipes/` — End-to-End Applications
- **Module Overview:** [`07-recipes/README.md`](./07-recipes/README.md)
- [`00-document-qa-with-citations.md`](./07-recipes/00-document-qa-with-citations.md) — Grounded RAG pipeline with source citations
- [`01-sql-analytics-agent.md`](./07-recipes/01-sql-analytics-agent.md) — Read-only SQL agent with schema inspection and guardrails
- [`02-support-ticket-triage.md`](./07-recipes/02-support-ticket-triage.md) — Structured classification, routing, and human-in-the-loop escalation
- [`03-research-assistant.md`](./07-recipes/03-research-assistant.md) — Multi-tool search, synthesis, and citation verification
- [`04-structured-extraction-pipeline.md`](./07-recipes/04-structured-extraction-pipeline.md) — Batch document extraction with Pydantic v2 / Zod schemas
- [`05-streaming-chat-api.md`](./07-recipes/05-streaming-chat-api.md) — SSE streaming API with `thread_id` memory
- [`06-mcp-tool-client.md`](./07-recipes/06-mcp-tool-client.md) — Connecting `create_agent` / `createAgent` to an MCP server

---

## `08-interview/` — Interview Preparation
- **Module Overview:** [`08-interview/README.md`](./08-interview/README.md)
- [`00-langchain-interview-bank.md`](./08-interview/00-langchain-interview-bank.md) — Curated Q&A across core, RAG, agents, middleware, and production

---

## `09-cheatsheets/` — Quick Reference
- **Module Overview:** [`09-cheatsheets/README.md`](./09-cheatsheets/README.md)
- [`00-langchain-api-cheatsheet.md`](./09-cheatsheets/00-langchain-api-cheatsheet.md) — Side-by-side Python & TypeScript API quick reference
- [`01-streaming-events-and-migration.md`](./09-cheatsheets/01-streaming-events-and-migration.md) — Streaming event shapes & v0.x-to-v1.x migration lookup

---

**Navigation:** [Track README](./README.md) | [Roadmap](./ROADMAP.md) | [Glossary](./GLOSSARY.md) | [Contributing](./CONTRIBUTING.md)
