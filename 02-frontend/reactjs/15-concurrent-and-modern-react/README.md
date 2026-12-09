# 15 — Concurrent and Modern React

React 18 and 19 fundamentally changed what React *can do*, not just what it looks like. The foundational capability: **rendering can be interrupted.** That one capability powers transitions, deferred values, Suspense for data, streaming server rendering, React 19 Actions, and hardware-accelerated View Transitions.

```text
Interruptible rendering                      (00 — the foundation)
   ├─ Transitions / useTransition            (01 — mark updates as non-urgent)
   ├─ useDeferredValue                       (02 — lag a value behind)
   ├─ Suspense                               (03 — declarative loading)
   └─ Error boundaries                       (04 — declarative failure)

React 19 additions                           (05 — Actions, use, ref as prop, …)
React Compiler                               (06 — automatic memoization)
Server rendering and Server Components       (07 — work moved to the server)
View Transitions API                         (08 — GPU-accelerated page morphs)
```

---

## What you'll be able to do after this module

- **Master the Concurrent Mental Model**: Understand cooperative multitasking, time slicing, urgent vs non-urgent update queues, and why render purity is mandatory.
- **Implement Non-Blocking Transitions**: Use `startTransition` and `useTransition` to keep inputs and animations responsive while heavy background views render.
- **Defer Expensive Values**: Use `useDeferredValue` to lag expensive computations behind user typing without manual debouncing timers.
- **Coordinate Suspense Hierarchies**: Nest `<Suspense>` boundaries to eliminate loading waterfalls and orchestrate graceful reveal sequences.
- **Architect Resilient Error Boundaries**: Use `react-error-boundary` and `QueryErrorResetBoundary` to catch render exceptions and offer scoped user retries.
- **Adopt React 19 (19.0–19.3) Paradigms**: Leverage Actions, `useActionState`, `useOptimistic`, native `ref` props, `<Activity>`, `useEffectEvent`, `<ViewTransition>`, Fragment Refs, and document metadata hoisting.
- **Integrate React Compiler 1.0**: Enable build-time auto-memoization with `eslint-plugin-react-hooks` (`^7.1.1`) and clean Rules-of-React purity.
- **Integrate Native View Transitions**: Implement React 19.3 `<ViewTransition>`, `document.startViewTransition` with `flushSync`, and React Router v8 `viewTransition` links for smooth GPU cross-fades and shared element morphing.

---

## Module Syllabus

| # | Note | Description | Key Concept / API |
|---|------|-------------|:---:|
| 00 | [00-concurrent-rendering.md](./00-concurrent-rendering.md) | Cooperative time-slicing, interruptible render work loop | Fiber Engine |
| 01 | [01-transitions.md](./01-transitions.md) | `useTransition`, `startTransition`, async transitions | Transitions |
| 02 | [02-useDeferredValue.md](./02-useDeferredValue.md) | Deferring values, stale render lag, `initialValue` | Deferred Values |
| 03 | [03-suspense.md](./03-suspense.md) | Declarative loading boundaries, `React.lazy`, `use()`, waterfall prevention | Suspense |
| 04 | [04-error-boundaries.md](./04-error-boundaries.md) | Catching render errors, `QueryErrorResetBoundary`, root error hooks | Error Boundaries |
| 05 | [05-react-19-features.md](./05-react-19-features.md) | Actions, `useActionState`, `ref` prop, `<Activity>`, `useEffectEvent`, Fragment Refs | React 19.0–19.3 |
| 06 | [06-react-compiler.md](./06-react-compiler.md) | React Compiler 1.0 build-time auto-memoization & ESLint rules | React Compiler 1.0 |
| 07 | [07-server-components-and-ssr.md](./07-server-components-and-ssr.md) | SSR, hydration, streaming, RSC architecture, `"use client"` / `"use server"` | RSC & SSR |
| 08 | [08-view-transitions-api.md](./08-view-transitions-api.md) | React 19.3 `<ViewTransition>`, `document.startViewTransition`, `flushSync` | View Transitions |

---

## Boundary with Other Modules

- **React 19 Hooks**: Read [`03-hooks/`](../03-hooks/README.md) for individual deep dives into `useOptimistic` (15), `useActionState` (16), `useFormStatus` (17), `use` (18), and `useEffectEvent` (19).
- **Performance Profiling**: Read [`14-performance/00-profiling-and-measuring.md`](../14-performance/00-profiling-and-measuring.md) for profiling transitions in Chrome DevTools.
- **Routing Transitions**: Read [`10-routing/07-react-router-v7-library-vs-framework.md`](../10-routing/07-react-router-v7-library-vs-framework.md) for React Router Library vs. Framework Mode View Transitions.

---
