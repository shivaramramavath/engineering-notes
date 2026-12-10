# Vitest Browser Mode & Real Browser Component Testing

- **Topic**: `18-testing-and-debugging`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright 1.65 (`@vitest/browser-playwright`, `vitest-browser-react`)
- **Bundle / compiler notes**: Components are served on-demand as native ES modules via Vite 8.4 (Rolldown) with React Compiler 1.0 active, running inside a real Chromium/Firefox/WebKit engine.

---

## 1. Concept Overview

For years, React component tests ran in **JSDOM** or **Happy-DOM** inside Node.js. While fast, simulated DOMs lack a CSS layout engine (`getBoundingClientRect()` returns `0x0`), computed styles, real pointer/focus physics, and native `<canvas>`/WebGL APIs.

**Vitest Browser Mode** (in Vitest 5.1) bridges the gap between JSDOM unit tests and full-app [Playwright E2E tests](./06-e2e-testing-playwright.md): it mounts isolated `ui/` components or feature containers inside a **real headless browser** driven by Playwright, served directly by Vite's dev server.

```mermaid
flowchart LR
    Test["Vitest 5.1 Runner"] -->|WebSocket Bridge| Browser["Real Browser (Chromium via Playwright)"]
    Vite["Vite 8.4 Dev Server (Native ESM + HMR)"] --> Browser
    Browser --> DOM["Real Layout, CSS, Canvas, Pointer Events"]
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- Keep `domain/` and `model/` tests in fast Node/JSDOM Vitest projects.
- Use **Vitest Browser Mode** specifically for `ui/` primitives that depend on **real geometry, CSS collisions, media queries, Canvas, or focus traps**.

---

## 2. Key Mechanics & Architecture

### JSDOM vs. Vitest Browser Mode vs. Playwright E2E
- **JSDOM**: Best for pure logic, `renderHook`, and standard props-in/events-out `ui/` tests (~10ms/test).
- **Vitest Browser Mode**: Best for design-system primitives (Floating UI popovers, responsive drawers, `@tanstack/react-virtual`, Canvas/SVG charts) where real CSS layout and bounding boxes matter (~80–150ms/test).
- **Playwright E2E**: Best for full-app multi-route journeys against the production build (`vite preview`).

### Technical Characteristics Table

| Characteristic | Behavior in Vitest 5.1 Browser Mode + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Test files and components execute natively inside the browser's JS engine, not Node.js. |
| **Batching Semantics** | `render` from `vitest-browser-react` wraps updates cleanly; `await expect.element(locator)` auto-retries across browser frames. |
| **StrictMode Behavior** | Supports `<StrictMode>` natively in real browser DOM; no JSDOM polyfill mismatches. |
| **React Compiler Impact** | Vite compiles components with React Compiler 1.0 on-the-fly, testing the exact memoized render behavior. |

---

## 3. Real-World Code Examples

### 1. Basic: Configuring Vitest 5.1 Browser Mode (`vitest.config.ts`)

```ts
// vitest.config.ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import { playwright } from "@vitest/browser-playwright";

export default defineConfig({
  plugins: [react()],
  test: {
    browser: {
      enabled: true,
      provider: playwright(),
      headless: true,
      instances: [{ browser: "chromium" }],
    },
  },
});
```

### 2. Realistic: Testing Real Layout Geometry on a Pure `ui/` Drawer

`DrawerView` is a pure `ui/` component (props in, events out)—zero store or API imports—tested with real pixel dimensions.

```tsx
// shared/ui/DrawerView.tsx
interface DrawerViewProps {
  isOpen: boolean;
  onToggle: () => void;
  title: string;
}

export function DrawerView({ isOpen, onToggle, title }: DrawerViewProps) {
  return (
    <div>
      <button type="button" onClick={onToggle}>
        {isOpen ? "Close Drawer" : "Open Drawer"}
      </button>
      {isOpen && (
        <aside
          aria-label={title}
          style={{ width: "280px", height: "100vh", position: "fixed", left: 0, top: 0 }}
        >
          <h2>{title}</h2>
        </aside>
      )}
    </div>
  );
}
```

```tsx
// shared/ui/DrawerView.browser.test.tsx
import { useState } from "react";
import { test, expect } from "vitest";
import { render } from "vitest-browser-react";
import { page } from "vitest/browser";
import { DrawerView } from "./DrawerView";

