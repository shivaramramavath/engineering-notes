# Theming and Dark Mode

- **Topic**: `07-styling`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Tailwind CSS v4
- **Bundle / compiler notes**: Semantic CSS custom properties + `@theme inline` switch themes in a single style recalculation without React tree re-renders; theme state and DOM sync live strictly in `state/` + `model/`, never in `ui/`.

---

## 1. Concept Overview

A **theme** is a set of design decisions—colors, typography, radii, elevation—expressed as **semantic design tokens** (`--background`, `--foreground`, `--primary`) rather than raw color values (`#ffffff`). Components reference semantic tokens; themes swap token values.

In a layered React architecture:
- **`domain/`**: Pure types (`ThemePreference = "light" | "dark" | "system"`, `ResolvedTheme = "light" | "dark"`) and pure `resolveTheme(preference, systemTheme)` function.
- **`state/`**: Client theme store (Zustand or Context) + `Storage` interface for persisting `preference`.
- **`model/`**: `useThemeViewModel()` subscribes to `prefers-color-scheme`, derives `resolved`, and syncs `document.documentElement.dataset.theme` + `colorScheme`.
- **`ui/`**: Pure `<ThemeToggle preference={...} onSelect={...} />`—zero `localStorage`, zero `matchMedia`, zero `useEffect`.

```text
index.html (<head> script) ──► Sets data-theme before first paint (Zero FOUC)
                                     │
state/ (preference) + matchMedia ────▼──► model/ (derives resolved, syncs <html>) ──► ui/ (ThemeToggle props)
```

### When to Use
- Any application supporting Light / Dark / System modes, white-label brand themes (`data-brand="acme"`), or high-contrast accessibility modes.

---

## 2. Key Mechanics & Architecture

### Two-Layer Token Model
1. **Primitive tokens** (raw palette): `--gray-50`, `--blue-600` (never referenced directly in `ui/`).
2. **Semantic tokens** (role-based): `--background`, `--foreground`, `--border`, `--primary`.

### FOUC Prevention (`index.html`)
If theme logic waits for React to mount, dark-mode users see a white flash on load. Run a tiny synchronous inline script inside `<head>` *before* the stylesheet and app bundle:

```html
<script>
  (function () {
    try {
      var pref = localStorage.getItem("theme") || "system";
      var dark = pref === "dark" ||
        (pref === "system" && window.matchMedia("(prefers-color-scheme: dark)").matches);
      var resolved = dark ? "dark" : "light";
      document.documentElement.dataset.theme = resolved;
      document.documentElement.style.colorScheme = resolved;
    } catch (e) {}
  })();
</script>
```

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `<head>` script runs before first paint; `model/` `useEffect` syncs subsequent OS/user changes to `<html>`. |
| **Batching Semantics** | CSS variable changes on `:root` trigger a single browser style recalculation—no React re-renders needed for styled `ui/`. |
| **StrictMode Behavior** | `model/` `matchMedia` listener cleanup removes listeners cleanly on StrictMode unmount/remount. |
| **React Compiler Impact** | `ui/` components using semantic CSS/Tailwind classes (`bg-background`) have zero dynamic theme props to invalidate memoization. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Semantic CSS Tokens + Tailwind v4 `@theme inline`
```css
/* src/index.css */
@import "tailwindcss";
@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));

:root {
  color-scheme: light;
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.55 0.22 260);
  --border: oklch(0.92 0 0);
}

:root[data-theme="dark"] {
  color-scheme: dark;
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  --primary: oklch(0.68 0.19 260);
  --border: oklch(1 0 0 / 12%);
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-border: var(--border);
}
```

### Example 2: Realistic — Layered Theme Architecture (`domain/` + `state/` + `model/` + `ui/`)
```ts
// src/features/theme/domain/theme.ts (pure TS, zero React/DOM)
export type ThemePreference = "light" | "dark" | "system";
export type ResolvedTheme = "light" | "dark";

export function resolveTheme(pref: ThemePreference, system: ResolvedTheme): ResolvedTheme {
  return pref === "system" ? system : pref;
}

export function parseThemePreference(raw: string | null): ThemePreference {
  return raw === "light" || raw === "dark" || raw === "system" ? raw : "system";
}
```

