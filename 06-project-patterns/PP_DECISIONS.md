# `06-project-patterns/` — Architectural & Editorial Decisions (`PP_DECISIONS.md`)

| # | Decision | Rationale | Alternative Considered |
| :---: | :--- | :--- | :--- |
| 1 | **Back up original `auth/` notes into `06-project-patterns/_trash-review/auth-originals/` before converting** | Guarantees zero loss of user-written content per SAFETY rule while converting `auth/` in place to pseudocode-only conventions | Relying solely on Git history (less visible locally) |
| 2 | **Validate all SQL & concurrency races locally on SQLite 3.50.4; verify PostgreSQL/MySQL/Mongo/Dynamo/Redis against official docs** | SQLite 3.50.4 is available locally (`sqlite3`), whereas PostgreSQL/Docker/Redis daemons are not running; keeps every SQL claim empirically tested where possible and honestly documented in `PP_BLOCKERS.md` | Skipping local SQL validation altogether |
| 3 | **Use `pseudo`, `sql`, `redis`, `mermaid`, `text` as the ONLY allowed fenced block tags** | Strictly enforces the Concept + Pseudocode Only rule; replaces `js`, `jsx`, `bash`, `json`, `yaml`, `lua`, `http` everywhere | Allowing `json`/`http` blocks for payloads (explicitly disallowed by prompt) |
| 4 | **Add `auth/03-tokens/05-atomic-rotation-lua.md` conversion in place (preserving filename) + new `atomic-refresh-rotation-as-compare-and-swap.md`** | Preserves existing internal links while cleanly fulfilling the target structure's `atomic-refresh-rotation-as-compare-and-swap` note | Renaming `05-atomic-rotation-lua.md` (could break existing bookmarks) |
| 5 | **Organize execution in prioritized batches with `lint_pp.js` automated checks after batches** | Ensures zero bad fences, zero `import`/`require` leaks, and zero broken links across all ~200+ planned notes | Manual spot-checking only |

| 6 | **Override all pattern notes to strict 19-section `pattern-template.md` + `js` code & explanation** | User explicitly requested overriding all files in `06-project-patterns` to follow the 19-section template with JavaScript code and explanation | Keeping compact summary notes without JS |
