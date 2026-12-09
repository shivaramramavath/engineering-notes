# Accessibility Checklist (WCAG 2.2 AA)

- **Topic**: `08-accessibility`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, axe-core 4.14
- **Bundle / compiler notes**: Zero runtime cost; `eslint-plugin-jsx-a11y`, `axe-core`, and Playwright run strictly at build/test time (`devDependencies`).

---

## 1. Concept Overview

The **Web Content Accessibility Guidelines (WCAG) 2.2 Level AA** form the global engineering baseline behind legal mandates (ADA, Section 508, European Accessibility Act). Rather than treating accessibility as a pre-release audit, high-performing React teams embed it into design reviews, PR checklists, automated CI gates, and manual keyboard/screen-reader spot checks.

WCAG is structured around four principles—**POUR**:

```text
POUR Principles (Target: WCAG 2.2 Level AA)
├── Perceivable    ──▶ alt text, captions, 4.5:1 text contrast, 3:1 UI contrast, reflow at 320px
├── Operable       ──▶ keyboard access, :focus-visible, focus not obscured, 24x24px targets
├── Understandable ──▶ <html lang>, predictable navigation, error identification, no cognitive auth traps
└── Robust         ──▶ valid semantic HTML, ARIA name/role/state, live status regions
```

In our layered architecture:
- **`ui/`** satisfies semantic structure, contrast tokens, target sizes (`>= 24x24px`), `prefers-reduced-motion`, and ARIA attributes.
- **`model/`** handles route focus recovery, form error summaries, and live status triggers.
- **`domain/`** enforces pure validation messages and safe URL/content invariants.

---

## 2. Key Mechanics & Architecture

### WCAG 2.2 AA Key Additions for React Apps

| Criterion | Requirement | Practical React Implementation |
| :--- | :--- | :--- |
| **2.4.11 Focus Not Obscured** | Focused element must not be completely hidden by sticky headers/banners | `scroll-padding-top` on `html`; dismissible sticky banners |
| **2.5.7 Dragging Movements** | Any drag action must have a single-pointer non-dragging alternative | Render Move Up / Move Down buttons alongside drag handles |
| **2.5.8 Target Size (Minimum)** | Interactive targets must be ≥ 24×24 CSS px (or spaced ≥ 24px) | Enforce `min-h-6 min-w-6` (aim for `44x44px` on touch UIs) |
| **3.3.7 Redundant Entry** | Do not force users to re-enter previously provided info in a flow | Persist wizard step state in `state/` |
| **3.3.8 Accessible Authentication** | No cognitive function tests (e.g., blocking password paste) | Allow paste on `<input type="password">`; support passkeys/managers |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Static checks run in ESLint; DOM/ARIA rules run in Vitest; real CSS contrast & target sizes run in Playwright |
| **Batching Semantics** | Automated CI gates combine `eslint`, `vitest` (`axe-core`), and `@axe-core/playwright` |
| **StrictMode Behavior** | Double-render in dev surfaces duplicate IDs and unguarded focus effects early |
| **React Compiler Impact** | Auto-memoization preserves focus stability during parent re-renders |

---

## 3. Real-World Code Examples

### Example 1: Basic — Contrast & Target Size Compliant Button (`ui/`)

Normal text requires **4.5:1** contrast; large text (≥ 24px or ≥ 18.66px bold) and UI boundaries/focus rings require **3:1**; interactive targets require **≥ 24×24 CSS px**.

```tsx
// src/shared/ui/IconActionButtonView.tsx
export interface IconActionButtonViewProps {
  label: string;
  onClick: () => void;
}

export function IconActionButtonView({ label, onClick }: IconActionButtonViewProps) {
  return (
    <button
      type="button"
      aria-label={label}
      onClick={onClick}
      className="inline-flex min-h-11 min-w-11 items-center justify-center rounded border border-zinc-600 bg-white text-zinc-900 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
    >
      <span aria-hidden="true">✎</span>
    </button>
  );
}
```
```text
Output:
- Target size: 44x44 CSS px (exceeds 24x24px WCAG 2.2 SC 2.5.8)
- Contrast: zinc-900 on white > 15:1; border zinc-600 on white > 5.7:1
```

### Example 2: Realistic — The Production PR Accessibility Checklist

Use this checklist in pull request templates and design reviews:

