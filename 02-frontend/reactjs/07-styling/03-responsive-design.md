# Responsive Design

- **Topic**: `07-styling`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Tailwind CSS v4
- **Bundle / compiler notes**: CSS media queries, container queries (`@container`), and `clamp()` run natively in the browser with zero JS runtime; JS `matchMedia` hooks belong strictly in `shared/dom-hooks/` and `model/`.

---

## 1. Concept Overview

Responsive design ensures a React interface adapts gracefully across phones, tablets, laptops, ultrawide monitors, touch vs pointer inputs, and user zoom/font-size preferences.

In a layered React architecture:
- **Visual responsiveness** (layouts, grids, typography, container queries) lives purely in **`ui/`** / **`shared/ui/`** CSS or Tailwind classes.
- **Structural responsiveness** (when the component tree itself must swap, e.g., `<Sidebar />` vs `<MobileDrawer />`) uses a neutral `useMediaQuery` hook in **`shared/dom-hooks/`** consumed by **`model/`**—never calling `window.matchMedia` directly inside `ui/`.

```text
Visual Adaptation (90% of cases):  CSS Media Queries + @container + clamp()  ──► Pure ui/
Tree Adaptation (10% of cases):    shared/dom-hooks/useMediaQuery ──► model/ ──► ui/
```

### When to Use CSS vs JS Media Queries
- **Use CSS** (`min-width`, `@container`, `auto-fit`, `clamp()`) for all layout, spacing, and visibility changes.
- **Use JS (`useMediaQuery`)** only when mounting a different component tree avoids heavy hidden DOM or incompatible interaction models (e.g., desktop popover vs mobile bottom sheet).

---

## 2. Key Mechanics & Architecture

- **Viewport meta tag**: Keep `<meta name="viewport" content="width=device-width, initial-scale=1" />` in `index.html`. Never set `user-scalable=no` or `maximum-scale=1` (blocks zoom and fails WCAG).
- **Mobile-first (`min-width`)**: Write phone styles unprefixed; layer complexity upward with `min-width` queries in `rem`/`em` (`sm:` 40rem, `md:` 48rem, `lg:` 64rem, `xl:` 80rem).
- **Fluid before fixed**: Use `flex-wrap`, `grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr))`, `min(100% - 2rem, 70rem)`, and `clamp(1.5rem, 1rem + 2vw, 2.5rem)` before adding breakpoints.
- **Container queries (`@container`)**: Media queries measure the viewport; container queries measure the parent container. Use media queries for page shells and `@container` (`@sm:`, `@md:` in Tailwind v4) for reusable cards.
- **User-capability queries**: `@media (hover: hover) and (pointer: fine)` prevents sticky hover states on touch screens.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | CSS queries evaluate during browser style/layout; `useMediaQuery` subscribes via `useSyncExternalStore` in `shared/dom-hooks/`. |
| **Batching Semantics** | Viewport/container CSS changes repaint without React renders; `matchMedia` change events batch with React state updates. |
| **StrictMode Behavior** | `useSyncExternalStore`-based `useMediaQuery` handles StrictMode double-subscription cleanly with zero leaks. |
| **React Compiler Impact** | Static responsive utility classes in `ui/` are memoized; `model/` passes a primitive `isDesktop: boolean` to `ui/`. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Mobile-First Tailwind Layout & Fluid Grid
Unprefixed classes target phones; `sm:` and `lg:` enhance upward.

```tsx
// src/features/catalog/ui/ProductGrid.tsx
export interface ProductSummary {
  id: string;
  name: string;
}

export function ProductGrid({ items }: { items: ProductSummary[] }) {
  return (
    <section className="mx-auto w-full max-w-6xl px-4 py-6">
      <header className="mb-6 flex flex-col gap-3 md:flex-row md:items-center md:justify-between">
        <h1 className="text-2xl font-semibold md:text-3xl">Catalog</h1>
      </header>
      <ul className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
        {items.map((item) => (
          <li key={item.id} className="rounded-lg border p-4">
            {item.name}
          </li>
        ))}
      </ul>
    </section>
  );
}
```

