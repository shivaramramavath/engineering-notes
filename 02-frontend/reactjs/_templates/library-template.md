# Library Reference Template — ReactJS Curriculum

> **Source of Truth** for all library reference notes in `02-frontend/reactjs/_libraries/`. Derived from `_templates/concept.md` and `RR_ARCHITECTURE_RULES.md`.

```markdown
# [Library Name] (`[npm-package]`)

- **Category**: [State Management / Forms / Server State / Routing / Animation / UI Primitives / Browser APIs / Testing]
- **Package**: `[npm-package]`
- **Version tested**: `[x.y.z]` (verified late 2026)
- **Maintenance status**: [Active / Stable / Mature / Deprecated -> Alternative]
- **Architecture layer**: [`ui/` | `model/` | `state/` | `api/` | `domain/` | `shared/`]

---

## 1. Purpose & When to Use (and Not Use)

[Concise summary of the problem it solves, when it is the right tool, and when built-in React/Web APIs or a simpler alternative should be used instead.]

---

## 2. Installation & Setup

```bash
npm install [npm-package]
```

[Minimal Vite / TypeScript / ESLint setup notes if needed.]

---

## 3. Minimal Layered Example

[Complete, strict-TypeScript example respecting `RR_ARCHITECTURE_RULES.md` (separating `domain/` or `api/` or `model/` from `ui/`).]

```tsx
// Layered example
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `[api1]` | [What it does] | `[layer]` | [React 19 / TS gotcha] |

---

## 5. Gotchas & Common Mistakes

- **[Gotcha 1]:** [Why it happens and how to avoid it.]
- **[Gotcha 2]:** [Why it happens and how to avoid it.]

---

## 6. Layer Fit & Replaceability

[Explain which layer owns this library, why `ui/` components must not import it directly (if `model/`/`api/`/`state/`), and how to wrap it behind an interface/port if replaceable.]

---

## 7. Official Links & Further Reading

- [Official Docs]([verified-url])
- Deep dive in this track: [Related module note](../XX-module/YY-note.md)
```
