# Node Parsers & Chunking (Dual-Language Framework Note)

> Transform `Document` objects into retrieval-ready `TextNode`s using `SentenceSplitter`, `TokenTextSplitter`, `MarkdownNodeParser`, and `HierarchicalNodeParser`—and handle TypeScript parity honestly where `HierarchicalNodeParser` is absent.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`./00-documents-nodes-and-metadata.md`](./00-documents-nodes-and-metadata.md) |
| **Time to Read** | 20–25 minutes |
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
- **What It Is:** A `NodeParser` converts `Document[]` into `TextNode[]` while preserving `NodeRelationship` links (`SOURCE`, `PREVIOUS`, `NEXT`, `PARENT`, `CHILD`) and propagating metadata.
- **Why It Exists:** Naive fixed-character splitting cuts sentences and Markdown code blocks in half, destroying semantic meaning. Choosing the right parser balances retrieval precision (small chunks) with synthesis context (large or hierarchical chunks):
  - `SentenceSplitter`: Splits on sentence boundaries first, then falls back to token limits (`chunk_size`, `chunk_overlap`). Best default for prose.
  - `TokenTextSplitter`: Splits strictly by token count, ignoring sentence boundaries. Useful when hard token budgets matter more than prose boundaries.
  - `MarkdownNodeParser`: Splits Markdown by heading hierarchy (`#`, `##`, `###`) and attaches heading metadata.
  - `HierarchicalNodeParser`: Builds a multi-level tree of parent and leaf nodes (e.g., `128 -> 48 -> 24` tokens) so you can embed leaves and merge up to parents at query time.
- **Setup Reference:** Global `Settings.text_splitter` / `Settings.chunk_size` configuration lives in [`../00-setup/06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Doc["Document"] --> Choice{"Select NodeParser"}
    Choice -->|Prose default| SS["SentenceSplitter (sentence-aware)"]
    Choice -->|Strict tokens| TS["TokenTextSplitter (hard token budget)"]
    Choice -->|Structured docs| MD["MarkdownNodeParser (heading-aware)"]
    Choice -->|Parent-child RAG| HN["HierarchicalNodeParser (multi-granularity tree)"]
    SS --> Nodes["TextNode[] with NEXT/PREVIOUS"]
    TS --> Nodes
    MD --> Nodes
    HN --> Tree["Root + Leaf TextNode[] with PARENT/CHILD"]
```

---

## 3. Python Implementation
> **Setup:** Uses `llama-index-core` node parsers configured per [`../00-setup/03-setup-python.md`](../00-setup/03-setup-python.md).

```python
from llama_index.core import Document
from llama_index.core.node_parser import (
    HierarchicalNodeParser,
    MarkdownNodeParser,
    SentenceSplitter,
    TokenTextSplitter,
    get_leaf_nodes,
    get_root_nodes,
)

sample_text = (
    "LlamaIndex separates ingestion from retrieval. "
    "Node parsers split long documents into overlapping chunks. "
    "SentenceSplitter respects sentence boundaries before falling back to tokens. "
    "Choosing chunk_size and chunk_overlap directly controls recall and latency."
)
long_doc = Document(text=sample_text, metadata={"doc_type": "guide"})

sent_nodes = SentenceSplitter(chunk_size=32, chunk_overlap=8).get_nodes_from_documents([long_doc])
token_nodes = TokenTextSplitter(chunk_size=24, chunk_overlap=4).get_nodes_from_documents([long_doc])

md_doc = Document(
    text="# Overview\nCore concepts.\n\n## Chunking\nSplit by headings first.\n\n### Overlap\nKeep context.",
    metadata={"file": "guide.md"},
)
md_nodes = MarkdownNodeParser().get_nodes_from_documents([md_doc])

hier_doc = Document(text=" ".join([sample_text] * 4))
hier_parser = HierarchicalNodeParser.from_defaults(chunk_sizes=[128, 48, 24])
hier_nodes = hier_parser.get_nodes_from_documents([hier_doc])
roots = get_root_nodes(hier_nodes)
leaves = get_leaf_nodes(hier_nodes)

print(f"SentenceSplitter chunks: {len(sent_nodes)} | first='{sent_nodes[0].text}'")
print(f"TokenTextSplitter chunks: {len(token_nodes)} | first='{token_nodes[0].text}'")
print(f"MarkdownNodeParser chunks: {len(md_nodes)} | headers={[n.metadata.get('header_path') for n in md_nodes]}")
print(f"HierarchicalNodeParser total={len(hier_nodes)}, roots={len(roots)}, leaves={len(leaves)}")
```

**Observed Output (Python, scratch-verified):**
```text
SentenceSplitter chunks: 2 | first='LlamaIndex separates ingestion from retrieval. Node parsers split long documents into overlapping chunks.'
TokenTextSplitter chunks: 3 | first='LlamaIndex separates ingestion from retrieval. Node parsers split long documents into overlapping chunks.'
MarkdownNodeParser chunks: 3 | headers=['/', '/Overview/', '/Overview/Chunking/']
HierarchicalNodeParser total=25, roots=2, leaves=17
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `llamaindex` parsers configured per [`../00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md). Because `HierarchicalNodeParser` is not in `LlamaIndexTS`, we show a clean `interface`-backed TS equivalent.