- **Structure & Semantics**: Single `<h1>`, sequential headings, `<main>` + named `<nav>` landmarks, `<button type="button">` for actions, `<a href>` for navigation, `<html lang>` and unique `<title>`.
- **Keyboard & Focus**: All flows operable via `Tab`/`Enter`/`Space`/`Escape`/Arrows; skip link present; `:focus-visible` ring visible and not obscured by sticky headers; modals trap and restore focus.
- **Forms**: Visible `<label htmlFor={useId()}>` on every input; `type` and `autoComplete` set; `aria-invalid` + `aria-describedby` for errors; paste allowed on auth fields.
- **Visual & Motion**: 4.5:1 text contrast (light & dark themes); info never conveyed by color alone; 320px reflow without horizontal scroll; `prefers-reduced-motion` respected.
- **Dynamic & Screen Readers**: Pre-mounted `role="status"`/`aria-live="polite"` for updates; loading states have text equivalents; SPA route changes update `<title>` and focus `<h1>`.

### Example 3: Edge Case — Respecting `prefers-reduced-motion` in `shared/dom-hooks/`

Animations must disable or simplify when the user enables "Reduce motion" at the OS level (WCAG 2.3.3).

```ts
// src/shared/dom-hooks/usePrefersReducedMotion.ts
import { useSyncExternalStore } from 'react';

const QUERY = '(prefers-reduced-motion: reduce)';

function subscribe(callback: () => void) {
  const mq = window.matchMedia(QUERY);
  mq.addEventListener('change', callback);
  return () => mq.removeEventListener('change', callback);
}

function getSnapshot() {
  return window.matchMedia(QUERY).matches;
}

function getServerSnapshot() {
  return false;
}

export function usePrefersReducedMotion(): boolean {
  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}
```
```text
Output:
- Returns true reactively when OS Reduce Motion is enabled, without hydration mismatch
```

### Example 4: Failure Mode & Fix — Blocking Password Paste (WCAG 2.2 SC 3.3.8)

```tsx
// ❌ BAD: Blocking paste breaks password managers and fails WCAG 2.2 Accessible Authentication
<input type="password" onPaste={(e) => e.preventDefault()} />

// ✅ GOOD: Allow paste and enable autoComplete for password managers
export function PasswordLoginFieldView({
  id,
  value,
  onChange,
}: {
  id: string;
  value: string;
  onChange: (val: string) => void;
}) {
  return (
    <div>
      <label htmlFor={id}>Password</label>
      <input
        id={id}
        type="password"
        autoComplete="current-password"
        value={value}
        onChange={(e) => onChange(e.target.value)}
      />
    </div>
  );
}
```
```text
Output:
- Password managers and copy/paste work seamlessly, satisfying WCAG 2.2 SC 3.3.8
```

### Example 5: Modern React 19 — Layered Tooling Pipeline (ESLint 10 + Vitest 5.1 + Playwright)

```js
// eslint.config.js (ESLint 10 flat config snippet)
import jsxA11y from 'eslint-plugin-jsx-a11y';

export default [
  jsxA11y.flatConfigs.recommended,
  {
    rules: {
      'jsx-a11y/no-autofocus': 'error',
      'jsx-a11y/anchor-is-valid': 'error',
    },
  },
];
```
```text
Output:
- Static violations (missing alt, div onClick, invalid aria-*) fail lint immediately in the IDE and CI
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Treating a clean `axe` scan as 100% accessible** | Automation catches ~40–50% of WCAG issues; misses focus order and copy clarity. | Pair `axe` with keyboard walkthroughs and screen reader spot checks. |
| **Checking contrast only in light mode** | Dark mode or disabled/placeholder states often fall below 4.5:1. | Audit contrast tokens across all themes in Playwright. |
| **Installing third-party "a11y overlay" widgets** | Overlays do not fix underlying DOM semantics and often conflict with screen readers. | Fix semantics and focus directly in `shared/ui/` components. |
| **Running `color-contrast` in jsdom Vitest** | jsdom has no layout/canvas engine (`HTMLCanvasElement.getContext` unimplemented). | Disable `color-contrast` in jsdom `axe.run()` and test contrast in Playwright. |
| **Fixing a11y bugs page-by-page** | Root cause usually lives in a shared button, input, or modal primitive. | Fix `shared/ui/` once so every feature inherits compliance. |
| **Putting `useMatchMedia` or `fetch` inside `ui/`** | Breaks layer boundaries. | Keep `usePrefersReducedMotion` in `shared/dom-hooks/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **`useSyncExternalStore` for Media Queries**: Subscribing to `window.matchMedia` via `useSyncExternalStore` guarantees tear-free reads during concurrent rendering and safe SSR fallback via `getServerSnapshot`.
2. **Design System Leverage**: Fixing one `<TextFieldView>` or `<Button>` in `shared/ui/` updates hundreds of fiber subtrees across the app simultaneously.