Output:
```html
<ul class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">...</ul>
```

### Example 2: Realistic — Container Query Card (`@container`)
Built natively into Tailwind v4—this card adapts to its parent column width whether placed in a narrow sidebar or wide main area.

```tsx
// src/shared/ui/ProfileCard.tsx
export function ProfileCard({ name, role }: { name: string; role: string }) {
  return (
    <div className="@container rounded-xl border p-4">
      <div className="flex flex-col items-center gap-3 @sm:flex-row @sm:items-start">
        <div className="flex size-12 shrink-0 items-center justify-center rounded-full bg-blue-600 font-bold text-white">
          {name.charAt(0)}
        </div>
        <div className="text-center @sm:text-left">
          <p className="font-semibold">{name}</p>
          <p className="text-sm text-zinc-600">{role}</p>
        </div>
      </div>
    </div>
  );
}
```

### Example 3: Edge Case — Responsive Images & CLS Prevention
Always set `width` and `height` (or `aspect-ratio`) so images reserve layout space before decoding.

```tsx
export function HeroBanner() {
  return (
    <img
      src="/hero-800.webp"
      srcSet="/hero-400.webp 400w, /hero-800.webp 800w, /hero-1600.webp 1600w"
      sizes="(min-width: 64rem) 50vw, 100vw"
      width={800}
      height={450}
      alt="Team reviewing analytics dashboard"
      decoding="async"
      className="h-auto w-full rounded-xl object-cover"
    />
  );
}
```

### Example 4: Failure Mode & Fix — `window.matchMedia` Inside `ui/` & SSR Mismatch
Calling `window.matchMedia` inside a `ui/` component breaks layer rules and causes hydration mismatches in SSR. Put `useMediaQuery` in `shared/dom-hooks/` using `useSyncExternalStore` with a server snapshot!

```ts
// src/shared/dom-hooks/useMediaQuery.ts
import { useSyncExternalStore } from "react";

export function useMediaQuery(query: string, serverFallback = false): boolean {
  return useSyncExternalStore(
    (onStoreChange) => {
      const mql = window.matchMedia(query);
      mql.addEventListener("change", onStoreChange);
      return () => mql.removeEventListener("change", onStoreChange);
    },
    () => window.matchMedia(query).matches,
    () => serverFallback
  );
}
```

```tsx
// src/features/shell/model/useShellLayoutViewModel.ts
import { useMediaQuery } from "@/shared/dom-hooks/useMediaQuery";

export function useShellLayoutViewModel() {
  const isDesktop = useMediaQuery("(min-width: 64rem)");
  return { layoutMode: isDesktop ? ("sidebar" as const) : ("drawer" as const) };
}
```

### Example 5: Modern React 19 — `<Activity>` Preserving Mobile Drawer State
React 19.2+ `<Activity mode={...}>` keeps hidden navigation state alive without unmounting when switching responsive modes if needed, while pure CSS handles visual hiding.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Reading `sm:` in Tailwind as "small screens only"** | Tailwind is mobile-first; `sm:` means "40rem and up". | Put mobile styles unprefixed, then layer `sm:`, `md:`, `lg:`. |
| **Calling `window.matchMedia` inside `ui/`** | Violates `ui/` purity and breaks SSR hydration. | Wrap `useSyncExternalStore` in `shared/dom-hooks/useMediaQuery.ts` and call in `model/`. |
| **Blocking zoom with `user-scalable=no`** | Prevents low-vision users from zooming; fails WCAG 2.2. | Keep `width=device-width, initial-scale=1`. |
| **Using `100vh` for full-screen mobile layouts** | Address bar show/hide causes vertical clipping/jumping. | Use `100dvh` (`min-h-dvh` in Tailwind). |
| **Hiding heavy trees with `display: none` when behavior differs** | Both desktop and mobile trees stay mounted and run effects. | Conditionally render via `model/` `isDesktop` flag when trees differ. |
| **Sub-16px font size on mobile `<input>`** | iOS Safari auto-zooms the viewport on focus. | Keep input font sizes at `>= 1rem` (`text-base`). |

