# LlamaIndex Track Conventions (`LI_CONVENTIONS.md`)

> Authoring standard for `05-ai/llamaindex/`, extending [`../AI_CONVENTIONS.md`](../AI_CONVENTIONS.md).

---

## 1. Dual-Language Rules & Honest Parity

1. **Both Languages in Every Topic Note:** Follow [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md) (Concept & Mental Model -> Architecture & Flow -> Python Implementation -> TypeScript Implementation -> Python vs TypeScript Differences & Parity -> Interfaces, Swappability & Caching -> Pitfalls & Best Practices -> When to Use / Not Use -> Interview Questions -> Further Reading).
2. **Honest TypeScript Parity:** LlamaIndex Python (`llama-index-core`) is the reference implementation. `LlamaIndexTS` (`llamaindex`, `@llamaindex/core`) has been archived/deprecated upstream (`0.12.x` / `0.6.x`) and lacks features such as `PropertyGraphIndex` and native `BM25Retriever`. Every note must document TS status honestly in its parity table and provide a clean `interface`-backed TS equivalent or hybrid FastAPI-service pattern where TS lacks native support.
3. **Setup & Fake Models Written Once:** Install commands, `.env` loading (`MODEL_NAME`), `Settings` global configuration, and `MockLLM` / deterministic fake embeddings live **once** in `00-setup/` (`03-setup-python.md`, `04-setup-typescript.md`, `05-provider-interface-and-fake-llm-and-embedder.md`, `06-settings-and-global-configuration.md`).
4. **No `ServiceContext` as Current:** Never teach `ServiceContext` or `set_global_service_context()` as current; use `Settings` (or explicit dependency injection).
5. **Markdown-Only Inside Repo:** Zero `.py`, `.ts`, `.js`, `.json` files inside `05-ai/llamaindex/`.
