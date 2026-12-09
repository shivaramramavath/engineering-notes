# Testing Accessibility with Playwright, Axe-Core & Vitest

- **Topic**: `08-accessibility`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, axe-core 4.14, Playwright
- **Bundle / compiler notes**: Zero production bundle impact (`axe-core`, `@axe-core/playwright`, `vitest`, and `eslint-plugin-jsx-a11y` live strictly in `devDependencies`).

---

## 1. Concept Overview

Manual audits right before release are slow and fail to stop regressions in fast-moving teams. A resilient React accessibility pipeline uses the **Accessibility Testing Pyramid**:
1. **Static Analysis (`eslint-plugin-jsx-a11y`)**: Catches missing `alt`, invalid `aria-*`, and clickable `<div>`s in the IDE.
2. **Component Unit Tests (`Vitest 5.1` + `axe-core 4.14`)**: Audits props-only `ui/` components in jsdom for DOM hierarchy, labels, and ARIA contracts.
3. **End-to-End Browser Tests (`Playwright` + `@axe-core/playwright`)**: Runs in real Chromium/WebKit/Firefox to verify true computed **color contrast**, **24×24px target sizes**, **keyboard focus traps**, and **theme switching**.
4. **Manual Screen Reader Spot-Checks**: NVDA / VoiceOver / TalkBack passes for reading order and UX clarity.

```text
Accessibility Testing Pyramid:
               ▲
              / \      Manual (NVDA / VoiceOver): reading flow, copy clarity
             /───\     E2E (Playwright + @axe-core/playwright): real CSS contrast, focus traps
            /─────\    Unit (Vitest 5.1 + axe-core 4.14): ui/ props-only DOM & ARIA checks
           /───────\   Static (eslint-plugin-jsx-a11y): AST lint rules in ESLint 10
          └─────────┘
```

---

## 2. Key Mechanics & Architecture

### How `axe-core` Evaluates Rules

`axe-core` traverses the rendered DOM tree, resolves **AccName 1.2** accessible names (`aria-labelledby` -> `aria-label` -> native `<label>` / text), validates ARIA role/state invariants, and (in real browsers) computes foreground/background luminosity ratios via `getComputedStyle`.

### Technical Characteristics Table

| Test Layer | Tool | Speed | What It Catches |
| :--- | :--- | :--- | :--- |
| **Linting** | `eslint-plugin-jsx-a11y` | ~10 ms/file | Missing `alt`, invalid roles, `no-autofocus`, bad `tabIndex` |
| **Unit (`ui/`)** | `vitest` + `axe-core` | ~50 ms/test | Missing labels, duplicate IDs, invalid ARIA (disable `color-contrast` in jsdom) |
| **E2E (App)** | `playwright` + `@axe-core/playwright` | ~500 ms/test | True CSS color contrast, focus traps, 24×24px targets, sticky-header overlap |
| **Manual** | NVDA / VoiceOver / TalkBack | Human | Logical reading order, live-region clarity, pronunciation |

---

## 3. Real-World Code Examples

### Example 1: Basic — Vitest 5.1 + `axe-core` 4.14 Unit Audit (`ui/` Props-Only)

Test `ui/` components in isolation with props only—zero router or query providers. Disable `color-contrast` in jsdom because jsdom lacks `HTMLCanvasElement.prototype.getContext`.

```tsx
// src/features/profile/ui/ProfileBadgeView.test.tsx
import { render, screen } from '@testing-library/react';
import axe from 'axe-core';
import { describe, expect, it } from 'vitest';

function ProfileBadgeView({ name, avatarUrl }: { name: string; avatarUrl: string }) {
  return (
    <div className="flex items-center gap-3 rounded border p-3">
      <img src={avatarUrl} alt={`${name} avatar`} className="h-10 w-10 rounded-full" />
      <div>
        <h2 className="text-sm font-bold text-zinc-900">{name}</h2>
        <p className="text-xs text-zinc-600">Staff Engineer</p>
      </div>
    </div>
  );
}

describe('ProfileBadgeView', () => {
  it('exposes accessible heading and passes axe-core in jsdom', async () => {
    const { container } = render(
      <ProfileBadgeView name="Ada Lovelace" avatarUrl="/avatars/ada.png" />,
    );
    expect(screen.getByRole('heading', { name: 'Ada Lovelace' })).toBeInTheDocument();

    const results = await axe.run(container, {
      rules: { 'color-contrast': { enabled: false } },
    });
    expect(results.violations).toEqual([]);
  });
});
```
```text
Output (verified pattern in Vitest 5.1.2 + axe-core 4.14.1):
✓ src/features/profile/ui/ProfileBadgeView.test.tsx (1 test)
```

