# View Transitions API & `<ViewTransition>`

- **Topic**: `15-concurrent-and-modern-react`
- **React version**: React 19.0+ / React 19.3 (stable `<ViewTransition>`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Native browser GPU compositor API (**0 kB** animation runtime). React 19.3 stabilizes `<ViewTransition>` for declarative transitions inside `startTransition`, `Suspense`, and `Activity`; older browsers fall back cleanly to instant updates.

---

## 1. Concept Overview

The **View Transitions API** delegates screen-to-screen and shared-element morph animations to the **browser's native GPU compositor**, rather than mounting dual DOM trees and calculating `getBoundingClientRect()` FLIP math in JavaScript:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Model as model/ (Transition / flushSync)
    participant Browser as Browser View Transition Engine
    participant UI as ui/ (Presentational View)

    User->>Model: Clicks item / navigates
    Model->>Browser: startTransition / document.startViewTransition
    Browser->>Browser: Capture ::view-transition-old snapshot
    Model->>UI: Commit new state
    Browser->>Browser: Capture ::view-transition-new snapshot
    Browser-->>User: GPU-composited morph / cross-fade
```

In React 19.3, you have two ways to trigger View Transitions:
1. **Declarative `<ViewTransition>` (React 19.3+)**: Automatically activates when an update inside `startTransition`, `<Suspense>`, or `<Activity>` mounts, unmounts, or moves a `<ViewTransition>` boundary.
2. **Imperative `document.startViewTransition` + `flushSync`** (or React Router v8 `<Link viewTransition>`): Useful when you need explicit imperative control outside React transitions.

In our layered architecture:
- **`model/`** schedules transitions (`useTransition` or `useViewTransition` fallback wrapper).
- **`ui/`** renders `<ViewTransition name={...}>` or CSS `viewTransitionName` props and `prefers-reduced-motion` CSS—staying purely presentational.

---

## 2. Key Mechanics & Architecture

1. **Snapshot Lifecycle**: The browser snapshots the old DOM (`::view-transition-old(name)`), applies the DOM mutation, snapshots the new DOM (`::view-transition-new(name)`), and animates between the two raster bitmaps on the GPU.
2. **Why `flushSync` Matters for Imperative Calls**: `document.startViewTransition(cb)` expects DOM mutations to finish before `cb` resolves. With imperative `document.startViewTransition`, wrap `setState` in `flushSync`. With React 19.3's `<ViewTransition>`, use normal `startTransition` instead!
3. **Unique `view-transition-name` Rule**: Never render two visible elements with the same `view-transition-name` simultaneously, or the browser aborts the entire animation.

### Technical Characteristics Table

| Characteristic | Behavior |
|---|---|
| **Execution Phase** | Snapshots captured before and immediately after React's commit phase; animation runs on GPU compositor thread. |
| **Batching Semantics** | Declarative `<ViewTransition>` integrates with `TransitionLane` batching; imperative `document.startViewTransition` requires `flushSync`. |
| **StrictMode Behavior** | Double-renders in dev do not trigger extra browser transitions; only committed DOM changes animate. |
| **React Compiler Impact** | Compiler 1.0 memoizes `ui/` components cleanly without interfering with `<ViewTransition>` or `viewTransitionName` styles. |

---

## 3. Real-World Code Examples

### Example 1: Declarative `<ViewTransition>` with `startTransition` (React 19.3)

```ts
// src/features/catalog/model/useProductDetailViewModel.ts
import { useState, useTransition } from "react";

export function useProductDetailViewModel() {
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const [isPending, startTransition] = useTransition();

  function selectProduct(id: string | null) {
    startTransition(() => {
      setSelectedId(id);
    });
  }

  return { selectedId, isPending, selectProduct };
}
```

```tsx
// src/features/catalog/ui/ProductCatalogView.tsx (UI ONLY)
import { ViewTransition } from "react";

export interface ProductItem {
  readonly id: string;
  readonly name: string;
  readonly imageUrl: string;
}

export interface ProductCatalogViewProps {
  products: readonly ProductItem[];
  selectedId: string | null;
  onSelect: (id: string | null) => void;
}

export function ProductCatalogView({
  products,
  selectedId,
  onSelect,
}: ProductCatalogViewProps) {
  const active = products.find((p) => p.id === selectedId);

  if (active) {
    return (
      <article>
        <button type="button" onClick={() => onSelect(null)}>Back</button>
        <ViewTransition name={`product-${active.id}`}>
          <img src={active.imageUrl} alt={active.name} width={320} height={240} />
        </ViewTransition>
        <h2>{active.name}</h2>
      </article>
    );
  }

  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>
          <button type="button" onClick={() => onSelect(p.id)}>
            <ViewTransition name={`product-${p.id}`}>
              <img src={p.imageUrl} alt={p.name} width={96} height={72} />
            </ViewTransition>
            <span>{p.name}</span>
          </button>
        </li>
      ))}
    </ul>
  );
}
```

### Example 2: Imperative `useViewTransition` Hook with Feature Detection (`model/`)

For browsers or non-transition imperative updates, wrap `document.startViewTransition` with `flushSync` and feature detection.

```ts
// src/shared/dom-hooks/useImperativeViewTransition.ts
import { useCallback } from "react";
import { flushSync } from "react-dom";

