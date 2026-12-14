# LlamaIndex Glossary (`GLOSSARY.md`)

> A–Z reference of 55+ LlamaIndex terms across Python (`llama-index-core`, `llama-index-workflows`) and TypeScript (`llamaindex`, `@llamaindex/workflow`), linked to modules `00`–`07`.

---

## A
- **`accumulate`:** Response synthesis mode that runs the query separately over each retrieved node and concatenates the answers ([`01-core`](./01-core/04-response-synthesizers-and-modes.md)).
- **`AgentWorkflow`:** Event-driven multi-agent orchestrator in `llama_index.core.agent.workflow` supporting `FunctionAgent` handoffs via `can_handoff_to` (missing in TS; bridge via FastAPI or `@llamaindex/workflow`) ([`03-agents-and-workflows`](./03-agents-and-workflows/03-agent-workflows-and-multi-agent-handoff.md)).
- **`AutoMergingRetriever`:** Retriever that merges child leaf nodes back into their parent node when a threshold of sibling chunks is retrieved ([`02-rag`](./02-rag/08-sub-question-and-multi-document-agents.md)).

## B
- **`BaseEmbedding`:** Abstract base class for embedding models in Python and TypeScript, wrapped behind an `EmbedderProvider` interface for testing ([`00-setup`](./00-setup/05-provider-interface-and-fake-llm-and-embedder.md)).
- **`BaseEventHandler` / `BaseSpanHandler`:** `llama_index.core.instrumentation` hooks for capturing structured LLM, retrieval, and workflow lifecycle events and spans ([`01-core`](./01-core/07-callbacks-and-instrumentation.md), [`04-production`](./04-production/00-tracing-and-observability.md)).
- **`BaseLLM`:** Abstract LLM interface implemented by vendor adapters as well as deterministic `MockLLM` / `FakeLLM` test doubles ([`00-setup`](./00-setup/05-provider-interface-and-fake-llm-and-embedder.md)).
- **`BM25Retriever`:** Lexical/sparse keyword retriever using BM25 scoring; native in Python (`llama-index-retrievers-bm25`), absent in TS (use a `LexicalRetriever` `interface` or FastAPI bridge) ([`02-rag`](./02-rag/04-bm25-and-hybrid-search.md)).

## C
- **`CachePort`:** Swappable `Protocol` (Python) / `interface` (TS) backed by Redis for caching embeddings, retrieval results, and LLM responses ([`04-production`](./04-production/03-cost-latency-and-caching-with-redis.md)).
- **`ChatEngine` (`as_chat_engine()`):** Stateful conversational interface over an index that maintains chat history via `ChatMemoryBuffer` and condenses follow-up questions ([`01-core`](./01-core/05-query-engines-vs-chat-engines.md)).
- **`ChatMemoryBuffer`:** Token-bounded conversation memory storing recent messages while respecting the LLM's context window ([`01-core`](./01-core/06-memory.md), [`03-agents-and-workflows`](./03-agents-and-workflows/06-agent-memory-and-state.md)).
- **`compact`:** Default response synthesis mode that stuffs as many retrieved nodes as fit into a single prompt before refining across remaining chunks ([`01-core`](./01-core/04-response-synthesizers-and-modes.md)).
- **`Context` (Workflow):** Per-run state container passed to `@step` functions (`ctx.store`) for sharing typed state across workflow steps ([`03-agents-and-workflows`](./03-agents-and-workflows/02-workflows-events-and-steps.md)).
- **`CorrectnessEvaluator`:** LLM-as-a-judge evaluator comparing a generated answer against a reference ground-truth answer ([`02-rag`](./02-rag/10-evaluation-modules.md)).
- **`createWorkflow` (`@llamaindex/workflow`):** TypeScript functional API for building event-driven workflows with `workflowEvent` and `.handle(...)` ([`03-agents-and-workflows`](./03-agents-and-workflows/02-workflows-events-and-steps.md)).

