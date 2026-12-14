# Module 02: RAG Pipelines & Retrieval (`02-rag/`)

> Build production-grade Retrieval-Augmented Generation (RAG) pipelines in Python (`llama-index-core`) and TypeScript (`llamaindex` / `@llamaindex/core`)—from document ingestion, incremental upserts, and swappable vector stores to hybrid search, query fusion, reranking, GraphRAG, and automated evaluation.

## Prerequisites

Before starting this module, complete [`../01-core/README.md`](../01-core/README.md) (documents, nodes, node parsers, index types, storage contexts, and query engines) and [`../00-setup/README.md`](../00-setup/README.md) (`Settings`, `MockLLM`, and deterministic fake embeddings).

---

## Notes Index (`00`–`13`)

| # | Note | Core Abstractions | TS Parity |
| :--- | :--- | :--- | :--- |
| `00` | [Readers & Parsing](./00-readers-and-parsing.md) | `SimpleDirectoryReader`, `LlamaParse` (credit-based tiers) | Partial (`SimpleDirectoryReader` moved to `@llamaindex/readers/directory`; `DocumentReaderPort` `interface` shown) |
| `01` | [Ingestion Pipelines](./01-ingestion-pipelines.md) | `IngestionPipeline`, transformations, `DocstoreStrategy.UPSERTS`, `IngestionCache` (local/Redis) | Partial (`DocStoreStrategy` casing differs; `run()` return behavior differs) |
| `02` | [Vector Store Integrations Behind an Interface](./02-vector-store-integrations-behind-an-interface.md) | `SimpleVectorStore`, `VectorStorePort` (`Protocol` / `interface`), pgvector/Qdrant/Chroma adapters | Partial (core `SimpleVectorStore` supported; external store adapters vary) |
| `03` | [Retrievers & Postprocessors](./03-retrievers-and-postprocessors.md) | `VectorIndexRetriever`, `SimilarityPostprocessor`, `RerankerPort` | Partial (`VectorIndexRetriever` & `SimilarityPostprocessor` supported; cross-encoder rerankers need adapter/API) |
| `04` | [BM25 & Hybrid Search](./04-bm25-and-hybrid-search.md) | `BM25Retriever`, `LexicalRetriever` `interface`, Reciprocal Rank Fusion (RRF) | Missing native `BM25Retriever` (`LexicalRetriever` TS `interface` verified offline) |
| `05` | [Query Fusion & Multi-Query Retrieval](./05-query-fusion.md) | `QueryFusionRetriever`, query rewriting, RRF & distribution-based fusion | Missing native `QueryFusionRetriever` (TS `interface` / FastAPI adapter) |
| `06` | [Query Transforms & Routing](./06-query-transforms-and-routing.md) | `HyDEQueryTransform`, `RouterQueryEngine`, `PydanticSingleSelector` | Partial (Zod-validated `QueryRouterPort` in TS) |
| `07` | [Metadata Filtering & Auto-Retrieval](./07-metadata-filtering-and-auto-retrieval.md) | `MetadataFilters`, `ExactMatchFilter`, `FilterCondition.AND`, `VectorIndexAutoRetriever` | Partial (`MetadataRetrieverPort` + Zod filter parser in TS) |
| `08` | [Sub-Question & Multi-Document Agents](./08-sub-question-and-multi-document-agents.md) | `SubQuestionQueryEngine`, `LLMQuestionGenerator` | Missing native (`SubQuestionPort` / FastAPI bridge in TS) |
| `09` | [Structured Retrieval & Text-to-SQL](./09-structured-retrieval-and-text-to-sql.md) | `NLSQLTableQueryEngine`, `SQLDatabase`, read-only `SELECT` validation | Partial (`node:sqlite` `PRAGMA query_only` in TS) |
| `10` | [Evaluation Modules](./10-evaluation-modules.md) | `FaithfulnessEvaluator`, `RelevancyEvaluator`, `CorrectnessEvaluator`, `RetrieverEvaluator` | Partial (`RetrieverEvaluator` missing in TS) |
| `11` | [Graph & Property Graph Indexes](./11-graph-and-property-graph-indexes.md) | `PropertyGraphIndex`, `SchemaLLMPathExtractor`, Neo4j | Missing (FastAPI Python service bridge in TS) |
| `12` | [Multimodal Indexes Overview](./12-multimodal-indexes-overview.md) | `MultiModalVectorStoreIndex`, `ImageNode`, `TextNode` | Partial (`ImageNode` supported; `MultiModalVectorStoreIndex` missing) |
| `13` | [Caching & Incremental Indexing](./13-caching-and-incremental-indexing.md) | `IngestionPipeline`, `IngestionCache`, `DocstoreStrategy.UPSERTS`, `CachePort` (Redis) | Partial (`DocStoreStrategy` casing differs) |

---

## Learning Path

```mermaid
flowchart LR
    P["01-core (Nodes, Indexes, Storage)"] --> N0["00: Readers & Parsing"]
    N0 --> N1["01: Ingestion Pipelines"]
    N1 --> N2["02: Vector Stores (Port)"]
    N2 --> N3["03: Retrievers & Postprocessors"]
    N3 --> N4["04: BM25 & Hybrid Search"]
    N4 --> N5["05–08: Advanced Retrieval"]
    N5 --> N9["09–11: Structured, Graph & Multimodal"]
    N9 --> N12["12–13: Evaluation & Production"]
```

---

**Navigation:** [Prev: Core Module](../01-core/README.md) | [LlamaIndex Track](../README.md) | [Next: 00 - Readers & Parsing](./00-readers-and-parsing.md)