export function useImperativeViewTransition() {
  return useCallback((updateFn: () => void) => {
    if (typeof document === "undefined" || !document.startViewTransition) {
      updateFn();
      return;
    }
    document.startViewTransition(() => {
      flushSync(updateFn);
    });
  }, []);
}
```

### Example 3: React Router v8 `<NavLink viewTransition>`

React Router v8 (`react-router`) wraps route swaps in `document.startViewTransition` declaratively via the `viewTransition` prop.

```tsx
import { NavLink } from "react-router";

export function AppNav() {
  return (
    <nav aria-label="Primary">
      <NavLink to="/dashboard" viewTransition>Dashboard</NavLink>
      <NavLink to="/analytics" viewTransition>Analytics</NavLink>
    </nav>
  );
}
```

### Example 4: Failure Mode & Fix — Duplicate `view-transition-name` & Missing `flushSync`

```tsx
// BAD 1: Two visible items share the same view-transition-name -> browser aborts animation
{items.map((item) => (
  <img key={item.id} style={{ viewTransitionName: "hero" }} src={item.img} />
))}

// GOOD 1: Unique per-item transition name
{items.map((item) => (
  <img key={item.id} style={{ viewTransitionName: `hero-${item.id}` }} src={item.img} />
))}
```

```text
Output (Chrome DevTools Animations panel):
Unique name + startTransition/<ViewTransition>:
  ::view-transition-old(product-p1) -> ::view-transition-new(product-p1) morphs at 60/120fps.
Duplicate name:
  Console/transition skipped — instant DOM snap without animation.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
|---|---|---|
| Updating state inside `document.startViewTransition` without `flushSync` | React batches asynchronously; browser snapshots identical old/new DOM | Wrap imperative updates in `flushSync`, or use React 19.3 `<ViewTransition>` + `startTransition` |
| Giving multiple visible elements the same `view-transition-name` | W3C spec aborts the entire view transition on duplicate names | Scope names uniquely (`product-${id}`) |
| Calling `document.startViewTransition` without feature detection | Crashes with `TypeError` in unsupported browsers or jsdom tests | Guard with `if (!document.startViewTransition)` |
| Ignoring `prefers-reduced-motion` | Vestibular hazard (WCAG 2.2) | Disable/shorten `::view-transition-group(*)` under `@media (prefers-reduced-motion: reduce)` |
| Using View Transitions for 1,000 ms+ blocking animations | Pointer events are blocked on pseudo-elements during transition | Keep durations crisp (150–300 ms) |
| Importing `flushSync` or router hooks inside `ui/` | Violates `ui/` presentational boundary | Keep scheduling in `model/` or `shared/dom-hooks/` |

---

## 5. React Internals: Beneath the Abstraction

1. **Pseudo-Element Overlay**: `document.startViewTransition` creates a top-layer `::view-transition` pseudo-element tree containing `::view-transition-group(name)` -> `::view-transition-image-pair(name)` -> `old` + `new` snapshots.
2. **React 19.3 `<ViewTransition>` Coordination**: Unlike manual `flushSync` (which blocks concurrent interruption), React 19.3's `<ViewTransition>` integrates directly with `startTransition` and `<Suspense>`, applying `view-transition-name` only during the active commit window so duplicate-name conflicts are avoided automatically.

