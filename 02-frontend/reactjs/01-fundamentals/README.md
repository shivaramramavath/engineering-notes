# Module 01: Core Fundamentals

## Syllabus & Topic Overview

Module 01 explores the foundational principles that govern the React programming model. Moving beyond superficial syntax tutorials, this module examines how React transforms declarative JSX into virtual element trees, how reconciliation keys protect against state aliasing, synthetic event delegation, and the mathematical purity contract required for Concurrent Mode and the React Compiler.

### Concept Notes Index

1. [00-thinking-in-react.md](./00-thinking-in-react.md) - The mental model: decomposing mockups into component hierarchies, identifying minimal state representation, and inverse data flow.
2. [01-jsx.md](./01-jsx.md) - JavaScript XML syntax rules: single parent constraint, fragment syntax (`<>`), camelCase attributes, and embedding expressions.
3. [02-components-and-props.md](./02-components-and-props.md) - Functional components, read-only props, default parameters, destructuring, and unidirectional data flow.
4. [03-children-and-composition.md](./03-children-and-composition.md) - The `children` prop, container components, visual slots, and composition over inheritance.
5. [04-conditional-rendering.md](./04-conditional-rendering.md) - Ternary operators, short-circuit evaluation (`&&`), early returns, and the `0` falsy number rendering bug.
6. [05-lists-and-keys.md](./05-lists-and-keys.md) - Rendering collections with `map()`, why index keys cause state aliasing, pure `domain/` filtering/sorting (`toSorted`), and Fiber reconciliation diffing.
7. [06-events.md](./06-events.md) - Synthetic events, `#root` event delegation, stopping propagation, keyboard accessibility, and emitting semantic callbacks from `ui/` to `model/`.
8. [07-forms-basics.md](./07-forms-basics.md) - Controlled inputs (`value`/`onChange`), React 19 `<form action>` / `useActionState` / `useFormStatus`, and layered `domain/` validation + `model/` orchestration + `ui/` forms.
9. [08-jsx-transform-and-compilation.md](./08-jsx-transform-and-compilation.md) - Deep dive into modern `react/jsx-runtime`, `_jsx` vs `_jsxs`, the `$$typeof` XSS security tag, and keeping `domain/` free of JSX runtime overhead.
10. [09-component-purity-and-side-effects.md](./09-component-purity-and-side-effects.md) - The $\text{UI} = f(\text{State}, \text{Props})$ formula, isolating side effects in `model/`/`api/`, local mutations, derived state, and React Compiler 1.0 purity rules.

---

## Learning Outcomes & Core Takeaways

- **Layered UI Separation**: Keep `ui/` components strictly presentational (props in, events out) while placing business rules/validation in `domain/`, data access in `api/`, and orchestration in `model/`.
- **JSX De-mystified**: Understand what JSX actually outputs (`_jsx` element trees) and how the internal `$$typeof` Symbol prevents cross-site scripting (XSS) via injected JSON.
- **Component Purity**: Write deterministic components with zero render side-effects, unlocking automatic memoization in React Compiler 1.0.
- **Reconciliation Keys**: Avoid state-aliasing bugs by always providing unique, stable string/numeric keys rather than array indices.
- **Modern Event & Form Architecture**: Leverage React's `#root` synthetic event delegation, controlled inputs, and React 19 Form Actions (`useActionState`, `useFormStatus`).