---

## 5. React Internals: Beneath the Abstraction

When `useMediaQuery` uses `useSyncExternalStore`:
1. During SSR or initial hydration, React calls `getServerSnapshot()` (`() => serverFallback`), guaranteeing zero hydration mismatch.
2. On mount, React subscribes to `MediaQueryList`'s `"change"` event and reads `getSnapshot()`.
3. When the viewport crosses the breakpoint, React schedules a synchronous re-render only for components consuming that `model/` hook.

---

## 6. Performance, Bundling & React Compiler

- **Zero JS for CSS layouts**: CSS media queries and `@container` rules never trigger React re-renders during window resizing.
- **Image payload savings**: `srcSet` + `sizes` prevent mobile devices from downloading desktop-sized hero images.
- **React Compiler 1.0**: Passing a primitive `layoutMode: "sidebar" | "drawer"` from `model/` to `ui/` allows optimal memoization.

---

## 7. Accessibility (a11y) & Usability

- **Touch targets**: Ensure interactive controls meet at least 24×24 CSS px (WCAG 2.2 minimum) and aim for **44×44 CSS px** on touch screens using padding.
- **200% zoom reflow**: Test at 200% browser zoom—content must reflow without horizontal scrolling or clipped controls.
- **Safe areas**: Use `padding-bottom: env(safe-area-inset-bottom)` with `viewport-fit=cover` for notched devices.

---

## 8. Testing & Verification Patterns

Test `useShellLayoutViewModel` by mocking `window.matchMedia` in Vitest, and test `ui/` components purely with props.

```tsx
// src/shared/ui/ProfileCard.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { ProfileCard } from "./ProfileCard";

describe("ProfileCard", () => {
  it("renders container query wrapper and user details", () => {
    const { container } = render(<ProfileCard name="Ada Lovelace" role="Architect" />);
    expect(container.firstChild).toHaveClass("@container");
    expect(screen.getByText("Ada Lovelace")).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useEffect` + `useState` for `matchMedia` listeners. | Prone to tearing and hydration mismatches. |
| **React 18** | Introduced `useSyncExternalStore` with `getServerSnapshot`. | Use `useSyncExternalStore` for `useMediaQuery`. |
| **React 19** | Pairs `useSyncExternalStore` hooks with Tailwind v4 native `@container` and `<Activity>`. | Prefer CSS `@container` over JS resize observers where possible. |

---

## 10. Security & Hardening

1. **No sensitive data hidden only via CSS**: Never render admin-only controls with `hidden lg:block` if unauthorized users shouldn't access them—omit them in `model/`/`domain/` authorization checks.
2. **Safe image URLs**: Validate dynamic `src`/`srcSet` URLs in `domain/` before passing to `ui/`.

---

## 11. Real-World Case Study

A SaaS project board replaced JS `ResizeObserver` hooks in 12 widget components with Tailwind v4 `@container` queries:
- Eliminated 12 `ResizeObserver` subscriptions and dozens of layout-driven React re-renders per second during sidebar resizing.
- Widgets became truly portable between the main canvas and narrow sidebars with zero JS changes.

---

## 12. Interview Q&A

<details>
<summary>1. What is mobile-first CSS, and how does Tailwind implement it?</summary>

Mobile-first means writing base styles for small screens (`min-width` queries) and adding complexity at larger widths. In Tailwind, unprefixed utilities apply at all widths, while `sm:`, `md:`, `lg:` apply at that breakpoint and above.
</details>

<details>
<summary>2. When should you use container queries (`@container`) instead of media queries?</summary>

Use media queries for page-level shell layout (header, sidebar, overall columns) and `@container` for reusable components whose layout depends on their parent container's width rather than the viewport.
</details>

<details>
<summary>3. Why should `useMediaQuery` use `useSyncExternalStore` instead of `useState` + `useEffect`?</summary>

`useSyncExternalStore` accepts a `getServerSnapshot` argument that prevents SSR hydration mismatches and avoids tearing in concurrent React renders.
</details>

<details>
<summary>4. How do you build a responsive card grid without any media queries?</summary>

