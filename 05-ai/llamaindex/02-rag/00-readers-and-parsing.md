# Readers & Parsing (Dual-Language Framework Note)

> Load local files and complex documents (PDFs, tables, Markdown) into normalized LlamaIndex `Document` objects using `SimpleDirectoryReader` for standard files and `LlamaParse` for layout-heavy documents.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`../01-core/00-documents-nodes-and-metadata.md`](../01-core/00-documents-nodes-and-metadata.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (`SimpleDirectoryReader` verified offline; `LlamaParse` unverified — needs `LLAMA_CLOUD_API_KEY`) |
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
- **What It Is:** Readers are connectors that turn raw data sources (local directories, PDFs, HTML, Notion, S3) into uniform `Document` objects (`text` + `metadata`). Parsers (like `LlamaParse`) specialize in extracting clean Markdown/tables from complex layouts (multi-column PDFs, scanned invoices, embedded charts).
- **Why It Exists:** Downstream chunkers (`SentenceSplitter`, `MarkdownNodeParser`) and embedders assume clean, structured text. Naive PDF text extraction scrambles reading order and destroys table columns, causing retrieval hallucinations before indexing even begins.
- **LlamaParse Pricing Model (LlamaCloud):** Credit-based tiers — **Pay-as-you-go** (`$0/mo` base, `10,000` free credits/mo, ~`$1.25–$1.50` per `1,000` extra credits), **Starter** (~`$50/mo`), **Pro** (~`$500/mo`), and **Enterprise** (custom, HIPAA, on-prem).
- **Setup Reference:** Package installation and `.env` loading (`LLAMA_CLOUD_API_KEY`) live in [`../00-setup/03-setup-python.md`](../00-setup/03-setup-python.md) and [`../00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Raw["Raw Files (.md, .txt, .pdf)"] --> Port["DocumentReaderPort"]
    Port -->|"Simple files"| Local["SimpleDirectoryReader / LocalDirectoryReader"]
    Port -->|"Complex PDFs / Tables"| Cloud["LlamaParse (LlamaCloud API)"]
    Local --> Docs["Normalized Document[] + file_name metadata"]
    Cloud --> Docs
    Docs --> Pipe["IngestionPipeline / NodeParser"]
```

---

## 3. Python Implementation
> **Setup:** Uses `llama-index-core` configured per [`../00-setup/03-setup-python.md`](../00-setup/03-setup-python.md).

```python
import tempfile
from pathlib import Path
from llama_index.core import SimpleDirectoryReader

with tempfile.TemporaryDirectory() as tmpdir:
    p = Path(tmpdir)
    (p / "guide.md").write_text("# LlamaIndex Guide\nReaders load files into Document objects.", encoding="utf-8")
    (p / "notes.txt").write_text("SimpleDirectoryReader inspects file extensions automatically.", encoding="utf-8")

    loaded_docs = SimpleDirectoryReader(input_dir=tmpdir).load_data()
    print(f"Loaded {len(loaded_docs)} docs | files={[d.metadata.get('file_name') for d in loaded_docs]}")
```

**Observed Output (Python, scratch-verified):**
```text
Loaded 2 docs | files=['guide.md', 'notes.txt']
```

**LlamaParse (Cloud PDF/Table Parsing — `unverified (needs LLAMA_CLOUD_API_KEY)`):**
```python
# Requires: pip install llama-parse and LLAMA_CLOUD_API_KEY in .env
from llama_parse import LlamaParse

parser = LlamaParse(result_type="markdown")
# docs = parser.load_data("complex_financial_report.pdf")
```

**Observed Output (LlamaParse):**
```text
unverified (needs LLAMA_CLOUD_API_KEY)
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `llamaindex` configured per [`../00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md). In `llamaindex@0.12.1`, `SimpleDirectoryReader` was moved to the separate `@llamaindex/readers/directory` package; below is an `interface`-backed `DocumentReaderPort` verified offline with core `Document`.

```typescript
import fs from "node:fs";
import os from "node:os";
import path from "node:path";
import { Document } from "llamaindex";

interface DocumentReaderPort {
  loadData(dirPath: string): Promise<Document[]>;
}

class LocalDirectoryReader implements DocumentReaderPort {
  async loadData(dirPath: string): Promise<Document[]> {
    const entries = fs.readdirSync(dirPath, { withFileTypes: true });
    return entries
      .filter((e) => e.isFile() && /\.(md|txt)$/i.test(e.name))
      .map((e) => {
        const fullPath = path.join(dirPath, e.name);
        return new Document({
          text: fs.readFileSync(fullPath, "utf-8"),
          metadata: { file_name: e.name, file_path: fullPath },
        });
      });
  }
}

const tmpDir = fs.mkdtempSync(path.join(os.tmpdir(), "li-rag-"));
try {
  fs.writeFileSync(path.join(tmpDir, "guide.md"), "# LlamaIndex Guide\nReaders load files into Document objects.");
  fs.writeFileSync(path.join(tmpDir, "notes.txt"), "LocalDirectoryReader inspects file extensions.");
  const loadedDocs = await new LocalDirectoryReader().loadData(tmpDir);
  console.log(`Loaded ${loadedDocs.length} docs | files=${JSON.stringify(loadedDocs.map((d) => d.metadata.file_name))}`);
} finally {
  fs.rmSync(tmpDir, { recursive: true, force: true });
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
Loaded 2 docs | files=["guide.md","notes.txt"]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Directory Reader** | `SimpleDirectoryReader` in `llama_index.core` | Split into `@llamaindex/readers/directory` (`FileReader` in core) | Core `llamaindex@0.12.1` does not export `SimpleDirectoryReader`; wrap `fs` or install `@llamaindex/readers`. |
| **LlamaParse** | `llama-parse` (`LlamaParse`) | `LlamaParseReader` in `@llamaindex/readers` | Both call LlamaCloud REST API and consume credits; TS package is archived upstream. |
| **Metadata Keys** | `file_name`, `file_path`, `file_type`, `page_label` | `file_name`, `file_path` (adapter-dependent) | Normalize metadata keys at the `DocumentReaderPort` boundary so downstream filters match. |
| **Feature Parity** | Full (100+ LlamaHub loaders) | Partial (core readers archived) | For exotic loaders (Confluence, SharePoint, complex PDFs), run Python ingestion behind a worker or FastAPI service. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary (`DocumentReaderPort`):** Keep file/cloud parsing behind a `Protocol` (Python) or `interface` (`DocumentReaderPort` in TypeScript) that returns `Document[]`. You can swap `SimpleDirectoryReader` for `LlamaParse` or an OCR service without touching chunking or indexing code.
- **Caching Parsed Output:** Cloud parsing (like `LlamaParse`) costs credits and latency (`1–10s` per PDF). Hash the raw file bytes (`sha256`), check Redis or an object store (`parsed/{sha256}.md`) before calling the parser API, and only re-parse when the file hash changes.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Parsing PDFs with naive text extractors | Both | Tables collapse into unreadable single lines; LLM hallucinates numbers | Route layout-heavy PDFs to `LlamaParse(result_type="markdown")` and preserve Markdown tables. |
| Re-parsing unchanged files on every deploy | Both | Wasted LlamaCloud credits and slow CI/ingestion runs | Content-hash files before calling readers and cache parsed Markdown in Redis/S3. |
| Unbounded `SimpleDirectoryReader(recursive=True)` | Python | Accidentally ingests `.git/`, `node_modules/`, or binary blobs | Always pass `required_exts=[".md", ".pdf"]` and `exclude=[".git", "node_modules"]`. |
| Assuming `SimpleDirectoryReader` is in `llamaindex` TS core | TypeScript | `SyntaxError: does not provide an export named 'SimpleDirectoryReader'` | Install `@llamaindex/readers` or implement `DocumentReaderPort` over Node `fs`. |

---

## 8. When to Use (and When NOT to Use)
- **Use `SimpleDirectoryReader` When:** Ingesting local `.md`, `.txt`, `.csv`, or simple `.json` knowledge bases with predictable structure.
- **Use `LlamaParse` When:** Ingesting multi-column PDFs, financial statements, or documents where table structure and headers determine retrieval accuracy.
- **Avoid / Simplify When:** Data already lives in a clean database table or API JSON payload—construct `Document(text=..., metadata=...)` directly instead of serializing to files first.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why shouldn't you pass raw binary PDFs directly to a `SentenceSplitter` without a layout-aware parser?</summary>

- **Concise Answer:** `SentenceSplitter` operates on plain text strings; raw PDF bytes or naive text extraction lose table columns, reading order across multi-column layouts, and section hierarchy.
- **Go Deeper:** Using `LlamaParse` with `result_type="markdown"` preserves `#` headings and Markdown table pipes (`| col1 | col2 |`), which `MarkdownNodeParser` can then split cleanly without severing table rows from headers.
- **Common Trap:** Increasing `chunk_size` to "fix" bad parsing—bigger chunks just feed more garbled text to the LLM.
</details>

<details>
<summary>2. [Intermediate] How do you prevent duplicate credit burn when using a paid cloud parser like `LlamaParse` in an ingestion pipeline?</summary>

- **Concise Answer:** Compute a SHA-256 hash of each source file's bytes and check a Redis or S3 cache keyed by `parsed:{sha256}` before invoking `LlamaParse`.
- **Go Deeper:** Pair the parser cache with `IngestionPipeline(..., docstore_strategy=DocstoreStrategy.UPSERTS)` so unchanged documents never reach the embedder or vector store either.
- **Common Trap:** Keying the cache only by `file_name`—if a user uploads a revised `policy.pdf` with the same name, stale parsed text will be served.
</details>

<details>
<summary>3. [Advanced] How would you design a polyglot ingestion architecture when your web backend is TypeScript/Next.js but you need Python-only LlamaHub readers?</summary>

- **Concise Answer:** Keep the TS/Next.js app as the API/UI edge and enqueue ingestion jobs (via Redis/BullMQ or HTTP) to a Python worker/FastAPI service running `llama-index-core` and LlamaHub loaders.
- **Go Deeper:** Both services write normalized `Document`/`TextNode` records into a shared vector store (e.g., pgvector or Qdrant) with an agreed metadata schema (`tenant_id`, `doc_hash`, `file_name`).
- **Common Trap:** Trying to re-implement complex Python PDF/Confluence loaders in TypeScript when `LlamaIndexTS` is archived upstream.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Loading Docs](https://docs.llamaindex.ai/en/stable/module_guides/loading/)
- [LlamaCloud / LlamaParse Docs](https://docs.cloud.llamaindex.ai/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 - Ingestion Pipelines](./01-ingestion-pipelines.md)