## D
- **`Dispatcher`:** Central event bus in `llama_index.core.instrumentation` routing spans and events to registered handlers ([`04-production`](./04-production/00-tracing-and-observability.md)).
- **`DocstoreStrategy.UPSERTS`:** Ingestion deduplication strategy that hashes document/node IDs and updates only changed content ([`02-rag`](./02-rag/01-ingestion-pipelines.md), [`02-rag`](./02-rag/13-caching-and-incremental-indexing.md)).
- **`Document`:** Top-level container for raw ingested content (`text`, `metadata`, `doc_id` / `id_`) before chunking into `TextNode` objects ([`01-core`](./01-core/00-documents-nodes-and-metadata.md)).

## E
- **`early_stopping_method`:** Agent loop guard controlling how execution terminates when `max_iterations` is reached ([`03-agents-and-workflows`](./03-agents-and-workflows/07-error-handling-and-retries.md)).
- **`Event` (Workflow):** Typed Pydantic message class passed between `@step` handlers in a `Workflow` ([`03-agents-and-workflows`](./03-agents-and-workflows/02-workflows-events-and-steps.md)).
- **`excluded_llm_metadata_keys` / `excluded_embed_metadata_keys`:** Node metadata allow/deny lists controlling which fields are visible to the LLM vs. the embedding model ([`01-core`](./01-core/00-documents-nodes-and-metadata.md)).

## F
- **`FaithfulnessEvaluator`:** Reference-free evaluator checking whether every claim in a generated response is supported by retrieved context nodes ([`02-rag`](./02-rag/10-evaluation-modules.md), [`04-production`](./04-production/02-evaluation-in-ci.md)).
- **`FakeLLM` / `MockLLM`:** Deterministic offline LLM test doubles returning scripted or echo responses without network calls ([`00-setup`](./00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`04-production`](./04-production/01-testing-with-mock-llms.md)).
- **`FunctionAgent`:** Tool-calling agent built on `Workflow` and native LLM function calling, composable inside `AgentWorkflow` ([`03-agents-and-workflows`](./03-agents-and-workflows/03-agent-workflows-and-multi-agent-handoff.md)).
- **`FunctionTool`:** Wrapper exposing a Python function (with Pydantic `fn_schema`) or TypeScript `tool()` (with Zod schema) to an agent ([`03-agents-and-workflows`](./03-agents-and-workflows/00-tools-and-function-tools.md)).

## G
- **GraphRAG:** Retrieval pattern combining vector similarity with entity-relationship graph traversal via `PropertyGraphIndex` ([`02-rag`](./02-rag/11-graph-and-property-graph-indexes.md)).

## H
- **`HierarchicalNodeParser`:** Parser creating multi-level parent/child node trees (`chunk_sizes=[2048, 512, 128]`) for auto-merging retrieval ([`01-core`](./01-core/01-node-parsers-and-chunking.md)).
- **`HumanResponseEvent` / `InputRequiredEvent`:** Built-in workflow events enabling human-in-the-loop pause and resume cycles ([`03-agents-and-workflows`](./03-agents-and-workflows/04-human-in-the-loop-workflows.md)).
- **HyDE (Hypothetical Document Embeddings):** Query transform that asks an LLM to generate a hypothetical answer and embeds that answer for vector search ([`02-rag`](./02-rag/06-query-transforms-and-routing.md)).

## I
- **`IngestionCache`:** Cache attached to `IngestionPipeline` (local or Redis-backed) that skips re-running unchanged transformations ([`02-rag`](./02-rag/01-ingestion-pipelines.md), [`02-rag`](./02-rag/13-caching-and-incremental-indexing.md)).
- **`IngestionPipeline`:** Composable pipeline running a sequence of `TransformComponent` steps (splitters, extractors, embedders) with caching and docstore upserts ([`02-rag`](./02-rag/01-ingestion-pipelines.md)).
- **Instrumentation (`llama_index.core.instrumentation`):** Current span- and event-based observability system replacing legacy `CallbackManager` in Python ([`00-setup`](./00-setup/02-versions-and-migration-guide.md), [`01-core`](./01-core/07-callbacks-and-instrumentation.md)).

## K
- **`KeywordTableIndex`:** Index mapping extracted keywords to nodes for exact-term lookup without vector embeddings ([`01-core`](./01-core/02-index-types-compared.md)).