---

## 6. Performance, Bundling & React Compiler

- **Zero Production Overhead**: `eslint-plugin-jsx-a11y`, `axe-core`, and Playwright are `devDependencies` and add 0 bytes to the Vite 8 production bundle.
- **CSS-First Reduced Motion**: Prefer `@media (prefers-reduced-motion: reduce)` in CSS where possible; use `usePrefersReducedMotion()` when JS/Motion animations (`motion/react`) need conditional props.

---

## 7. Accessibility (a11y) & Usability

- **Reflow & Zoom (WCAG 2.2 SC 1.4.4 / 1.4.10)**: Test at **200% text zoom** and **320 CSS px viewport width** (400% zoom on 1280px) to ensure zero horizontal scrolling or clipped text.
- **Accessibility Statement**: Publish an accessibility statement with known limitations and a user feedback channel.

---

## 8. Testing & Verification Patterns

Layer your checks across the Accessibility Testing Pyramid:
1. **Static (`eslint-plugin-jsx-a11y`)**: Catches AST-level issues while coding.
2. **Unit (`vitest` + `axe-core` 4.14)**: Fast DOM & ARIA verification (disable `color-contrast` in jsdom).
3. **E2E (`@axe-core/playwright`)**: Real Chromium/WebKit contrast, target sizes, and keyboard flows.
4. **Manual**: Keyboard-only pass + NVDA/VoiceOver spot check.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | WCAG 2.1 AA baseline; legacy `.eslintrc` configs. | Upgrade to flat ESLint 10 config. |
| **React 18** | `useSyncExternalStore` + `useId()` standardized accessible hooks. | Replace manual `matchMedia` `useEffect` state with `useSyncExternalStore`. |
| **React 19** | WCAG 2.2 AA baseline; native `<title>`, `inert`, and `ref` prop simplify compliance. | Audit modals/forms against WCAG 2.2 SC 2.4.11, 2.5.7, 2.5.8, 3.3.8. |

---

## 10. Security & Hardening

- **Accessible Auth vs. CAPTCHAs**: Visual/audio CAPTCHAs fail WCAG 2.2 SC 3.3.8 unless an accessible alternative (passkeys, WebAuthn, email magic links) is provided.
- **No `user-scalable=no`**: Never lock pinch-to-zoom in `<meta name="viewport">`—low-vision users rely on zoom.

---

## 11. Real-World Case Study

**Enterprise Design System Audit**: A fintech portal had 120+ `axe-core` violations across 40 pages. Rather than patching 40 feature routes, the team fixed 4 primitives in `shared/ui/` (`Button`, `TextField`, `Modal`, `Select`) and added `eslint-plugin-jsx-a11y` + `@axe-core/playwright` to CI, eliminating 92% of violations in one sprint.

---

## 12. Interview Q&A

<details>
<summary>1. What does POUR stand for in WCAG 2.2?</summary>

Perceivable, Operable, Understandable, and Robust—the four foundational principles organizing all WCAG success criteria.
</details>

<details>
<summary>2. What is the difference between WCAG Level A, AA, and AAA?</summary>

Level A is the bare minimum, Level AA is the standard target required by most accessibility laws and contracts, and Level AAA is the highest tier (often not achievable for all content types).
</details>

<details>
<summary>3. Name three new criteria introduced in WCAG 2.2 Level AA.</summary>

Focus Not Obscured (Minimum) (2.4.11), Dragging Movements (2.5.7), Target Size (Minimum 24×24 CSS px) (2.5.8), and Accessible Authentication (3.3.8).
</details>

<details>
<summary>4. What are the WCAG 2.2 AA minimum color contrast ratios?</summary>

4.5:1 for normal text, 3:1 for large text (≥ 24px or ≥ 18.66px bold), and 3:1 for UI components, borders, icons, and focus indicators.
</details>

<details>
<summary>5. Why can't automated tools like axe-core replace manual testing?</summary>

Automated scans detect roughly 40–50% of issues (missing labels, contrast, invalid ARIA). They cannot judge whether `alt` text is meaningful, whether Tab order makes logical sense, or whether screen reader announcements are clear.
</details>

<details>
<summary>6. Why do third-party "accessibility overlay" widgets fail compliance?</summary>

Overlays inject scripts on top of broken DOM instead of fixing semantic HTML, keyboard traps, or form associations, and frequently interfere with assistive technology.
</details>

