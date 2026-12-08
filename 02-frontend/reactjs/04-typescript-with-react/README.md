# 04 — TypeScript with React

This module provides a production-grade guide to TypeScript 7.0 (`tsgo`) with React 19.3. It covers component prop contracts, synthetic & DOM events, hook typing, generics, utility types, discriminated unions, React 19 native `ref` props (`forwardRef` deprecated), `useActionState` Form Actions, and polymorphic components—all structured around strict `domain/` -> `api/` -> `model/` -> `ui/` layer boundaries.

---

## What you'll be able to do after this module

- **Type Components & Props Idiomatically**: Use `ComponentProps<"button">`, `ReactNode`, and flat `ui/` prop contracts without legacy `React.FC`.
- **Type Synthetic & Native DOM Events**: Master `ChangeEvent<HTMLInputElement>`, `MouseEvent<HTMLButtonElement>`, `target` vs `currentTarget` narrowing, and value-callback boundaries.
- **Type Built-in & Custom Hooks**: Type `useState` unions, `useReducer` discriminated actions, React 19 `useRef`, `useContext` null-narrowing hooks, and `model/` view-model contracts.
- **Implement Generic Components & Ports**: Build type-safe `<DataTable<T>>`, `<Select<T>>`, and `PagedApiClient<T>` interfaces with inferred data structures.
- **Master Utility Types & Zod Schemas**: Leverage `Pick`, `Omit`, `satisfies`, `as const`, `Awaited<ReturnType<...>>`, and Zod v4 `z.infer` in `domain/`.
- **Modern React 19 Ref & Action Typing**: Pass `ref` as a standard prop (`ComponentProps<"input">`), write ref cleanup callbacks, and type `useActionState<State, FormData>`.
- **Author Type-Safe Polymorphic Components**: Build `shared/ui/` primitives using `PolymorphicProps<C, P>` or the `asChild` Slot pattern.

---

## Module Syllabus

| # | Note | Description | React & TS Version |
|---|------|-------------|:---:|
| 00 | [00-typing-components-and-props.md](./00-typing-components-and-props.md) | Component signatures, `ComponentProps`, `ReactNode`, layered `ui/` prop contracts | React 19.3 / TS 7.0 |
| 01 | [01-typing-events.md](./01-typing-events.md) | Form events, change/keyboard/mouse events, delegation, React 19 `<form action>` | React 19.3 / TS 7.0 |
| 02 | [02-typing-hooks.md](./02-typing-hooks.md) | `useState`, `useReducer` unions, React 19 `useRef`, `useContext`, view-model hooks | React 19.3 / TS 7.0 |
| 03 | [03-generics.md](./03-generics.md) | Generic components, `extends` & `keyof`, generic hooks & `createStrictContext` | React 19.3 / TS 7.0 |
| 04 | [04-utility-types.md](./04-utility-types.md) | `Pick`/`Omit`, `ComponentProps`, `as const`, `satisfies`, Zod v4 `z.infer` | React 19.3 / TS 7.0 |
| 05 | [05-advanced-typing-patterns.md](./05-advanced-typing-patterns.md) | Discriminated unions, `never` exclusions, `assertNever`, compound components, Zod boundaries | React 19.3 / TS 7.0 |
| 06 | [06-typing-refs-and-props-in-19.md](./06-typing-refs-and-props-in-19.md) | React 19 native `ref` props, `forwardRef` legacy, ref cleanups, `useActionState` | React 19.3 / TS 7.0 |
| 07 | [07-polymorphic-components.md](./07-polymorphic-components.md) | Type-safe `as` prop, `PolymorphicProps<C, P>`, `asChild` Slot pattern | React 19.3 / TS 7.0 |

---

## Recommended `tsconfig.json` Configuration

For React 19.3 + Vite 8.4 applications with TypeScript 7.0:

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "lib": ["DOM", "DOM.Iterable", "ES2023"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "skipLibCheck": true,
    "isolatedModules": true,
    "noEmit": true
  }
}
```

---

## Architectural Relationships & Layer Boundaries

```text
domain/ (Pure TS + Zod v4) ──▶ api/ (ApiClient interfaces) ──▶ model/ (use*ViewModel hooks) ──▶ ui/ (Presentational props only)
```

- **`ui/`** never imports `domain/`, `api/`, `state/`, or `model/`.
- **`domain/`** never imports `react` or `react-dom`.

---

## Boundary with Other Modules

- **Core Hooks**: Read [`03-hooks/`](../03-hooks/README.md) for runtime behavior of all React hooks.
- **Component Architecture**: Read [`05-component-design/`](../05-component-design/README.md) for headless UI, compound components, and `asChild` slots.
- **Forms & Validation**: Read [`06-forms/`](../06-forms/README.md) for Zod v4 validation, React Hook Form, and React 19 Form Actions.
- **Global TypeScript Knowledge**: Cross-link to [`01-languages/typescript/`](../../../01-languages/typescript/README.md) for language fundamentals and compiler internals.

---

## Next Steps

Advance to **[`05-component-design/README.md`](../05-component-design/README.md)** to design composable, headless, and slot-based component APIs.