```typescript
import {
  Document,
  MarkdownNodeParser,
  NodeRelationship,
  SentenceSplitter,
  TextNode,
  TokenTextSplitter,
} from "llamaindex";

const sampleText =
  "LlamaIndex separates ingestion from retrieval. " +
  "Node parsers split long documents into overlapping chunks. " +
  "SentenceSplitter respects sentence boundaries before falling back to tokens. " +
  "Choosing chunkSize and chunkOverlap directly controls recall and latency.";
const longDoc = new Document({ text: sampleText, metadata: { doc_type: "guide" } });

const sentNodes = new SentenceSplitter({ chunkSize: 32, chunkOverlap: 8 }).getNodesFromDocuments([longDoc]);
const tokenNodes = new TokenTextSplitter({ chunkSize: 24, chunkOverlap: 4 }).getNodesFromDocuments([longDoc]);

const mdDoc = new Document({
  text: "# Overview\nCore concepts.\n\n## Chunking\nSplit by headings first.\n\n### Overlap\nKeep context.",
  metadata: { file: "guide.md" },
});
const mdNodes = new MarkdownNodeParser().getNodesFromDocuments([mdDoc]);

// Honest parity: HierarchicalNodeParser is absent in LlamaIndexTS; interface-backed TS equivalent
interface HierarchicalSplitResult {
  roots: TextNode[];
  leaves: TextNode[];
}
function splitHierarchical(d: Document, parentSize = 128, leafSize = 32): HierarchicalSplitResult {
  const roots = new SentenceSplitter({ chunkSize: parentSize, chunkOverlap: 0 }).getNodesFromDocuments([d]);
  const leaves: TextNode[] = [];
  for (const r of roots) {
    const children = new SentenceSplitter({ chunkSize: leafSize, chunkOverlap: 4 }).getNodesFromDocuments([
      new Document({ text: r.text, metadata: r.metadata }),
    ]);
    for (const c of children) {
      c.relationships[NodeRelationship.PARENT] = { nodeId: r.id_ };
      leaves.push(c);
    }
  }
  return { roots, leaves };
}

const hier = splitHierarchical(new Document({ text: Array(4).fill(sampleText).join(" ") }), 128, 32);

console.log(`SentenceSplitter chunks: ${sentNodes.length} | first='${sentNodes[0].text}'`);
console.log(`TokenTextSplitter chunks: ${tokenNodes.length} | first='${tokenNodes[0].text}'`);
console.log(`MarkdownNodeParser chunks: ${mdNodes.length} | headers=${JSON.stringify(mdNodes.map((n) => n.metadata.Header_1 ?? n.metadata.header_path))}`);
console.log(`TS Hierarchical equivalent: roots=${hier.roots.length}, leaves=${hier.leaves.length}`);
```