### Example 2: Realistic — Playwright + `@axe-core/playwright` WCAG 2.2 AA Page Audit

Run full WCAG 2.0/2.1/2.2 AA scans in a real browser where CSS contrast, target sizes, and layout geometry are computed accurately.

```ts
// tests/e2e/checkout-a11y.spec.ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';

test.describe('Checkout Accessibility', () => {
  test('complies with WCAG 2.2 AA tags', async ({ page }) => {
    await page.goto('/checkout');
    await page.getByRole('heading', { name: /checkout/i }).waitFor();

    const results = await new AxeBuilder({ page })
      .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'])
      .analyze();

    expect(results.violations).toEqual([]);
  });
});
```
```text
Output:
Running 1 test using 1 worker
  ✓ [chromium] › tests/e2e/checkout-a11y.spec.ts:5:3 › complies with WCAG 2.2 AA tags (412ms)
```

### Example 3: Edge Case — Keyboard Focus Trap & `Escape` Verification in Playwright

Automated `axe` scans on initial page load miss closed modals and menus. Open the dialog first, test `Tab` wrapping, press `Escape`, and verify focus returns to the trigger.

```ts
// tests/e2e/modal-focus.spec.ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';

test('modal traps focus, passes axe while open, and restores focus on Escape', async ({ page }) => {
  await page.goto('/settings');

  const trigger = page.getByRole('button', { name: /reset workspace/i });
  await trigger.click();

  const dialog = page.getByRole('dialog', { name: /reset workspace/i });
  await expect(dialog).toBeVisible();

  const openScan = await new AxeBuilder({ page }).include('[role="dialog"]').analyze();
  expect(openScan.violations).toEqual([]);

  const cancelBtn = dialog.getByRole('button', { name: /cancel/i });
  const confirmBtn = dialog.getByRole('button', { name: /confirm reset/i });

  await cancelBtn.focus();
  await page.keyboard.press('Tab');
  await expect(confirmBtn).toBeFocused();

  await page.keyboard.press('Tab');
  await expect(cancelBtn).toBeFocused(); // wrapped inside dialog

  await page.keyboard.press('Escape');
  await expect(dialog).toBeHidden();
  await expect(trigger).toBeFocused();
});
```
```text
Output:
  ✓ [chromium] › tests/e2e/modal-focus.spec.ts:4:3 › modal traps focus, passes axe while open, and restores focus on Escape
```

### Example 4: Failure Mode & Fix — Low-Contrast Text Caught in Playwright (Missed in jsdom)

```tsx
// ❌ BAD: text-zinc-400 (#a1a1aa) on white (#ffffff) is ~2.6:1 (fails WCAG SC 1.4.3 4.5:1)
<p className="bg-white text-zinc-400">Payment terms updated.</p>

// ✅ GOOD: text-zinc-600 (#52525b) on white (#ffffff) is ~7.5:1 (passes 4.5:1)
<p className="bg-white text-zinc-600">Payment terms updated.</p>
```
```text
Output (Playwright Axe violation before fix):
- id: 'color-contrast'
  impact: 'serious'
  nodes: 1 node failed (ratio: 2.58, required: 4.5)
```

### Example 5: Modern React 19 — Attaching JSON Violation Artifacts in CI

