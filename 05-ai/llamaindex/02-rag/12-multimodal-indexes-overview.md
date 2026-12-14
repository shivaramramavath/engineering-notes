# Multimodal Indexes Overview (Dual-Language Framework Note)

> Index and retrieve both `TextNode` and `ImageNode` items using `MultiModalVectorStoreIndex` in Python, and use a `MultiModalIndexPort` `interface` in TypeScript where `LlamaIndexTS` lacks a native multimodal index.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (live CLIP / vision LLM calls `unverified: requires API key / external service`) |
| **Python Baseline** | `llama-index-core >= 0.14.26`, Python `3.12+` |
| **TypeScript Baseline** | `llamaindex >= 0.12.1`, `@llamaindex/core >= 0.6.22`, Node `22 LTS` / `24` |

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
- **What It Is:** A dual-store indexing pattern where text chunks (`TextNode`) are embedded with a text embedding model and images (`ImageNode` / `ImageDocument`) are embedded with a vision/CLIP-style `MultiModalEmbedding` model into separate vector collections, then retrieved together at query time.
- **Why It Exists:** PDFs, architecture slides, and product catalogs contain diagrams, charts, and screenshots that text-only chunking discards. `MultiModalVectorStoreIndex` lets a single query retrieve both relevant prose (`similarity_top_k`) and relevant images (`image_similarity_top_k`) for a vision-capable LLM.
- **Setup Reference:** Shared `Settings`, `MockLLM`, and `MockEmbedding` patterns live in [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) and [`06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Query["User Query (text)"] --> TextEmb["Text Embedder"]
    Query --> ImgEmb["MultiModalEmbedding (CLIP / Vision)"]
    TextEmb --> TextVS["Text Vector Store"]
    ImgEmb --> ImgVS["Image Vector Store (ImageNode)"]
    TextVS -->|"similarity_top_k"| Merge["Retrieved Context (Text + Image)"]
    ImgVS -->|"image_similarity_top_k"| Merge
    Merge --> VLM["Vision LLM (MODEL_NAME) / FastAPI Bridge"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockLLM`, and `MockEmbedding` from [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Live CLIP (`OpenCLIP` / `ClipEmbedding`) or vision LLM synthesis is `unverified (requires API key / external service)`.

```python
from llama_index.core import Settings, StorageContext
from llama_index.core.embeddings import MockEmbedding, MultiModalEmbedding
from llama_index.core.indices.multi_modal import MultiModalVectorStoreIndex
from llama_index.core.llms import MockLLM
from llama_index.core.schema import ImageNode, TextNode


class MockMultiModalEmbedding(MultiModalEmbedding):
    """Deterministic offline image+text embedder for MultiModalVectorStoreIndex."""

    embed_dim: int = 8

    def _get_query_embedding(self, query: str) -> list[float]:
        return [float((len(query) + i) % 5) for i in range(self.embed_dim)]

    async def _aget_query_embedding(self, query: str) -> list[float]:
        return self._get_query_embedding(query)

    def _get_text_embedding(self, text: str) -> list[float]:
        return self._get_query_embedding(text)

    def _get_image_embedding(self, img_file_path) -> list[float]:
        return [0.25] * self.embed_dim

    async def _aget_image_embedding(self, img_file_path) -> list[float]:
        return self._get_image_embedding(img_file_path)


Settings.llm = MockLLM(max_tokens=16)
Settings.embed_model = MockEmbedding(embed_dim=8)

nodes = [
    TextNode(text="Architecture diagram: FastAPI sits in front of LlamaIndex."),
    ImageNode(image_url="https://example.com/rag-arch.png", text="RAG architecture diagram"),
]

mm_index = MultiModalVectorStoreIndex(
    nodes=nodes,
    embed_model=Settings.embed_model,
    image_embed_model=MockMultiModalEmbedding(),
    storage_context=StorageContext.from_defaults(),
)

retriever = mm_index.as_retriever(similarity_top_k=1, image_similarity_top_k=1)
results = retriever.retrieve("architecture diagram")
print("mm_retrieved:", len(results), [type(r.node).__name__ for r in results])
```

**Observed Output (Python, scratch-verified):**
```text
mm_retrieved: 1 ['ImageNode']
```

---

## 4. TypeScript Implementation
> **Honest Parity:** `LlamaIndexTS` (`llamaindex@0.12.x`) exports `ImageNode`, `ImageDocument`, and `MultiModalEmbedding`, **but does NOT provide `MultiModalVectorStoreIndex`**. Define a `MultiModalIndexPort` `interface` backed by dual vector stores or a Python FastAPI service in production.

```typescript
import { ImageNode, TextNode } from "llamaindex";

export interface MultiModalSearchResult {
  textHits: Array<{ id: string; text: string; score: number }>;
  imageHits: Array<{ id: string; imageUrl: string; score: number }>;
}

/**
 * Port boundary: LlamaIndexTS exports ImageNode/ImageDocument,
 * but lacks MultiModalVectorStoreIndex. Implement via dual-store or FastAPI bridge.
 */
export interface MultiModalIndexPort {
  search(query: string, topK: number): Promise<MultiModalSearchResult>;
}

export class InMemoryMultiModalAdapter implements MultiModalIndexPort {
  private readonly textNodes: TextNode[];
  private readonly imageNodes: ImageNode[];

  constructor(textNodes: TextNode[], imageNodes: ImageNode[]) {
    this.textNodes = textNodes;
    this.imageNodes = imageNodes;
  }

  async search(query: string, topK: number): Promise<MultiModalSearchResult> {
    const q = query.toLowerCase();
    const textHits = this.textNodes
      .filter((n) => n.text.toLowerCase().includes(q))
      .slice(0, topK)
      .map((n) => ({ id: n.id_, text: n.text, score: 1.0 }));
    const imageHits = this.imageNodes
      .slice(0, topK)
      .map((n) => ({ id: n.id_, imageUrl: String(n.image ?? ""), score: 0.9 }));
    return { textHits, imageHits };
  }
}

const textNode = new TextNode({ text: "RAG architecture diagram overview" });
const imageNode = new ImageNode({ image: "https://example.com/rag-arch.png" });

const mmPort: MultiModalIndexPort = new InMemoryMultiModalAdapter([textNode], [imageNode]);
const res = await mmPort.search("architecture", 1);
console.log("ts_mm_hits:", res.textHits.length, res.imageHits.length, res.imageHits[0]?.imageUrl);
```

**Observed Output (TypeScript, scratch-verified):**
```text
ts_mm_hits: 1 1 https://example.com/rag-arch.png
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Multimodal Nodes** | `ImageNode`, `ImageDocument`, `TextNode` | `ImageNode`, `ImageDocument`, `TextNode` | Node primitives exist in both languages. |
| **Multimodal Index** | `MultiModalVectorStoreIndex` (`llama_index.core.indices.multi_modal`) | **Not supported** in `llamaindex@0.12.x` | TS requires a custom dual-store adapter or FastAPI bridge via `MultiModalIndexPort`. |
| **Image Embedding** | `MultiModalEmbedding` (`_get_image_embedding`) | `MultiModalEmbedding` | Both require an explicit image embedder (e.g., CLIP) for visual similarity. |
| **Feature Parity** | Full | **Partial** (nodes only, no index) | Keep multimodal indexing in Python when using `MultiModalVectorStoreIndex` + `image_store`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep multimodal search behind `MultiModalIndexPort` (`interface` in TS, `Protocol` in Python) so you can swap `MultiModalVectorStoreIndex` (CLIP embeddings) with **caption-then-embed** (vision LLM generates text captions for images, then indexes them in a standard `VectorStoreIndex`).
- **Caching & Async Ingestion:**
  - Image embedding and vision-LLM captioning are slow and expensive. Cache image embeddings and captions in Redis keyed by `sha256(image_bytes)` so identical assets across documents are embedded once.
  - Process PDF image extraction and embedding asynchronously via a Redis-backed worker queue.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| **Using a text-only `MockEmbedding` for `image_embed_model`** | Python | `MultiModalVectorStoreIndex` fails or cannot embed `ImageNode` | Pass a `MultiModalEmbedding` subclass (implements `_get_image_embedding` and `_get_text_embedding`). |
| **Storing raw base64 image payloads inside vector store metadata** | Both | Vector DB payload bloat, slow retrieval, OOM errors | Store images in object storage (S3/Blob) and keep only `image_url` or object key on `ImageNode`. |
| **Assuming `ImageNode` text is automatically image-embedded** | Both | Text queries fail to match visual content | Either use a joint text-image embedding space (CLIP) or caption images into `TextNode`s at ingestion time. |
| **Looking for `MultiModalVectorStoreIndex` in `LlamaIndexTS`** | TypeScript | Missing export error | Use `MultiModalIndexPort` + captioning or a Python FastAPI service. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Queries depend on visual layouts, charts, diagrams, or product photos alongside text.
- **Avoid / Simplify When:**
  - Images are decorative or can be losslessly summarized at ingestion time—**captioning images once with a vision LLM and indexing the captions in a standard `VectorStoreIndex`** is often simpler, cheaper, and works identically in Python and TypeScript.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does MultiModalVectorStoreIndex store text and images differently from VectorStoreIndex?</summary>

- **Concise Answer:** It maintains separate embedding pipelines and stores for `TextNode` (text embedder) and `ImageNode` (`image_embed_model`), allowing independent `similarity_top_k` and `image_similarity_top_k` retrieval.
- **Go Deeper:** Text embeddings and CLIP image embeddings live in different vector spaces (or dimensions), so they cannot be mixed in a single vector index without a unified multimodal embedder.
- **Common Trap:** Passing only `embed_model` without `image_embed_model` when indexing `ImageNode`s.
</details>

<details>
<summary>2. [Intermediate] When is "caption-at-ingestion" better than CLIP-based image embeddings?</summary>

- **Concise Answer:** When documents contain dense charts, tables, or architecture diagrams where a vision LLM caption captures exact labels and numbers that coarse CLIP vectors miss.
- **Go Deeper:** Captioning converts `ImageNode`s into searchable `TextNode`s, enabling hybrid BM25 + dense retrieval and eliminating the need for a separate image vector store.
- **Common Trap:** Storing full base64 images in vector DB metadata alongside captions instead of using S3/object URLs.
</details>

<details>
<summary>3. [Advanced] How do you handle multimodal RAG in a TypeScript backend when LlamaIndexTS lacks MultiModalVectorStoreIndex?</summary>

- **Concise Answer:** Expose a `MultiModalIndexPort` `interface` in TypeScript; either index vision-generated captions in TS `VectorStoreIndex` or delegate dual-store CLIP retrieval to a Python FastAPI service.
- **Go Deeper:** Deduplicate images by content hash in Redis before calling vision models so repeated logos or headers are never re-processed.
- **Common Trap:** Blocking HTTP upload handlers while extracting and embedding every image synchronously.
</details>

---

## 10. Further Reading
- [LlamaIndex Multimodal Guide (Python)](https://docs.llamaindex.ai/en/stable/module_guides/models/multi_modal/)
- [LlamaIndex.TS Archived Reference](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Graph & Property Graph Indexes](./11-graph-and-property-graph-indexes.md) | [Module Index](./README.md) | [Next: Caching & Incremental Indexing](./13-caching-and-incremental-indexing.md)
