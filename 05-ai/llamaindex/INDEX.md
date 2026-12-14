# LlamaIndex Track Index (`INDEX.md`)

> Complete map of all modules (`00`–`07`), topic notes, and root guides in `05-ai/llamaindex/`.

---

## Root Guides
- [`README.md`](./README.md) — Dual-language LlamaIndex track overview, verified scratch baseline, `Settings` vs `ServiceContext` note, honest TS parity summary, and cross-track links
- [`ROADMAP.md`](./ROADMAP.md) — Role-based learning paths with time estimates
- [`GLOSSARY.md`](./GLOSSARY.md) — A–Z LlamaIndex glossary (50+ terms)
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — Authoring conventions, honest TS parity rule, no-`ServiceContext` rule, Markdown-only rule, and `E:\Learning\LI-scratch\` verification workflow

---

## `00-setup/` — Setup, Architecture & Parity
- **Module Overview:** [`00-setup/README.md`](./00-setup/README.md)
- [`00-llamaindex-overview-and-how-it-differs-from-langchain.md`](./00-setup/00-llamaindex-overview-and-how-it-differs-from-langchain.md) — Data-to-LLM mental model; LlamaIndex vs LangChain & LangGraph
- [`01-python-vs-typescript-feature-parity-table.md`](./00-setup/01-python-vs-typescript-feature-parity-table.md) — Honest parity matrix (`LlamaIndexTS` `0.12.x` archived); FastAPI bridge pattern
- [`02-versions-and-migration-guide.md`](./00-setup/02-versions-and-migration-guide.md) — `ServiceContext` -> `Settings`, `Workflow` & `AgentWorkflow`, `instrumentation`
- [`03-setup-python.md`](./00-setup/03-setup-python.md) — Python `3.14`, `llama-index-core 0.14.26`, `llama-index-workflows 2.26.1`, `.env` (`MODEL_NAME`)
- [`04-setup-typescript.md`](./00-setup/04-setup-typescript.md) — Node `24` ESM, `llamaindex ^0.12.1`, `@llamaindex/core`, `@llamaindex/workflow`, `zod`, `vitest`
- [`05-provider-interface-and-fake-llm-and-embedder.md`](./00-setup/05-provider-interface-and-fake-llm-and-embedder.md) — `LlmProvider` / `EmbedderProvider` boundaries; verified `MockLLM` / `FakeLLM` & fake embedders
- [`06-settings-and-global-configuration.md`](./00-setup/06-settings-and-global-configuration.md) — `Settings.llm`, `Settings.embed_model`, `chunk_size`, `MODEL_NAME` vs explicit dependency injection

---

## `01-core/` — Core Primitives & Engines
- **Module Overview:** [`01-core/README.md`](./01-core/README.md)
- [`00-documents-nodes-and-metadata.md`](./01-core/00-documents-nodes-and-metadata.md) — `Document`, `TextNode`, `NodeRelationship`, `MetadataMode`, excluded LLM/embed keys
- [`01-node-parsers-and-chunking.md`](./01-core/01-node-parsers-and-chunking.md) — `SentenceSplitter`, `TokenTextSplitter`, `MarkdownNodeParser`, `HierarchicalNodeParser`
- [`02-index-types-compared.md`](./01-core/02-index-types-compared.md) — `VectorStoreIndex`, `SummaryIndex`, `KeywordTableIndex`, `TreeIndex`
- [`03-storage-contexts-and-persistence.md`](./01-core/03-storage-contexts-and-persistence.md) — `StorageContext`, `SimpleDocumentStore`, `SimpleVectorStore`, `persist()`, `load_index_from_storage()`
- [`04-response-synthesizers-and-modes.md`](./01-core/04-response-synthesizers-and-modes.md) — `get_response_synthesizer`, `compact`, `refine`, `tree_summarize`, `accumulate`
- [`05-query-engines-vs-chat-engines.md`](./01-core/05-query-engines-vs-chat-engines.md) — `as_query_engine()`, `as_chat_engine()`, `RetrieverQueryEngine`, `CondensePlusContextChatEngine`
- [`06-memory.md`](./01-core/06-memory.md) — `ChatMemoryBuffer`, token-bounded chat history, session store interfaces
- [`07-callbacks-and-instrumentation.md`](./01-core/07-callbacks-and-instrumentation.md) — `llama_index.core.instrumentation` (`Dispatcher`, span/event handlers) vs `Settings.callbackManager`

---

## `02-rag/` — RAG Pipelines & Advanced Retrieval
- **Module Overview:** [`02-rag/README.md`](./02-rag/README.md)
- [`00-readers-and-parsing.md`](./02-rag/00-readers-and-parsing.md) — `SimpleDirectoryReader`, `LlamaParse` (credit-based tiers), `DocumentReaderPort`
- [`01-ingestion-pipelines.md`](./02-rag/01-ingestion-pipelines.md) — `IngestionPipeline`, transformations, `DocstoreStrategy.UPSERTS`, `IngestionCache`
- [`02-vector-store-integrations-behind-an-interface.md`](./02-rag/02-vector-store-integrations-behind-an-interface.md) — `SimpleVectorStore`, `VectorStorePort` (`Protocol` / `interface`), pgvector/Qdrant/Chroma adapters
- [`03-retrievers-and-postprocessors.md`](./02-rag/03-retrievers-and-postprocessors.md) — `VectorIndexRetriever`, `SimilarityPostprocessor`, `RerankerPort`
- [`04-bm25-and-hybrid-search.md`](./02-rag/04-bm25-and-hybrid-search.md) — `BM25Retriever`, `LexicalRetriever` TS `interface`, Reciprocal Rank Fusion (RRF)
- [`05-query-fusion.md`](./02-rag/05-query-fusion.md) — `QueryFusionRetriever`, multi-query rewriting, RRF & relative-score fusion
- [`06-query-transforms-and-routing.md`](./02-rag/06-query-transforms-and-routing.md) — HyDE, query decomposition, `RouterQueryEngine`, `LLMSingleSelector`
- [`07-metadata-filtering-and-auto-retrieval.md`](./02-rag/07-metadata-filtering-and-auto-retrieval.md) — `MetadataFilters`, `FilterOperator`, `VectorIndexAutoRetriever`
- [`08-sub-question-and-multi-document-agents.md`](./02-rag/08-sub-question-and-multi-document-agents.md) — `SubQuestionQueryEngine`, `QueryEngineTool`, multi-document synthesis
- [`09-structured-retrieval-and-text-to-sql.md`](./02-rag/09-structured-retrieval-and-text-to-sql.md) — `NLSQLTableQueryEngine`, `SQLTableRetrieverQueryEngine`, Pydantic/Zod structured extraction
- [`10-evaluation-modules.md`](./02-rag/10-evaluation-modules.md) — `FaithfulnessEvaluator`, `RelevancyEvaluator`, `CorrectnessEvaluator`, `RetrieverEvaluator`
- [`11-graph-and-property-graph-indexes.md`](./02-rag/11-graph-and-property-graph-indexes.md) — `PropertyGraphIndex`, entity/relation extractors, FastAPI bridge for TS
- [`12-multimodal-indexes-overview.md`](./02-rag/12-multimodal-indexes-overview.md) — `MultiModalVectorStoreIndex`, image/text nodes, VLM retrieval
- [`13-caching-and-incremental-indexing.md`](./02-rag/13-caching-and-incremental-indexing.md) — Content hashing, `IngestionCache` with Redis, incremental upserts & deletes

---

## `03-agents-and-workflows/` — Tools, Agents & Event-Driven Workflows
- **Module Overview:** [`03-agents-and-workflows/README.md`](./03-agents-and-workflows/README.md)
- [`00-tools-and-function-tools.md`](./03-agents-and-workflows/00-tools-and-function-tools.md) — `FunctionTool` + Pydantic `fn_schema`, `llamaindex` `tool()` + `zod`, `return_direct`
- [`01-query-engine-tools.md`](./03-agents-and-workflows/01-query-engine-tools.md) — `QueryEngineTool`, `ToolMetadata`, agentic RAG tool wrapping
- [`02-workflows-events-and-steps.md`](./03-agents-and-workflows/02-workflows-events-and-steps.md) — `Workflow`, `@step`, `Event`, `StartEvent`, `StopEvent`, `Context`, `createWorkflow`
- [`03-agent-workflows-and-multi-agent-handoff.md`](./03-agents-and-workflows/03-agent-workflows-and-multi-agent-handoff.md) — `AgentWorkflow`, `FunctionAgent`, `can_handoff_to`, TS workflow handoff adapter
- [`04-human-in-the-loop-workflows.md`](./03-agents-and-workflows/04-human-in-the-loop-workflows.md) — `InputRequiredEvent`, `HumanResponseEvent`, pause/resume patterns
- [`05-mcp-integration.md`](./03-agents-and-workflows/05-mcp-integration.md) — `MCPToolSpec` (`llama-index-tools-mcp`), external MCP servers, TS adapter
- [`06-agent-memory-and-state.md`](./03-agents-and-workflows/06-agent-memory-and-state.md) — `ChatMemoryBuffer`, `Context.store`, Redis-backed workflow state
- [`07-error-handling-and-retries.md`](./03-agents-and-workflows/07-error-handling-and-retries.md) — `RetryPolicy`, step timeouts, `early_stopping_method`, fallback routing

---

## `04-production/` — Observability, Testing, Caching & Serving
- **Module Overview:** [`04-production/README.md`](./04-production/README.md)
- [`00-tracing-and-observability.md`](./04-production/00-tracing-and-observability.md) — `Dispatcher`, `BaseSpanHandler`, `BaseEventHandler`, `SpanExporter` port
- [`01-testing-with-mock-llms.md`](./04-production/01-testing-with-mock-llms.md) — `pytest` + `MockLLM`/`MockEmbedding`, `vitest` + `FakeLLM`/`FakeEmbedding`
- [`02-evaluation-in-ci.md`](./04-production/02-evaluation-in-ci.md) — `RetrieverEvaluator` (`hit_rate`, `mrr`), `FaithfulnessEvaluator`, CI threshold gates
- [`03-cost-latency-and-caching-with-redis.md`](./04-production/03-cost-latency-and-caching-with-redis.md) — `CachePort`, `RedisCacheAdapter`, SHA-256 versioned keys, TTL, cost tracking
- [`04-security.md`](./04-production/04-security.md) — Prompt injection defense, PII redaction, tenant metadata isolation, output guardrails
- [`05-serving.md`](./04-production/05-serving.md) — FastAPI RAG/Workflow service + TypeScript API edge, SSE streaming, health checks
- [`06-ingestion-workers-with-redis-queues.md`](./04-production/06-ingestion-workers-with-redis-queues.md) — Redis-backed worker queues, async ingestion, retries, backpressure
- [`07-deployment-options.md`](./04-production/07-deployment-options.md) — Horizontal scaling, index versioning, containerization, rollout checklists

---

## `05-recipes/` — End-to-End Patterns
- **Module Overview:** [`05-recipes/README.md`](./05-recipes/README.md) — Production-ready recipes combining ingestion, hybrid retrieval, event-driven `Workflow`, and FastAPI + TS edge serving

---

## `06-interview/` — Interview Prep
- **Module Overview:** [`06-interview/README.md`](./06-interview/README.md)
- [`00-llamaindex-interview-bank.md`](./06-interview/00-llamaindex-interview-bank.md) — Categorized LlamaIndex interview questions (core, RAG, workflows, parity, production)

---

## `07-cheatsheets/` — Quick Reference
- **Module Overview:** [`07-cheatsheets/README.md`](./07-cheatsheets/README.md)
- [`00-llamaindex-api-cheatsheet.md`](./07-cheatsheets/00-llamaindex-api-cheatsheet.md) — Side-by-side Python & TypeScript API quick reference
- [`01-parity-choosers-and-recipes.md`](./07-cheatsheets/01-parity-choosers-and-recipes.md) — Decision matrices for indexes, retrievers, workflows, and Python vs TS architecture

---

**Navigation:** [Track README](./README.md) | [Roadmap](./ROADMAP.md) | [Glossary](./GLOSSARY.md) | [Contributing](./CONTRIBUTING.md)