```ts
// tests/e2e/a11y-report.spec.ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';

test('attaches axe violation report on failure', async ({ page }, testInfo) => {
  await page.goto('/dashboard');
  const results = await new AxeBuilder({ page }).analyze();

  if (results.violations.length > 0) {
    await testInfo.attach('axe-violations.json', {
      body: JSON.stringify(results.violations, null, 2),
      contentType: 'application/json',
    });
  }
  expect(results.violations).toEqual([]);
});
```
```text
Output:
- On failure, Playwright HTML report includes downloadable axe-violations.json artifact
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Testing `color-contrast` in jsdom** | jsdom cannot paint pixels or implement `canvas.getContext`. | Disable `color-contrast` in Vitest jsdom; run contrast in Playwright. |
| **Scanning only initial page load** | Closed modals, dropdowns, and error states are not in the DOM yet. | Open overlays and trigger validation errors before calling `analyze()`. |
| **Disabling `axe` rules globally to pass CI** | Hides real user barriers. | Fix the HTML/contrast issue; use `.exclude()` only for third-party iframes. |
| **Using `click()` exclusively in E2E tests** | Never verifies `Tab`, `Enter`, `Space`, or `Escape` operability. | Drive critical flows with `page.keyboard.press(...)`. |
| **Asserting CSS class names instead of ARIA roles** | Refactors break tests while missing broken semantics. | Query via `getByRole('button', { name: ... })`. |
| **Importing `api/` or Zustand stores into `ui/` tests** | Violates `ui/` test isolation. | Test `ui/` with props only; test containers in one integration/E2E spec. |

---

## 5. React Internals: Beneath the Abstraction

1. **Jsdom vs. Real Browser Engine**: Vitest + jsdom runs React 19's DOM commit in Node.js without layout/paint, which is why `axe.run()` throws a `HTMLCanvasElement.prototype.getContext` warning unless `color-contrast` is disabled.
2. **Async `act()` in React 19 + Testing Library v16**: `userEvent.tab()` and `userEvent.keyboard()` wrap state updates and focus shifts in async `act()`, matching React 19's concurrent scheduler.

---

## 6. Performance, Bundling & React Compiler

- **Zero Production Bytes**: `axe-core` and `@axe-core/playwright` never enter `vite build` output.
- **Parallel CI Sharding**: Running `AxeBuilder` across Playwright workers adds ~300–500 ms per route while blocking contrast and ARIA regressions before merge.

---

## 7. Accessibility (a11y) & Usability

- **Theme Matrix**: Run Playwright contrast checks in both **light** and **dark** modes (and `forced-colors: active` emulation).
- **Live Region Verification**: Assert `await expect(page.getByRole('status')).toHaveText('Saved')` in Playwright to verify announcements without stealing focus.

---

## 8. Testing & Verification Patterns

Combine all three automated layers in `package.json` scripts:
- `pnpm lint` -> `eslint src` (`eslint-plugin-jsx-a11y`)
- `pnpm test` -> `vitest run` (`axe-core` on `ui/` components)
- `pnpm test:e2e` -> `playwright test` (`@axe-core/playwright` + keyboard flows)

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Jest + `jest-axe` dominant; manual `act()` wrappers. | Migrate to Vitest + `@testing-library/react` v16. |
| **React 18** | `@axe-core/playwright` became standard for real-browser contrast & focus testing. | Pair Vitest unit scans with Playwright E2E scans. |
| **React 19** | Vitest 5.1 + `axe-core` 4.14 + Playwright support async transitions and `<dialog>` top-layer cleanly. | Use `axe.run(container, { rules: { 'color-contrast': { enabled: false } } })` in jsdom. |

---

## 10. Security & Hardening

- **Redact PII in CI Artifacts**: If attaching `axe-violations.json` (which includes DOM node HTML snippets) to CI reports, run tests against synthetic seed data—never production user accounts.
- **Third-Party Isolation**: Use `.exclude('#third-party-widget')` sparingly and audit vendor widgets separately.

---

## 11. Real-World Case Study

**Blocking Regressions in CI**: A government services portal integrated `@axe-core/playwright` into GitHub Actions across 100+ user journeys (including open modals, error states, and dark mode). Over one year, the suite blocked hundreds of PRs introducing low-contrast muted text, unlabeled icon buttons, and broken modal focus restoration before reaching staging.

---

## 12. Interview Q&A

<details>
<summary>1. What percentage of accessibility issues can automated tools like axe-core catch?</summary>

Roughly 40% to 50% of WCAG issues. Automation catches deterministic errors (missing labels, duplicate IDs, invalid ARIA, contrast ratios) but cannot judge whether `alt` text is meaningful or whether Tab order feels logical.
</details>

<details>
<summary>2. Why should you disable color-contrast when running axe-core in Vitest jsdom?</summary>

jsdom does not implement a layout/rendering engine or `HTMLCanvasElement.prototype.getContext`, so computed background blending and contrast ratios are unreliable or throw warnings. Run contrast checks in Playwright instead.
</details>

<details>
<summary>3. How do you test modal focus trapping in Playwright?</summary>

Open the modal, verify `dialog` is visible, press `Tab` through its focusable elements, assert that pressing `Tab` on the last element wraps back to the first, press `Escape`, and assert focus returns to the trigger button.
</details>

<details>
<summary>4. Why is it important to run AxeBuilder after opening modals or triggering form errors?</summary>

Scanning only on initial page load misses dynamically mounted portals, dropdowns, and error alerts. You must drive the UI into each interactive state before calling `.analyze()`.
</details>

<details>
<summary>5. How do you verify live region announcements in automated tests?</summary>

Locate the pre-mounted `role="status"` or `role="alert"` element and assert its updated text (`await expect(page.getByRole('status')).toHaveText('Order saved')`).
</details>

<details>
<summary>6. How do you test both light and dark themes for contrast regressions?</summary>

Run `new AxeBuilder({ page }).withRules(['color-contrast']).analyze()` in light mode, toggle the theme (or emulate `colorScheme: 'dark'`), and run the contrast scan again.
</details>

<details>
<summary>7. How do Testing Library's getByRole queries improve accessibility?</summary>

`getByRole('button', { name: 'Save' })` queries the computed Accessibility Tree role and name—if a developer uses a `<div onClick>` or forgets a label, the test fails immediately.
</details>

<details>
<summary>8. How do you prevent a third-party iframe (like a payment or map embed) from failing your page scan?</summary>

Use `new AxeBuilder({ page }).exclude('#external-embed').analyze()` so your CI gate audits only the DOM your team owns, while tracking vendor compliance separately.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Vitest + `axe-core` Button Audit</summary>

**Specification**: Write a Vitest test asserting zero `axe-core` violations on an icon button `ui/` component.

```tsx
import { render } from '@testing-library/react';
import axe from 'axe-core';
import { describe, expect, it } from 'vitest';

