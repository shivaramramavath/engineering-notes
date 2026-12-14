# Text Splitters Compared (Dual-Language Framework Note)

> Choosing and configuring chunking strategies (`RecursiveCharacterTextSplitter`, `CharacterTextSplitter`, `MarkdownHeaderTextSplitter`, `TokenTextSplitter`, `SemanticChunker`) while preserving metadata.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-text-splitters` / `@langchain/textsplitters` & `langchain-core`) |
| **Level** | Beginner |
| **Prerequisites** | [`00-document-loaders.md`](./00-document-loaders.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **What It Is:** A text splitter breaks long `Document` objects into smaller chunks bounded by `chunk_size` with `chunk_overlap` so each chunk fits inside embedding model limits and represents a focused semantic unit.
- **Why It Exists:** Embedding a 20-page PDF as one vector averages out every topic into noise; splitting too small loses context. Good chunking preserves paragraph/heading boundaries and propagates parent `metadata` + `chunk_index`.

### Strategy Comparison

| Splitter | How It Splits | Best For | Tradeoff |
| :--- | :--- | :--- | :--- |
| **Character** | Single separator (e.g. `\n\n`) | Uniform logs or simple lists | Fails if a single paragraph exceeds `chunk_size` |
| **Recursive Character** | Tries `["\n\n", "\n", ". ", " ", ""]` in order | **Default for prose & mixed docs** | Character count != exact token count |
| **Markdown / HTML Header** | Splits on `#`, `##`, `###` and attaches header metadata | Runbooks, docs, RFCs | Needs a recursive pass if sections are huge |
| **Token (`tiktoken`)** | Counts exact LLM/embedding tokens | Strict context-window budgets | Slower; coupled to a specific tokenizer |
| **Semantic Chunker** | Splits where cosine distance between adjacent sentences spikes | Long narrative transcripts | Requires embedding every sentence at ingest time |

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Doc["Document(page_content, metadata)"] --> Try1{"len <= chunk_size?"}
    Try1 -->|Yes| Out["Emit Chunk + chunk_index"]
    Try1 -->|No| Sep["Split on highest-priority separator"]
    Sep --> Merge["Merge small pieces up to chunk_size with overlap"]
    Merge --> Oversize{"Piece still > chunk_size?"}
    Oversize -->|Yes| Recurse["Recurse with next separator"]
    Oversize -->|No| Out
```

---

## 3. Python Implementation
> **Setup:** Uses the shared workspace from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md). Below is a dependency-free recursive splitter verified offline; in projects with `langchain-text-splitters` installed, `RecursiveCharacterTextSplitter(chunk_size=..., chunk_overlap=...)` implements the same algorithm.

```python
from __future__ import annotations

from collections.abc import Sequence
from langchain_core.documents import Document


def recursive_split_documents(
    docs: Sequence[Document],
    chunk_size: int = 65,
    chunk_overlap: int = 15,
    separators: tuple[str, ...] = ("\n\n", "\n", ". ", " "),
) -> list[Document]:
    """Dependency-free recursive character splitter with metadata propagation."""
    chunks: list[Document] = []

    def _split_text(text: str, seps: tuple[str, ...]) -> list[str]:
        if len(text) <= chunk_size or not seps:
            step = max(1, chunk_size - chunk_overlap)
            return [text[i : i + chunk_size] for i in range(0, len(text), step)]
        sep = seps[0]
        parts = text.split(sep)
        if len(parts) == 1:
            return _split_text(text, seps[1:])
        merged: list[str] = []
        buf = ""
        for part in parts:
            candidate = f"{buf}{sep}{part}" if buf else part
            if len(candidate) <= chunk_size:
                buf = candidate
            else:
                if buf:
                    merged.append(buf)
                if len(part) > chunk_size:
                    merged.extend(_split_text(part, seps[1:]))
                    buf = ""
                else:
                    tail = buf[-chunk_overlap:] if chunk_overlap and buf else ""
                    buf = f"{tail}{sep}{part}".strip() if tail else part
        if buf:
            merged.append(buf)
        return merged

    for doc in docs:
        for idx, piece in enumerate(_split_text(doc.page_content, separators)):
            chunks.append(
                Document(
                    page_content=piece,
                    metadata={**doc.metadata, "chunk_index": idx, "chunk_len": len(piece)},
                )
            )
    return chunks


