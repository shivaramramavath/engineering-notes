# Module 01: Core Primitives (`01-core/`)

> Master the foundational LlamaIndex abstractions—`Document`, `TextNode`, node parsers, index structures, storage contexts, response synthesizers, query/chat engines, retrievers, and streaming—in both Python (`llama-index-core`) and TypeScript (`llamaindex` / `@llamaindex/core`).

## Prerequisites

Before starting this module, complete [`../00-setup/README.md`](../00-setup/README.md) (Python & TypeScript environment setup, `Settings` global configuration, and the shared offline `MockLLM` / deterministic fake embedder).

---

## Notes Index (`00`–`07`)

| # | Note | Core Abstractions | TS Parity |
| :--- | :--- | :--- | :--- |
| `00` | [Documents, Nodes & Metadata](./00-documents-nodes-and-metadata.md) | `Document`, `TextNode`, `NodeRelationship`, `MetadataMode`, `excluded_llm_metadata_keys` / `excluded_embed_metadata_keys` | Full |
| `01` | [Node Parsers & Chunking](./01-node-parsers-and-chunking.md) | `SentenceSplitter`, `TokenTextSplitter`, `MarkdownNodeParser`, `HierarchicalNodeParser` | Partial (`HierarchicalNodeParser` missing; `interface`-backed TS equivalent shown) |
| `02` | [Index Types Compared](./02-index-types-compared.md) | `VectorStoreIndex`, `SummaryIndex`, `KeywordTableIndex`, `TreeIndex` | Partial (`TreeIndex` missing; `KeywordTableIndex` & `SummaryIndex` supported) |
| `03` | [Storage Contexts & Persistence](./03-storage-contexts-and-persistence.md) | `StorageContext`, `SimpleDocumentStore`, `SimpleVectorStore`, `persist()`, `load_index_from_storage()` | Partial (auto-persisted via `persistDir`, no explicit `.persist()` method) |
| `04` | [Response Synthesizers & Modes](./04-response-synthesizers-and-modes.md) | `get_response_synthesizer`, `compact`, `refine`, `tree_summarize`, `accumulate` | Partial |
| `05` | [Query Engines vs Chat Engines](./05-query-engines-vs-chat-engines.md) | `as_query_engine()`, `as_chat_engine()`, `condense_question`, `context`, `condense_plus_context` | Partial (`condense_plus_context` missing in TS) |
| `06` | [Memory](./06-memory.md) | `ChatMemoryBuffer`, `Memory.from_defaults`, `SimpleChatStore`, `SessionStorePort` | Partial |
| `07` | [Callbacks & Instrumentation](./07-callbacks-and-instrumentation.md) | `llama_index.core.instrumentation` spans/events, TS `Settings.callbackManager` | Partial |

---

## Learning Path

```mermaid
flowchart LR
    S["00-setup (Settings & Mocks)"] --> N0["00: Documents & Nodes"]
    N0 --> N1["01: Node Parsers"]
    N1 --> N2["02: Index Types"]
    N2 --> N3["03: Storage & Persistence"]
    N3 --> N4["04: Response Synthesizers"]
    N4 --> N5["05: Query & Chat Engines"]
    N5 --> N6["06: Retrievers & Postprocessors"]
    N6 --> N7["07: Streaming & Async"]
```

---

**Navigation:** [Prev: Setup Module](../00-setup/README.md) | [LlamaIndex Track](../README.md) | [Next: 00 - Documents, Nodes & Metadata](./00-documents-nodes-and-metadata.md)
