# Contributing to the ReactJS Curriculum (`CONTRIBUTING.md`)

> Engineering guidelines, layered architecture enforcement, verification requirements, and formatting rules for all authors and technical reviewers.

---

## 1. Core Principles

1. **Markdown-Only Repository Policy**:
   - `02-frontend/reactjs/` contains **ONLY `.md` files** (plus `tree.txt`).
   - Never commit `.tsx`, `.ts`, `.js`, `.json`, `.css`, or `node_modules` into `02-frontend/reactjs/`.
   - All source code, configs, and tests must reside inside language-tagged fenced code blocks (`tsx`, `ts`, `bash`, `text`, `mermaid`, `css`, `json`) within markdown documents.
2. **Strict Layered Architecture (`RR_ARCHITECTURE_RULES.md`)**:
   - Every UI example and project MUST follow the 6-layer structure defined in **[RR_ARCHITECTURE_RULES.md](./RR_ARCHITECTURE_RULES.md)**: `domain/`, `api/`, `state/`, `model/`, `ui/`, and `shared/`.
   - **`ui/` $\to$ `shared/` only**: Presentational components in `ui/` receive props and emit events. They MUST NEVER import `api/`, `state/`, `model/`, `domain/` business rules, TanStack Query, Zustand, React Hook Form, or router hooks.
   - Where teaching fat-component refactoring, show **Before** (fat component) and **After** (layered).
3. **Real Verification in the Scratch Workspace**:
   - Never invent or fabricate console outputs, render counts, type errors, or test results.
   - Test non-trivial code snippets, boundary lints, and Vitest/Playwright suites in the external scratch workspace (`E:\Learning\rr-scratch-workspace\`) and paste **real observed output** into `Output:` blocks.
4. **Canonical Templates (`RR_TEMPLATE_CHECKLIST.md`)**:
   - Every concept note, project note, and library card MUST match **[RR_TEMPLATE_CHECKLIST.md](./RR_TEMPLATE_CHECKLIST.md)** (derived from `_templates/concept.md`, `_templates/project-template.md`, and `_templates/library-template.md`).
   - Concept notes must include exact metadata (`Topic`, `React version`, `Tested with`, `Bundle / compiler notes`), all 13 numbered sections, 8 Interview Q&As in `<details>`, 6 Exercises (2 Easy, 2 Medium, 2 Hard) in `<details>`, and a `**Navigation:**` footer.
5. **Length & Link Hygiene**:
   - Concept notes must be **120–900 lines** (target **400–700 lines**).
   - Zero `TODO` / `TBD` placeholders.
   - Zero broken relative links—verify every relative link resolves on disk.

---

## 2. Technical Standards & Version Baselines (`RR_FACTS.md`)

- **Baseline Runtime**: React **19.3+**, React Compiler **1.0**, TypeScript **7.0+** (strict mode), Vite **8.4+**, Vitest **5.1+**, ESLint **10+** (flat config). See **[RR_FACTS.md](./RR_FACTS.md)** for all verified library versions.
- **No Legacy Deprecations**:
  - Do NOT teach Create React App (CRA) as current practice.
  - Do NOT use `forwardRef()` for React 19 notes (pass `ref` as a regular prop).
  - Do NOT use `useFormState` (use `useActionState`), `cacheTime` (use `gcTime`), or `{ suspense: true }` in TanStack Query (use `useSuspenseQuery`).
  - Do NOT import from `"framer-motion"` in new Motion v15 notes (use `import { motion, AnimatePresence } from "motion/react"`).
  - Do NOT recommend manual `useMemo`/`useCallback` without explaining React Compiler 1.0.
- **Accessibility by Default**:
  - Always provide semantic HTML, keyboard navigation, and proper ARIA attributes (`aria-expanded`, `aria-label`, `role`).
  - Never teach clickable non-interactive elements (e.g., `<div onClick={...}>`).

---

## 3. Resumable Workflow & Git Commits

- Log completed module rewrites and verification summaries in `RR_CHANGELOG.md` and `RR_SCORES.md`.
- Group changes into **one commit per completed module or batch**:
  ```bash
  git add 02-frontend/reactjs/<module-dir>/
  git commit -m "feat(react): update Module XX - [Topic Name]"
  ```
