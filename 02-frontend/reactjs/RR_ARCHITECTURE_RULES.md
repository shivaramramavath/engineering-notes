# React Track Architecture Rules (`RR_ARCHITECTURE_RULES.md`)

> **Core Principle:** UI, logic, state, and data access are strictly separated. Components contain **UI only**. Business rules, validation, data fetching, store subscriptions, and router hooks live outside presentational components.

---

## 1. Feature-Based Layered Structure

Every feature in this track uses a consistent 6-layer directory layout:

```text
src/
├── shared/
│   ├── ui/            # Design-system primitives (Button, Input, Dialog) — UI only
│   ├── dom-hooks/     # Neutral browser-API hooks (useInView, useMediaQuery, useResizeObserver)
│   └── utils/         # Pure generic helpers (invariant, formatters)
└── features/
    └── <feature>/
        ├── domain/    # Pure TypeScript: types, Zod schemas, business rules, mappers (NO React)
        ├── api/       # ApiClient interface, real & fake/MSW adapters, queryKey factories, queryOptions
        ├── state/     # Client-only state: Zustand stores (UI/preferences/wizards), URL state (nuqs)
        ├── model/     # View-model hooks (useXViewModel) + thin container components
        └── ui/        # Presentational components ONLY (props in, events out)
```

---

## 2. Layer Responsibilities & Forbidden Imports

| Layer | Allowed Responsibilities | Forbidden (MUST NOT import or call) |
| :--- | :--- | :--- |
| **`ui/`** | JSX markup, Tailwind/CSS styling, ARIA attributes, `motion/react` animation props, React primitives, local purely-visual state (`isOpen`, `isFocused`), neutral `shared/dom-hooks` | `api/`, `state/`, `model/`, `domain/` business rules, TanStack Query (`useQuery`, `useMutation`), Zustand stores, React Hook Form (`useForm`, `useController`), Router hooks (`useNavigate`, `useParams`), `fetch`, `localStorage`, validation schemas |
| **`model/`** | View-model hooks (`useFeatureViewModel(deps)`) composing `state/` + `api/` + `domain/` into `{ state, actions }` or ready-to-spread props; thin containers (`const vm = useFeatureViewModel(deps); return <FeatureView {...vm} />`); RHF, TanStack Query, Zustand selectors, router hooks, side effects | Direct JSX markup (except 3-line thin container wrapper); concrete `fetch` calls bypassing `api/` interfaces |
| **`state/`** | Client UI/session/wizard state (Zustand stores behind interfaces where replaceable, URL search params via `nuqs`) | Server data caches (no copying TanStack Query data into Zustand), `ui/`, `model/` |
| **`api/`** | Typed `ApiClient` interfaces, real HTTP & in-memory/MSW fake implementations, TanStack Query key factories, `queryOptions`, mutation definitions | `ui/`, `state/`, `model/`, React components |
| **`domain/`** | Pure framework-free TypeScript: entity types, Zod schemas, invariants, price/date calculators, DTO-to-ViewModel mappers | `react`, `react-dom`, DOM globals (`window`, `document`), `api/`, `state/`, `model/`, `ui/` |
| **`shared/`** | Design-system primitives (`shared/ui`), neutral DOM behavior hooks (`shared/dom-hooks`) with zero business logic | Any `features/*` module |

---

## 3. Dependency Direction & Dependency Inversion

```text
ui     ──▶ shared (only)
model  ──▶ state, api, domain, shared
state  ──▶ domain, shared/utils
api    ──▶ domain, shared/utils
domain ──▶ (nothing — pure TS)
```

Every replaceable external dependency (`ApiClient`, `Storage`, `Clock`, `Analytics`, `Notifier`, `AuthStore`) MUST be modeled as a TypeScript **interface** and injected via parameter, constructor, or React Context provider — never imported as a concrete singleton inside `ui/`.

---

## 4. Automated Enforcement (ESLint + Dependency Cruiser)

We enforce these boundaries automatically in the scratch workspace and every `22-projects/` example:
1. **ESLint `no-restricted-imports`** in `eslint.config.js` (ESLint 10 flat config):
   - Files matching `**/ui/**/*.{ts,tsx}` cannot import `@tanstack/react-query`, `zustand`, `react-hook-form`, `react-router`, `@tanstack/react-router`, or `**/api/**`, `**/state/**`, `**/model/**`.
   - Files matching `**/domain/**/*.ts` cannot import `react`, `react-dom`, or any UI/API/state layer.
2. **`dependency-cruiser`** (`.dependency-cruiser.cjs`):
   - Fails CI if `ui` depends on `model`, `state`, `api`, or `domain` business rules, or if `domain` depends on `react`.
3. **Negative Test Requirement:** Every project and architecture note demonstrates a deliberate boundary violation (e.g., `ui/BadCard.tsx` importing `useQuery` or a Zustand store) **failing** ESLint and `dependency-cruiser`.

---

## 5. Testing Strategy Per Layer

| Layer | Test Tooling | Setup Required |
| :--- | :--- | :--- |
| **`domain/`** | Vitest plain unit tests | Zero React, zero DOM, zero mocks |
| **`api/`** | Vitest + MSW or in-memory fake | Contract tests against `ApiClient` interface |
| **`state/`** | Vitest | Direct `store.getState()` / `resetStore()` tests |
| **`model/`** | Vitest + `renderHook` | Inject fake `ApiClient` / `Storage` / `Clock` via wrapper/deps |
| **`ui/`** | Vitest + `@testing-library/react` + `axe` | **Props only — zero providers, zero query client, zero router** |
| **Container** | Vitest + RTL or Playwright | One integration test wiring real/MSW providers to `<FeatureContainer />` |

---

## 6. Honest Trade-Offs (When Pragmatism Applies)

- **React Hook Form `register` spreading:** The view-model (`model/`) calls `useForm` and passes `{ value, onChange, onBlur, ref, error }` or `register('email')` props to `ui/`. The `ui/` input component stays pure (`<input {...fieldProps} />`) with zero `react-hook-form` import.
- **Design-system inputs & `Controller`:** When a custom `<Select>` needs controlled `{ value, onChange }`, `useController` lives in a `model/` field-adapter or the view-model passes `value` + `onChange` props down to the pure `ui/` `<Select>`.
- **Measured performance escape hatch:** Only if profiling proves a deep list item needs direct store subscription to avoid parent re-renders may a container/slot wrap that item — documented explicitly with profiler evidence.