**Observed Output (TypeScript, scratch-verified):**
```text
SentenceSplitter chunks: 2 | first='LlamaIndex separates ingestion from retrieval. Node parsers split long documents into overlapping chunks.'
TokenTextSplitter chunks: 3 | first='LlamaIndex separates ingestion from retrieval. Node parsers split long documents into overlapping chunks.'
MarkdownNodeParser chunks: 3 | headers=["Overview","Overview","Overview"]
TS Hierarchical equivalent: roots=2, leaves=7
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `llama_index.core.node_parser` | `llamaindex` | TS exports `SentenceSplitter`, `TokenTextSplitter`, `MarkdownNodeParser`, `CodeSplitter`, `HTMLNodeParser`, `SentenceWindowNodeParser`. |
| **Markdown Metadata** | `metadata["header_path"]` (`"/Overview/Chunking/"`) | `metadata.Header_1`, `Header_2`, etc. | Downstream metadata filters must match the language's actual key schema. |
| **HierarchicalNodeParser** | Built-in (`HierarchicalNodeParser.from_defaults`) | **Missing** in `LlamaIndexTS` (`0.12.x`) | Implement a small `interface`-backed two-pass splitter in TS, or run Python ingestion behind FastAPI. |
| **Feature Parity** | Full | Partial | Core splitters match; advanced parsers (`HierarchicalNodeParser`, `SemanticSplitterNodeParser`) require Python or custom TS code. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap chunking behind a `Chunker` `Protocol` (Python) or `interface Chunker { split(docs: Document[]): TextNode[] }` (TypeScript) so you can swap `SentenceSplitter` for `MarkdownNodeParser` or a custom semantic splitter without changing your indexing pipeline.
- **Caching & Queues:** Cache parsed `TextNode[]` in **Redis** keyed by `(doc_hash, parser_name, chunk_size, chunk_overlap)` so re-running ingestion with unchanged parameters is instant. For large PDFs/repositories, enqueue parsing jobs onto a **Redis-backed queue** before embedding.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| `chunk_size` smaller than metadata length | Both | Warning: `"Metadata length is close to chunk size"` and tiny/empty chunks. | Exclude verbose metadata from `MetadataMode.EMBED` or increase `chunk_size` (typically `256`–`1024`). |
| Zero `chunk_overlap` on dense prose | Both | Facts spanning a sentence boundary get split and miss retrieval. | Use `10%–20%` overlap (e.g., `chunk_size=512, chunk_overlap=64`). |
| Using `SentenceSplitter` on Markdown tables/code | Both | Code fences or tables are broken mid-block. | Use `MarkdownNodeParser` or `CodeSplitter` for structured formats. |
| Indexing all `HierarchicalNodeParser` nodes in vector store | Python | Duplicate/redundant hits from both parents and children. | Embed only `get_leaf_nodes(nodes)` in the vector store and keep all nodes in `docstore`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Your source documents exceed embedding model context windows or contain mixed topics where chunk-level precision improves top-k retrieval.
- **Avoid / Simplify When:** Every record is already a short, self-contained unit (e.g., an FAQ pair or product title under 150 tokens)—wrap each record directly as a `TextNode` without a splitter.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does SentenceSplitter usually outperform TokenTextSplitter for general text?</summary>

- **Concise Answer:** `SentenceSplitter` tries to keep complete sentences intact and only falls back to token-level splitting if a single sentence exceeds `chunk_size`, preserving grammatical and semantic coherence.
- **Go Deeper:** `TokenTextSplitter` cuts strictly at token counts, which can sever a subject from its predicate or split numbers from their units right at chunk boundaries.
- **Common Trap:** Setting `chunk_overlap >= chunk_size`, which causes infinite-loop guards or degenerate duplicate chunks.
</details>

<details>
<summary>2. [Intermediate] How does HierarchicalNodeParser improve RAG compared to flat chunking?</summary>

- **Concise Answer:** It creates a parent-child tree of chunks so you can embed small leaf nodes (high vector-search precision) and merge up to larger parent nodes (rich LLM synthesis context) at query time.
- **Go Deeper:** Paired with `AutoMergingRetriever`, if multiple leaf nodes share the same parent, the retriever replaces them with the parent node from the `docstore`.
- **Common Trap:** Embedding both root and leaf nodes into the vector store—only leaf nodes should be embedded, while all nodes are stored in the `docstore`.
</details>

<details>
<summary>3. [Advanced] How do you account for metadata tokens when configuring chunk_size?</summary>

- **Concise Answer:** LlamaIndex's `MetadataAwareTextSplitter` subtracts the formatted metadata token length (under `MetadataMode.EMBED` / `LLM`) from `chunk_size` before computing the available text budget per chunk.
- **Go Deeper:** If a document has 150 tokens of unexcluded metadata and `chunk_size=256`, only ~106 tokens remain for actual text, triggering warnings and overly fragmented chunks.
- **Common Trap:** Assuming `chunk_size=512` always produces 512-token text chunks regardless of metadata size.
</details>

---

## 10. Further Reading
- [Official LlamaIndex Python Docs](https://docs.llamaindex.ai/)
- [Official LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: 00 - Documents, Nodes & Metadata](./00-documents-nodes-and-metadata.md) | [Module Index](./README.md) | [Next: 02 - Index Types Compared](./02-index-types-compared.md)