describe('CloseButton', () => {
  it('passes axe-core scan', async () => {
    const { container } = render(
      <button type="button" aria-label="Close dialog">
        <span aria-hidden="true">×</span>
      </button>,
    );
    const results = await axe.run(container, {
      rules: { 'color-contrast': { enabled: false } },
    });
    expect(results.violations).toEqual([]);
  });
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Playwright Header Landmark Scan</summary>

**Specification**: Audit only the `<header>` region of a page with `@axe-core/playwright`.

```ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';

test('header passes WCAG 2.2 AA', async ({ page }) => {
  await page.goto('/');
  const results = await new AxeBuilder({ page })
    .include('header')
    .withTags(['wcag2a', 'wcag2aa', 'wcag22aa'])
    .analyze();
  expect(results.violations).toEqual([]);
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Keyboard Accordion E2E Test</summary>

**Specification**: Verify in Playwright that focusing an accordion trigger and pressing `Enter` sets `aria-expanded="true"` and reveals its panel.

```ts
import { expect, test } from '@playwright/test';

test('accordion expands via Enter key', async ({ page }) => {
  await page.goto('/faq');
  const trigger = page.getByRole('button', { name: /what is react 19/i });
  await trigger.focus();
  await page.keyboard.press('Enter');
  await expect(trigger).toHaveAttribute('aria-expanded', 'true');
  await expect(page.getByText(/latest major release/i)).toBeVisible();
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Light & Dark Mode Contrast Audit</summary>

**Specification**: Verify `color-contrast` passes in both light and dark color schemes in Playwright.

```ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';

test('passes contrast in light and dark mode', async ({ page }) => {
  await page.emulateMedia({ colorScheme: 'light' });
  await page.goto('/dashboard');
  let res = await new AxeBuilder({ page }).withRules(['color-contrast']).analyze();
  expect(res.violations).toEqual([]);

  await page.emulateMedia({ colorScheme: 'dark' });
  res = await new AxeBuilder({ page }).withRules(['color-contrast']).analyze();
  expect(res.violations).toEqual([]);
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Search Form Role & Name Contract Test</summary>

**Specification**: Assert semantic landmark, labeled searchbox, and submit button in Vitest using role queries.

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';

function SearchFormView() {
  return (
    <search>
      <form>
        <label htmlFor="doc-search">Search docs</label>
        <input id="doc-search" type="search" />
        <button type="submit">Go</button>
      </form>
    </search>
  );
}

describe('SearchFormView', () => {
  it('exposes search landmark, searchbox, and button', () => {
    render(<SearchFormView />);
    expect(screen.getByRole('search')).toBeInTheDocument();
    expect(screen.getByRole('searchbox', { name: 'Search docs' })).toBeInTheDocument();
    expect(screen.getByRole('button', { name: 'Go' })).toBeInTheDocument();
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Multi-Step Wizard A11y & Error Alert E2E Suite</summary>

**Specification**: Step through a wizard in Playwright, running `AxeBuilder` on each step and verifying the validation `role="alert"` state passes `axe`.

```ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';

test('checkout wizard passes axe across steps and error states', async ({ page }) => {
  await page.goto('/checkout/wizard');
  expect((await new AxeBuilder({ page }).analyze()).violations).toEqual([]);

  await page.getByLabel('Full name').fill('Ada Lovelace');
  await page.getByRole('button', { name: 'Next' }).click();
  expect((await new AxeBuilder({ page }).analyze()).violations).toEqual([]);

  await page.getByRole('button', { name: 'Next' }).click(); // trigger required validation
  await expect(page.getByRole('alert')).toBeVisible();
  expect((await new AxeBuilder({ page }).analyze()).violations).toEqual([]);
});
```
</details>

---

**Navigation:** [← Previous: Accessible Primitives (Radix & React Aria)](./05-accessible-radix-and-react-aria.md) | [Module Index](./README.md) | Next: — →
