# Documents, Nodes & Metadata (Dual-Language Framework Note)

> Understand LlamaIndex's fundamental data primitives—`Document`, `TextNode`, `NodeRelationship`, and `MetadataMode`—to control exactly what text and metadata reach your embedder versus your LLM.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (Python & TypeScript verified) |
| **Python Baseline** | `llama-index-core >= 0.14.26`, Python 3.12+ |
| **TypeScript Baseline** | `llamaindex >= 0.12.1`, `@llamaindex/core >= 0.6.22`, Node 22 LTS, TS 5.x |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** A `Document` is a coarse-grained container for an entire source artifact (a PDF, Markdown file, or database row). A `TextNode` is an atomic, indexable chunk derived from a `Document`, linked to siblings and parents via `NodeRelationship` (`SOURCE`, `PREVIOUS`, `NEXT`, `PARENT`, `CHILD`).
- **Why It Exists:** Raw documents often carry operational metadata (`tenant_id`, `internal_hash`, `acl_groups`, `file_path`) that you need for filtering in a vector database, but must **hide** from the embedding model (so hashes don't pollute semantic similarity) and/or from the LLM prompt (to save tokens and prevent prompt leakage). `excluded_llm_metadata_keys` and `excluded_embed_metadata_keys` solve this cleanly via `MetadataMode`.
- **Setup Reference:** Package installation, `.env` loading, and `MockLLM` / fake embedder setup live once in [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    D["Document (Raw Source + Metadata)"] -->|NodeParser| N1["TextNode A"]
    D -->|NodeParser| N2["TextNode B"]
    N1 <-->|"NEXT / PREVIOUS"| N2
    N1 -->|"SOURCE"| D
    N1 -->|"MetadataMode.EMBED"| E["Embedder Input (filtered keys)"]
    N1 -->|"MetadataMode.LLM"| L["LLM Prompt Context (filtered keys)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `llama-index-core` primitives configured per [`../00-setup/03-setup-python.md`](../00-setup/03-setup-python.md).

```python
from llama_index.core import Document
from llama_index.core.schema import (
    MetadataMode,
    NodeRelationship,
    RelatedNodeInfo,
    TextNode,
)

doc = Document(
    text="LlamaIndex indexes documents into nodes for retrieval.",
    metadata={
        "source": "architecture.md",
        "tenant_id": "acme-prod",
        "internal_hash": "sha256:9f86d08",
    },
    excluded_llm_metadata_keys=["internal_hash"],
    excluded_embed_metadata_keys=["internal_hash", "tenant_id"],
)

node_a = TextNode(
    text="LlamaIndex indexes documents into nodes.",
    id_="node-a",
    metadata={"source": "architecture.md", "internal_hash": "sha256:9f86d08"},
    excluded_llm_metadata_keys=["internal_hash"],
    excluded_embed_metadata_keys=["internal_hash"],
)
node_b = TextNode(
    text="Nodes maintain explicit graph relationships.",
    id_="node-b",
    metadata={"source": "architecture.md"},
)

node_a.relationships[NodeRelationship.SOURCE] = RelatedNodeInfo(node_id=doc.doc_id)
node_a.relationships[NodeRelationship.NEXT] = RelatedNodeInfo(node_id=node_b.node_id)
node_b.relationships[NodeRelationship.PREVIOUS] = RelatedNodeInfo(node_id=node_a.node_id)

print("LLM view:\n" + node_a.get_content(metadata_mode=MetadataMode.LLM))
print("EMBED view:\n" + doc.get_content(metadata_mode=MetadataMode.EMBED))
print("node_a NEXT ->", node_a.relationships[NodeRelationship.NEXT].node_id)
```

**Observed Output (Python, scratch-verified):**
```text
LLM view:
source: architecture.md

LlamaIndex indexes documents into nodes.
EMBED view:
source: architecture.md

LlamaIndex indexes documents into nodes for retrieval.
node_a NEXT -> node-b
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `llamaindex` primitives configured per [`../00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md).

```typescript
import {
  Document,
  MetadataMode,
  NodeRelationship,
  TextNode,
} from "llamaindex";

const doc = new Document({
  text: "LlamaIndex indexes documents into nodes for retrieval.",
  metadata: {
    source: "architecture.md",
    tenant_id: "acme-prod",
    internal_hash: "sha256:9f86d08",
  },
  excludedLlmMetadataKeys: ["internal_hash"],
  excludedEmbedMetadataKeys: ["internal_hash", "tenant_id"],
});

const nodeA = new TextNode({
  id_: "node-a",
  text: "LlamaIndex indexes documents into nodes.",
  metadata: { source: "architecture.md", internal_hash: "sha256:9f86d08" },
  excludedLlmMetadataKeys: ["internal_hash"],
  excludedEmbedMetadataKeys: ["internal_hash"],
});

const nodeB = new TextNode({
  id_: "node-b",
  text: "Nodes maintain explicit graph relationships.",
  metadata: { source: "architecture.md" },
});

nodeA.relationships[NodeRelationship.SOURCE] = { nodeId: doc.id_ };
nodeA.relationships[NodeRelationship.NEXT] = { nodeId: nodeB.id_ };
nodeB.relationships[NodeRelationship.PREVIOUS] = { nodeId: nodeA.id_ };

console.log("LLM view:\n" + nodeA.getContent(MetadataMode.LLM));
console.log("EMBED view:\n" + doc.getContent(MetadataMode.EMBED));
console.log("nodeA NEXT ->", (nodeA.relationships[NodeRelationship.NEXT] as { nodeId: string }).nodeId);
```

**Observed Output (TypeScript, scratch-verified):**
```text
LLM view:
source: architecture.md

LlamaIndex indexes documents into nodes.
EMBED view:
source: architecture.md

LlamaIndex indexes documents into nodes for retrieval.
nodeA NEXT -> node-b
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `llama_index.core` / `llama_index.core.schema` | `llamaindex` (`@llamaindex/core`) | `LlamaIndexTS` is archived/deprecated upstream (`0.12.x`), though core `Document`/`TextNode` remain stable. |
| **ID Attribute** | `doc.doc_id` / `node.node_id` (and `id_`) | `doc.id_` / `node.id_` | TS uses `id_` consistently rather than `doc_id` / `node_id`. |
| **Relationship Value** | `RelatedNodeInfo(node_id=...)` | `{ nodeId: string }` (`RelatedNodeType`) | Python uses a Pydantic model; TS uses a plain object literal. |
| **Metadata Exclusion Keys** | `excluded_llm_metadata_keys` / `excluded_embed_metadata_keys` | `excludedLlmMetadataKeys` / `excludedEmbedMetadataKeys` | `snake_case` vs `camelCase`. |
| **Feature Parity** | Full | Full | Core `Document`, `TextNode`, `NodeRelationship`, and `MetadataMode` have full parity. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep document ingestion behind a domain `Protocol` (Python) or `interface` (TypeScript) such as `DocumentSource { load(): Promise<Document[]> }` so S3, Notion, or Postgres loaders can be swapped without touching indexing logic.
- **Caching & Queues:** Store deterministic content hashes (`sha256` of `text + metadata`) in **Redis** to skip re-embedding unchanged `TextNode`s. Offload slow document extraction/OCR to a **Redis-backed queue** (e.g., BullMQ in TS or RQ/Celery in Python).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Leaving UUIDs or hashes in `MetadataMode.EMBED` | Both | Embedding vectors cluster by hash/ID noise instead of semantics. | Add operational keys to `excluded_embed_metadata_keys` / `excludedEmbedMetadataKeys`. |
| Huge metadata dictionaries (> `chunk_size`) | Both | `SentenceSplitter` emits warnings or fails because metadata eats the entire token budget. | Keep metadata concise and exclude verbose fields from `MetadataMode.LLM` and `EMBED`. |
| Mutating `node.metadata` after indexing | Both | Vector store payload becomes stale relative to in-memory `TextNode`. | Re-upsert modified nodes or treat `TextNode` instances as immutable after ingestion. |
| Using `node.text` instead of `get_content(MetadataMode.LLM)` | Python | Prompts miss source/title metadata when formatting context manually. | Always call `get_content(metadata_mode=MetadataMode.LLM)` when building custom prompts. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You need chunk provenance, neighbor traversal (`NEXT`/`PREVIOUS`), parent-child linking, or fine-grained control over which metadata keys reach embeddings vs. LLM prompts.
- **Avoid / Simplify When:** You are passing a single short string directly to an LLM chat completion—a plain SDK call with a string prompt is simpler and has zero framework overhead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a Document and a TextNode in LlamaIndex?</summary>

- **Concise Answer:** A `Document` represents a whole raw data source (e.g., a file or web page), whereas a `TextNode` is a smaller, chunked unit derived from a `Document` that is actually embedded, stored, and retrieved.
- **Go Deeper:** `TextNode` inherits from `BaseNode` and adds `NodeRelationship` pointers (`SOURCE`, `PREVIOUS`, `NEXT`, `PARENT`, `CHILD`) so retrieval can traverse back to surrounding context or the parent document.
- **Common Trap:** Treating `Document` as the retrieval unit directly without chunking—large documents exceed embedding context limits and dilute semantic similarity.
</details>

<details>
<summary>2. [Intermediate] Why does LlamaIndex separate excluded_llm_metadata_keys from excluded_embed_metadata_keys?</summary>

- **Concise Answer:** Embeddings and LLMs need different signals. An embedding model needs semantic text without noisy IDs/timestamps, while an LLM may need `source_url` or `author` for citations, and neither should see internal secrets like `internal_hash`.
- **Go Deeper:** Calling `node.get_content(MetadataMode.EMBED)` vs `MetadataMode.LLM` formats the same `TextNode` differently at embed time and synthesis time while still keeping all metadata available for vector-store metadata filtering.
- **Common Trap:** Deleting keys from `node.metadata` altogether—if you delete `tenant_id` from `metadata`, you can no longer use it for multi-tenant metadata filtering in your vector store.
</details>

<details>
<summary>3. [Advanced] How do NodeRelationship links enable advanced RAG patterns beyond naive top-k?</summary>

- **Concise Answer:** Explicit `PREVIOUS`/`NEXT` and `PARENT`/`CHILD` links allow retrievers and postprocessors to fetch small, high-precision child chunks for vector search, then expand to adjacent siblings or the larger parent node before synthesis.
- **Go Deeper:** `AutoMergingRetriever` and `SentenceWindowNodeParser` rely directly on `NodeRelationship` pointers stored in the `docstore` to swap retrieved leaf nodes for parent context at query time.
- **Common Trap:** Persisting only the vector store without the `docstore`—if parent/sibling nodes aren't in a persistent `docstore`, relationship traversal fails after restart.
</details>

---

## 10. Further Reading
- [Official LlamaIndex Python Docs](https://docs.llamaindex.ai/)
- [Official LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 - Node Parsers & Chunking](./01-node-parsers-and-chunking.md)
