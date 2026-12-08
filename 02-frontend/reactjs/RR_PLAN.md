# React Track Rewrite Plan (`RR_PLAN.md`)

> **Strategy:** Rewrite every note in `02-frontend/reactjs/` into the strict layered architecture (`ui/` -> `shared/` only; `model/` -> `state/`, `api/`, `domain/`, `shared/`; `domain/` -> pure TS) verified in `E:\Learning\rr-scratch-workspace\`.

---

## Rewrite Order (By Priority & Audit Weakness)

1. **Batch 1 — Groundwork & Setup (`00-setup`, `01-fundamentals`):**
   - Add `enforcing-architecture-boundaries.md` and `project-template-for-layered-features.md` to `00-setup/`.
   - Rewrite `00-setup/*` and `01-fundamentals/*` (fixing legacy CRA/propTypes/defaultProps and introducing layered feature structure from day one).
2. **Batch 2 — Core Spine (`02-state-and-rendering`, `03-hooks`, `04-typescript-with-react`, `05-component-design`):**
   - Teach render/commit/Fiber/batching/StrictMode/Compiler mechanics + React 19 `use()`, `useActionState`, `useOptimistic`, `useEffectEvent`, `<Activity>`.
   - Expand `05-component-design/` with `ui-only-components`, `view-model-hooks`, `refactoring-a-fat-component-step-by-step`, `dependency-inversion-for-api-and-stores`, `testing-each-layer`, `layer-anti-patterns`.
3. **Batch 3 — Deep Dive: Forms (`06-forms`, 22+ notes):**
   - Full React Hook Form v7.93 + Zod v4.6 (`domain/` schemas, `model/` view-models, `ui/` pure inputs) + TanStack Form v1 + accessibility + wizards.
4. **Batch 4 — Deep Dive: Server State (`12-server-state`, 26+ notes):**
   - Full TanStack Query v5.108 (`api/` `ApiClient` interface + fakes/MSW + `queryOptions`, `model/` view-model hooks, `ui/` pure views) + RTK Query & SWR comparisons.
5. **Batch 5 — Deep Dive: Client State (`13-state-management`, 17+ notes):**
   - Full Zustand v5.1 (`useShallow`, slices, `persist`/`immer`, stores behind interfaces, SSR store-per-request, `BroadcastChannel`, testing) + Jotai, RTK, XState, Signals.
6. **Batch 6 — Architecture, A11y, Performance & Concurrent (`20-frontend-architecture`, `08-accessibility`, `14-performance`, `15-concurrent-and-modern-react`):**
   - Import-boundary enforcement (`eslint`, `dependency-cruiser`), WCAG 2.2, INP/Compiler 1.0, `<ViewTransition>`, `<Activity>`.
7. **Batch 7 — Browser APIs & Motion (`25-browser-apis-in-react` NEW, `21-specializations/animation` Motion v15):**
   - 25+ Browser API notes verified in both Vitest/jsdom and Playwright Chromium; Motion (`motion/react`) in `ui/`-only components.
8. **Batch 8 — Remaining Core Modules (`07-styling`, `09-ui-components`, `10-routing`, `11-api-integration`, `16-advanced-react`, `17-react-internals`, `18-testing-and-debugging`, `19-production`, `21-specializations`):**
   - Contiguous numbering in `21-specializations/`, full layered examples across all modules.
9. **Batch 9 — Libraries (`_libraries/`, 35+ cards) & Projects (`22-projects/`, 19 projects):**
   - Update existing 19 + add 22+ new library cards using `_templates/library-template.md`.
   - Rebuild all 15 existing projects + 4 new projects (`infinite-feed-with-intersection-observer`, `form-heavy-app-with-rhf-wizard-and-autosave`, `ui-kit-with-motion-and-storybook`, `offline-capable-notes-with-query-persistence-and-zustand`) with layered `src/`, boundary lint, and real `tsc`/`vitest`/`vite build`/`playwright` logs.
10. **Batch 10 — Interview (`23-interview`), Cheatsheets (`24-cheatsheets`), Root Files & Full Verification:**
    - Add deep-dive Q&As & cheatsheets, update `README.md`, `INDEX.md`, `ROADMAP.md`, `GLOSSARY.md`, `CONTRIBUTING.md`, regenerate `tree.txt`, run full lint & boundary checks, write `RR_FINAL_REPORT.md`.