sample = Document(
    page_content=(
        "## Retrieval\n\n"
        "Chunk size balances precision and context. "
        "Small chunks improve vector match accuracy. "
        "Overlap prevents cutting sentences at boundaries."
    ),
    metadata={"source": "handbook.md", "doc_id": "hb-1"},
)
chunks = recursive_split_documents([sample], chunk_size=65, chunk_overlap=15)
print(f"[01] Split 1 doc into {len(chunks)} chunks:")
for c in chunks:
    print(f"  - idx={c.metadata['chunk_index']} len={c.metadata['chunk_len']}: {c.page_content!r}")
```

**Observed Output (Python, scratch-verified with `python`, `mypy`, and `ruff`):**
```text
[01] Split 1 doc into 4 chunks:
  - idx=0 len=12: '## Retrieval'
  - idx=1 len=41: 'Chunk size balances precision and context'
  - idx=2 len=59: 'ion and context. Small chunks improve vector match accuracy'
  - idx=3 len=65: 'match accuracy. Overlap prevents cutting sentences at boundaries.'
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the shared workspace from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md). Below is a dependency-free recursive splitter verified offline; in projects with `@langchain/textsplitters` installed, `new RecursiveCharacterTextSplitter({ chunkSize, chunkOverlap })` provides the same behavior.

```typescript
import { Document } from "@langchain/core/documents";

function recursiveSplitDocuments(
  docs: Document[],
  chunkSize = 65,
  chunkOverlap = 15,
  separators = ["\n\n", "\n", ". ", " "]
): Document[] {
  const splitText = (text: string, seps: string[]): string[] => {
    if (text.length <= chunkSize || seps.length === 0) {
      const step = Math.max(1, chunkSize - chunkOverlap);
      const out: string[] = [];
      for (let i = 0; i < text.length; i += step) {
        out.push(text.slice(i, i + chunkSize));
      }
      return out;
    }
    const [sep, ...rest] = seps;
    const parts = text.split(sep);
    if (parts.length === 1) return splitText(text, rest);

    const merged: string[] = [];
    let buf = "";
    for (const part of parts) {
      const candidate = buf ? `${buf}${sep}${part}` : part;
      if (candidate.length <= chunkSize) {
        buf = candidate;
      } else {
        if (buf) merged.push(buf);
        if (part.length > chunkSize) {
          merged.push(...splitText(part, rest));
          buf = "";
        } else {
          const tail = chunkOverlap && buf ? buf.slice(-chunkOverlap) : "";
          buf = tail ? `${tail}${sep}${part}`.trim() : part;
        }
      }
    }
    if (buf) merged.push(buf);
    return merged;
  };

  const chunks: Document[] = [];
  for (const doc of docs) {
    splitText(doc.pageContent, separators).forEach((piece, idx) => {
      chunks.push(
        new Document({
          pageContent: piece,
          metadata: { ...doc.metadata, chunk_index: idx, chunk_len: piece.length },
        })
      );
    });
  }
  return chunks;
}

const sample = new Document({
  pageContent:
    "## Retrieval\n\nChunk size balances precision and context. Small chunks improve vector match accuracy. Overlap prevents cutting sentences at boundaries.",
  metadata: { source: "handbook.md", doc_id: "hb-1" },
});
const chunks = recursiveSplitDocuments([sample], 65, 15);
console.log(`[01] Split 1 doc into ${chunks.length} chunks:`);
for (const c of chunks) {
  console.log(
    `  - idx=${c.metadata.chunk_index} len=${c.metadata.chunk_len}: ${JSON.stringify(c.pageContent)}`
  );
}
```

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1` and `tsc`):**
```text
[01] Split 1 doc into 4 chunks:
  - idx=0 len=12: "## Retrieval"
  - idx=1 len=41: "Chunk size balances precision and context"
  - idx=2 len=59: "ion and context. Small chunks improve vector match accuracy"
  - idx=3 len=65: "match accuracy. Overlap prevents cutting sentences at boundaries."
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package** | `langchain-text-splitters` (separate from `langchain-core`) | `@langchain/textsplitters` (separate from `@langchain/core`) | Neither is bundled in core; install only if you need built-in language/HTML splitters |
| **Method Names** | `split_documents(docs)` / `split_text(text)` | `await splitter.splitDocuments(docs)` | TS `splitDocuments` is `async` (`Promise<Document[]>`) |
| **Markdown Headers** | `MarkdownHeaderTextSplitter` | `MarkdownTextSplitter` / custom header pass | Python has dedicated header-to-metadata splitter out of the box |
| **Feature Parity** | Full | Full (`splitDocuments` is async) | Wrap behind a `TextChunker` port for identical callers |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Define a `TextChunker` `Protocol` (Python) / `interface` (TypeScript) with `split(docs) -> list[Document]` so you can switch from recursive character splitting to Markdown-header or token splitting without touching loaders or vector stores.
- **Caching & Queues:** Version your chunker config (`chunker_v=1_size=512_overlap=64`) in Redis alongside `doc_hash`; if neither the document nor the chunker version changed, skip re-chunking and re-embedding.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| `chunk_overlap >= chunk_size` | Both | Infinite loop or zero forward progress | Enforce `chunk_overlap < chunk_size` (typically 10–20% of `chunk_size`) |
| Splitting code or Markdown with plain character splitter | Both | Broken functions/tables across chunks | Use language-aware separators or `MarkdownHeaderTextSplitter` + recursive pass |
| Dropping `doc_id` or `source` during splitting | Both | Cannot trace or delete chunks when source doc updates | Spread `{**doc.metadata, "chunk_index": i}` onto every chunk |
| Using character length for dense CJK/code near token limit | Both | Embedding API rejects chunk for exceeding max tokens | Use token-based splitting (`tiktoken` / `js-tiktoken`) for strict token caps |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Documents exceed ~300–500 tokens or cover multiple distinct topics in a single file.
- **Avoid / Simplify When:** Records are already short, atomic units (FAQ pairs, product descriptions, support tickets under 300 tokens)—splitting them only fragments context.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is RecursiveCharacterTextSplitter preferred over CharacterTextSplitter?</summary>

