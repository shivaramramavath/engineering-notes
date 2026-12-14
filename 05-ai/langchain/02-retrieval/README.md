# 02-retrieval: Ingestion, Vector Stores, Retrievers & RAG Evaluation (`00`–`07`)

> **Scope:** Dual-language (**Python & TypeScript**) retrieval engineering in LangChain v1.x: document loaders, text splitters, embeddings, swappable vector store ports/adapters, seven retriever strategies, two-step RAG chains vs agentic RAG, grounded citations, and RAG evaluation metrics.
> **Prerequisites:** [`../00-setup/README.md`](../00-setup/README.md) (shared setup, `MODEL_NAME` config, [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)) and [`../01-core/README.md`](../01-core/README.md).

---

## Module Index (`00`–`07`)

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-document-loaders.md`](./00-document-loaders.md) | `Document`, `BaseLoader` / `BaseDocumentLoader`, `load()` vs `lazy_load()`, metadata hygiene | Complete |
| 01 | [`01-text-splitters-compared.md`](./01-text-splitters-compared.md) | Character, Recursive, Markdown-Header, Token, and Semantic splitting compared | Complete |
| 02 | [`02-embeddings.md`](./02-embeddings.md) | `Embeddings` / `EmbeddingsInterface`, cosine similarity, batching, Redis embedding cache | Complete |
| 03 | [`03-vector-store-interface-and-adapters.md`](./03-vector-store-interface-and-adapters.md) | `VectorStorePort` (`Protocol` / `interface`), `InMemoryVectorStore` (verified), `pgvector` / Qdrant / Chroma adapters | Complete |
| 04 | [`04-retrievers.md`](./04-retrievers.md) | Similarity, MMR, Multi-Query, Parent-Document, Self-Query, Contextual Compression, Hybrid RRF | Complete |
| 05 | [`05-rag-chain-vs-agentic-rag.md`](./05-rag-chain-vs-agentic-rag.md) | Two-step `Runnable` RAG chain vs `create_agent` / `createAgent` retriever-tool loop | Complete |
| 06 | [`06-citations-and-sources.md`](./06-citations-and-sources.md) | Grounded citations, structured `CitedAnswer`, hallucinated-ID verification | Complete |
| 07 | [`07-evaluating-rag.md`](./07-evaluating-rag.md) | Context Precision, Context Recall, Faithfulness, Groundedness, offline & LangSmith evals | Complete |

---

## Learning Outcomes
After completing `02-retrieval/`, you will be able to:
1. Stream documents lazily with clean `source`, `doc_id`, and `tenant_id` metadata and chunk them without breaking semantic boundaries.
2. Keep embeddings and vector stores behind swappable `EmbeddingProvider` and `VectorStorePort` boundaries (`Protocol` in Python, `interface` in TypeScript).
3. Choose and combine retrieval strategies (Similarity, MMR, Multi-Query, Parent-Document, Self-Query, Contextual Compression, Hybrid RRF).
4. Decide cleanly between a deterministic two-step RAG chain and an agentic `create_agent` / `createAgent` RAG loop.
5. Enforce verifiable source citations and measure Context Precision, Context Recall, Faithfulness, and Groundedness.

---

**Navigation:** [Prev Module: 01-core](../01-core/README.md) | [LangChain Track](../README.md) | [Start: 00 Document Loaders](./00-document-loaders.md)