```ts
// src/features/theme/state/themeStore.ts (Zustand v5 store)
import { create } from "zustand";
import { parseThemePreference, type ThemePreference } from "../domain/theme";

export interface ThemeStorage {
  get(key: string): string | null;
  set(key: string, value: string): void;
}

const STORAGE_KEY = "theme";

export function createThemeStore(storage: ThemeStorage) {
  return create<{ preference: ThemePreference; setPreference: (p: ThemePreference) => void }>(
    (set) => ({
      preference: parseThemePreference(storage.get(STORAGE_KEY)),
      setPreference: (p) => {
        storage.set(STORAGE_KEY, p);
        set({ preference: p });
      },
    })
  );
}
```

```ts
// src/features/theme/model/useThemeViewModel.ts
import { useEffect, useSyncExternalStore } from "react";
import { resolveTheme, type ResolvedTheme, type ThemePreference } from "../domain/theme";

const subscribeSystem = (cb: () => void) => {
  const mql = window.matchMedia("(prefers-color-scheme: dark)");
  mql.addEventListener("change", cb);
  return () => mql.removeEventListener("change", cb);
};
const getSystemSnapshot = (): ResolvedTheme =>
  window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";

export function useThemeViewModel(
  useStore: () => { preference: ThemePreference; setPreference: (p: ThemePreference) => void }
) {
  const { preference, setPreference } = useStore();
  const system = useSyncExternalStore(subscribeSystem, getSystemSnapshot, () => "light");
  const resolved = resolveTheme(preference, system);

  useEffect(() => {
    document.documentElement.dataset.theme = resolved;
    document.documentElement.style.colorScheme = resolved;
  }, [resolved]);

  return { preference, resolved, setPreference };
}
```

```tsx
// src/features/theme/ui/ThemeToggle.tsx (pure presentational ui/)
import type { ThemePreference } from "../domain/theme";

export interface ThemeToggleProps {
  preference: ThemePreference;
  onSelect: (pref: ThemePreference) => void;
}

export function ThemeToggle({ preference, onSelect }: ThemeToggleProps) {
  return (
    <fieldset className="inline-flex gap-2 rounded-lg border border-border bg-background p-1 text-foreground">
      <legend className="sr-only">Theme</legend>
      {(["light", "dark", "system"] as const).map((option) => (
        <label key={option} className="cursor-pointer rounded px-2 py-1 text-xs font-medium has-checked:bg-primary has-checked:text-white">
          <input
            type="radio"
            name="theme"
            value={option}
            checked={preference === option}
            onChange={() => onSelect(option)}
            className="sr-only"
          />
          {option}
        </label>
      ))}
    </fieldset>
  );
}
```

Output:
```html
<fieldset class="inline-flex gap-2 rounded-lg border border-border bg-background p-1 text-foreground">
  <legend class="sr-only">Theme</legend>
  <!-- Selecting "dark" invokes onSelect("dark") -> updates store -> syncs data-theme="dark" on <html> -->
</fieldset>
```

### Example 3: Edge Case — Subtree & Multi-Brand Theming
Because custom properties cascade, `<section data-theme="dark">` themes a dark footer inside a light page with zero extra React code.

### Example 4: Failure Mode & Fix — Storing `resolved` Instead of `preference`
```ts
// ❌ BAD: storing "dark" loses the user's intent to follow OS "system" changes
localStorage.setItem("theme", resolved);

// ✅ GOOD: store preference ("light" | "dark" | "system") and derive resolved in domain/model
localStorage.setItem("theme", preference);
```

### Example 5: Modern React 19 — `<Context value={...}>` Without `.Provider`
When using React Context for theme injection in `model/`, React 19 allows `<ThemeContext value={value}>` directly without `.Provider`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Applying theme only inside `useEffect`** | First paint renders default light theme, causing white FOUC. | Inject a tiny synchronous `<head>` script before CSS/JS. |
| **Reading `localStorage` inside `ui/ThemeToggle.tsx`** | Violates `ui/` layer boundaries and crashes in private mode if unguarded. | Wrap `Storage` behind an interface in `state/` with `try/catch`. |
| **Naming tokens after colors (`--white`)** | In dark mode `--white` becomes dark, creating confusion. | Name tokens after semantic roles (`--background`, `--surface`). |
| **Forgetting `color-scheme: dark`** | Native `<select>`, scrollbars, and autofill stay bright white. | Set `color-scheme: light` / `dark` on `:root` and `:root[data-theme="dark"]`. |
| **Animating `* { transition: all 0.3s }`** | Causes jank and flashes during initial load and layout shifts. | Only transition `background-color` / `color` after mount if needed. |
| **Re-rendering the entire tree via `useTheme()`** | Components only needing colors don't need JS theme state. | Let CSS variables update styles automatically; only read `resolved` in JS for charts/canvas. |

