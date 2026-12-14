# LangGraph Track Conventions (`LG_CONVENTIONS.md`)

> Authoring standard for `05-ai/langgraph/`, extending [`../AI_CONVENTIONS.md`](../AI_CONVENTIONS.md).

---

## 1. Dual-Language Rules (Python AND TypeScript)

1. **Both Languages in Every Topic Note:** Follow [`../_templates/framework-note-template.md`](../_templates/framework-note-template.md) (Concept & Mental Model -> Architecture & Flow -> Python Implementation -> TypeScript Implementation -> Python vs TypeScript Differences & Parity -> Interfaces, Swappability & Caching -> Pitfalls & Best Practices -> When to Use / Not Use -> Interview Questions -> Further Reading).
2. **Setup & Provider Interface Written Once:**
   - Install commands, `.env` loading, and dev tooling live **once** in `00-setup/` (`02-setup-python.md`, `03-setup-typescript.md`).
   - Provider interfaces & fake models link directly to [`../langchain/00-setup/04-provider-interface-and-fake-model.md`](../langchain/00-setup/04-provider-interface-and-fake-model.md) and `00-setup/04-provider-interface-and-fake-model.md` without repeating boilerplate.
3. **Critical LangGraph Correctness Rules:**
   - Never teach deprecated `create_react_agent` / `createReactAgent` as current; point to `create_agent` / `createAgent` (`../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md`) or custom `StateGraph`.
   - Always explain **interrupt/resume semantics** accurately: when resumed via `Command(resume=...)`, the interrupted node **re-executes from its start** (never place non-idempotent side effects before `interrupt()` without wrapping in `@task` / `task` or idempotency keys).
   - Always set `recursion_limit` / `recursionLimit` on cyclic graphs, keep state JSON/msgpack-serializable (no secrets/DB connections in state), and set `LANGGRAPH_STRICT_MSGPACK=true` in production.
4. **Markdown-Only Inside Repo:** Zero `.py`, `.ts`, `.js`, `.json` files inside `05-ai/langgraph/`.