## L
- **`LlamaIndexTS` (`llamaindex@0.12.x`):** TypeScript port of LlamaIndex; archived/deprecated upstream with partial parity compared to Python ([`00-setup`](./00-setup/01-python-vs-typescript-feature-parity-table.md)).
- **`LlamaParse`:** LlamaCloud managed document parser for complex PDFs, tables, and layouts using credit-based tiers ([`02-rag`](./02-rag/00-readers-and-parsing.md)).
- **`load_index_from_storage()`:** Function that reconstructs an index from a persisted `StorageContext` on disk or remote store ([`01-core`](./01-core/03-storage-contexts-and-persistence.md)).

## M
- **`MCPToolSpec`:** Adapter (`llama-index-tools-mcp`) connecting LlamaIndex agents and workflows to Model Context Protocol (MCP) tool servers ([`03-agents-and-workflows`](./03-agents-and-workflows/05-mcp-integration.md)).
- **`MetadataFilters`:** Structured filter expression (`FilterOperator.EQ`, `IN`, `GTE`, etc.) applied during vector retrieval for tenant isolation and scoped search ([`02-rag`](./02-rag/07-metadata-filtering-and-auto-retrieval.md), [`04-production`](./04-production/04-security.md)).
- **`MetadataMode`:** Enum (`ALL`, `LLM`, `EMBED`, `NONE`) controlling which metadata fields are rendered when serializing a `TextNode` ([`01-core`](./01-core/00-documents-nodes-and-metadata.md)).

## N
- **`NLSQLTableQueryEngine`:** Query engine that translates natural-language questions into SQL queries against registered database tables ([`02-rag`](./02-rag/09-structured-retrieval-and-text-to-sql.md)).
- **`NodeRelationship`:** Typed graph link between nodes (`SOURCE`, `PREVIOUS`, `NEXT`, `PARENT`, `CHILD`) preserved during chunking ([`01-core`](./01-core/00-documents-nodes-and-metadata.md)).
- **`NodeWithScore`:** Retrieval result wrapper pairing a `BaseNode`/`TextNode` with its similarity or reranker score ([`02-rag`](./02-rag/03-retrievers-and-postprocessors.md)).

## P
- **Postprocessor (`BaseNodePostprocessor`):** Component that filters, reranks, or transforms `NodeWithScore` lists between retrieval and response synthesis ([`02-rag`](./02-rag/03-retrievers-and-postprocessors.md)).
- **`PropertyGraphIndex`:** Knowledge-graph index storing labeled entities and relations alongside vector embeddings (Python-only; use FastAPI service for TS) ([`02-rag`](./02-rag/11-graph-and-property-graph-indexes.md)).

## Q
- **`QueryEngine` (`as_query_engine()`):** Stateless single-turn pipeline combining a `Retriever`, optional postprocessors, and a `ResponseSynthesizer` ([`01-core`](./01-core/05-query-engines-vs-chat-engines.md)).
- **`QueryEngineTool`:** Tool wrapper allowing an agent or `RouterQueryEngine` to invoke an index's query engine with a description ([`03-agents-and-workflows`](./03-agents-and-workflows/01-query-engine-tools.md)).
- **`QueryFusionRetriever`:** Retriever that generates query variations and merges results across dense and sparse retrievers using RRF ([`02-rag`](./02-rag/05-query-fusion.md)).

## R
- **Reciprocal Rank Fusion (RRF):** Score-agnostic rank aggregation formula combining ranked lists from multiple retrievers (e.g., dense vector + BM25) ([`02-rag`](./02-rag/04-bm25-and-hybrid-search.md)).
- **`refine`:** Response synthesis mode that iteratively updates an initial answer as it processes each subsequent retrieved node ([`01-core`](./01-core/04-response-synthesizers-and-modes.md)).
- **`RelevancyEvaluator`:** Evaluator scoring whether the retrieved context and generated response are relevant to the original query ([`02-rag`](./02-rag/10-evaluation-modules.md)).
- **`RetrieverEvaluator`:** Offline retrieval benchmark computing `hit_rate` and `mrr` (Mean Reciprocal Rank) for CI regression gates ([`04-production`](./04-production/02-evaluation-in-ci.md)).
- **`RouterQueryEngine`:** Query engine that uses an LLM or embedding selector to route a query to one or more `QueryEngineTool` candidates ([`02-rag`](./02-rag/06-query-transforms-and-routing.md)).