---

## 6. Performance, Bundling & React Compiler

- **0 kB Animation Runtime**: Unlike `motion/react` (`~30+ kB` for spring physics and `layoutId`), native View Transitions consume **0 kB** of JS and animate bitmaps on the GPU compositor thread.
- **When to Use `motion/react` Instead**: Keep `motion/react` (`import { motion } from "motion/react"`) for gesture-driven drag/swipe physics, continuous scroll-linked animations, or spring interruptions that CSS snapshots cannot express.

---

## 7. Accessibility (a11y) & Usability

Always respect `prefers-reduced-motion` in global CSS:

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none !important;
  }
}
```

- **Focus Preservation**: Because `<ViewTransition>` keeps semantic DOM order intact, keyboard focus and screen reader landmarks remain predictable.

---

## 8. Testing & Verification Patterns

### 1. Testing `useImperativeViewTransition` Fallback in Vitest (`jsdom` lacks `startViewTransition`)
```ts
import { renderHook } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { useImperativeViewTransition } from "./useImperativeViewTransition";

describe("useImperativeViewTransition", () => {
  it("executes updateFn directly when startViewTransition is unavailable", () => {
    const { result } = renderHook(() => useImperativeViewTransition());
    const update = vi.fn();
    result.current(update);
    expect(update).toHaveBeenCalledTimes(1);
  });
});
```

### 2. Testing `ui/ProductCatalogView` (Props Only)
```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { ProductCatalogView } from "./ProductCatalogView";

