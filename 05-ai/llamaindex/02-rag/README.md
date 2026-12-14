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
| `06` | [Metadata Filtering & Auto-Retrieval](./06-metadata-filtering-and-auto-retrieval.md) | `MetadataFilters`, `FilterOperator`, `VectorIndexAutoRetriever` | Partial |
| `07` | [Sub-Question & Router Query Engines](./07-sub-question-and-router-query-engines.md) | `SubQuestionQueryEngine`, `RouterQueryEngine`, `QueryEngineTool` | Missing `SubQuestionQueryEngine` |
| `08` | [Hierarchical & Sentence-Window Retrieval](./08-hierarchical-and-sentence-window-retrieval.md) | `AutoMergingRetriever`, `SentenceWindowNodeParser`, `MetadataReplacementPostProcessor` | Missing (`interface`-backed TS pattern) |
| `09` | [Structured Outputs & Pydantic Programs](./09-structured-outputs-and-pydantic-programs.md) | `as_structured_llm`, `LLMTextCompletionProgram`, Pydantic v2 / Zod | Partial (Zod schema validation) |
| `10` | [Property Graph Index & GraphRAG](./10-property-graph-index.md) | `PropertyGraphIndex`, entity/relation extractors | Missing (FastAPI Python service recommended) |
| `11` | [Multimodal RAG](./11-multimodal-rag.md) | Multimodal nodes, image-to-text & VLM retrieval | Partial |
| `12` | [RAG Evaluation](./12-rag-evaluation.md) | `FaithfulnessEvaluator`, `RelevancyEvaluator`, `CorrectnessEvaluator`, `RetrieverEvaluator` | Missing advanced eval suites |
| `13` | [Production RAG Architecture](./13-production-rag-architecture.md) | End-to-end hybrid RAG, Redis caching/queues, FastAPI + TS edge | Hybrid (TS edge + Python RAG service) |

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
