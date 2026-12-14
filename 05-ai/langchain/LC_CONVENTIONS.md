# LangChain Track Conventions (`LC_CONVENTIONS.md`)

> Authoring standard for `05-ai/langchain/`, extending [`../AI_CONVENTIONS.md`](../AI_CONVENTIONS.md).

---

## 1. Dual-Language Rules (Python AND TypeScript)

1. **Both Languages in Every Topic Note:** Follow [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md):
   - Concept & Mental Model (language-neutral)
   - Architecture & Flow (Mermaid)
   - Python Implementation (`python` block, minimal imports, linked to `00-setup`)
   - TypeScript Implementation (`typescript` block, minimal imports, linked to `00-setup`)
   - Python vs TypeScript Differences & Parity
   - Interfaces, Swappability & Caching (`Protocol`/`ABC` in Python, `interface` in TypeScript, Redis caching & queues)
   - Pitfalls & Best Practices (table)
   - When to Use (and When NOT to Use)
   - Interview Questions (`<details>`)
   - Further Reading (verified URLs)
2. **Setup & Provider Interface Written Once:**
   - Install commands, `.env` loading (`MODEL_NAME`), provider interface (`Protocol` / `interface`), and fake/mock chat models + embeddings live **once** in `00-setup/` (`02-setup-python.md`, `03-setup-typescript.md`, `04-provider-interface-and-fake-model.md`).
   - All later notes import/reference those shared helpers without repeating install commands or boilerplate.
3. **No Legacy Teaching as Current:** Never teach `AgentExecutor`, `initialize_agent`, `LLMChain`, `RetrievalQA`, or `ConversationBufferMemory` as current patterns. Use `create_agent` / `createAgent`, `middleware`, LangGraph checkpointers, and `Runnable` composition; cover legacy replacements only in migration/pitfall sections (`langchain-classic`).
4. **No Hard-Coded Model IDs:** Always read `MODEL_NAME` from environment/config or use the shared fake model in offline verified examples.
5. **Markdown-Only Inside Repo:** Zero `.py`, `.ts`, `.js`, `.json` files inside `05-ai/langchain/`.