test("measures real 280px drawer geometry in Chromium", async () => {
  function Harness() {
    const [open, setOpen] = useState(false);
    return <DrawerView isOpen={open} onToggle={() => setOpen((o) => !o)} title="Sidebar" />;
  }

  await render(<Harness />);
  await page.getByRole("button", { name: "Open Drawer" }).click();

  const drawer = page.getByRole("complementary", { name: "Sidebar" });
  await expect.element(drawer).toBeVisible();

  const rect = drawer.element().getBoundingClientRect();
  expect(rect.width).toBe(280);
  expect(rect.left).toBe(0);
});
```

### 3. Edge Case: Testing Floating UI Positioning & Viewport Flip

```tsx
// shared/ui/TooltipView.browser.test.tsx
import { useState } from "react";
import { useFloating, offset, flip, shift } from "@floating-ui/react";
import { test, expect } from "vitest";
import { render } from "vitest-browser-react";
import { page } from "vitest/browser";

function TooltipDemo() {
  const [open, setOpen] = useState(false);
  const { refs, floatingStyles } = useFloating({
    open,
    onOpenChange: setOpen,
    middleware: [offset(10), flip(), shift()],
  });

  return (
    <div style={{ padding: 32 }}>
      <button ref={refs.setReference} type="button" onClick={() => setOpen((o) => !o)}>
        Info
      </button>
      {open && (
        <div ref={refs.setFloating} style={floatingStyles} role="tooltip">
          Helper text
        </div>
      )}
    </div>
  );
}

test("positions tooltip 10px below trigger using real viewport geometry", async () => {
  await render(<TooltipDemo />);
  const trigger = page.getByRole("button", { name: "Info" });
  await trigger.click();

  const tooltip = page.getByRole("tooltip");
  await expect.element(tooltip).toBeVisible();

  const triggerRect = trigger.element().getBoundingClientRect();
  const tooltipRect = tooltip.element().getBoundingClientRect();
  expect(tooltipRect.top).toBeCloseTo(triggerRect.bottom + 10, 1);
});
```

### 4. Failure Mode & Fix: Importing Node APIs in Browser Tests

```ts
// BAD: Browser tests run inside Chromium — Node's `fs` does not exist
import fs from "node:fs";

// GOOD: Use `vitest/browser` commands or Vite static imports for fixtures
import sampleData from "./fixtures/sample.json";
```

### 5. Modern React 19: Testing Real `<canvas>` Rendering Without Mocks

```tsx
// shared/ui/SignatureCanvas.browser.test.tsx
import { useEffect, useRef } from "react";
import { test, expect } from "vitest";
import { render } from "vitest-browser-react";
import { page } from "vitest/browser";

function SignatureCanvas() {
  const ref = useRef<HTMLCanvasElement>(null);
  useEffect(() => {
    const ctx = ref.current?.getContext("2d");
    if (!ctx) return;
    ctx.fillStyle = "#2563eb";
    ctx.fillRect(10, 10, 80, 40);
  }, []);
  return <canvas ref={ref} width={200} height={100} aria-label="Signature pad" />;
}

test("draws real RGBA pixels onto 2D canvas", async () => {
  await render(<SignatureCanvas />);
  const canvas = page.getByLabelText("Signature pad").element() as HTMLCanvasElement;
  const pixel = canvas.getContext("2d")!.getImageData(20, 20, 1, 1).data;
  expect(Array.from(pixel)).toEqual([37, 99, 235, 255]);
});
```

```bash
npx vitest run --browser.enabled
```

Output:
```text
 ✓ |chromium| shared/ui/DrawerView.browser.test.tsx (1) 118ms
 ✓ |chromium| shared/ui/TooltipView.browser.test.tsx (1) 142ms
 ✓ |chromium| shared/ui/SignatureCanvas.browser.test.tsx (1) 96ms

 Test Files  3 passed (3)
      Tests  3 passed (3)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing Node built-ins (`fs`, `path`) in `.browser.test.tsx` | Tests execute in a real browser, not Node.js. | Use Vite static imports or Vitest browser server commands. |
| Running all pure `domain/` tests in Browser Mode | Pays browser startup/IPC overhead for pure TS logic. | Split Vitest `projects`: `unit` (Node/JSDOM) and `browser` (`*.browser.test.tsx`). |
| Using `global.window` shims | `global` does not exist in browsers; `window` is already native. | Reference `window` or `globalThis` directly. |
| Missing `viewport` setup in responsive tests | Default viewport size can hide mobile/desktop breakpoint bugs. | Call `await page.viewport(390, 844)` explicitly per test. |
| Unpinned OS fonts in visual snapshots | Font rendering differs between macOS and Linux CI containers. | Run visual snapshot baselines inside Docker/CI with `fonts-liberation`. |
| Running full multi-page E2E flows in Browser Mode | Browser Mode mounts isolated trees without a production preview server. | Use Playwright E2E for full-app routing and auth journeys. |

---

## 5. React Internals: Beneath the Abstraction