---

## 5. React Internals: Beneath the Abstraction

Updating `document.documentElement.dataset.theme = resolved` mutates a single DOM attribute on `<html>`. Because all `ui/` components consume CSS custom properties (`var(--background)`), the browser's CSS engine recalculates computed styles in one pass—**zero React component re-renders** occur outside the `ThemeToggle` itself.

---

## 6. Performance, Bundling & React Compiler

- **Zero tree re-renders**: CSS variables decouple visual theme updates from React reconciliation.
- **Zustand v5**: `createThemeStore` uses `useSyncExternalStore` natively, avoiding extra provider wrappers.
- **React Compiler 1.0**: `ThemeToggle` receives primitive `preference` and a stable store action `onSelect`, keeping renders minimal.

---

## 7. Accessibility (a11y) & Usability

- **Contrast in both themes**: Avoid pure `#000` + `#fff` (causes halation); use dark grays/OKLCH neutrals and verify 4.5:1 contrast for muted and disabled text in both themes.
- **Semantic control**: A `<fieldset>` with radio inputs announces `"Theme, dark, radio button, checked"` cleanly to screen readers.
- **Forced colors**: Test `@media (forced-colors: active)` so borders remain visible in Windows High Contrast mode.

---

## 8. Testing & Verification Patterns

Test `domain/` resolution purely, `state/` with an in-memory `ThemeStorage` fake, and `ui/` with props only.