<details>
<summary>7. How does WCAG 2.2 SC 2.5.8 (Target Size) apply to icon buttons?</summary>

Interactive targets must be at least 24×24 CSS pixels (or have enough spacing so a 24px circle around the target doesn't overlap another target). Aiming for 44×44px on touch UIs satisfies both WCAG 2.2 AA and mobile ergonomics.
</details>

<details>
<summary>8. Why should you never block paste on password inputs?</summary>

Blocking paste prevents password manager usage and forces users to transcribe complex strings from memory, violating WCAG 2.2 SC 3.3.8 (Accessible Authentication).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Minimum Target Size Button</summary>

**Specification**: Create a compact close button in `ui/` that meets the 24×24 CSS px minimum target size even when its icon is 16×16px.

```tsx
export function CompactCloseButtonView({ onClose }: { onClose: () => void }) {
  return (
    <button
      type="button"
      aria-label="Close notification"
      onClick={onClose}
      className="inline-flex min-h-6 min-w-6 items-center justify-center p-1"
    >
      <span aria-hidden="true">×</span>
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Color-Independent Status Badge</summary>

**Specification**: Render an invoice status badge that uses both color and an explicit text/icon indicator (never color alone).

```tsx
export function StatusBadgeView({ status }: { status: 'paid' | 'overdue' }) {
  const isOverdue = status === 'overdue';
  return (
    <span className={isOverdue ? 'text-red-700 font-semibold' : 'text-emerald-700 font-semibold'}>
      <span aria-hidden="true">{isOverdue ? '⚠ ' : '✓ '}</span>
      {isOverdue ? 'Overdue' : 'Paid'}
    </span>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Motion-Safe Animated Banner</summary>

**Specification**: Use `usePrefersReducedMotion()` from `shared/dom-hooks/` to disable slide animations when reduced motion is preferred.

```tsx
import { usePrefersReducedMotion } from '../../../shared/dom-hooks/usePrefersReducedMotion';

export function PromoBannerView({ message }: { message: string }) {
  const reducedMotion = usePrefersReducedMotion();
  return (
    <div className={reducedMotion ? 'p-3 border' : 'p-3 border transition-transform duration-300'}>
      {message}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Accessible Login Form (No Cognitive Traps)</summary>

**Specification**: Build a login form view with `<label>`, `autoComplete`, and paste-friendly password input.

```tsx
import { useId } from 'react';

export function LoginFormView({ onSubmit }: { onSubmit: (email: string, pw: string) => void }) {
  const emailId = useId();
  const pwId = useId();

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        const fd = new FormData(e.currentTarget);
        onSubmit(String(fd.get('email') ?? ''), String(fd.get('password') ?? ''));
      }}
    >
      <label htmlFor={emailId}>Email</label>
      <input id={emailId} name="email" type="email" autoComplete="username" required />
      <label htmlFor={pwId}>Password</label>
      <input id={pwId} name="password" type="password" autoComplete="current-password" required />
      <button type="submit">Sign in</button>
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Error Summary Banner with Focus Target</summary>

**Specification**: On failed submit, focus an error summary region listing field errors with anchor links to each field.

```tsx
import { useEffect, useRef } from 'react';

export interface FieldErrorItem {
  fieldId: string;
  message: string;
}

export function ErrorSummaryView({ errors }: { errors: readonly FieldErrorItem[] }) {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (errors.length > 0) ref.current?.focus();
  }, [errors]);

  if (errors.length === 0) return null;

  return (
    <div ref={ref} tabIndex={-1} role="alert" aria-labelledby="err-summary-title">
      <h2 id="err-summary-title">Please fix {errors.length} errors</h2>
      <ul>
        {errors.map((err) => (
          <li key={err.fieldId}>
            <a href={`#${err.fieldId}`}>{err.message}</a>
          </li>
        ))}
      </ul>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Vitest + `axe-core` 4.14 Reusable Audit Helper</summary>

**Specification**: Write a test helper that runs `axe.run(container)` with `color-contrast` disabled in jsdom and asserts zero violations.

```ts
import axe from 'axe-core';
import { expect } from 'vitest';

export async function expectNoA11yViolations(container: HTMLElement) {
  const results = await axe.run(container, {
    rules: { 'color-contrast': { enabled: false } },
  });
  expect(results.violations).toEqual([]);
}
```
</details>

---

**Navigation:** [← Previous: Screen Readers](./03-screen-readers.md) | [Module Index](./README.md) | [Next: Accessible Primitives (Radix & React Aria) →](./05-accessible-radix-and-react-aria.md)