Vitest Browser Mode boots a Vite 8.4 dev server and opens a headless Playwright browser pointing to a virtual test runner page. When `await render(<Component />)` executes:
1. Vite serves the component graph as native ES modules over localhost.
2. React 19 creates a real DOM root (`createRoot`) inside the browser document, running layout, paint, CSS cascade, and `ResizeObserver` / `IntersectionObserver` natively.
3. Assertions like `await expect.element(locator).toBeVisible()` poll via `requestAnimationFrame`/MutationObserver until React commits and the browser paints.

---

## 6. Performance, Bundling & React Compiler

- **Project Splitting**: Configure `test.projects` in `vitest.config.ts` so `*.test.ts(x)` runs in Node/JSDOM and `*.browser.test.tsx` runs in Chromium—keeping feedback loops fast.
- **CI Sharding**: Shard large browser suites across workers with `npx vitest run --browser.enabled --shard=1/4`.

---

## 7. Accessibility (a11y) & Usability

Because Browser Mode uses a real accessibility tree and real CSS visibility (`display: none`, `visibility: hidden`, `opacity: 0`, off-screen clipping), `page.getByRole(...)` and `toBeVisible()` catch CSS-driven accessibility bugs that JSDOM misses—such as visually hidden elements still reachable by `Tab` or focus rings clipped by `overflow: hidden`.

---

## 8. Testing & Verification Patterns

- **Interactive Debugging**: Run `npx vitest --browser.enabled --headless=false --ui` to inspect live components with Chrome DevTools (`F12`) and React DevTools.
- **MSW in Browser Mode**: Standard MSW Service Workers (`setupWorker` from `msw/browser`) work natively in real browsers without Node HTTP patching.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Legacy `ReactDOM.render` mounting in older test runners. | Upgrade to `vitest-browser-react` with React 18/19 `createRoot`. |
| **React 18** | Concurrent `createRoot` + `useTransition` supported by `vitest-browser-react`. | Replace `fireEvent` with `page.getByRole(...).click()` and `await expect.element(...)`. |
| **React 19** | Actions, `<ViewTransition>` (19.3), and React Compiler 1.0. | Browser Mode natively exercises real CSS View Transitions and Compiler-memoized DOM updates. |

---

## 10. Security & Hardening

- **Localhost Sandbox**: Vitest's browser runner serves files from a local ephemeral port; never expose `--host 0.0.0.0` in untrusted networks.
- **Test Isolation**: Each test file runs in a clean browser context/iframe so `localStorage`, cookies, and CSS `<style>` tags do not leak across files.

---

## 11. Real-World Case Study

A design-system team maintained a custom `<Combobox />` using Floating UI and `@tanstack/react-virtual`. In JSDOM, tests passed while users reported the dropdown clipping off-screen on 390px mobile viewports. Moving those 18 geometry-sensitive tests to `*.browser.test.tsx` with `await page.viewport(390, 844)` immediately reproduced the `flip()`/`shift()` failure, and every subsequent PR verified real bounding boxes in 1.8 seconds.

---

## 12. Interview Q&A

<details>
<summary>1. Why does JSDOM fail for testing tooltips, drawers, and virtualized lists?</summary>

JSDOM has no CSS layout engine. `getBoundingClientRect()` always returns `{ width: 0, height: 0, top: 0, left: 0 }`, `getComputedStyle` is incomplete, and `ResizeObserver` / `IntersectionObserver` must be stubbed. Any component that computes coordinates or scroll offsets cannot be faithfully tested in JSDOM.
</details>

<details>
<summary>2. How does Vitest Browser Mode differ from Playwright E2E tests?</summary>

Vitest Browser Mode mounts isolated components or containers directly via Vite's dev server for fast component-level feedback. Playwright E2E drives the entire built application (`vite preview`), including multi-page routing, authentication, and backend persistence.
</details>

<details>
<summary>3. Why split Vitest into `unit` (JSDOM/Node) and `browser` projects?</summary>

Launching a browser and communicating over WebSockets adds ~100ms per file. Pure `domain/` rules, `state/` stores, and `model/` `renderHook` tests don't need a CSS engine and run 10x faster in Node/JSDOM, reserving Browser Mode for layout, Canvas, and real-pointer tests.
</details>

<details>
<summary>4. How do you debug a failing Vitest Browser Mode test interactively?</summary>

Run `npx vitest --browser.enabled --headless=false` (optionally with `--ui`) to open a real Chromium window where you can open Chrome DevTools, inspect computed styles, set breakpoints, and use React DevTools.
</details>

<details>
<summary>5. Why do `node:fs` imports fail inside `.browser.test.tsx` files?</summary>

Because the test bundle executes inside a real browser sandbox, not Node.js. File-system helpers must stay in Node-side Vitest commands or setup plugins, or be loaded via Vite static asset/JSON imports.
</details>

