# `matchMedia` and User Preference Hooks

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (React 18+ `useSyncExternalStore`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; `useSyncExternalStore` handles SSR fallback and prevents tearing. React Compiler 1.0 memoizes derived theme/motion objects automatically.

---

## 1. Concept Overview

Users configure operating-system and browser preferences such as **dark mode** (`prefers-color-scheme: dark`), **reduced motion** (`prefers-reduced-motion: reduce`), **high contrast** (`prefers-contrast: more`), and responsive **viewport breakpoints** (`(min-width: 768px)`).

In plain words: **`window.matchMedia(query)`** is the browser's JavaScript interface for CSS media queries. It returns a `MediaQueryList` object with a boolean `.matches` property and emits a `'change'` event whenever the user's OS setting or window size crosses that media query.

```mermaid
flowchart LR
    OS["OS / Browser Media Query"] -->|"change event"| MQL["window.matchMedia(query)"]
    MQL -->|"useSyncExternalStore"| HOOK["shared/dom-hooks/useMediaQuery"]
    HOOK --> PREF["usePrefersDarkMode / usePrefersReducedMotion"]
    PREF -->|"props or neutral hook"| UI["ui/ Pure Component"]
```

Because `matchMedia` is a synchronous, readable external store with a `'change'` event, it is a **textbook fit for `useSyncExternalStore`**.

---

## 2. Key Mechanics & Architecture

### Modern `addEventListener('change', ...)` vs Legacy `addListener`

Modern browsers (2020+) use `mql.addEventListener('change', callback)` and `mql.removeEventListener('change', callback)`. Only very old Safari (<14) required `addListener`. In our 2026 baseline, `addEventListener('change', ...)` is standard—and in Vitest `jsdom` mocks, supporting `addEventListener` keeps tests clean.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `getSnapshot` (`matchMedia(query).matches`) runs during **Render Phase**; `subscribe` attaches `'change'` listener during **Commit Phase**. |
| **Batching Semantics** | React 19 batches updates when OS preferences or viewport media queries flip. |
| **StrictMode Behavior** | Double subscribe/unsubscribe in dev verifies zero leaked `MediaQueryList` listeners. |
| **React Compiler Impact** | `subscribe` depends on `query`; memoizing `subscribe` per `query` (or using `useCallback(fn, [query])` as an explicit subscription-stability escape hatch) avoids re-attaching listeners on unrelated parent renders. |

---

## 3. Real-World Code Examples

### 3.1 SSR-Safe `useMediaQuery` (`shared/dom-hooks/useMediaQuery.ts`)

```ts
// src/shared/dom-hooks/useMediaQuery.ts
import { useCallback, useSyncExternalStore } from 'react';

export function useMediaQuery(query: string, serverFallback = false): boolean {
  const subscribe = useCallback(
    (onStoreChange: () => void) => {
      if (typeof window === 'undefined' || typeof window.matchMedia !== 'function') {
        return () => {};
      }
      const mql = window.matchMedia(query);
      mql.addEventListener('change', onStoreChange);
      return () => mql.removeEventListener('change', onStoreChange);
    },
    [query],
  );

  const getSnapshot = () => {
    if (typeof window === 'undefined' || typeof window.matchMedia !== 'function') {
      return serverFallback;
    }
    return window.matchMedia(query).matches;
  };

  return useSyncExternalStore(subscribe, getSnapshot, () => serverFallback);
}
```

### 3.2 Semantic Preference Hooks (`usePrefersDarkMode` & `usePrefersReducedMotion`)

```ts
// src/shared/dom-hooks/useUserPreferences.ts
import { useMediaQuery } from './useMediaQuery';

export function usePrefersDarkMode(serverFallback = false): boolean {
  return useMediaQuery('(prefers-color-scheme: dark)', serverFallback);
}

export function usePrefersReducedMotion(serverFallback = false): boolean {
  return useMediaQuery('(prefers-reduced-motion: reduce)', serverFallback);
}
```

### 3.3 Pure `ui/` Component Adapting Motion & Theme via Props

```tsx
// src/features/hero/ui/AnimatedHeroCard.tsx
import { motion } from 'motion/react';

export interface AnimatedHeroCardProps {
  title: string;
  subtitle: string;
  reducedMotion: boolean;
  theme: 'light' | 'dark';
}

export function AnimatedHeroCard({
  title,
  subtitle,
  reducedMotion,
  theme,
}: AnimatedHeroCardProps) {
  return (
    <motion.section
      initial={reducedMotion ? false : { opacity: 0, y: 12 }}
      animate={{ opacity: 1, y: 0 }}
      transition={reducedMotion ? { duration: 0 } : { duration: 0.35 }}
      data-theme={theme}
      className={
        theme === 'dark'
          ? 'rounded-xl bg-slate-900 p-6 text-slate-100'
          : 'rounded-xl bg-white p-6 text-slate-900 shadow-sm'
      }
    >
      <h2 className="text-2xl font-bold">{title}</h2>
      <p className="mt-2 text-sm opacity-80">{subtitle}</p>
    </motion.section>
  );
}
```

### 3.4 Failure Mode & Fix: Hydration Mismatch on Dark Mode

If your server renders `theme="light"` (`serverFallback = false`) and a dark-mode user's browser immediately evaluates `getSnapshot()` as `true` during hydration, `useSyncExternalStore` handles this **gracefully without throwing a hydration error**: it renders the `getServerSnapshot` value during the hydration pass and immediately schedules a synchronous client update to `true`. To prevent even a single-frame light flash, inject a tiny blocking `<script>` in `index.html` setting `data-theme` on `<html>` and use CSS variables for colors.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Reading `window.matchMedia(...).matches` in `useState` initializer | Causes React hydration mismatch when SSR HTML differs from client OS preference. | Use `useSyncExternalStore` with an explicit `serverFallback`. |
| Using `matchMedia` for pure CSS color/layout styling | Adds JS render overhead for things CSS `@media (prefers-color-scheme: dark)` handles natively. | Use CSS `@media` for styling; use `useMediaQuery` only when JS/JSX logic needs the boolean (e.g., `motion/react` config, chart palettes). |
| Calling `useMediaQuery` with dynamic un-memoized `subscribe` | Re-attaches `MediaQueryList` listeners on every parent re-render. | Stabilize `subscribe` with `useCallback(..., [query])`. |
| Ignoring user's explicit in-app theme override | Always forcing OS `prefers-color-scheme` overrides user's manual toggle. | Combine OS preference + persisted user override in `model/` (`themeOverride ?? (osDark ? 'dark' : 'light')`). |
| Forgetting `reducedMotion` in `motion/react` animations | Violates WCAG 2.2 SC 2.3.3 for vestibular-sensitive users. | Pass `reducedMotion` from `usePrefersReducedMotion()` or wrap app in `<MotionConfig reducedMotion="user">`. |
| Calling `window.matchMedia` in `jsdom` tests without mocking | `jsdom` does not implement `window.matchMedia` (`undefined` by default). | Stub `window.matchMedia` cleanly in Vitest setup/test files. |

---

## 5. React Internals: Beneath the Abstraction

During SSR hydration, React calls `getServerSnapshot()` (the third argument to `useSyncExternalStore`) so the hydrated Virtual DOM matches the server HTML byte-for-byte. Immediately after hydration finishes, React calls `getSnapshot()` and, if it differs from `serverFallback`, schedules a `SyncLane` update before the user interacts. This guarantees zero hydration mismatch warnings.

---

## 6. Performance, Bundling & React Compiler

- **Zero bundle bloat**: ~25 lines of TypeScript, 0 KB third-party dependencies.
- **React Compiler 1.0**: Even with React Compiler enabled, keeping `useCallback` on `subscribe` inside `useMediaQuery` is a clean, explicit guarantee that `useSyncExternalStore` never sees a new `subscribe` reference when `query` hasn't changed.

---

## 7. Accessibility (a11y) & Usability

- **`prefers-reduced-motion: reduce`** (WCAG 2.2 SC 2.3.3): Disable parallax, auto-playing carousels, and large `y`-axis spring animations when `reducedMotion` is `true`.
- **`prefers-contrast: more`**: Expose `useMediaQuery('(prefers-contrast: more)')` when rendering custom SVG/canvas charts so stroke widths and colors can increase automatically.
- **User choice wins**: Always allow an in-app toggle ("System / Light / Dark") in `state/`/`model/` rather than locking users solely to OS settings.

---

## 8. Testing & Verification Patterns

### 8.1 Mocking `window.matchMedia` in Vitest / `jsdom`

```tsx
// src/shared/dom-hooks/__tests__/useMediaQuery.test.tsx
import { act, renderHook } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { usePrefersReducedMotion } from '../useUserPreferences';

function mockMatchMedia(initialMatches: boolean) {
  let matches = initialMatches;
  const listeners = new Set<() => void>();

  vi.stubGlobal(
    'matchMedia',
    vi.fn((query: string) => ({
      matches,
      media: query,
      addEventListener: (_: string, cb: () => void) => listeners.add(cb),
      removeEventListener: (_: string, cb: () => void) => listeners.delete(cb),
    })),
  );

  return {
    setMatches(next: boolean) {
      matches = next;
      listeners.forEach((cb) => cb());
    },
  };
}

afterEach(() => {
  vi.unstubAllGlobals();
});

describe('usePrefersReducedMotion', () => {
  it('reacts to OS reduced-motion preference changes', () => {
    const controller = mockMatchMedia(false);
    const { result } = renderHook(() => usePrefersReducedMotion());
    expect(result.current).toBe(false);

    act(() => controller.setMatches(true));
    expect(result.current).toBe(true);
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

Playwright supports emulating OS media features natively without mocks:
- `await page.emulateMedia({ colorScheme: 'dark', reducedMotion: 'reduce' });`
- Assert `<section data-theme="dark">` and verify animations complete immediately.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useState` + `useEffect` + legacy `mql.addListener` | Prone to SSR hydration warnings and tearing. |
| **React 18** | `useSyncExternalStore` + `mql.addEventListener('change', ...)` | Standardizes SSR fallback and concurrent consistency. |
| **React 19** | `useSyncExternalStore` + React Compiler 1.0 | Zero breaking changes; `<MotionConfig reducedMotion="user">` pairs seamlessly with React 19. |

---

## 10. Security & Hardening

- **Media query string safety**: Never pass untrusted user input directly into `window.matchMedia(userInput)`; use predefined constants or validated breakpoint tokens from `domain/`.
- **Fingerprinting awareness**: Avoid probing dozens of obscure media queries simultaneously for analytics/tracking.

---

## 11. Real-World Case Study

A financial charting app renders WebGL/SVG candlestick charts that normally animate smoothly and use a light palette. By composing `usePrefersDarkMode()` and `usePrefersReducedMotion()` in `model/useChartViewModel.ts` (combined with the user's manual theme toggle in Zustand `state/`), the chart switches to high-contrast dark colors and instant frame transitions—while `ui/CandlestickChart.tsx` receives plain `{ theme, animate }` props.

---

## 12. Interview Q&A

<details>
<summary>1. Why is `useSyncExternalStore` ideal for `window.matchMedia`?</summary>

`MediaQueryList` is a synchronous external store with `.matches` (`getSnapshot`) and `'change'` events (`subscribe`). `useSyncExternalStore` prevents concurrent tearing and handles SSR via `getServerSnapshot`.

</details>

<details>
<summary>2. Why does `jsdom` require mocking `window.matchMedia` in Vitest?</summary>

`jsdom` does not have a CSS layout or media-query engine, so `window.matchMedia` is `undefined` by default.

</details>

<details>
<summary>3. How does Playwright test `prefers-color-scheme` and `prefers-reduced-motion` without mocks?</summary>

Using `await page.emulateMedia({ colorScheme: 'dark', reducedMotion: 'reduce' })`, which configures real Chromium media features.

</details>

<details>
<summary>4. When should you use CSS `@media` instead of `useMediaQuery`?</summary>

Always prefer CSS `@media` for pure styling (colors, spacing, grid columns) because it applies before JS executes with zero re-renders. Use `useMediaQuery` when JS logic (e.g., `motion/react` config, virtualizer columns, chart options) needs the boolean.

</details>

<details>
<summary>5. How do you combine OS `prefers-color-scheme` with a user's manual theme toggle?</summary>

Store the user's explicit choice (`'system' | 'light' | 'dark'`) in `state/` (Zustand/`localStorage`) and resolve the effective theme in `model/` (`choice === 'system' ? (osDark ? 'dark' : 'light') : choice`).

</details>

<details>
<summary>6. Why is `addEventListener('change', ...)` preferred over `addListener(...)`?</summary>

`MediaQueryList.addListener` is deprecated in modern browsers; `addEventListener('change', ...)` is the standard DOM `EventTarget` API.

</details>

<details>
<summary>7. How does `useSyncExternalStore` prevent SSR hydration mismatches for `useMediaQuery`?</summary>

During hydration, React uses `getServerSnapshot` (`serverFallback`) to match server HTML, then immediately updates to `getSnapshot()` on the client if they differ.

</details>

<details>
<summary>8. How can you apply `prefers-reduced-motion` globally with `motion/react`?</summary>

Wrap the app in `<MotionConfig reducedMotion="user">` from `motion/react`, and use `usePrefersReducedMotion()` for custom non-Motion animations or timers.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create `usePrefersHighContrast`</summary>

Use `useMediaQuery` to detect `(prefers-contrast: more)`.

```ts
import { useMediaQuery } from './useMediaQuery';

export function usePrefersHighContrast(): boolean {
  return useMediaQuery('(prefers-contrast: more)', false);
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Build a pure `ui/` `MotionSafeBanner`</summary>

Render a banner that disables CSS transitions when `reducedMotion` is `true`.

```tsx
export function MotionSafeBanner({ message, reducedMotion }: { message: string; reducedMotion: boolean }) {
  return (
    <div className={reducedMotion ? 'p-3' : 'p-3 transition-transform duration-300 hover:scale-[1.01]'}>
      {message}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Resolve `'system' | 'light' | 'dark'` in `domain/`</summary>

Write a pure `domain/` function `resolveTheme(preference, osPrefersDark)` and test it with zero DOM.

```ts
export type ThemePreference = 'system' | 'light' | 'dark';
export type ResolvedTheme = 'light' | 'dark';

export function resolveTheme(preference: ThemePreference, osPrefersDark: boolean): ResolvedTheme {
  if (preference === 'system') return osPrefersDark ? 'dark' : 'light';
  return preference;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Build `useBreakpoint` with predefined tokens</summary>

Map safe breakpoint keys (`'sm' | 'md' | 'lg'`) to media query strings inside `shared/dom-hooks/`.

```ts
import { useMediaQuery } from './useMediaQuery';

const QUERIES = {
  sm: '(min-width: 640px)',
  md: '(min-width: 768px)',
  lg: '(min-width: 1024px)',
} as const;

export function useBreakpoint(bp: keyof typeof QUERIES): boolean {
  return useMediaQuery(QUERIES[bp], false);
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Playwright test toggling `emulateMedia`</summary>

Verify `<AnimatedHeroCard />` switches from `data-theme="light"` to `data-theme="dark"` dynamically when OS color scheme changes.

```ts
import { expect, test } from '@playwright/test';

test('updates theme when OS color scheme changes', async ({ page }) => {
  await page.emulateMedia({ colorScheme: 'light' });
  await page.goto('/hero');
  await expect(page.locator('section[data-theme]')).toHaveAttribute('data-theme', 'light');

  await page.emulateMedia({ colorScheme: 'dark' });
  await expect(page.locator('section[data-theme]')).toHaveAttribute('data-theme', 'dark');
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Avoid listener churn when observing multiple media queries</summary>

Create a module-level `Map<string, MediaQueryList>` cache so multiple components querying `(prefers-color-scheme: dark)` share one `MediaQueryList` lookup.

```ts
const mqlCache = new Map<string, MediaQueryList>();

export function getCachedMediaQueryList(query: string): MediaQueryList | null {
  if (typeof window === 'undefined' || typeof window.matchMedia !== 'function') return null;
  let mql = mqlCache.get(query);
  if (!mql) {
    mql = window.matchMedia(query);
    mqlCache.set(query, mql);
  }
  return mql;
}
```

</details>

---

**Navigation:** [← Previous: MutationObserver Use Cases](./04-mutation-observer-use-cases.md) | [Module Index](./README.md) | [Next: Page Visibility & Window Focus →](./06-page-visibility-and-window-focus.md)