## S
- **`SentenceSplitter`:** Default text splitter respecting sentence boundaries while targeting `chunk_size` and `chunk_overlap` ([`01-core`](./01-core/01-node-parsers-and-chunking.md)).
- **`ServiceContext` (Deprecated):** Legacy configuration bundle removed in modern LlamaIndex; replaced by global `Settings` or explicit dependency injection ([`00-setup`](./00-setup/02-versions-and-migration-guide.md), [`00-setup`](./00-setup/06-settings-and-global-configuration.md)).
- **`Settings`:** Global singleton (`Settings.llm`, `Settings.embed_model`, `Settings.chunk_size`) replacing `ServiceContext` ([`00-setup`](./00-setup/06-settings-and-global-configuration.md)).
- **`SimilarityPostprocessor`:** Postprocessor that drops retrieved nodes whose similarity score falls below `similarity_cutoff` ([`02-rag`](./02-rag/03-retrievers-and-postprocessors.md)).
- **`SimpleDirectoryReader`:** Built-in local file loader supporting `.txt`, `.md`, `.pdf`, and extensible file extractors ([`02-rag`](./02-rag/00-readers-and-parsing.md)).
- **`StartEvent` / `StopEvent`:** Built-in entry and terminal events defining the input and output boundary of a `Workflow` ([`03-agents-and-workflows`](./03-agents-and-workflows/02-workflows-events-and-steps.md)).
- **`@step`:** Python decorator registering an async method as an event-driven step in a `Workflow` ([`03-agents-and-workflows`](./03-agents-and-workflows/02-workflows-events-and-steps.md)).
- **`StorageContext`:** Bundle holding `docstore`, `index_store`, `vector_store`, and `graph_store` for persistence and loading ([`01-core`](./01-core/03-storage-contexts-and-persistence.md)).
- **`SubQuestionQueryEngine`:** Query engine that decomposes complex multi-part questions into sub-questions routed to specialized `QueryEngineTool` instances ([`02-rag`](./02-rag/08-sub-question-and-multi-document-agents.md)).
- **`SummaryIndex`:** Sequential list index scanning all nodes (useful for small corpora or full-document summarization) ([`01-core`](./01-core/02-index-types-compared.md)).

## T
- **`TextNode`:** Atomic chunk unit containing text, metadata, embedding vector, and `NodeRelationship` links ([`01-core`](./01-core/00-documents-nodes-and-metadata.md)).
- **`tree_summarize`:** Response synthesis mode that recursively summarizes chunks bottom-up into a single final answer ([`01-core`](./01-core/04-response-synthesizers-and-modes.md)).

## V
- **`VectorIndexAutoRetriever`:** Retriever that uses an LLM to infer structured `MetadataFilters` from a natural-language query ([`02-rag`](./02-rag/07-metadata-filtering-and-auto-retrieval.md)).
- **`VectorStoreIndex`:** Primary semantic index storing node embeddings in a vector store for top-k similarity retrieval ([`01-core`](./01-core/02-index-types-compared.md)).
- **`VectorStorePort`:** Swappable `Protocol` / `interface` decoupling application code from `SimpleVectorStore`, pgvector, Qdrant, or Chroma ([`02-rag`](./02-rag/02-vector-store-integrations-behind-an-interface.md)).

## W
- **`Workflow`:** Event-driven orchestration class (`llama-index-workflows`) connecting typed `@step` handlers via `Event` emissions, supporting loops, branching, streaming, and HITL pauses ([`03-agents-and-workflows`](./03-agents-and-workflows/02-workflows-events-and-steps.md)).

---

**Navigation:** [Track README](./README.md) | [Full Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Contributing](./CONTRIBUTING.md)
