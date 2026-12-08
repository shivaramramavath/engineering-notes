# React Rewrite Template Checklist (`RR_TEMPLATE_CHECKLIST.md`)

> Derived directly from `_templates/concept.md`, `_templates/project-template.md`, and `_templates/library-template.md`.  
> Every rewritten note in `02-frontend/reactjs/` MUST match these exact metadata fields and numbered headings in order.

---

## 1. Concept Note Checklist (`_templates/concept.md`)

### Required Header & Metadata (Lines 1–12)
- `# [Concept Name]` (H1)
- `- **Topic**: \`[module-folder]\``
- `- **React version**: React 19+ (or version introduced, e.g., React 18+, React 19.2+)`
- `- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1` (matching actual scratch workspace versions)
- `- **Bundle / compiler notes**: [React Compiler 1.0 auto-memoization / Vite tree-shaking notes]`

### Required 13 Numbered Headings (in exact order)
1. `## 1. Concept Overview` (intuition/mental model first, ASCII/Mermaid diagram, why before how, where it sits in the `ui/model/state/api/domain` layers)
2. `## 2. Key Mechanics & Architecture` (deep dive + `### Technical Characteristics Table` with Execution Phase, Batching Semantics, StrictMode Behavior, React Compiler Impact)
3. `## 3. Real-World Code Examples` (progression: Basic -> Realistic -> Edge Case -> Failure Mode & Fix -> Modern React 19; layered `ui/` + `model/` + `domain/` + `api/` fake where applicable, with real `Output:` blocks)
4. `## 4. Common Anti-Patterns & Gotchas` (table: `Bad Practice | Root Cause | Clean Solution`, minimum 6 rows including layer-violation pitfalls)
5. `## 5. React Internals: Beneath the Abstraction` (Fiber nodes, work-in-progress trees, lanes, hook dispatcher, compiler HIR, or subscription mechanics)
6. `## 6. Performance, Bundling & React Compiler` (re-renders, bundle impact, tree-shaking, React Compiler transform)
7. `## 7. Accessibility (a11y) & Usability` (keyboard navigation, focus management, ARIA roles/attributes, WCAG 2.2)
8. `## 8. Testing & Verification Patterns` (UI props-only test, `renderHook` view-model test with fakes, domain unit test, and Playwright/axe notes where applicable)
9. `## 9. Version History & Migration (React 17 -> 18 -> 19)` (table: `React Version | Behavior / API Status | Migration Notes`)
10. `## 10. Security & Hardening` (XSS, sanitization, open redirects, safe prop spreading, token/URL safety)
11. `## 11. Real-World Case Study` (production architecture scenario in layered form)
12. `## 12. Interview Q&A` (8 `<details><summary>N. ...</summary>...</details>` items)
13. `## 13. Practical Challenges & Exercises` (6 `<details><summary>Exercise N (Easy/Medium/Hard): ...</summary>...</details>` items with verified TSX solutions)

### Required Footer
- Prev / Module Index / Next navigation footer: `**Navigation:** [← Previous: ...](./...) | [Module Index](./README.md) | [Next: ... →](./...)`

### Length & Quality Bounds
- Target length: **120–900 lines** (strictly verified by lint script).
- All code fences MUST have a language tag (`tsx`, `ts`, `bash`, `text`, `mermaid`, `css`, `json`, `html`).
- Zero `TODO` / `TBD` placeholders (unless marked `Status: Draft (reason)`).
- Every glossary term linked on first use or present in `GLOSSARY.md`.
- Every relative link resolves on disk.

---

## 2. Project Note Checklist (`_templates/project-template.md`)

- `# Project [XX]: [Project Title] (\`[project-slug]\`)`
- Metadata table (`Project Code`, `React Version`, `Tested With`, `Bundler`, `State Architecture`, `Styling`, `Complexity Level`)
- `## 1. Architectural Overview & Component Hierarchy` (`1.1 System Architecture & Data Flow` with layered `ui/model/state/api/domain/shared` diagram, `1.2 Directory Layout`)
- `## 2. Complete Project Source Code` (config files including ESLint boundary lint + dependency-cruiser, domain, api interface + fake, state, model, ui, App shell)
- `## 3. Testing & Verification Suite` (UI props-only tests, view-model `renderHook` tests, domain unit tests, container integration test, negative boundary-lint test, Playwright smoke test)
- `## 4. Build, Run, and Benchmark Output` (`4.1 Running the Project`, `4.2 Real Verification Log` with pasted `tsc`, `eslint`, `vitest`, `vite build`, and `playwright` outputs)

---

## 3. Library Reference Checklist (`_templates/library-template.md`)

- `# [Library Name] (\`[npm-package]\`)`
- Metadata (`Category`, `Package`, `Version tested`, `Maintenance status`, `Architecture layer`)
- `## 1. Purpose & When to Use (and Not Use)`
- `## 2. Installation & Setup`
- `## 3. Minimal Layered Example` (`domain/` / `api/` / `model/` / `ui/` separation)
- `## 4. Key API Reference`
- `## 5. Gotchas & Common Mistakes`
- `## 6. Layer Fit & Replaceability` (how to hide behind an interface/port if applicable)
- `## 7. Official Links & Further Reading`