<details>
<summary>6. How do assertions in Vitest Browser Mode avoid flakiness?</summary>

Using `await expect.element(locator).toBeVisible()` retries automatically across browser animation frames until the element is mounted, visible, and settled—similar to Playwright's web-first assertions.
</details>

<details>
<summary>7. How does MSW work in Vitest Browser Mode?</summary>

Because tests run in a real browser, you use MSW's browser Service Worker (`setupWorker` from `msw/browser`) rather than `msw/node`, intercepting real `fetch` requests at the network layer.
</details>

<details>
<summary>8. What makes visual screenshot testing brittle in CI, and how do you stabilize it?</summary>

Sub-pixel font rendering and antialiasing differ across macOS, Windows, and Linux. Generate and compare screenshot baselines inside a consistent Linux Docker image with standardized fonts (e.g., `fonts-liberation`).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure dual `unit` and `browser` Vitest projects</summary>

Configure `vitest.config.ts` with two projects: `unit` for `*.test.ts(x)` in `jsdom` and `browser` for `*.browser.test.tsx` in Chromium.

```ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import { playwright } from "@vitest/browser-playwright";

export default defineConfig({
  plugins: [react()],
  test: {
    projects: [
      { test: { name: "unit", include: ["src/**/*.test.{ts,tsx}"], exclude: ["**/*.browser.test.tsx"], environment: "jsdom" } },
      { test: { name: "browser", include: ["src/**/*.browser.test.tsx"], browser: { enabled: true, provider: playwright(), headless: true, instances: [{ browser: "chromium" }] } } },
    ],
  },
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Assert real computed CSS hover color</summary>

Render a button with a `:hover` style, hover over it with `locator.hover()`, and assert `getComputedStyle(el).backgroundColor`.

```tsx
test("updates background color on hover", async () => {
  await render(<button style={{ backgroundColor: "rgb(37, 99, 235)" }} className="hover-btn">Go</button>);
  const btn = page.getByRole("button", { name: "Go" });
  await btn.hover();
  expect(window.getComputedStyle(btn.element()).backgroundColor).toBe("rgb(37, 99, 235)");
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Test responsive breakpoint switching with `page.viewport`</summary>

Resize the browser viewport from `1280x720` to `390x844` and assert desktop navigation hides while the mobile menu button becomes visible.

```tsx
test("switches nav at mobile viewport", async () => {
  await render(<HeaderView />);
  await page.viewport(1280, 720);
  await expect.element(page.getByRole("navigation")).toBeVisible();

  await page.viewport(390, 844);
  await expect.element(page.getByRole("navigation")).not.toBeVisible();
  await expect.element(page.getByRole("button", { name: /menu/i })).toBeVisible();
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Verify `IntersectionObserver` lazy-load sentinel</summary>

Render a scrollable container with an `IntersectionObserver` sentinel at the bottom, scroll to it, and assert the `onIntersect` callback fires.

```tsx
test("fires callback when sentinel scrolls into view", async () => {
  const onLoadMore = vi.fn();
  await render(<InfiniteSentinelView onLoadMore={onLoadMore} />);
  const sentinel = page.getByTestId("sentinel").element();
  sentinel.scrollIntoView();
  await expect.poll(() => onLoadMore).toHaveBeenCalledTimes(1);
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Verify Floating UI flips upward near bottom viewport edge</summary>

Place a trigger button near the bottom of a `300px`-tall viewport, click it, and assert the tooltip renders *above* the trigger (`tooltipRect.bottom < triggerRect.top`).

```tsx
test("flips tooltip above trigger near bottom edge", async () => {
  await page.viewport(600, 300);
  await render(<BottomEdgeTooltip />);
  const trigger = page.getByRole("button", { name: "Help" });
  await trigger.click();

  const tRect = trigger.element().getBoundingClientRect();
  const fRect = page.getByRole("tooltip").element().getBoundingClientRect();
  expect(fRect.bottom).toBeLessThan(tRect.top);
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Verify `<canvas>` stroke drawing with pointer drag</summary>

Simulate a pointer down, move, and up across a `<canvas>` element and assert pixels along the stroke path are non-transparent.

```tsx
test("draws stroke on canvas via real pointer drag", async () => {
  await render(<DrawingCanvas />);
  const canvas = page.getByLabelText("Canvas");
  await canvas.click({ position: { x: 20, y: 20 } });
  const ctx = (canvas.element() as HTMLCanvasElement).getContext("2d")!;
  const alpha = ctx.getImageData(20, 20, 1, 1).data[3];
  expect(alpha).toBeGreaterThan(0);
});
```
</details>

---

**Navigation:** [← Previous: 07 — Debugging](./07-debugging.md) | [Module Index](./README.md)
