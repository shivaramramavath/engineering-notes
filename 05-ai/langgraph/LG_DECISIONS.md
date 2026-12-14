# LangGraph Track Decisions (`LG_DECISIONS.md`)

| ID | Decision | Rationale | Alternative Considered |
| :--- | :--- | :--- | :--- |
| LG-ADR-001 | Verify all offline graphs, reducers, `Command`/`Send`, `interrupt`/`resume`, `InMemorySaver`, and `SqliteSaver` in `E:\Learning\LG-scratch\` using deterministic fake models/stubs; mark Postgres/Redis checkpointers and LangGraph Platform server `"unverified (requires Docker/external service)"`. | Guarantees 100% deterministic offline verification for Python and TypeScript without external servers. | Requiring running Docker Postgres/Redis containers. |
| LG-ADR-002 | Link `00-setup/04-provider-interface-and-fake-model.md` to `../langchain/00-setup/04-provider-interface-and-fake-model.md` and show minimal graph-specific stubs rather than duplicating LangChain provider boilerplate. | Enforces "write once, no repeated boilerplate" across `05-ai/`. | Copying `ChatProvider` definitions verbatim into `05-ai/langgraph/`. |
| LG-ADR-003 | Render future `ai-agents` cross-references as plain text `ai-agents (planned)` because `05-ai/ai-agents/` does not exist in the rebuilt `05-ai/`. | Keeps relative link checks at `0` errors. | Adding dead links to `../ai-agents/`. |