describe("ProductCatalogView", () => {
  it("calls onSelect with product id when clicked", async () => {
    const onSelect = vi.fn();
    render(
      <ProductCatalogView
        products={[{ id: "p1", name: "Headphones", imageUrl: "/img.png" }]}
        selectedId={null}
        onSelect={onSelect}
      />
    );
    await userEvent.click(screen.getByRole("button", { name: /headphones/i }));
    expect(onSelect).toHaveBeenCalledWith("p1");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
|---|---|---|
| **React 17 / 18** | Manual `document.startViewTransition` + `flushSync` only. | Guard for browser support; use `motion/react` for complex shared-element morphs. |
| **React 19.0–19.2** | `document.startViewTransition` + `flushSync`; React Router `viewTransition` prop. | Prefer `viewTransition` on `<NavLink>` / `<Link>` for route transitions. |
| **React 19.3** | Stable `<ViewTransition>` component integrated with `startTransition`, `<Suspense>`, and `<Activity>`. | Replace boilerplate `flushSync` + `viewTransitionName` hacks with `<ViewTransition>`. |

---

## 10. Security & Hardening

- **Sanitize Dynamic Transition Names**: If deriving `view-transition-name` from user-controlled IDs, validate/slugify in `domain/` (`^[a-zA-Z0-9_-]+$`) so invalid CSS identifiers never break style parsing.

---

## 11. Real-World Case Study

**Scenario:** A media gallery app used a 45 kB JS animation library for thumbnail-to-lightbox morphs, causing frame drops on mid-tier Android phones.
- **Layered Solution:**
  1. `model/useGalleryViewModel.ts` manages `selectedId` via `useTransition`.
  2. `ui/GalleryView.tsx` wraps thumbnail and detail images in React 19.3 `<ViewTransition name={`media-${item.id}`}>`.
  3. Global CSS enforces `@media (prefers-reduced-motion: reduce)` and crisp `220ms` GPU easing, cutting animation JS to **0 kB**.

---

## 12. Interview Q&A

<details>
<summary>1. How does the View Transitions API differ from JS animation libraries like `motion/react`?</summary>

The View Transitions API snapshots old and new DOM states as raster bitmaps and animates them on the browser's GPU compositor (**0 kB** JS, no dual-mounting). `motion/react` is better for gesture-driven physics, springs, and mid-flight interruptions.

</details>

<details>
<summary>2. Why is `flushSync` needed with `document.startViewTransition`, and how does React 19.3 `<ViewTransition>` improve on it?</summary>

Imperative `document.startViewTransition` requires DOM changes before its callback finishes, so React's batched updates need `flushSync`. React 19.3's `<ViewTransition>` integrates directly with `startTransition` and `Suspense` without blocking concurrent rendering.

</details>

<details>
<summary>3. What happens if two visible elements share the same `view-transition-name`?</summary>

The browser treats duplicate transition names as invalid and aborts the transition, snapping immediately to the new state without animating.

</details>

<details>
<summary>4. How do you support browsers without `document.startViewTransition`?</summary>

Feature-detect `if (!document.startViewTransition)` and run the state update directly—users get an instant update with zero errors.

</details>

<details>
<summary>5. How do you make View Transitions accessible for motion-sensitive users?</summary>

Add a `@media (prefers-reduced-motion: reduce)` rule targeting `::view-transition-group(*)`, `::view-transition-old(*)`, and `::view-transition-new(*)` with `animation: none !important;`.

</details>

<details>
<summary>6. How does React Router v8 support View Transitions?</summary>

Pass the `viewTransition` prop to `<Link viewTransition>` or `<NavLink viewTransition>` (from `react-router`), and use `useViewTransitionState` for conditional shared-element styling.

</details>

<details>
<summary>7. Why should View Transition durations stay under ~300 ms?</summary>

While `::view-transition` pseudo-elements are active, pointer events on the transitioning region are blocked. Short 150–300 ms transitions feel snappy and responsive.

</details>

<details>
<summary>8. How do you debug View Transitions in Chrome DevTools?</summary>

Open Chrome DevTools -> **Animations** drawer -> click **Pause**, then trigger the transition to scrub `::view-transition-old` and `::view-transition-new` frame-by-frame.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add Reduced-Motion Support</summary>

Write the CSS media query disabling View Transition animations when `prefers-reduced-motion: reduce` is active.

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none !important;
  }
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Feature-Safe Imperative Wrapper</summary>

Implement a `runViewTransition(fn)` helper that falls back cleanly when `document.startViewTransition` is missing.

```ts
import { flushSync } from "react-dom";

export function runViewTransition(update: () => void) {
  if (typeof document === "undefined" || !document.startViewTransition) {
    update();
    return;
  }
  document.startViewTransition(() => flushSync(update));
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Shared-Element Morph with `<ViewTransition>`</summary>

Use React 19.3 `<ViewTransition>` inside `startTransition` to morph a card into a detail header.

```tsx
import { ViewTransition, useState, useTransition } from "react";

export function CardMorph({ id, title }: { id: string; title: string }) {
  const [expanded, setExpanded] = useState(false);
  const [, startTransition] = useTransition();

  return (
    <button onClick={() => startTransition(() => setExpanded((e) => !e))}>
      <ViewTransition name={`card-${id}`}>
        <div>{expanded ? `Expanded: ${title}` : title}</div>
      </ViewTransition>
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Unique Transition Names in a Dynamic List</summary>

Ensure a sortable list assigns unique `viewTransitionName` styles per item ID.

```tsx
export function TagChips({ tags }: { tags: readonly { id: string; label: string }[] }) {
  return (
    <div>
      {tags.map((t) => (
        <span key={t.id} style={{ viewTransitionName: `tag-${t.id}` }}>
          {t.label}
        </span>
      ))}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Custom Directional Slide Class Cleanup</summary>

Apply a `slide-forward` class on `document.documentElement` and remove it in `transition.finished.finally(...)`.

```ts
import { flushSync } from "react-dom";

export function slideForward(update: () => void) {
  if (!document.startViewTransition) {
    update();
    return;
  }
  document.documentElement.classList.add("slide-forward");
  const transition = document.startViewTransition(() => flushSync(update));
  transition.finished.finally(() => {
    document.documentElement.classList.remove("slide-forward");
  });
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Test Fallback Behavior in Vitest (`jsdom`)</summary>

Verify `runViewTransition` executes the state updater in environments without `document.startViewTransition`.

```ts
import { describe, expect, it, vi } from "vitest";
import { runViewTransition } from "./runViewTransition";

describe("runViewTransition", () => {
  it("falls back to direct execution when unsupported", () => {
    const fn = vi.fn();
    runViewTransition(fn);
    expect(fn).toHaveBeenCalledTimes(1);
  });
});
```

</details>

---

**Navigation:** [← Previous: 07 — Server Components and SSR](./07-server-components-and-ssr.md) | [Module Index](./README.md) | Next: —