```tsx
// src/features/theme/ui/ThemeToggle.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect, vi } from "vitest";
import { resolveTheme } from "../domain/theme";
import { ThemeToggle } from "./ThemeToggle";

describe("Theme domain & UI", () => {
  it("resolves system preference from OS setting", () => {
    expect(resolveTheme("system", "dark")).toBe("dark");
    expect(resolveTheme("light", "dark")).toBe("light");
  });

  it("calls onSelect when user picks dark mode", async () => {
    const onSelect = vi.fn();
    render(<ThemeToggle preference="system" onSelect={onSelect} />);
    await userEvent.click(screen.getByLabelText("dark"));
    expect(onSelect).toHaveBeenCalledWith("dark");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Context-heavy theme objects (`ThemeProvider` passing hex colors). | Migrate JS theme objects to CSS custom properties. |
| **React 18** | `useSyncExternalStore` enables tear-free `matchMedia` subscriptions. | Replace `useEffect` + `useState` OS listeners with `useSyncExternalStore`. |
| **React 19** | `<Context value={...}>` shorthand + Tailwind v4 `@theme inline` + OKLCH. | Combine `<head>` script with `state/`/`model/` derivation. |

---

## 10. Security & Hardening

1. **CSP nonce/hash**: The inline `<head>` script requires a strict CSP `'nonce-...'` or SHA-256 hash when `script-src 'self'` is enforced.
2. **Validate stored values**: Always pass `localStorage.getItem("theme")` through `parseThemePreference()` so tampered storage values fall back safely to `"system"`.

---

## 11. Real-World Case Study

A multi-tenant B2B portal supported Light, Dark, and 12 customer brand themes. Moving from a React Context JS theme object (which triggered 800+ component re-renders on theme switch) to CSS custom properties + `data-theme`/`data-brand` attributes cut theme switch latency from 140ms to **< 4ms**.

---

## 12. Interview Q&A

<details>
<summary>1. Why does applying dark mode inside React's `useEffect` cause a white flash (FOUC)?</summary>

`useEffect` runs *after* the browser has already parsed HTML, loaded CSS, and painted the first frame. A tiny synchronous `<script>` in `<head>` sets `data-theme` on `<html>` before the first paint occurs.
</details>

<details>
<summary>2. Why separate `preference` (`light | dark | system`) from `resolved` (`light | dark`)?</summary>

Storing `preference` preserves the user's intent to track OS changes when `"system"` is selected, while `resolved` is derived at runtime from `preference` + `prefers-color-scheme`.
</details>

<details>
<summary>3. What does `color-scheme: dark` do?</summary>

It informs the browser that the page supports dark mode so native UI elements—scrollbars, `<select>` dropdowns, date pickers, and form autofill—render with dark surfaces automatically.
</details>

<details>
<summary>4. Why are semantic tokens (`--background`) better than palette tokens (`--white`) for theming?</summary>

Palette names describe a literal color, which becomes contradictory in dark mode. Semantic names describe the UI role, allowing the underlying value to change per theme without touching `ui/` components.
</details>

<details>
<summary>5. How do you configure Tailwind v4 `dark:` to follow `[data-theme="dark"]` instead of OS preference?</summary>

Add `@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));` in your main CSS file.
</details>

<details>
<summary>6. Why should `ui/` components avoid calling `useTheme()` just to style backgrounds?</summary>

If `ui/` uses CSS custom properties (`bg-background`), CSS updates the UI automatically with zero React re-renders. Only read `resolved` in `model/` when JS needs it (e.g., configuring a `<canvas>` chart).
</details>

<details>
<summary>7. How do you handle `localStorage` throwing in private browsing or restricted iframes?</summary>

Wrap storage reads and writes in `try/catch` inside the `Storage` adapter in `state/` (and in the `<head>` inline script), falling back to `"system"`.
</details>

<details>
<summary>8. How can you theme a specific section (e.g., a dark footer) on a light page?</summary>

Because CSS custom properties cascade, setting `data-theme="dark"` on that `<footer data-theme="dark">` element overrides semantic tokens for that subtree alone.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Semantic CSS Token Block</summary>

```css
:root { color-scheme: light; --surface: #ffffff; --ink: #111827; }
:root[data-theme="dark"] { color-scheme: dark; --surface: #0f172a; --ink: #f8fafc; }
```
</details>

<details>
<summary>Exercise 2 (Easy): Pure `resolveTheme` Domain Helper</summary>

```ts
export type Preference = "light" | "dark" | "system";
export type Resolved = "light" | "dark";
export const resolveTheme = (pref: Preference, os: Resolved): Resolved =>
  pref === "system" ? os : pref;
```
</details>

<details>
<summary>Exercise 3 (Medium): FOUC-Free `<head>` Script</summary>

```html
<script>
  (function () {
    try {
      var p = localStorage.getItem("theme") || "system";
      var d = p === "dark" || (p === "system" && matchMedia("(prefers-color-scheme: dark)").matches);
      document.documentElement.dataset.theme = d ? "dark" : "light";
      document.documentElement.style.colorScheme = d ? "dark" : "light";
    } catch (e) {}
  })();
</script>
```
</details>

<details>
<summary>Exercise 4 (Medium): Tailwind v4 `@theme inline` Mapping</summary>

```css
@import "tailwindcss";
@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));
@theme inline {
  --color-surface: var(--surface);
  --color-ink: var(--ink);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Safe `Storage` Adapter with In-Memory Fake</summary>

```ts
export interface ThemeStorage { get(k: string): string | null; set(k: string, v: string): void; }

export const browserStorage: ThemeStorage = {
  get: (k) => { try { return localStorage.getItem(k); } catch { return null; } },
  set: (k, v) => { try { localStorage.setItem(k, v); } catch {} },
};

export function createMemoryStorage(initial: Record<string, string> = {}): ThemeStorage {
  const map = new Map(Object.entries(initial));
  return { get: (k) => map.get(k) ?? null, set: (k, v) => { map.set(k, v); } };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Pure `ui/` Theme Select Component</summary>

```tsx
import type { Preference } from "./theme";

export function ThemeSelect({ value, onChange }: { value: Preference; onChange: (v: Preference) => void }) {
  return (
    <label className="flex items-center gap-2 text-sm">
      <span>Theme</span>
      <select
        value={value}
        onChange={(e) => onChange(e.target.value as Preference)}
        className="rounded border border-border bg-background px-2 py-1 text-foreground"
      >
        <option value="system">System</option>
        <option value="light">Light</option>
        <option value="dark">Dark</option>
      </select>
    </label>
  );
}
```
</details>

---

**Navigation:** [← Previous: Responsive Design](./03-responsive-design.md) | [Module Index](./README.md) | [Next: Styling Approaches Compared →](./05-styling-approaches-compared.md)
