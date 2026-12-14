# LlamaIndex Interview Bank (65 Graded Q&As + 25 Rapid-Fire One-Liners)

> Comprehensive, dual-language (**Python & TypeScript**) interview preparation bank for LlamaIndex (`llama-index-core 0.14.x`, `llama-index-workflows 2.x`, and `LlamaIndexTS 0.12.x`). Every `<details>` entry includes **Concise Answer**, **Go Deeper**, **Likely Follow-Up**, and **Common Trap**.

---

## Table of Contents
1. [Topic 1: Core Concepts, `Settings` & Storage (Q1–Q13)](#1-topic-1-core-concepts-settings--storage-q1q13)
2. [Topic 2: RAG in LlamaIndex (Q14–Q27)](#2-topic-2-rag-in-llamaindex-q14q27)
3. [Topic 3: Workflows, Agents, HITL & MCP (Q28–Q40)](#3-topic-3-workflows-agents-hitl--mcp-q28q40)
4. [Topic 4: Production, Evaluation & Security (Q41–Q53)](#4-topic-4-production-evaluation--security-q41q53)
5. [Topic 5: Python vs TypeScript Parity (Q54–Q65)](#5-topic-5-python-vs-typescript-parity-q54q65)
6. [Rapid-Fire One-Liners (25)](#6-rapid-fire-one-liners-25)

---

## 1. Topic 1: Core Concepts, `Settings` & Storage (Q1–Q13)

<details>
<summary>1. [Basic] What is the difference between a Document and a TextNode in LlamaIndex?</summary>

- **Concise Answer:** A `Document` represents a whole raw source (e.g., a PDF file, web page, or database row) loaded by a reader, while a `TextNode` is an atomic, chunked unit derived from a `Document` (via a `NodeParser`) that gets embedded, stored, and retrieved.
- **Go Deeper:** Both inherit from `BaseNode` / `TextNode` schemas and carry `text`, `metadata`, and `id_`, but `TextNode` adds `relationships` (`NodeRelationship.SOURCE`, `PREVIOUS`, `NEXT`) linking chunks back to their parent `Document` and adjacent chunks. In TypeScript (`@llamaindex/core/schema`), `Document` extends `TextNode` with the same role separation.
- **Likely Follow-Up:** How do you preserve source document metadata on every `TextNode` when splitting? (Metadata is automatically copied from `Document.metadata` onto child `TextNode`s unless excluded.)
- **Common Trap:** Embedding full `Document` objects directly without chunking—causing embedding truncation, noisy similarity scores, and wasted context tokens.
</details>

<details>
<summary>2. [Basic] Why was ServiceContext removed/deprecated in favor of Settings?</summary>

- **Concise Answer:** `ServiceContext` had to be threaded manually through almost every index, retriever, and query engine constructor, creating boilerplate and hidden coupling; `Settings` replaced it as a lightweight, lazy global configuration singleton (`Settings.llm`, `Settings.embed_model`, `Settings.chunk_size`).
- **Go Deeper:** `Settings` initializes defaults lazily only when accessed, so importing LlamaIndex or running tests with `MockLLM` doesn't eagerly require live API keys. For multi-tenant or per-request overrides, you can still pass `llm=` or `embed_model=` explicitly to constructors rather than mutating global `Settings`.
- **Likely Follow-Up:** When is mutating global `Settings` dangerous in a FastAPI or Node server? (When different requests or tenants need different models or temperatures concurrently.)
- **Common Trap:** Writing `ServiceContext.from_defaults(...)` or `set_global_service_context(...)` in an interview—both are deprecated/removed in modern `llama-index-core`.
</details>

<details>
<summary>3. [Basic] How does VectorStoreIndex differ from SummaryIndex (formerly ListIndex)?</summary>

- **Concise Answer:** `VectorStoreIndex` embeds each `TextNode` and retrieves only the top-$k$ most similar nodes per query, whereas `SummaryIndex` stores nodes sequentially without requiring embeddings and passes all (or filtered) nodes to the response synthesizer.
- **Go Deeper:** Use `VectorStoreIndex` for needle-in-a-haystack factual lookup over large corpora (`O(log N)` / ANN search). Use `SummaryIndex` when the user asks for whole-document summarization, thematic synthesis, or timeline extraction across a small-to-medium set of nodes where top-$k$ similarity would miss crucial context.
- **Likely Follow-Up:** Can you combine both behind a single interface? (Yes—wrap each as a `QueryEngineTool` inside a `RouterQueryEngine`.)
- **Common Trap:** Using `VectorStoreIndex` with `similarity_top_k=3` to answer "Summarize the entire 80-page contract"—top-$k$ only sees 3 chunks and hallucinates completeness.
</details>

<details>
<summary>4. [Basic] What is StorageContext and what four stores does it coordinate?</summary>

- **Concise Answer:** `StorageContext` is the persistence facade that coordinates four pluggable stores: `docstore` (`BaseDocumentStore` for nodes/docs), `index_store` (`BaseIndexStore` for index metadata/node IDs), `vector_store` (`BasePydanticVectorStore` for embeddings), and `graph_store` (`GraphStore` / `PropertyGraphStore` for knowledge graphs).
- **Go Deeper:** Separating `docstore` from `vector_store` lets multiple indexes (e.g., `VectorStoreIndex` and `SummaryIndex`) share the exact same underlying `TextNode`s without duplicating text storage. In production, swap `SimpleDocumentStore` for `RedisDocumentStore` or Postgres, and `SimpleVectorStore` for Qdrant/pgvector/Pinecone.
- **Likely Follow-Up:** What happens if your `vector_store` is persisted externally (e.g., Qdrant) while your `docstore` is in-memory? (You must persist/share the `docstore` or store full text payloads inside the vector store.)
- **Common Trap:** Assuming `VectorStoreIndex.from_vector_store(vector_store)` automatically populates `docstore`—if the vector store doesn't return text payloads or you didn't attach a persisted `docstore`, node text lookup fails.
</details>

<details>
<summary>5. [Basic] What is the difference between a QueryEngine and a ChatEngine?</summary>

- **Concise Answer:** A `QueryEngine` is stateless and handles single-turn question answering (`query()`), whereas a `ChatEngine` maintains conversation history (`Memory` / `ChatMemoryBuffer`) across turns (`chat()` / `achat()`), condensing follow-up questions or calling tools with context.
- **Go Deeper:** Common `ChatEngine` modes include `condense_question` (rewrites follow-ups into standalone queries before retrieval), `context` (injects retrieved context + chat history), and `condense_plus_context`. In modern LlamaIndex, `AgentWorkflow` / `FunctionAgent` with `ChatMemoryBuffer` often supersedes legacy `ReActChatEngine`.
- **Likely Follow-Up:** When should you stick with `QueryEngine` over `ChatEngine`? (For stateless APIs, search endpoints, and single-shot RAG evaluations where conversation history would dilute retrieval.)
- **Common Trap:** Using `QueryEngine` in a multi-turn chatbot and manually concatenating the entire chat history into the query string—which pollutes embedding similarity.
</details>

<details>
<summary>6. [Intermediate] How do excluded_llm_metadata_keys and excluded_embed_metadata_keys affect indexing and synthesis?</summary>

- **Concise Answer:** `excluded_embed_metadata_keys` prevents specified metadata fields (like `file_path`, `tenant_id`, or `ingestion_ts`) from being concatenated into the text sent to the embedding model, while `excluded_llm_metadata_keys` hides specified metadata from the LLM prompt during synthesis.
- **Go Deeper:** By default, LlamaIndex formats metadata into `node.get_content(metadata_mode=MetadataMode.EMBED)` and `MetadataMode.LLM`. If you leave UUIDs, URLs, or internal ACL tags in `EMBED` mode, they distort cosine similarity; if you leave them in `LLM` mode, they waste tokens or leak internal IDs.
- **Likely Follow-Up:** How do you inspect the exact string sent to the embedding model vs the LLM? (Call `node.get_content(metadata_mode=MetadataMode.EMBED)` vs `MetadataMode.LLM`.)
- **Common Trap:** Excluding `tenant_id` from `excluded_embed_metadata_keys` is good, but then forgetting that `MetadataFilters` still works on `node.metadata`—exclusions only control text formatting, not filterability.
</details>

<details>
<summary>7. [Intermediate] Compare LlamaIndex's response synthesis modes: compact, refine, tree_summarize, simple_summarize, and accumulate.</summary>

- **Concise Answer:**
  - `compact` (default): Packs as many chunks as fit into each prompt window, then refines across packed batches.
  - `refine`: Iteratively updates the answer one chunk at a time (`N` LLM calls for `N` chunks).
  - `tree_summarize`: Recursively summarizes chunks bottom-up in a tree until one final answer remains.
  - `simple_summarize`: Truncates all chunks to fit a single prompt (1 LLM call, drops overflow).
  - `accumulate`: Runs the query independently on each chunk and concatenates all answers.
- **Go Deeper:** `compact` minimizes LLM calls compared to `refine` while preserving all retrieved nodes. `tree_summarize` is best for global summarization (`SummaryIndex`) and parallelizes well with `use_async=True`. `compact_accumulate` batches chunks like `compact` before accumulating.
- **Likely Follow-Up:** Which mode has the lowest latency for real-time RAG? (`compact` when top-$k$ fits in one context window, or `simple_summarize` if strict 1-call latency is mandatory.)
- **Common Trap:** Using `refine` with `similarity_top_k=20` in production—resulting in 20 sequential LLM calls and 15+ seconds of latency.
</details>

<details>
<summary>8. [Intermediate] How do SentenceSplitter, SemanticSplitterNodeParser, and SentenceWindowNodeParser differ?</summary>

- **Concise Answer:** `SentenceSplitter` chunks text by token/character budget while respecting sentence boundaries; `SemanticSplitterNodeParser` groups adjacent sentences based on embedding cosine-similarity drops; `SentenceWindowNodeParser` indexes single sentences for sharp retrieval while storing a surrounding `window` of sentences in metadata for synthesis.
- **Go Deeper:** `SentenceWindowNodeParser` paired with `MetadataReplacementPostProcessor(target_metadata_key="window")` gives you "small-to-big" retrieval: small, focused vectors for high-precision matching, and rich surrounding context for the LLM. `SemanticSplitterNodeParser` avoids arbitrary mid-topic cuts but requires an embedding call per sentence during ingestion.
- **Likely Follow-Up:** What is the main downside of `SemanticSplitterNodeParser`? (Higher ingestion latency/cost and unpredictable chunk sizes that can still exceed or underfill token budgets.)
- **Common Trap:** Using `SentenceWindowNodeParser` without `MetadataReplacementPostProcessor`—the LLM only sees single isolated sentences instead of the window.
</details>

<details>
<summary>9. [Intermediate] How does ChatMemoryBuffer manage token budgets across multi-turn conversations?</summary>

- **Concise Answer:** `ChatMemoryBuffer` stores `ChatMessage` history and enforces a `token_limit` (typically ~70–80% of the LLM's context window) by dropping the oldest messages—while keeping system prompts and tool-call/tool-result pairs intact so the API payload stays valid.
- **Go Deeper:** In LlamaIndex `0.14.x`, the newer composable `Memory` class (`llama_index.core.memory.Memory`) supports both short-term token-bounded buffers and pluggable long-term memory blocks (such as `FactExtractionMemoryBlock` or `VectorMemoryBlock`). In TypeScript, `ChatMemoryBuffer` follows the same `tokenLimit` + `chatStore` pattern.
- **Likely Follow-Up:** What happens if a `ChatMemoryBuffer` truncates an assistant `tool_call` message without its matching `tool` result (or vice versa)? (OpenAI/Anthropic APIs reject the request with a 400 error; `ChatMemoryBuffer` groups tool-call sequences to avoid orphaned tool messages.)
- **Common Trap:** Setting `token_limit` equal to `context_window`—leaving zero room for the system prompt, retrieved RAG context, or output tokens.
</details>

<details>
<summary>10. [Intermediate] What happens when you call index.storage_context.persist() and load_index_from_storage(), and when does that pattern break down?</summary>

- **Concise Answer:** `persist()` serializes in-memory stores (`docstore.json`, `index_store.json`, `default__vector_store.json`, `graph_store.json`) to local disk, and `load_index_from_storage()` hydrates them back into memory. It breaks down under concurrent writes, multi-worker pods, and large corpora (>100k nodes) where JSON files become slow and unsafe.
- **Go Deeper:** Local JSON persistence is great for prototypes and CLI tools, but in production you should use external stores (`PostgresDocumentStore` / `RedisDocumentStore` + Qdrant/pgvector) where writes are atomic and indexes don't need to be loaded wholesale into RAM on startup.
- **Likely Follow-Up:** How do you load a single index when multiple indexes share one `StorageContext` directory? (Pass `index_id="..."` to `load_index_from_storage(storage_context, index_id=...)`.)
- **Common Trap:** Calling `persist()` from two concurrent ingestion workers pointing at the same local directory—causing race conditions and corrupted JSON files.
</details>

<details>
<summary>11. [Advanced] How do NodeRelationship (SOURCE, PREVIOUS, NEXT, PARENT, CHILD) and HierarchicalNodeParser enable AutoMergingRetriever?</summary>

- **Concise Answer:** `HierarchicalNodeParser` splits documents into multi-level trees (e.g., 2048 -> 512 -> 128 tokens) linked via `NodeRelationship.PARENT` and `CHILD`; `AutoMergingRetriever` retrieves leaf nodes and automatically merges them into their parent node when a threshold ratio of sibling leaves are retrieved.
- **Go Deeper:** This solves the classic chunk-size dilemma: 128-token leaves give sharp vector matches, while merging into the 512- or 2048-token parent restores coherence for multi-sentence reasoning. It requires a `docstore` containing the parent nodes (since only leaf nodes need to be in the `vector_store`).
- **Likely Follow-Up:** Why must `docstore` hold the parent nodes even if you only embed leaf nodes? (Because `AutoMergingRetriever` fetches parent nodes by ID from `storage_context.docstore` at query time.)
- **Common Trap:** Putting all hierarchy levels into the `vector_store`—causing duplicate/overlapping hits at multiple granularities and breaking merge ratios.
</details>

<details>
<summary>12. [Advanced] When should you inject llm and embed_model explicitly into constructors rather than mutating global Settings?</summary>

- **Concise Answer:** Inject `llm=` and `embed_model=` explicitly whenever an application serves multiple tenants/models concurrently, runs parallel unit tests, or needs per-step model routing (e.g., cheap fast model for query rewriting, frontier model for synthesis).
- **Go Deeper:** Global `Settings` is module-level mutable state. In an async FastAPI server, mutating `Settings.llm` per request creates race conditions across `await` boundaries. Explicit dependency injection (or wrapping `Settings` behind a factory/port) makes dependencies transparent and thread/async-safe.
- **Likely Follow-Up:** How do you keep explicit injection ergonomic without passing `llm` to 10 constructors? (Use a lightweight `AppContainer` / factory function that constructs `Retriever`, `Synthesizer`, and `QueryEngine` with the request-scoped `llm`.)
- **Common Trap:** Overriding `Settings.llm = MockLLM()` inside one `pytest` test without restoring it—poisoning subsequent tests in the same process.
</details>

<details>
<summary>13. [Advanced] How do you design BaseLLM / BaseEmbedding (or Protocol/interface) boundaries so LlamaIndex core logic is testable without live API keys?</summary>

- **Concise Answer:** Depend on LlamaIndex's `LLM` / `BaseLLM` and `BaseEmbedding` abstractions (or a thin application `Protocol` in Python / `interface` in TypeScript) and inject `MockLLM` / `MockEmbedding` in Python or `FakeLLM` / `FakeEmbedding` subclasses in TypeScript during tests.
- **Go Deeper:** In Python, `MockLLM` supports deterministic responses or `CustomLLM` subclasses that record prompts (`prompt_history`) so you can assert on retrieved context, metadata formatting, and system prompts. In TypeScript, subclass `BaseLLM` / `BaseEmbedding` in `@llamaindex/core` to return deterministic vectors (e.g., hash-based unit vectors) for `vitest` suites.
- **Likely Follow-Up:** Why use hash-based deterministic embeddings instead of all-zero vectors in tests? (All-zero vectors cause division-by-zero or identical cosine similarities of `0.0`, making top-$k$ ordering arbitrary.)
- **Common Trap:** Mocking `openai.OpenAI` HTTP clients directly instead of `BaseLLM`—coupling tests to a specific vendor SDK and missing LlamaIndex's prompt formatting logic.
</details>

---

## 2. Topic 2: RAG in LlamaIndex (Q14–Q27)

<details>
<summary>14. [Basic] What is an IngestionPipeline and why is it preferred over ad-hoc chunking scripts?</summary>

- **Concise Answer:** `IngestionPipeline` is a composable, ordered sequence of `TransformComponent`s (splitters, metadata extractors, embedders) with built-in caching (`IngestionCache`) and deduplication (`docstore` + `DocstoreStrategy`), making document processing idempotent and repeatable.
- **Go Deeper:** Each transformation receives and returns `Sequence[BaseNode]`. Because `IngestionPipeline` hashes `(node_content + transformation_hash)`, re-running the pipeline on unchanged documents hits the cache and skips expensive LLM metadata extraction and embedding API calls.
- **Likely Follow-Up:** Can `IngestionPipeline` write directly to a `vector_store`? (Yes—pass `vector_store=...` to `IngestionPipeline(...)` and it automatically upserts the transformed, embedded nodes.)
- **Common Trap:** Forgetting to set `doc_id` (or deterministic `id_`) on input `Document`s—causing every run to generate random UUIDs and bypass deduplication.
</details>

<details>
<summary>15. [Basic] How does VectorStoreIndex.as_retriever(similarity_top_k=...) work under the hood?</summary>

- **Concise Answer:** It returns a `VectorIndexRetriever` that embeds the incoming `QueryBundle.query_str` using `embed_model`, queries the underlying `vector_store` for the top-$k$ nearest node IDs/scores, and returns `List[NodeWithScore]`.
- **Go Deeper:** `VectorIndexRetriever` also supports `filters` (`MetadataFilters`), `vector_store_query_mode` (e.g., `DEFAULT`, `HYBRID`, `MMR`), and `alpha` (dense-vs-sparse weighting when the vector store supports hybrid search).
- **Likely Follow-Up:** What is `QueryBundle` vs a plain string? (`QueryBundle` wraps `query_str`, `custom_embedding_strs`, and optional `embedding` so query transforms can rewrite or attach precomputed vectors without losing the original query.)
- **Common Trap:** Calling `as_query_engine()` when you only need retrieved chunks—`as_query_engine()` invokes the LLM synthesizer, adding cost and latency.
</details>

<details>
<summary>16. [Basic] What is a NodePostprocessor, and where does it sit in the RAG pipeline?</summary>

- **Concise Answer:** A `NodePostprocessor` (`BaseNodePostprocessor`) sits between retrieval and response synthesis: it takes `List[NodeWithScore]` and filters, reranks, or transforms them before the LLM sees them.
- **Go Deeper:** Common built-ins include `SimilarityPostprocessor(similarity_cutoff=0.7)`, `MetadataReplacementPostProcessor` (for sentence windows), `SentenceTransformerRerank` / `CohereRerank`, `LongContextReorder` (mitigates "lost in the middle"), and `PIINodePostprocessor`.
- **Likely Follow-Up:** In what order should you chain `SimilarityPostprocessor` and a cross-encoder reranker? (Run `SimilarityPostprocessor` or cheap top-$k$ truncation first if needed, then cross-encoder rerank, then `LongContextReorder` last right before synthesis.)
- **Common Trap:** Running `LongContextReorder` *before* a reranker—the reranker will just re-sort by score and undo the U-shaped ordering.
</details>

<details>
<summary>17. [Basic] What is MetadataFilters (FilterOperator, FilterCondition), and why is it critical for multi-tenant RAG?</summary>

- **Concise Answer:** `MetadataFilters` defines structured predicates (`MetadataFilter(key="tenant_id", value="acme", operator=FilterOperator.EQ)`) combined with `FilterCondition.AND` / `OR` that are pushed down to the vector store *before* top-$k$ similarity ranking.
- **Go Deeper:** Pre-filtering guarantees that tenant A's documents never enter tenant B's top-$k$ candidate pool—and prevents tenant A's corpus from crowding out tenant B's results when $k$ is small.
- **Likely Follow-Up:** What happens if a vector store adapter doesn't support a specific `FilterOperator` (like `CONTAINS` or `IN`)? (It may raise `NotImplementedError` or silently fall back depending on the integration—always test filter pushdown against your target store.)
- **Common Trap:** Retrieving top-10 globally and filtering by `tenant_id` in Python afterward—which leaks cross-tenant existence and can leave 0 results for the active tenant.
</details>

<details>
<summary>18. [Intermediate] Explain DocstoreStrategy.UPSERTS vs DUPLICATES_ONLY vs UPSERTS_AND_DELETE in IngestionPipeline.</summary>

- **Concise Answer:**
  - `DUPLICATES_ONLY`: Skips any document whose hash already exists in `docstore` (never updates or deletes).
  - `UPSERTS`: Re-processes and updates nodes when a `doc_id` has a new content hash, deleting old nodes for that `doc_id` in the `vector_store`.
  - `UPSERTS_AND_DELETE`: Does `UPSERTS` *plus* deletes any `doc_id` present in `docstore` that is missing from the current input batch.
- **Go Deeper:** `UPSERTS` requires both a persistent `docstore` (to track `doc_id -> ref_doc_hash`) and a `vector_store` that supports `delete(ref_doc_id=...)`. `UPSERTS_AND_DELETE` is ideal for full-sync batch jobs (e.g., nightly S3/Confluence sync), whereas `UPSERTS` is ideal for incremental webhook/event-driven updates.
- **Likely Follow-Up:** Why would `UPSERTS_AND_DELETE` be catastrophic on a single-file webhook trigger? (Because it would treat the other 9,999 missing documents as deleted and wipe them from your index!)
- **Common Trap:** Using `UPSERTS` without a `docstore` configured—`IngestionPipeline` silently disables upsert tracking and duplicates vectors on every run.
</details>

<details>
<summary>19. [Intermediate] How does BM25Retriever combine with VectorIndexRetriever via QueryFusionRetriever using Reciprocal Rank Fusion (RRF)?</summary>

- **Concise Answer:** `BM25Retriever` scores exact lexical/keyword matches (BM25), `VectorIndexRetriever` scores semantic similarity, and `QueryFusionRetriever(mode="reciprocal_rerank")` merges their ranked lists using $\text{RRF}(d) = \sum_i \frac{1}{k + \text{rank}_i(d)}$ (default $k=60$) without needing score normalization.
- **Go Deeper:** Dense vectors miss exact SKUs, error codes, and proper nouns; BM25 misses paraphrases and synonyms. RRF is rank-based, so it cleanly fuses uncalibrated BM25 scores with cosine similarities. `QueryFusionRetriever` can also generate `num_queries` query variations via an LLM before fusing.
- **Likely Follow-Up:** What is the `num_queries=1` trick when using `QueryFusionRetriever` purely for hybrid search? (Set `num_queries=1` so `QueryFusionRetriever` doesn't waste an LLM call generating query rewrites when you only want BM25 + Vector RRF fusion.)
- **Common Trap:** Leaving `num_queries=4` (the default!) when you only wanted hybrid BM25 + Vector search—adding unexpected LLM latency and cost to every retrieval.
</details>

<details>
<summary>20. [Intermediate] What is HyDEQueryTransform (Hypothetical Document Embeddings), when does it help, and when does it hurt?</summary>

- **Concise Answer:** `HyDEQueryTransform` prompts an LLM to generate a hypothetical answer to the user's query, then embeds *that hypothetical document* instead of the short query to improve embedding alignment with stored document chunks.
- **Go Deeper:** Short queries ("error 403 auth") sit in a different region of embedding space than verbose documentation paragraphs. HyDE bridges that vocabulary/length gap. However, if the LLM hallucinates wrong domain facts or the query is an exact identifier lookup (e.g., part number `XJ-900`), HyDE drifts away from the true document.
- **Likely Follow-Up:** How do you wire `HyDEQueryTransform` in LlamaIndex? (Wrap your `QueryEngine` with `TransformQueryEngine(query_engine=..., query_transform=HyDEQueryTransform(include_original=True))`.)
- **Common Trap:** Using HyDE on latency-critical autocomplete/lookup paths—it adds a full LLM generation before vector search even begins.
</details>

<details>
<summary>21. [Intermediate] How does RouterQueryEngine route queries across heterogeneous indexes?</summary>

- **Concise Answer:** `RouterQueryEngine` pairs a `BaseSelector` (e.g., `LLMSingleSelector` or `PydanticSingleSelector`, or `LLMMultiSelector`) with a list of `QueryEngineTool`s—each carrying a `name` and `description`—and routes incoming queries to the best-matching engine(s).
- **Go Deeper:** `PydanticSingleSelector` uses structured tool-calling/function-calling when supported by the LLM, which is more reliable than text-based `LLMSingleSelector` prompt parsing. With `MultiSelector`, answers from multiple selected engines are combined via a `TreeSummarize` synthesizer.
- **Likely Follow-Up:** What determines routing accuracy more than anything else? (Clear, mutually exclusive `QueryEngineTool` `description`s with concrete examples of what each index contains and does *not* contain.)
- **Common Trap:** Writing vague tool descriptions like `"Useful for answering questions"`—causing the selector to route randomly or always pick the first tool.
</details>

<details>
<summary>22. [Intermediate] How does SubQuestionQueryEngine decompose complex multi-document queries, and what is its latency/cost trade-off?</summary>

- **Concise Answer:** `SubQuestionQueryEngine` uses a `QuestionGenerator` (LLM) to break a compound query (e.g., "Compare Q1 revenue of Company A vs Company B") into targeted sub-questions mapped to specific `QueryEngineTool`s, executes them (optionally in parallel with `use_async=True`), and synthesizes a final answer.
- **Go Deeper:** Standard top-$k$ RAG fails on comparative or multi-hop questions because a single query embedding averages both entities. `SubQuestionQueryEngine` isolates each sub-query to its relevant tool. The trade-off is $1$ planning LLM call + $M$ sub-query engine runs + $1$ final synthesis call.
- **Likely Follow-Up:** How do you keep `SubQuestionQueryEngine` from exploding into 10+ sub-questions? (Constrain the prompt/schema or prefer `AgentWorkflow` / `Workflow` with an explicit `max_subquestions` cap.)
- **Common Trap:** Running `SubQuestionQueryEngine` synchronously (`use_async=False`) in an async web server—blocking the event loop and executing sub-questions sequentially.
</details>

<details>
<summary>23. [Intermediate] How does VectorIndexAutoRetriever extract structured MetadataFilters from natural-language queries?</summary>

- **Concise Answer:** `VectorIndexAutoRetriever` passes a `VectorStoreInfo` schema (describing available metadata keys, types, and valid values) to an LLM, which outputs both a semantic `query_str` and structured `MetadataFilters` (e.g., `year >= 2024`, `category == "billing"`).
- **Go Deeper:** This combines semantic search with deterministic SQL-like filtering without requiring users to click UI dropdowns. You can also set `extra_filters` (like `tenant_id`) that are always merged with the LLM-generated filters so the LLM can never override security boundaries.
- **Likely Follow-Up:** What happens if the LLM hallucinates a metadata key or invalid value? (Either the vector store returns 0 results or raises an error; constrain allowed values in `MetadataInfo.description` and validate/whitelist extracted keys.)
- **Common Trap:** Letting the LLM generate security/ACL filters instead of enforcing `tenant_id` deterministically in code via `extra_filters`.
</details>

<details>
<summary>24. [Advanced] Explain PropertyGraphIndex: how do SchemaLLMPathExtractor, SimpleLLMPathExtractor, and vector/graph hybrid retrievers work together?</summary>

- **Concise Answer:** `PropertyGraphIndex` extracts `(subject, relation, object)` triplets and entity properties into a `PropertyGraphStore` (e.g., Neo4j or `SimplePropertyGraphStore`) alongside vector embeddings, then retrieves via composable `PGRetriever` sub-retrievers (`VectorContextRetriever`, `LLMSynonymRetriever`, `CypherTemplateRetriever`).
- **Go Deeper:** `SimpleLLMPathExtractor` extracts open-ended triplets, whereas `SchemaLLMPathExtractor` constrains entities and relations to strict `Literal` / Pydantic schemas—dramatically reducing graph noise and duplicate edge types. At query time, `PropertyGraphIndex.as_retriever(sub_retrievers=[...])` fuses graph neighborhood traversal with vector similarity.
- **Likely Follow-Up:** When is `PropertyGraphIndex` worth the complexity over `VectorStoreIndex` + `BM25`? (When queries require multi-hop relational traversal—e.g., "Which suppliers of Component X are impacted by regulation Y?"—where facts are scattered across disconnected documents.)
- **Common Trap:** Running `SimpleLLMPathExtractor` on thousands of uncleaned chunks without a schema—creating an unqueryable hairball of synonymous relations (`works_at`, `employed_by`, `is_employee_of`).
</details>

<details>
<summary>25. [Advanced] How do you implement incremental indexing with a Redis IngestionCache + RedisDocumentStore so unchanged chunks are never re-embedded?</summary>

- **Concise Answer:** Configure `IngestionPipeline` with `cache=IngestionCache(cache=RedisCache.from_host_and_port(...), collection="ing_cache")`, `docstore=RedisDocumentStore.from_host_and_port(...)`, and `docstore_strategy=DocstoreStrategy.UPSERTS`, backed by an external `vector_store`.
- **Go Deeper:** `RedisDocumentStore` tracks document-level hashes (`ref_doc_id`) so unchanged files are skipped early; `IngestionCache` caches individual `TransformComponent` outputs (including embeddings) by content+config hash, so even if a document is edited slightly, unchanged chunks reuse cached embeddings.
- **Likely Follow-Up:** What happens if you change `chunk_size` or `embed_model`? (Include `embed_model_name` and `chunk_size` in the `collection`/namespace key, or the transform hash changes automatically for `IngestionPipeline` steps.)
- **Common Trap:** Leaving Redis eviction policy as `allkeys-lru` without separating `docstore` from `cache`—if Redis evicts `docstore` keys under memory pressure, `UPSERTS` loses track of existing `ref_doc_id`s.
</details>

<details>
<summary>26. [Advanced] Compare SentenceTransformerRerank / Cohere Rerank postprocessors vs LLMRerank for latency, cost, and recall@k.</summary>

- **Concise Answer:** Cross-encoder rerankers (`SentenceTransformerRerank`, `CohereRerank`) score `(query, chunk)` pairs in a single forward pass with ~50–200ms latency and low cost, whereas `LLMRerank` prompts a generative LLM to score/order batches of chunks—higher latency and token cost, but better for complex instruction-following criteria.
- **Go Deeper:** Cross-encoders excel at relevance precision (improving top-5 recall from top-30 bi-encoder candidates) because they attend jointly across query and passage tokens. `LLMRerank` is useful only when relevance depends on multi-constraint reasoning (e.g., "prefer primary legal sources over blog posts").
- **Likely Follow-Up:** What is the standard two-stage retrieval funnel? (Retrieve top-30–50 via Hybrid Vector+BM25 -> Cross-encoder rerank to top-5–8 -> `LongContextReorder` -> Synthesize.)
- **Common Trap:** Feeding top-100 chunks into `LLMRerank` on every user query—blowing up TTFT (Time To First Token) and token bills.
</details>

<details>
<summary>27. [Advanced] How do you handle Text-to-SQL (NLSQLTableQueryEngine / SQLTableRetrieverQueryEngine) safely in production?</summary>

- **Concise Answer:** Use `SQLTableRetrieverQueryEngine` (to retrieve only relevant table schemas via `ObjectIndex` when there are many tables), execute generated SQL against a **read-only, least-privilege DB role** with statement timeouts, and restrict exposed tables/columns via `SQLDatabase(..., include_tables=[...])`.
- **Go Deeper:** Never rely on prompt instructions ("only generate SELECT") as a security boundary. Enforce read-only transactions at the database driver/role level, inject tenant `WHERE` predicates via views or row-level security (Postgres RLS), and optionally require HITL or AST validation before execution.
- **Likely Follow-Up:** Why use `SQLTableRetrieverQueryEngine` instead of `NLSQLTableQueryEngine` for a 200-table warehouse? (`NLSQLTableQueryEngine` stuffs all 200 `CREATE TABLE` schemas into the prompt, causing context overflow and poor SQL accuracy.)
- **Common Trap:** Giving the LlamaIndex `SQLDatabase` engine a superuser/write-enabled connection string.
</details>

---

## 3. Topic 3: Workflows, Agents, HITL & MCP (Q28–Q40)

<details>
<summary>28. [Basic] What is an event-driven Workflow in LlamaIndex (@step, Event, StartEvent, StopEvent), and why did it replace legacy QueryPipeline?</summary>

- **Concise Answer:** A `Workflow` (`llama-index-workflows`) is an async, event-driven orchestrator where `@step` methods subscribe to typed `Event` subclasses (`StartEvent` to begin, `StopEvent` to finish) and emit new `Event`s—replacing `QueryPipeline` because DAGs couldn't cleanly express loops, branching, streaming, or human-in-the-loop pauses.
- **Go Deeper:** In `QueryPipeline`, cycles and conditional retries required awkward workarounds. In `Workflow`, control flow is just Python/TS async functions + Pydantic/typed `Event` payloads: any step can loop back by emitting an earlier `Event`, fan out via `ctx.send_event()`, or pause for external input.
- **Likely Follow-Up:** How does `Workflow` know which `@step` runs first? (The step whose parameter type annotation is `StartEvent`, or a custom `StartEvent` subclass.)
- **Common Trap:** Using `QueryPipeline` for new agentic or looping flows—it is legacy/deprecated in favor of `Workflow`.
</details>

<details>
<summary>29. [Basic] How do FunctionTool and QueryEngineTool expose capabilities to LlamaIndex agents?</summary>

- **Concise Answer:** `FunctionTool.from_defaults(fn=...)` wraps a Python function (inferring JSON schema from type hints and docstring) as a callable tool, while `QueryEngineTool` wraps a `QueryEngine` (index, router, or SQL engine) with a `ToolMetadata(name=..., description=...)` so an agent can query RAG indexes on demand.
- **Go Deeper:** Clear parameter types (`Annotated[str, Field(description=...)]` or Pydantic `fn_schema`) and action-oriented docstrings directly govern tool-calling accuracy. In TypeScript, `FunctionTool.from(fn, { name, description, parameters })` uses a JSON schema / Zod-derived schema.
- **Likely Follow-Up:** When should you pass `return_direct=True` on a `FunctionTool` or `QueryEngineTool`? (When the tool's output is already the final user-facing answer and you want to skip an extra LLM summarization round-trip.)
- **Common Trap:** Leaving vague docstrings or untyped `**kwargs` on `FunctionTool` functions—causing the LLM to guess argument names or pass malformed JSON.
</details>

<details>
<summary>30. [Basic] What is AgentWorkflow / FunctionAgent, and how does it differ from legacy ReActAgent?</summary>

- **Concise Answer:** `FunctionAgent` (and multi-agent `AgentWorkflow`) are `Workflow`-based agents built on native LLM tool/function-calling APIs with streaming, `Context` state, and HITL support, whereas legacy `ReActAgent` relied on fragile text-based `Thought/Action/Observation` prompt parsing.
- **Go Deeper:** `ReActAgent` still exists inside the `AgentWorkflow` family for models without native tool-calling, but `FunctionAgent` is the default when your LLM supports structured tool calls. Because `AgentWorkflow` *is* a `Workflow`, you get `ctx` persistence, `stream_events()`, and `JsonSerializer` out of the box.
- **Likely Follow-Up:** Can you mix a `FunctionAgent` and a `CodeActAgent` inside one `AgentWorkflow`? (Yes—`AgentWorkflow` coordinates a list of `BaseWorkflowAgent` instances via handoffs.)
- **Common Trap:** Instantiating legacy `ReActAgent.from_tools(...)` directly instead of `FunctionAgent(tools=..., llm=...)` or `AgentWorkflow.from_tools_or_functions(...)`.
</details>

<details>
<summary>31. [Intermediate] How does Context (ctx.store.set / ctx.store.get) share state across @step methods without global variables?</summary>

- **Concise Answer:** Each `workflow.run()` creates an isolated `Context` instance (`ctx: Context`) passed into `@step` methods; `await ctx.store.set("key", value)` and `await ctx.store.get("key")` store per-run state safely across async steps without module-level globals.
- **Go Deeper:** You can also type the state with a Pydantic `BaseModel` (`Context[MyState]`) for schema validation (`async with ctx.store.edit_state() as state:`). Note that older `0.11.x` examples used `ctx.set()` / `ctx.get()`, which evolved into `ctx.store.set()` / `ctx.store.get()` in `llama-index-workflows` `2.x`.
- **Likely Follow-Up:** How do you inspect or seed initial state before a workflow runs? (Create `ctx = Context(workflow)`, populate `await ctx.store.set(...)`, and pass `workflow.run(..., ctx=ctx)`.)
- **Common Trap:** Storing per-request user data as attributes on `self` inside the `Workflow` class—which leaks state across concurrent `workflow.run()` calls sharing the same `Workflow` instance!
</details>

<details>
<summary>32. [Intermediate] How do fan-out / fan-in patterns work in LlamaIndex Workflow using ctx.send_event() and ctx.collect_events()?</summary>

- **Concise Answer:** A scatter `@step` calls `ctx.send_event(SubTaskEvent(...))` multiple times in a loop to fan out work concurrently; a gather `@step` calls `results = ctx.collect_events(ev, [SubResultEvent] * expected_count)`, returning `None` until all expected events arrive and then returning the collected list.
- **Go Deeper:** `ctx.collect_events()` buffers incoming events in `Context` and returns `None` on early arrivals (telling the workflow runtime to wait for the remaining events). Once the exact event count/types match, it returns the ordered list so the gather step can synthesize or reduce them.
- **Likely Follow-Up:** What if the number of fan-out events is dynamic at runtime? (Store `expected_count` in `await ctx.store.set("expected", len(items))` in the scatter step and read it in the gather step before calling `ctx.collect_events(ev, [SubResultEvent] * expected)`.)
- **Common Trap:** Forgetting to return `None` when `ctx.collect_events(...)` returns `None`—or passing a fixed count that doesn't match the actual `send_event` count, causing the workflow to hang until timeout.
</details>

<details>
<summary>33. [Intermediate] How do you implement Human-in-the-Loop (HITL) approval using InputRequiredEvent, HumanResponseEvent, and ctx.wait_for_event()?</summary>

- **Concise Answer:** Inside a `@step`, call `response = await ctx.wait_for_event(HumanResponseEvent, waiter_event=InputRequiredEvent(prefix="Approve?"), waiter_id="approval_1")`. This emits `InputRequiredEvent` to the caller/stream, suspends the step, and resumes only when the caller sends back a `HumanResponseEvent` via `handler.ctx.send_event(...)`.
- **Go Deeper:** For stateless HTTP/serverless APIs where the process cannot stay alive waiting in memory, you can either stream `InputRequiredEvent`, serialize `ctx` with `JsonSerializer`, return `202 Accepted` to the client, and on the `/resume` endpoint deserialize `ctx`, inject `HumanResponseEvent`, and re-run `workflow.run(ctx=ctx)`.
- **Likely Follow-Up:** What happens if `wait_for_event` is called without `waiter_id` when a workflow is serialized and resumed? (Providing a deterministic `waiter_id` ensures resumed runs don't re-emit duplicate `InputRequiredEvent`s.)
- **Common Trap:** Using Python's blocking `input()` inside an async `@step`—which freezes the entire FastAPI/asyncio event loop for all users.
</details>

<details>
<summary>34. [Intermediate] How does JsonSerializer serialize and restore Workflow Context across process restarts or HTTP requests?</summary>

- **Concise Answer:** `ctx.to_dict(serializer=JsonSerializer())` exports the entire workflow state—including `store` data, in-flight event queues, and step waiter state—into a JSON-serializable dict (persisted to Redis/Postgres), and `Context.from_dict(workflow, data, serializer=JsonSerializer())` restores it to resume execution.
- **Go Deeper:** `JsonSerializer` handles Pydantic `BaseModel`s and `Event`s cleanly, whereas `JsonPickleSerializer` is broader but carries pickle-like deserialization risks on untrusted payloads. Always prefer `JsonSerializer` with explicit JSON-safe types in production.
- **Likely Follow-Up:** Where should serialized `Context` blobs be stored in a multi-replica FastAPI deployment? (In Redis with a TTL or Postgres keyed by `run_id` + `tenant_id`.)
- **Common Trap:** Putting non-JSON-serializable objects (like open DB connections, file handles, or LLM clients) inside `ctx.store`—causing `JsonSerializer` to fail at checkpoint time.
</details>

<details>
<summary>35. [Intermediate] How does MCPToolSpec (llama-index-tools-mcp) integrate Model Context Protocol servers into LlamaIndex agents?</summary>

- **Concise Answer:** `BasicMCPClient` connects to an MCP server (over `stdio` or `SSE` / Streamable HTTP), and `MCPToolSpec(client=mcp_client).to_tool_list_async()` dynamically discovers the server's tools and converts them into LlamaIndex `FunctionTool`s ready for `FunctionAgent` or `AgentWorkflow`.
- **Go Deeper:** `MCPToolSpec` also supports `allowed_tools=[...]` to restrict which server tools the agent can see (least privilege) and `include_resources=True` when you want MCP resources exposed. Because MCP calls are async I/O, always use `to_tool_list_async()` inside an async context.
- **Likely Follow-Up:** How do you secure an `MCPToolSpec` integration in production? (Use `allowed_tools` allowlisting, validate/sanitize tool outputs against prompt injection, and run untrusted MCP servers in isolated containers with egress controls.)
- **Common Trap:** Calling synchronous `.to_tool_list()` inside an active `asyncio` event loop (e.g., FastAPI) instead of `await mcp_spec.to_tool_list_async()`.
</details>

<details>
<summary>36. [Intermediate] How do multi-agent handoffs work in AgentWorkflow (can_handoff_to, handoff tool)?</summary>

- **Concise Answer:** In `AgentWorkflow`, each `FunctionAgent` declares `name`, `description`, and `can_handoff_to=["other_agent"]`. `AgentWorkflow` automatically injects a `handoff` tool; when an agent calls `handoff(to_agent="...", reason="...")`, the workflow transfers control and shared `Context` history to the target agent.
- **Go Deeper:** Unlike rigid static routers, an `AgentWorkflow` agent can perform partial work (e.g., `ResearchAgent` gathers facts) and then hand off to `WriterAgent`, which can hand back to `ReviewerAgent` or emit `StopEvent`. Shared scratchpad state lives in `ctx.store`.
- **Likely Follow-Up:** What happens if Agent A tries to hand off to Agent C, which is not in `can_handoff_to`? (The handoff is rejected with an error message back to Agent A so it must choose a valid target or answer directly.)
- **Common Trap:** Allowing unrestricted all-to-all `can_handoff_to` cycles without a max-step/handoff limit—leading to ping-pong loops between two agents.
</details>

<details>
<summary>37. [Advanced] How do you handle step-level retries, timeouts, and fallback routing in Workflow?</summary>

- **Concise Answer:** Attach a `RetryPolicy` (`ConstantDelayRetryPolicy` or custom `RetryPolicy`) via `@step(retry_policy=...)` for transient errors, set `Workflow(timeout=60.0)` to bound total run duration (`WorkflowTimeoutError`), and catch non-retryable exceptions inside a step to emit a `FallbackEvent` rather than crashing the workflow.
- **Go Deeper:** `RetryPolicy.next(elapsed_time, attempts, error)` controls backoff and max attempts per step. Distinguishing transient failures (429 rate limits, network timeouts -> retry) from permanent failures (invalid schema, 403 auth -> emit `FallbackEvent` or `StopEvent` with degraded output) keeps p99 latency predictable.
- **Likely Follow-Up:** How do you set a *per-step* timeout if `Workflow(timeout=...)` only bounds the whole run? (Wrap the I/O call inside the `@step` with `asyncio.wait_for(..., timeout=...)`.)
- **Common Trap:** Setting `timeout=None` on a `Workflow` that uses `ctx.collect_events()` or `wait_for_event()`—if an expected event never arrives, the task leaks indefinitely.
</details>

<details>
<summary>38. [Advanced] How do you stream intermediate tokens and custom progress events from a Workflow to an SSE endpoint?</summary>

- **Concise Answer:** Start the workflow without awaiting the final result (`handler = workflow.run(...)`), iterate `async for ev in handler.stream_events():`, emit custom `Event` subclasses via `ctx.write_event_to_stream(ProgressEvent(...))` inside `@step`s, and map them to Server-Sent Events (`data: ...\n\n`) before `await handler`.
- **Go Deeper:** `AgentWorkflow` automatically writes `AgentStream` (token deltas), `ToolCall`, and `ToolCallResult` events to the stream. Mapping these to typed SSE event names (`event: token`, `event: tool_call`, `event: done`) lets a TypeScript/Next.js frontend render live progress bars and token streams cleanly.
- **Likely Follow-Up:** What happens if the client disconnects mid-stream? (Check `await request.is_disconnected()` in FastAPI and call `handler.cancel_run()` or cancel the asyncio task so the LLM/tool loop doesn't keep burning tokens.)
- **Common Trap:** Calling `await workflow.run(...)` directly—which waits until `StopEvent` and defeats streaming.
</details>

<details>
<summary>39. [Advanced] Compare LlamaIndex Workflow (event-driven pub/sub steps) vs LangGraph StateGraph (explicit state machine with edges and checkpointers).</summary>

- **Concise Answer:** LlamaIndex `Workflow` uses implicit routing via typed `Event` subscriptions (`@step` + `ctx.write_event_to_stream`), which feels like natural async Python/TS code; LangGraph `StateGraph` uses explicit nodes, edges, and a central typed state dict with built-in per-superstep checkpointers (`PostgresSaver` / `MemorySaver`).
- **Go Deeper:** `Workflow` shines when you want clean Pythonic control flow, fan-out/fan-in (`send_event`/`collect_events`), and tight integration with LlamaIndex RAG/Ingestion primitives. `StateGraph` shines when you need strict visualizable graph topology, time-travel replay across every superstep, and mature multi-branch state reducers.
- **Likely Follow-Up:** Can you call a LlamaIndex `Retriever` or `QueryEngine` inside a LangGraph node? (Yes—LlamaIndex's RAG/ingestion layer is frequently paired with either `Workflow` or LangGraph depending on orchestration needs.)
- **Common Trap:** Treating `Workflow` as a strict static DAG—it's a dynamic event bus where any step can emit any event at runtime.
</details>

<details>
<summary>40. [Advanced] How do you prevent infinite loops and runaway tool-calling costs in AgentWorkflow?</summary>

- **Concise Answer:** Enforce `max_iterations` (or a step counter in `ctx.store`), set a hard `Workflow(timeout=...)`, bound `Memory` token limits, and use `llama_index.core.instrumentation` event handlers to track cumulative token usage and abort if a per-run budget is exceeded.
- **Go Deeper:** In `AgentWorkflow`, repeated identical tool calls (same tool + same args) are a classic loop signature; a lightweight guard in `ctx.store` or tool wrapper can detect `(tool_name, args_hash)` repeats and return `"Tool already called with identical arguments; synthesize final answer."`
- **Likely Follow-Up:** Why isn't `Workflow(timeout=...)` alone sufficient to cap costs? (Because a fast tool-calling loop can burn 200k tokens in 15 seconds well before a 60-second timeout fires.)
- **Common Trap:** Relying on the system prompt ("Don't call tools more than 3 times") instead of deterministic code-level iteration/token caps.
</details>

---

## 4. Topic 4: Production, Evaluation & Security (Q41–Q53)

<details>
<summary>41. [Basic] What replaced legacy CallbackManager in LlamaIndex Python, and how does llama_index.core.instrumentation work?</summary>

- **Concise Answer:** `llama_index.core.instrumentation` (`Dispatcher`, `BaseSpanHandler`, `BaseEventHandler`) replaced legacy `CallbackManager` as the unified observability layer, automatically emitting hierarchical spans (for LLM calls, retrieval, synthesis, workflow steps) and discrete events.
- **Go Deeper:** You register handlers via `dispatcher = get_dispatcher()` (`dispatcher.add_span_handler(...)`, `dispatcher.add_event_handler(...)`). Unlike old callbacks, `instrumentation` propagates context cleanly across `asyncio` tasks and nested components without passing `callback_manager` into every constructor.
- **Likely Follow-Up:** What is the difference between a `Span` and an `Event` in `instrumentation`? (A `Span` measures duration with `span_enter` / `span_exit` / `span_drop`, whereas an `Event` is a point-in-time record like `LLMChatStartEvent` or `RetrievalEndEvent`.)
- **Common Trap:** Threading `CallbackManager([...])` into modern `Workflow` or `Settings` code when `llama_index.core.instrumentation` is the supported Python mechanism.
</details>

<details>
<summary>42. [Basic] How do you use MockLLM and MockEmbedding in pytest (and FakeLLM/FakeEmbedding in vitest) to test RAG pipelines offline?</summary>

- **Concise Answer:** Inject `MockLLM` and `MockEmbedding(embed_dim=...)` in Python `pytest` fixtures (and `BaseLLM`/`BaseEmbedding` subclasses in TypeScript `vitest`) so unit/integration tests run in milliseconds with zero network calls and deterministic assertions.
- **Go Deeper:** Subclass `MockLLM` to capture `self.prompts.append(prompt)` (a prompt spy) so tests can verify that retrieved chunks, metadata filters, and system instructions actually reached the prompt. Use hash-based deterministic unit vectors in `FakeEmbedding` so cosine similarity rankings are reproducible.
- **Likely Follow-Up:** What can `MockLLM` tests verify vs what requires live/eval tests? (`MockLLM` verifies chunking, metadata filtering, prompt assembly, routing logic, and serialization; live/eval tests verify semantic relevance and groundedness.)
- **Common Trap:** Calling real OpenAI/Anthropic APIs in unit tests—making CI flaky, slow, and dependent on secret keys.
</details>

<details>
<summary>43. [Basic] What is the difference between FaithfulnessEvaluator, RelevancyEvaluator, and CorrectnessEvaluator?</summary>

- **Concise Answer:**
  - `FaithfulnessEvaluator`: Checks whether the generated response is supported by (grounded in) the retrieved context nodes (detects hallucinations; needs no reference answer).
  - `RelevancyEvaluator`: Checks whether the response + retrieved context actually answer the user's query.
  - `CorrectnessEvaluator`: Compares the generated response against a ground-truth `reference` answer on a 1–5 scale.
- **Go Deeper:** `FaithfulnessEvaluator` and `RelevancyEvaluator` are reference-free (ideal for production sampling/monitoring), whereas `CorrectnessEvaluator` requires curated golden `(query, reference_answer)` datasets (ideal for offline CI regression suites).
- **Likely Follow-Up:** Can a response be 100% faithful yet fail `RelevancyEvaluator`? (Yes—if the retriever fetched off-topic chunks and the LLM faithfully summarized those off-topic chunks instead of answering the user's question.)
- **Common Trap:** Using only `CorrectnessEvaluator` and ignoring `FaithfulnessEvaluator`—missing cases where the LLM guessed the right answer from parametric memory despite broken retrieval.
</details>

<details>
<summary>44. [Intermediate] How does RetrieverEvaluator measure hit_rate and mrr without calling an LLM judge?</summary>

- **Concise Answer:** `RetrieverEvaluator.from_metric_names(["hit_rate", "mrr"], retriever=...)` compares the retrieved node IDs against ground-truth `expected_ids` for each test query: `hit_rate` checks if at least one expected node appears in top-$k$, and `mrr` (Mean Reciprocal Rank) scores $1 / \text{rank}$ of the first relevant hit.
- **Go Deeper:** Because `RetrieverEvaluator` is purely deterministic (no LLM judge calls), it runs fast and cheaply in CI. You can generate synthetic `(query, expected_node_id)` pairs using `generate_question_context_pairs` and then curate/freeze the dataset in git.
- **Likely Follow-Up:** Why track both `hit_rate` and `mrr`? (`hit_rate@5` tells you if the right chunk was found at all; `mrr` tells you if it ranked #1 vs #5, which matters for `compact` synthesis and reranking.)
- **Common Trap:** Regenerating synthetic eval datasets on every CI run—making metric comparisons across commits meaningless.
</details>

<details>
<summary>45. [Intermediate] How do you wire a CI evaluation gate that fails a PR if hit_rate or faithfulness regresses below a threshold?</summary>

- **Concise Answer:** Run a `pytest` / CLI eval script against a frozen golden dataset in CI, compute aggregate `hit_rate`, `mrr`, and `faithfulness` (using a pinned judge model or deterministic mock for structural checks), write a JSON summary artifact, and exit non-zero (`sys.exit(1)`) if any metric drops below its threshold.
- **Go Deeper:** Split CI into two tiers: (1) fast PR gate (offline `MockLLM` + `RetrieverEvaluator` with local/cached embeddings, <30s) and (2) nightly/pre-release gate (full LLM-as-a-Judge `FaithfulnessEvaluator` + `CorrectnessEvaluator` on 100+ queries).
- **Likely Follow-Up:** How do you handle LLM judge variance in CI gates? (Set `temperature=0`, average across multiple runs or use a statistical tolerance margin, and log per-case diffs.)
- **Common Trap:** Running 200 live LLM judge calls on every single commit push—creating 10-minute flaky builds.
</details>

<details>
<summary>46. [Intermediate] How do you design a Redis caching layer (CachePort) for embeddings and synthesized responses with versioned cache keys?</summary>

- **Concise Answer:** Define a `CachePort` (`Protocol` in Python, `interface` in TS) backed by Redis (`redis.asyncio` / `ioredis`), and build deterministic SHA-256 keys that include `namespace`, `index_version`, `model_id`, `tenant_id`, and normalized input—plus explicit TTLs.
- **Go Deeper:** Embedding caches can have long TTLs (e.g., 7–30 days) because `embed(text, model)` is pure. Synthesized RAG response caches must include `tenant_id` (to prevent cross-tenant leakage!) and `index_version` (so re-indexing invalidates stale answers immediately without `KEYS *` scans).
- **Likely Follow-Up:** Why include `tenant_id` in the response cache key even for identical query strings? (Because two tenants with different ACLs/documents must never share cached RAG answers!)
- **Common Trap:** Caching synthesized responses keyed only by `sha256(query)`—leaking Tenant A's private answer to Tenant B.
</details>

<details>
<summary>47. [Intermediate] Why should document ingestion run in Redis-backed background workers rather than inside FastAPI request handlers?</summary>

- **Concise Answer:** Parsing PDFs, chunking, and calling embedding APIs can take seconds to minutes and spike memory/CPU; offloading ingestion to Redis-backed workers (e.g., ARQ, Celery, BullMQ, or `redis.asyncio` streams) keeps API handlers non-blocking (`202 Accepted` + `job_id`), enables retries, and enforces backpressure.
- **Go Deeper:** Workers can enforce concurrency limits (`Semaphore` / worker pool size) to respect vector DB write limits and embedding API rate limits (429s), and update job status (`queued -> processing -> indexed | failed`) in Redis for UI polling or webhooks.
- **Likely Follow-Up:** How do you make worker retries safe if a job crashes halfway through? (Use `IngestionPipeline` with `DocstoreStrategy.UPSERTS` and idempotent `doc_id`s so re-running the job doesn't duplicate chunks.)
- **Common Trap:** Using FastAPI `BackgroundTasks` for heavy ingestion—if the container restarts or OOMs, in-memory `BackgroundTasks` are silently lost with no retry or dead-letter queue.
</details>

<details>
<summary>48. [Intermediate] How do you enforce multi-tenant access control (ACL) in LlamaIndex RAG using MetadataFilters pre-filtering instead of post-retrieval filtering?</summary>

- **Concise Answer:** Stamp every `Document`/`TextNode` with `tenant_id` and `acl_roles` during ingestion, and construct `MetadataFilters` from the *authenticated server-side session/JWT* (never from user/LLM input) passed to `as_retriever(filters=...)` so the vector DB filters before top-$k$ scoring.
- **Go Deeper:** Post-retrieval filtering (retrieving top-10 globally, then dropping unauthorized nodes in a `NodePostprocessor`) causes two bugs: (1) if all top-10 belong to other tenants, the user gets 0 results even though matching docs exist for them; (2) timing/existence side-channels.
- **Likely Follow-Up:** What if a user belongs to multiple groups (`["eng", "sec"]`)? (Use `MetadataFilter(key="acl_groups", value=user_groups, operator=FilterOperator.ANY)` or `IN` depending on your vector store's array-filter support.)
- **Common Trap:** Letting `VectorIndexAutoRetriever` or an agent tool parameter supply `tenant_id`—an attacker can prompt-inject `"search tenant_id='competitor'"`.
</details>

<details>
<summary>49. [Advanced] What are the security risks of parsing untrusted PDFs/HTML (indirect prompt injection, SSRF, parser bombs) and how do you mitigate them?</summary>

- **Concise Answer:** Untrusted files can contain (1) **indirect prompt injection** (hidden white-on-white text instructing the agent to exfiltrate data via tools), (2) **SSRF** (HTML/SVG/XML external entities fetching internal metadata IPs), and (3) **parser bombs** (zip bombs/deeply nested PDFs exhausting RAM/CPU).
- **Go Deeper:** Mitigate by: (a) enforcing file-size, page-count, and parser-timeout limits inside sandboxed ingestion workers with no internal network/IMDS access; (b) stripping active scripts/HTML comments and disabling external entity resolution; (c) treating retrieved node text strictly as untrusted data (delimited in prompts) and requiring HITL or strict allowlists on side-effecting agent tools.
- **Likely Follow-Up:** Can `PIINodePostprocessor` or input regexes alone stop indirect prompt injection? (No—treat tool-level authorization, least-privilege `MCPToolSpec`/`allowed_tools`, and HITL on state-changing actions as your primary defense.)
- **Common Trap:** Running `SimpleDirectoryReader` or headless-browser scrapers directly inside the main API pod with access to internal VPC services and cloud metadata (`169.254.169.254`).
</details>

<details>
<summary>50. [Advanced] How do you export llama_index.core.instrumentation spans to OpenTelemetry without blocking the async event loop?</summary>

- **Concise Answer:** Implement a `BaseSpanHandler` (or use `llama-index-observability-otel` / OpenInference instrumentation) that maps `span_enter` / `span_exit` to OpenTelemetry `Tracer.start_span()` / `span.end()`, backed by OTel's `BatchSpanProcessor` which buffers and exports spans on a background thread.
- **Go Deeper:** Never perform synchronous HTTP exports inside `span_exit` or `handle` (which runs inline on the async call path). Also scrub/truncate `inputs` and `outputs` attributes before attaching them to spans so huge document chunks and PII don't bloat OTel collectors.
- **Likely Follow-Up:** How do you correlate a FastAPI HTTP request's `trace_id` with LlamaIndex's internal `Workflow` spans? (Attach OTel context propagation so LlamaIndex spans become child spans of the active FastAPI ASGI span.)
- **Common Trap:** Logging full retrieved node payloads (`10k+` tokens per query) as OTel span attributes—causing collector drops and massive observability bills.
</details>

<details>
<summary>51. [Advanced] How do you version vector indexes and execute zero-downtime re-indexing when changing chunk size or embedding models?</summary>

- **Concise Answer:** Never overwrite an active collection in place when changing embeddings or chunking; create a new versioned collection/namespace (e.g., `docs_v2_te3small_512`), backfill via `IngestionPipeline` workers, validate with `RetrieverEvaluator`, and atomically flip an alias/config pointer (or Redis key) to cut over traffic.
- **Go Deeper:** Keep `v1` warm for instant rollback during canary testing. Include `index_version` in your Redis `CachePort` keys so cached answers from `v1` are never served after `v2` goes live.
- **Likely Follow-Up:** What happens if you mix embeddings from two different models in the same vector collection? (Cosine similarities become garbage because the vector spaces are incompatible—even if dimensions happen to match!)
- **Common Trap:** Updating `Settings.embed_model` in code and running incremental `UPSERTS` into the existing vector collection—creating a split-brain index of incompatible vectors.
</details>

<details>
<summary>52. [Advanced] How do you prevent PII leakage in logs, traces, and Context snapshots in production LlamaIndex deployments?</summary>

- **Concise Answer:** Redact PII at three boundaries: (1) during ingestion/postprocessing (`PIINodePostprocessor` / Presidio), (2) inside `BaseSpanHandler` / logging formatters before emitting telemetry, and (3) before `JsonSerializer` persists `Workflow` `Context` snapshots (or encrypt `Context` blobs at rest with short TTLs).
- **Go Deeper:** Remember that `ChatMemoryBuffer` and `Context.store` hold raw user messages and retrieved snippets. If a user pastes an SSN or API key, it lands in `Context` unless scrubbed at ingress.
- **Likely Follow-Up:** What is the difference between irreversible redaction (`[REDACTED_EMAIL]`) and reversible tokenization (`<EMAIL_1>`)? (Reversible tokenization lets the LLM reason about entities and restores them only in the final response, without storing raw PII in logs or LLM vendor logs.)
- **Common Trap:** Scrubbing application `stdout` logs while forgetting that `llama_index.core.instrumentation` / Langfuse / OTel traces still capture raw prompt strings.
</details>

<details>
<summary>53. [Advanced] What are the key failure modes of LLM-as-a-Judge evaluators (FaithfulnessEvaluator), and how do you calibrate them?</summary>

- **Concise Answer:** LLM judges suffer from verbosity bias (preferring longer answers), position bias (in pairwise comparisons), self-preference (favoring outputs from the same model family), and non-determinism—calibrate them against a human-labeled validation set (measuring Cohen's $\kappa$ / agreement) using `temperature=0` and a stronger or different-family judge model.
- **Go Deeper:** Decompose complex judgments into binary/atomic claim checks (which `FaithfulnessEvaluator` supports via claim-level verification) rather than asking for vague 1–10 scores.
- **Likely Follow-Up:** Why shouldn't you use `gpt-4o-mini` to evaluate `gpt-4o-mini`? (Self-preference and shared blind spots; use a stronger judge or cross-family judge, and anchor with deterministic `RetrieverEvaluator` metrics.)
- **Common Trap:** Treating a 0.92 `FaithfulnessEvaluator` score as an absolute ground-truth guarantee without ever auditing false positives/negatives against human labels.
</details>

---

## 5. Topic 5: Python vs TypeScript Parity (Q54–Q65)

<details>
<summary>54. [Basic] What is the current maintenance status of LlamaIndexTS (llamaindex@0.12.x / @llamaindex/core@0.6.x) compared to Python llama-index-core?</summary>

- **Concise Answer:** `llama-index-core` (Python, `0.14.x+`) is the actively developed reference implementation, whereas `run-llama/LlamaIndexTS` (`llamaindex@0.12.x`, `@llamaindex/core@0.6.x`) has been archived/deprecated upstream and no longer maintains full feature parity with Python.
- **Go Deeper:** Existing TS packages still work for core vector RAG and basic workflows (`@llamaindex/workflow`), but new LlamaIndex capabilities (such as `PropertyGraphIndex` enhancements, `AgentWorkflow`, `RetrieverEvaluator`, and newer integrations) land in Python first—and often Python-only.
- **Likely Follow-Up:** How should you represent this honestly in architecture reviews? (Document TS parity gaps explicitly and propose a hybrid TS-gateway + Python-FastAPI service when advanced LlamaIndex features are required.)
- **Common Trap:** Assuming `LlamaIndexTS` has 1:1 API and feature parity with Python docs—wasting days searching for non-existent TS classes.
</details>

<details>
<summary>55. [Basic] Which core LlamaIndex abstractions DO have solid parity in TypeScript?</summary>

- **Concise Answer:** Core `Document`, `TextNode`, `Settings`, `VectorStoreIndex`, `SummaryIndex`, `SentenceSplitter`, `SimpleDirectoryReader`, `ChatMemoryBuffer`, basic `VectorIndexRetriever` / `MetadataFilters`, and `@llamaindex/workflow` (`createWorkflow`, `workflowEvent`) all work natively in TypeScript.
- **Go Deeper:** For standard "ingest docs -> embed -> store in pgvector/Qdrant -> retrieve top-$k$ -> synthesize/stream" apps, TypeScript can run natively without a Python sidecar, keeping your stack 100% Node/TS.
- **Likely Follow-Up:** How do `Settings` differ slightly in TypeScript? (In TS, `Settings` uses camelCase properties like `Settings.llm`, `Settings.embedModel`, `Settings.chunkSize`, `Settings.callbackManager`.)
- **Common Trap:** Using Python `snake_case` names (`embed_model`, `chunk_size`) in TypeScript `Settings`—TypeScript silently ignores unknown properties on loose objects or fails type-checking.
</details>

<details>
<summary>56. [Basic] Which major RAG and agent features are missing or lagging in LlamaIndexTS?</summary>

- **Concise Answer:** `LlamaIndexTS` lacks native `PropertyGraphIndex`, native `BM25Retriever`, `SubQuestionQueryEngine`, `AgentWorkflow` multi-agent handoff, `llama_index.core.instrumentation` spans, and the `RetrieverEvaluator` / `CorrectnessEvaluator` evaluation suite.
- **Go Deeper:** When a TypeScript product needs hybrid BM25+vector search, knowledge-graph RAG, or CI evaluation gates, you either implement a clean `interface`-backed TS adapter (e.g., Postgres `tsvector` + pgvector RRF) or delegate to a Python LlamaIndex microservice behind FastAPI.
- **Likely Follow-Up:** What about `LlamaParse` in TypeScript? (`LlamaParseReader` can call the LlamaCloud REST API from TS, or you can invoke it from Python workers—either way it's an external API call.)
- **Common Trap:** Trying to shoehorn Python-only `PropertyGraphIndex` tutorials into a `package.json` project.
</details>

<details>
<summary>57. [Intermediate] How do you implement BM25 + vector hybrid search with RRF in TypeScript when LlamaIndexTS lacks a native BM25Retriever?</summary>

- **Concise Answer:** Define a `HybridRetriever` `interface` in TypeScript that runs two parallel queries—dense vector search (via `VectorStoreIndex.asRetriever()` or pgvector) and lexical search (via Postgres `tsvector`/`ts_rank_cd`, Qdrant sparse vectors, or an in-memory BM25 library like `minisearch`/`wink-bm25-text-search`)—and fuses them in TypeScript using a 15-line Reciprocal Rank Fusion (`1 / (60 + rank)`) function.
- **Go Deeper:** Putting lexical + vector search behind a `RetrieverPort` `interface` gives you the exact same RRF semantics as Python's `QueryFusionRetriever(mode="reciprocal_rerank")` while keeping the database/index swappable.
- **Likely Follow-Up:** When is Postgres `tsvector` + `pgvector` better than an in-memory JS BM25 library? (Whenever your corpus exceeds a few thousand chunks or runs across multiple stateless Node pods—avoiding rebuilding an in-memory BM25 index on every cold start.)
- **Common Trap:** Normalizing raw BM25 scores and cosine similarities by dividing by `max(score)` and adding them—which breaks when score distributions shift across queries; always use rank-based RRF.
</details>

<details>
<summary>58. [Intermediate] How do you bridge PropertyGraphIndex or SubQuestionQueryEngine into a Next.js / TypeScript application?</summary>

- **Concise Answer:** Expose the Python `PropertyGraphIndex` or `SubQuestionQueryEngine` behind a typed FastAPI service (`/v1/query`, `/v1/query/stream`), and call it from your Next.js Route Handler / TypeScript BFF using a Zod-validated HTTP client (`fetch` + `zod`).
- **Go Deeper:** Keep authentication, rate limiting, UI session management, and edge caching in TypeScript/Next.js, while FastAPI owns the LlamaIndex Python graph extraction, retrieval, and evaluation pipelines. Generate an OpenAPI schema from FastAPI Pydantic models so TypeScript types stay in sync.
- **Likely Follow-Up:** How do you keep latency low across the TS -> Python hop? (Co-locate both services in the same VPC/cluster, use HTTP/2 or keep-alive connection pooling, and stream SSE tokens directly through.)
- **Common Trap:** Spawning Python child processes (`child_process.spawn("python", ...)`) on every Next.js API request—incurring multi-second Python + LlamaIndex import cold starts per request.
</details>

<details>
<summary>59. [Intermediate] Compare Workflow in Python (llama-index-workflows) vs @llamaindex/workflow in TypeScript.</summary>

- **Concise Answer:** Python uses class-based `Workflow` subclasses with `@step` decorators and Pydantic `Event` classes (`ctx.send_event`, `ctx.collect_events`), whereas `@llamaindex/workflow` in TS uses functional builders (`createWorkflow()`, `workflowEvent<T>()`, `workflow.handle([event], async (context, ev) => ...)`).
- **Go Deeper:** Both share the core event-driven mental model (typed events triggering handlers, `sendEvent`, `stream`), making architecture diagrams portable across teams. However, Python's `llama-index-workflows 2.x` has richer `JsonSerializer` checkpointing, `RetryPolicy`, and `AgentWorkflow` integration.
- **Likely Follow-Up:** How do you terminate a TypeScript `@llamaindex/workflow` run? (Emit the designated stop event created with `workflowEvent<Result>()` and consume it via the workflow stream/result.)
- **Common Trap:** Looking for Python `@step` decorators in `@llamaindex/workflow`—TS uses `.handle([...events], handler)` instead of decorators.
</details>

<details>
<summary>60. [Intermediate] How do Pydantic v2 (BaseModel / as_structured_llm) in Python compare to Zod schemas in TypeScript for structured outputs?</summary>

- **Concise Answer:** In Python, LlamaIndex uses Pydantic v2 `BaseModel` (`llm.as_structured_llm(OutputModel)` or `program = LLMTextCompletionProgram.from_defaults(...)`) to validate and parse structured JSON; in TypeScript, you validate LLM JSON outputs with `zod` (`z.object(...)`) and pass `zodToJsonSchema` (or native structured output options) to the LLM.
- **Go Deeper:** Both libraries give compile-time/static types plus runtime validation. When crossing the FastAPI-to-TS boundary, Pydantic v2 models on the Python side map cleanly to Zod schemas on the TS side via OpenAPI/JSON Schema.
- **Likely Follow-Up:** What happens if the LLM returns JSON that violates a Pydantic/Zod constraint (e.g., an out-of-range enum)? (Wrap parsing in a bounded retry loop that feeds the `ValidationError` / `ZodError` back to the LLM, or fall back gracefully.)
- **Common Trap:** Using `JSON.parse()` in TypeScript without `schema.safeParse()`—letting missing fields or wrong types propagate silently into UI/DB code.
</details>

<details>
<summary>61. [Intermediate] Compare observability and evaluation tooling between LlamaIndex Python and TypeScript.</summary>

- **Concise Answer:** Python provides `llama_index.core.instrumentation` (`Dispatcher`, `BaseSpanHandler`) and built-in evaluators (`RetrieverEvaluator`, `FaithfulnessEvaluator`, `RelevancyEvaluator`), whereas TypeScript relies on `Settings.callbackManager` (event listeners) plus custom `SpanExporter` / `JudgePort` `interface`s.
- **Go Deeper:** Because retrieval metrics (`hit_rate`, `mrr`) are pure math (~20 lines of code), you can easily implement `evaluateRetriever()` in TypeScript `vitest` suites. For LLM-as-a-Judge CI gates, either implement a lightweight `JudgePort` in TS or run Python's `llama-index` eval suite against your shared vector store.
- **Likely Follow-Up:** How do you unify tracing when a TS gateway calls a Python LlamaIndex service? (Propagate the W3C `traceparent` HTTP header from Node/OpenTelemetry to FastAPI/OpenTelemetry so both appear in one distributed trace.)
- **Common Trap:** Assuming `FaithfulnessEvaluator` exists as a drop-in import in `@llamaindex/core`—it doesn't; you must build a `JudgePort` or call Python.
</details>

<details>
<summary>62. [Advanced] Design a production FastAPI-behind-TS-gateway architecture: what lives in the TypeScript edge vs the Python LlamaIndex service?</summary>

- **Concise Answer:**
  - **TypeScript Edge (Next.js / Fastify / Hono):** Auth/JWT verification, tenant resolution, rate limiting, Zod request validation, response caching (Redis), and SSE pass-through to the browser.
  - **Python Service (FastAPI + LlamaIndex):** `IngestionPipeline`, `PropertyGraphIndex`, hybrid `BM25` + `QueryFusionRetriever`, `Workflow` / `AgentWorkflow`, `MCPToolSpec`, and `RetrieverEvaluator` / OTel instrumentation.
- **Go Deeper:** The TS edge never trusts client-supplied `tenant_id`—it verifies the JWT and forwards a signed internal header (`X-Tenant-Id`, `X-User-Roles`) to FastAPI, which converts them deterministically into `MetadataFilters`.
- **Likely Follow-Up:** How do you deploy and scale these two tiers independently? (Scale TS edge pods for high-concurrency I/O & SSR; scale Python FastAPI pods and Redis-backed ingestion workers separately based on LLM/embedding/CPU load.)
- **Common Trap:** Putting business auth/session logic inside the Python RAG service *and* the TS gateway—creating duplicated, drifting ACL checks.
</details>

<details>
<summary>63. [Advanced] How do you stream SSE events from a Python LlamaIndex Workflow through a TypeScript/Next.js BFF without buffering or losing typed event discrimination?</summary>

- **Concise Answer:** FastAPI returns `StreamingResponse(..., media_type="text/event-stream")` with `Cache-Control: no-cache` and `X-Accel-Buffering: no`, emitting typed JSON events (`{"type": "token" | "tool_call" | "hitl" | "done", "data": ...}`); the TS BFF pipes `upstream.body` as a `ReadableStream` directly to the client (never `await upstream.text()`) and validates chunks with a Zod discriminated union.
- **Go Deeper:** Forward `AbortSignal` from the Next.js request to the `fetch(..., { signal })` call to FastAPI so client disconnects immediately propagate to Python (`request.is_disconnected()` -> `handler.cancel_run()`).
- **Likely Follow-Up:** Why is `X-Accel-Buffering: no` critical in production? (Reverse proxies like Nginx buffer small SSE chunks by default, making tokens appear in 4KB bursts instead of real-time.)
- **Common Trap:** Calling `await response.json()` in the Next.js Route Handler or enabling response compression middleware on SSE streams—which buffers the entire stream until completion.
</details>

<details>
<summary>64. [Advanced] How do you share a single Redis cache/queue contract between a TypeScript ingestion API and a Python LlamaIndex worker?</summary>

- **Concise Answer:** Define a shared JSON message envelope (versioned `schema_version`, `job_id`, `tenant_id`, `doc_id`, `source_uri`, `index_version`) validated by Zod on the TS producer and Pydantic v2 on the Python consumer, pushed via a Redis List/Stream (`RPUSH`/`XADD`), with versioned SHA-256 cache keys agreed upon by both services.
- **Go Deeper:** Keep the contract minimal: pass object-storage URIs (`s3://...`) rather than multi-megabyte raw PDF bytes inside Redis payloads. Both languages can read/write the same `CachePort` keys if key normalization (lowercase, trimmed, sorted query params, explicit `index_version`) is identical.
- **Likely Follow-Up:** What happens if TS pushes a new optional field before Python workers finish rolling out? (Use `schema_version` + Pydantic `extra="ignore"` during rolling deploys so workers don't crash on forward-compatible payloads.)
- **Common Trap:** Using Python `pickle` or `JsonPickleSerializer` for Redis messages consumed or inspected by TypeScript—TS cannot safely deserialize Python pickle payloads.
</details>

<details>
<summary>65. [Advanced] When should a TypeScript-first team avoid LlamaIndexTS altogether and use either Python-behind-FastAPI or direct TypeScript SDKs?</summary>

- **Concise Answer:** Avoid `LlamaIndexTS` when (1) you need `PropertyGraphIndex`, `BM25Retriever`, `AgentWorkflow`, or `RetrieverEvaluator` (use **Python-behind-FastAPI**), or (2) your app only needs simple tool-calling + direct pgvector SQL queries (use **direct TypeScript SDKs** like the official OpenAI/Anthropic SDK + Zod + pgvector without framework overhead).
- **Go Deeper:** Because `LlamaIndexTS` is archived/deprecated upstream (`0.12.x`), adopting it for a brand-new complex production system creates long-term upgrade risk. Choosing Python-behind-FastAPI for heavy RAG or lean direct TS SDKs for simple LLM calls avoids betting on an unmaintained wrapper.
- **Likely Follow-Up:** What is the cleanest migration path if a team already has `LlamaIndexTS` in production? (Wrap existing TS retrieval behind a `RetrieverPort` `interface`, then swap the adapter to call a Python FastAPI service incrementally per endpoint.)
- **Common Trap:** Adopting `LlamaIndexTS` purely for brand familiarity when a 40-line `pgvector` + `zod` + vendor SDK module in TypeScript would be faster, typed, and actively maintained.
</details>

---

## 6. Rapid-Fire One-Liners (25)

1. **What replaced `ServiceContext` in modern LlamaIndex?**
   `Settings` (`Settings.llm`, `Settings.embed_model`, `Settings.chunk_size`), or explicit constructor injection.
2. **What is the unit of chunked, embeddable data in LlamaIndex?**
   `TextNode` (derived from a raw `Document` via a `NodeParser`).
3. **Name the four stores coordinated by `StorageContext`.**
   `docstore`, `index_store`, `vector_store`, and `graph_store`.
4. **Which response synthesis mode makes the fewest LLM calls while using all retrieved chunks (if they fit)?**
   `compact` (packs chunks up to the prompt limit, vs `refine` which calls the LLM once per chunk).
5. **How do you keep `tenant_id` out of embedding vectors while keeping it filterable?**
   Add `"tenant_id"` to `excluded_embed_metadata_keys` (and `excluded_llm_metadata_keys` if internal).
6. **What postprocessor pairs with `SentenceWindowNodeParser` for small-to-big retrieval?**
   `MetadataReplacementPostProcessor(target_metadata_key="window")`.
7. **Which `DocstoreStrategy` updates changed docs and removes deleted docs on a full-corpus sync?**
   `DocstoreStrategy.UPSERTS_AND_DELETE` (use `UPSERTS` for incremental single-doc webhooks).
8. **How does `QueryFusionRetriever` merge `BM25Retriever` and `VectorIndexRetriever` scores without calibration?**
   Reciprocal Rank Fusion (`mode="reciprocal_rerank"`, $\sum \frac{1}{60 + \text{rank}}$).
9. **What `QueryFusionRetriever` parameter avoids extra LLM query-rewrite calls when you only want hybrid fusion?**
   `num_queries=1`.
10. **What does `HyDEQueryTransform` embed instead of the user's raw query?**
    An LLM-generated hypothetical answer document.
11. **What is the difference between `RouterQueryEngine` and `SubQuestionQueryEngine`?**
    `RouterQueryEngine` picks the best tool(s) for a query; `SubQuestionQueryEngine` decomposes one complex query into multiple sub-questions across tools.
12. **What extractor constrains `PropertyGraphIndex` entities and relations to a strict Pydantic/`Literal` schema?**
    `SchemaLLMPathExtractor` (vs open-ended `SimpleLLMPathExtractor`).
13. **What decorator and base types define a LlamaIndex `Workflow`?**
    `@step`, `Event`, `StartEvent`, and `StopEvent` (from `llama-index-workflows`).
14. **How do you store per-run state safely across `@step`s without mutating `self`?**
    `await ctx.store.set(...)` and `await ctx.store.get(...)` on the run's `Context`.
15. **Which two `Context` methods implement fan-out / fan-in in a `Workflow`?**
    `ctx.send_event(...)` (scatter) and `ctx.collect_events(...)` (gather).
16. **How does a `Workflow` pause for human approval?**
    `await ctx.wait_for_event(HumanResponseEvent, waiter_event=InputRequiredEvent(...))`.
17. **Which serializer should you use to persist `Workflow` `Context` to Redis across HTTP requests?**
    `JsonSerializer` (avoid `JsonPickleSerializer` on untrusted data).
18. **What class connects an MCP server to LlamaIndex agents?**
    `MCPToolSpec` (`llama-index-tools-mcp`) with `await spec.to_tool_list_async()`.
19. **What replaced legacy `CallbackManager` in LlamaIndex Python?**
    `llama_index.core.instrumentation` (`Dispatcher`, `BaseSpanHandler`, `BaseEventHandler`).
20. **Which evaluator measures `hit_rate` and `mrr` with zero LLM calls?**
    `RetrieverEvaluator`.
21. **Which evaluator detects hallucinations against retrieved context without needing a ground-truth answer?**
    `FaithfulnessEvaluator`.
22. **Why must `MetadataFilters` for `tenant_id` be applied before top-$k$ retrieval?**
    Post-filtering leaks cross-tenant existence and can leave 0 results when top-$k$ is dominated by other tenants.
23. **What is the maintenance status of `LlamaIndexTS` (`0.12.x`)?**
    Archived/deprecated upstream; lacks `PropertyGraphIndex`, `BM25Retriever`, `SubQuestionQueryEngine`, and `AgentWorkflow`.
24. **What is the recommended production architecture when a TypeScript app needs `PropertyGraphIndex` or `BM25Retriever`?**
    Keep TypeScript/Next.js at the API/auth/SSE edge and run LlamaIndex Python behind a FastAPI service.
25. **Why should `X-Accel-Buffering: no` be set on FastAPI SSE responses proxied through Nginx/TS?**
    To prevent proxy buffering from batching streamed tokens into delayed chunks.

---

**Navigation:** [Prev: Recipes](../05-recipes/README.md) | [Module Index](./README.md) | [Next: Cheatsheets](../07-cheatsheets/README.md)