- **Concise Answer:** `CharacterTextSplitter` uses only one separator, so a long paragraph without that separator exceeds `chunk_size`. `RecursiveCharacterTextSplitter` cascades through `["\n\n", "\n", ". ", " ", ""]` to keep semantic units intact whenever possible.
- **Go Deeper:** It tries the coarsest boundary first and only falls back to finer boundaries on oversized segments.
- **Common Trap:** Assuming `chunk_size=500` means 500 tokens—it means 500 characters unless you pass a token length function.
</details>

<details>
<summary>2. [Intermediate] How do you choose chunk_size and chunk_overlap?</summary>

- **Concise Answer:** Smaller chunks (200–400 tokens) sharpen retrieval precision for factoid queries; larger chunks (500–1,000 tokens) preserve reasoning context. Overlap of 10–20% prevents facts from being severed at boundaries.
- **Go Deeper:** If you need both precision and broad context, use Parent-Document retrieval (index small child chunks, return the larger parent chunk).
- **Common Trap:** Tuning `chunk_size` by gut feel instead of measuring Context Precision & Context Recall on an eval set.
</details>

<details>
<summary>3. [Advanced] What happens when a document is updated if you don't track chunk IDs deterministically?</summary>

- **Concise Answer:** Old chunks remain in the vector store alongside new chunks, causing stale/contradictory context to be retrieved.
- **Go Deeper:** Key chunks by `{doc_id}#chunk_{i}` and delete all chunks matching `metadata.doc_id == doc_id` before upserting new chunks.
- **Common Trap:** Only upserting new chunks when the updated document has *fewer* chunks than the previous version, leaving orphan tail chunks behind.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Document Loaders](./00-document-loaders.md) | [Module Index](./README.md) | [Next: Embeddings](./02-embeddings.md)