Use CSS Grid with `grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr))`. The browser fits as many `16rem` columns as possible and wraps automatically.
</details>

<details>
<summary>5. Why does `clamp(1.5rem, 1rem + 2vw, 3rem)` include `1rem` instead of using `vw` alone?</summary>

A pure `vw` font size ignores browser zoom and user root font-size preferences. Combining `rem` with `vw` ensures text scales when users zoom or increase their default font size.
</details>

<details>
<summary>6. What causes sticky hover effects on mobile touch devices, and how do you fix them?</summary>

Touch browsers emulate `:hover` after a tap until the user taps elsewhere. Wrap hover-only visual lifts in `@media (hover: hover) and (pointer: fine)`.
</details>

<details>
<summary>7. Why should you avoid `display: none` to swap between a desktop sidebar and a mobile drawer?</summary>

Both trees remain mounted in memory, running effects and subscriptions. When the component trees differ significantly, derive `isDesktop` in `model/` and conditionally render only the active tree.
</details>

<details>
<summary>8. What attributes prevent Cumulative Layout Shift (CLS) on responsive images?</summary>

Explicit `width` and `height` attributes (or CSS `aspect-ratio`) combined with `srcSet` and `sizes` let the browser reserve the exact aspect-ratio box before the image downloads.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Mobile-First Navigation Bar</summary>

```tsx
export function NavLinks({ links }: { links: { href: string; label: string }[] }) {
  return (
    <nav className="flex flex-col gap-2 md:flex-row md:gap-6">
      {links.map((link) => (
        <a key={link.href} href={link.href} className="text-sm font-medium hover:underline">
          {link.label}
        </a>
      ))}
    </nav>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Fluid `clamp()` Heading & Readable Prose</summary>

```css
.article-title { font-size: clamp(1.5rem, 1.1rem + 2vw, 2.75rem); }
.article-body { max-width: 65ch; line-height: 1.6; }
```
</details>

<details>
<summary>Exercise 3 (Medium): Auto-Fitting Responsive Grid</summary>

```tsx
export function AutoGrid({ children }: { children: React.ReactNode }) {
  return (
    <div className="grid grid-cols-[repeat(auto-fit,minmax(min(16rem,100%),1fr))] gap-4">
      {children}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Container-Query Product Tile</summary>

```tsx
export function ProductTile({ title, price }: { title: string; price: string }) {
  return (
    <article className="@container rounded-lg border p-4">
      <div className="flex flex-col justify-between gap-2 @md:flex-row @md:items-center">
        <h3 className="font-semibold">{title}</h3>
        <span className="font-mono text-sm font-bold">{price}</span>
      </div>
    </article>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): SSR-Safe `useMediaQuery` Hook in `shared/dom-hooks/`</summary>

```ts
import { useSyncExternalStore } from "react";

export function useMediaQuery(query: string, serverFallback = false): boolean {
  return useSyncExternalStore(
    (notify) => {
      const mql = window.matchMedia(query);
      mql.addEventListener("change", notify);
      return () => mql.removeEventListener("change", notify);
    },
    () => window.matchMedia(query).matches,
    () => serverFallback
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Layered Shell Container (`model/` + `ui/`)</summary>

```tsx
// ui/ShellView.tsx
export function ShellView({ mode }: { mode: "sidebar" | "drawer" }) {
  return <div data-layout={mode}>{mode === "sidebar" ? "Desktop Sidebar" : "Mobile Drawer"}</div>;
}

// model/ShellContainer.tsx
import { useMediaQuery } from "@/shared/dom-hooks/useMediaQuery";
import { ShellView } from "../ui/ShellView";

export function ShellContainer() {
  const isDesktop = useMediaQuery("(min-width: 64rem)");
  return <ShellView mode={isDesktop ? "sidebar" : "drawer"} />;
}
```
</details>

---

**Navigation:** [← Previous: Tailwind CSS](./02-tailwindcss.md) | [Module Index](./README.md) | [Next: Theming and Dark Mode →](./04-theming-and-dark-mode.md)
