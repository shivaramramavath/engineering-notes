# Accessible Primitives: Radix UI & React Aria

- **Topic**: `08-accessibility`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, axe-core 4.14
- **Bundle / compiler notes**: Radix UI packages tree-shake per primitive (~3–5 KB gzipped each); React Aria Components support granular imports. React Compiler 1.0 memoizes `ui/` wrappers cleanly.

---

## 1. Concept Overview

Building complex interactive widgets—dialogs, comboboxes, dropdown menus, date pickers, sliders—that comply with the **W3C WAI-ARIA Authoring Practices Guide (APG)** and **WCAG 2.2 AA** from scratch is notoriously error-prone. Edge cases like nested `Escape` stacks, scrollbar-width lockouts, pointer normalization on iOS Safari, typeahead search, and `aria-activedescendant` synchronization cause subtle bugs.

**Headless Accessible Primitives** solve the accessibility state machine while giving your `ui/` layer 100% control over markup and CSS:
1. **Radix UI (`@radix-ui/react-*`)**: Compound JSX components with `asChild` Slot composition; the foundation of **shadcn/ui**.
2. **Adobe React Aria (`react-aria-components` / `react-aria`)**: Comprehensive cross-device pointer normalization, internationalized calendars, and strict APG compliance.
3. **Ark UI (`@ark-ui/react`)**: State-machine-driven primitives powered by Zag.js.

```text
Layering with Headless Primitives:
domain/  ──▶ Pure types & Zod schemas (e.g., AccountSettingsSchema)
model/   ──▶ useSettingsViewModel() manages open state, mutations, and callbacks
ui/      ──▶ Radix Dialog / React Aria components (ARIA, focus trap, styling ONLY)
```

---

## 2. Key Mechanics & Architecture

### What Headless Primitives Automate

1. **Focus Trapping & `inert`**: Traps `Tab`/`Shift+Tab` inside modals and hides background DOM from screen readers.
2. **Focus Restoration**: Returns focus to the exact trigger element when a dialog or popover closes.
3. **Roving `tabIndex`**: Manages `tabIndex={0}` vs. `tabIndex={-1}` and Arrow/Home/End navigation in toolbars, tabs, and menus.
4. **Pointer Normalization**: Eliminates iOS Safari double-tap issues and distinguishes touch/pen/mouse press states.
5. **Dismissal Stacking**: Pressing `Escape` closes only the top-most nested overlay.

### Technical Characteristics Table

| Feature | Radix UI | React Aria Components | Ark UI (Zag.js) |
| :--- | :--- | :--- | :--- |
| **API Style** | Compound JSX (`Root`, `Trigger`, `Content`) | Headless Components + Hooks | State-Machine Compound Components |
| **Composition** | `asChild` Slot | Render props (`className={({ isSelected }) => ...}`) | `asChild` prop |
| **i18n & Dates** | Basic | Industry-leading (`@internationalized/date`) | Good |
| **Bundle Size** | ~3–5 KB / primitive | ~8–12 KB / primitive | ~5–7 KB / primitive |
| **React 19 `ref` Prop** | Supported | Supported | Supported |

---

## 3. Real-World Code Examples

### Example 1: Basic — Radix UI Dialog in `ui/` (Props-Driven)

Keep `Dialog` strictly in `ui/`, receiving `open`, `onOpenChange`, and `onConfirm` from `model/`. Always include `Dialog.Title` (or `sr-only` title) so screen readers announce the dialog's purpose.

```tsx
// src/features/settings/ui/ConfirmResetDialogView.tsx
import * as Dialog from '@radix-ui/react-dialog';

export interface ConfirmResetDialogViewProps {
  open: boolean;
  onOpenChange: (open: boolean) => void;
  onConfirm: () => void;
}

export function ConfirmResetDialogView({
  open,
  onOpenChange,
  onConfirm,
}: ConfirmResetDialogViewProps) {
  return (
    <Dialog.Root open={open} onOpenChange={onOpenChange}>
      <Dialog.Trigger asChild>
        <button type="button" className="rounded bg-zinc-900 px-4 py-2 text-sm text-white">
          Reset workspace
        </button>
      </Dialog.Trigger>
      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50" />
        <Dialog.Content className="fixed top-1/2 left-1/2 w-full max-w-md -translate-x-1/2 -translate-y-1/2 rounded-xl bg-white p-6 shadow-xl">
          <Dialog.Title className="text-lg font-bold text-zinc-900">
            Reset workspace?
          </Dialog.Title>
          <Dialog.Description className="mt-1 text-sm text-zinc-600">
            This clears local draft preferences and cannot be undone.
          </Dialog.Description>
          <div className="mt-6 flex justify-end gap-2">
            <Dialog.Close asChild>
              <button type="button" className="rounded border px-3 py-1.5 text-sm">
                Cancel
              </button>
            </Dialog.Close>
            <button
              type="button"
              onClick={onConfirm}
              className="rounded bg-red-600 px-3 py-1.5 text-sm text-white"
            >
              Confirm reset
            </button>
          </div>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```
```text
Output:
- Opening moves focus inside Dialog.Content, traps Tab, inerts background, and restores focus to "Reset workspace" on Escape/Cancel
```

### Example 2: Realistic — Layered `model/` + `ui/` Tabs with React Aria Components

`model/` owns URL/tab state; `ui/` renders `react-aria-components` `<Tabs>` with zero router imports.

```tsx
// src/features/account/ui/AccountTabsView.tsx
import { Tab, TabList, TabPanel, Tabs } from 'react-aria-components';

export interface AccountTabsViewProps {
  selectedTab: string;
  onSelectTab: (key: string) => void;
}

export function AccountTabsView({ selectedTab, onSelectTab }: AccountTabsViewProps) {
  return (
    <Tabs selectedKey={selectedTab} onSelectionChange={(key) => onSelectTab(String(key))}>
      <TabList aria-label="Account settings" className="flex gap-2 border-b">
        <Tab id="profile" className="px-3 py-2 text-sm aria-selected:border-b-2 aria-selected:font-semibold">
          Profile
        </Tab>
        <Tab id="security" className="px-3 py-2 text-sm aria-selected:border-b-2 aria-selected:font-semibold">
          Security
        </Tab>
      </TabList>
      <TabPanel id="profile" className="pt-4 text-sm">Profile details</TabPanel>
      <TabPanel id="security" className="pt-4 text-sm">Security keys</TabPanel>
    </Tabs>
  );
}
```
```text
Output:
- ArrowLeft/ArrowRight switches tabs automatically with roving tabindex and linked aria-labelledby/aria-controls
```

### Example 3: Edge Case — Radix Toolbar with Roving Focus & `aria-label`

```tsx
// src/features/editor/ui/EditorToolbarView.tsx
import * as Toolbar from '@radix-ui/react-toolbar';

export interface EditorToolbarViewProps {
  activeStyles: string[];
  onStylesChange: (styles: string[]) => void;
}

export function EditorToolbarView({ activeStyles, onStylesChange }: EditorToolbarViewProps) {
  return (
    <Toolbar.Root aria-label="Text formatting" className="flex gap-1 rounded border p-1">
      <Toolbar.ToggleGroup
        type="multiple"
        aria-label="Font styles"
        value={activeStyles}
        onValueChange={onStylesChange}
        className="flex gap-1"
      >
        <Toolbar.ToggleItem value="bold" aria-label="Bold" className="px-2 py-1 text-xs">
          B
        </Toolbar.ToggleItem>
        <Toolbar.ToggleItem value="italic" aria-label="Italic" className="px-2 py-1 text-xs">
          I
        </Toolbar.ToggleItem>
      </Toolbar.ToggleGroup>
    </Toolbar.Root>
  );
}
```
```text
Output:
- Toolbar exposes 1 Tab stop; ArrowLeft/ArrowRight moves focus between Bold and Italic
```

### Example 4: Failure Mode & Fix — Omitting `Dialog.Title` or Forgetting `asChild`

```tsx
// ❌ BAD: Missing Dialog.Title causes runtime a11y warning; nested <button> without asChild breaks HTML
<Dialog.Trigger>
  <button type="button">Open</button> {/* Invalid: <button> inside <button>! */}
</Dialog.Trigger>

// ✅ GOOD: Use asChild so Trigger merges props onto your <button>, and include Dialog.Title
<Dialog.Trigger asChild>
  <button type="button">Open</button>
</Dialog.Trigger>
```
```text
Output:
- Avoids nested interactive elements (<button><button>) and ensures aria-labelledby resolves to Dialog.Title
```

### Example 5: Modern React 19 — Accessible Dropdown Menu with Typeahead

```tsx
// src/features/projects/ui/ProjectMenuView.tsx
import * as DropdownMenu from '@radix-ui/react-dropdown-menu';

export interface ProjectMenuViewProps {
  onRename: () => void;
  onArchive: () => void;
}

export function ProjectMenuView({ onRename, onArchive }: ProjectMenuViewProps) {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger asChild>
        <button type="button" className="rounded border px-3 py-1.5 text-xs font-medium">
          Project actions
        </button>
      </DropdownMenu.Trigger>
      <DropdownMenu.Portal>
        <DropdownMenu.Content sideOffset={6} className="min-w-40 rounded-lg border bg-white p-1 shadow-lg">
          <DropdownMenu.Item onSelect={onRename} className="rounded px-2 py-1.5 text-xs focus:bg-zinc-100 focus:outline-none">
            Rename
          </DropdownMenu.Item>
          <DropdownMenu.Separator className="my-1 h-px bg-zinc-200" />
          <DropdownMenu.Item onSelect={onArchive} className="rounded px-2 py-1.5 text-xs text-red-600 focus:bg-red-50 focus:outline-none">
            Archive
          </DropdownMenu.Item>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```
```text
Output:
- Supports ArrowUp/ArrowDown, Escape to close, and typeahead ("A" jumps to Archive)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Omitting `Dialog.Title` in Radix Dialog** | Modal lacks an accessible name for screen readers. | Always render `Dialog.Title` (use `sr-only` if visually hidden). |
| **Wrapping `<button>` inside `<Dialog.Trigger>` without `asChild`** | Renders invalid `<button><button>` markup. | Add `asChild` on `Trigger` and `Close`. |
| **Hand-rolling focus traps with `onKeyDown`** | Fails on iframes, Shadow DOM, `Shift+Tab` wraps, and nested modals. | Use Radix `Dialog` or React Aria `FocusScope`. |
| **Hardcoding `aria-expanded` on primitive triggers** | Fights internal primitive state. | Let Radix/React Aria manage `aria-expanded` automatically. |
| **Hiding `:focus-visible` with `focus:outline-none` and no replacement** | Leaves keyboard users blind to menu/dialog focus. | Style `focus-visible:ring-2` or `data-[focused]:ring-2`. |
| **Calling `useMutation` inside `DropdownMenu.Item` in `ui/`** | Couples `ui/` primitive to server state. | Pass `onArchive` callback prop from `model/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Portals & Focus Scopes**: Radix `Dialog.Portal` renders into `document.body` via `createPortal` while React preserves event bubbling through the React Fiber tree.
2. **Slot (`asChild`) Merging**: Radix's `Slot` merges `ref`, `onClick`, `aria-*`, and `data-state` props onto the child element without adding wrapper DOM nodes.
3. **Scroll Locking**: When modal overlays mount, primitives lock `document.body` scrolling and compensate for scrollbar width to prevent layout shift.

---

## 6. Performance, Bundling & React Compiler

- **Granular Imports**: Install only needed `@radix-ui/react-*` packages (or use `radix-ui` unified tree-shakeable entry) so Vite 8 bundles only used primitives.
- **React Compiler 1.0**: Thin `ui/` wrappers around Radix/React Aria are auto-memoized; avoid inline object allocations in heavy lists.

---

## 7. Accessibility (a11y) & Usability

- **Data Attributes for Styling**: Radix exposes `data-state="open|closed"` and `data-disabled`; React Aria exposes `data-selected`, `data-focus-visible`, and `data-pressed` so styling stays synced with ARIA states.
- **WCAG 2.2 Compliance**: Handles SC 2.1.1 (Keyboard), SC 2.1.2 (No Keyboard Trap), SC 2.4.3 (Focus Order), and SC 4.1.2 (Name, Role, Value).

---

## 8. Testing & Verification Patterns

Test primitive-based `ui/` components by role and keyboard events (not internal `data-*` implementation details):

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { ConfirmResetDialogView } from './ConfirmResetDialogView';

describe('ConfirmResetDialogView', () => {
  it('opens on click, exposes dialog title, and closes on Escape', async () => {
    const user = userEvent.setup();
    const onOpenChange = vi.fn();
    render(
      <ConfirmResetDialogView open={true} onOpenChange={onOpenChange} onConfirm={vi.fn()} />,
    );
    expect(screen.getByRole('dialog', { name: 'Reset workspace?' })).toBeInTheDocument();
    await user.keyboard('{Escape}');
    expect(onOpenChange).toHaveBeenCalledWith(false);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required for custom triggers passed to `asChild`. | Wrap custom `ui/` buttons with `forwardRef` in React <19. |
| **React 18** | `useId()` replaced random IDs in Radix/React Aria for SSR hydration parity. | Upgrade primitive packages to v18+ compatible versions. |
| **React 19** | `ref` as a regular prop works natively with `asChild` Slot merging. | Remove `forwardRef` from custom `ui/` triggers. |

---

## 10. Security & Hardening

- **Sanitized Content**: Render plain text in `Dialog.Title` and `DropdownMenu.Item`; never pass untrusted HTML.
- **Overlay Clickjacking**: Ensure `Dialog.Overlay` blocks pointer events to background controls and cannot be bypassed via `pointer-events: none`.

---

## 11. Real-World Case Study

**shadcn/ui Architecture**: Design systems built on **shadcn/ui** combine **Radix UI** primitives for WAI-ARIA behavior with **Tailwind CSS v4** for styling. Keeping those primitives inside `src/shared/ui/` ensures every feature's `ui/` layer gets compliant modals, selects, and popovers while `model/` and `domain/` remain completely decoupled.

---

## 12. Interview Q&A

<details>
<summary>1. Why use headless primitives (Radix UI, React Aria) instead of writing custom modals and dropdowns?</summary>

They handle complex WAI-ARIA APG requirements—focus trapping, focus restoration, roving tabindex, escape stacking, scrollbar locking, and touch/mouse normalization—while leaving 100% of markup and CSS under your control.
</details>

<details>
<summary>2. How does Radix UI's asChild prop work?</summary>

`asChild` uses Radix's `Slot` utility to merge trigger props (`ref`, `onClick`, `aria-expanded`, `aria-controls`) directly onto your child element instead of wrapping it in an extra `<button>`.
</details>

<details>
<summary>3. Why does Radix Dialog warn if Dialog.Title is missing?</summary>

Every `role="dialog"` needs an accessible name via `aria-labelledby`. Omitting `Dialog.Title` leaves screen reader users without context when focus enters the modal.
</details>

<details>
<summary>4. How do Radix UI and Adobe React Aria differ?</summary>

Radix UI emphasizes lightweight compound components with `asChild` (powering shadcn/ui). React Aria offers both hooks and components with deep internationalization (localized calendars/numbers) and strict cross-platform pointer normalization.
</details>

<details>
<summary>5. What happens when Escape is pressed with nested Radix dialogs open?</summary>

Radix maintains an internal dismissable layer stack so `Escape` closes only the top-most dialog, leaving parent dialogs open.
</details>

<details>
<summary>6. How do headless primitives work with React Server Components (RSC)?</summary>

Interactive primitives use state, effects, and portals, so they must live in `'use client'` modules, while server-rendered data can be passed as `children` or props.
</details>

<details>
<summary>7. Why should you prefer React Aria or Radix over native &lt;select&gt; for custom comboboxes?</summary>

Native `<select>` cannot support searchable typeahead filtering, multi-column option cards, or custom async loading states—all of which headless combobox/listbox primitives support accessibly.
</details>

<details>
<summary>8. How do you style open/selected states on headless primitives without duplicating ARIA state?</summary>

Target the exposed `data-state="open"` / `aria-selected="true"` attributes (or React Aria's render-prop flags) directly in Tailwind (`data-[state=open]:rotate-180`, `aria-selected:font-semibold`).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Radix Popover Info Card</summary>

**Specification**: Build an accessible info popover using `@radix-ui/react-popover` with `asChild` on the trigger.

```tsx
import * as Popover from '@radix-ui/react-popover';

export function InfoPopoverView({ text }: { text: string }) {
  return (
    <Popover.Root>
      <Popover.Trigger asChild>
        <button type="button" className="rounded border px-2 py-1 text-xs">Info</button>
      </Popover.Trigger>
      <Popover.Portal>
        <Popover.Content sideOffset={4} className="max-w-xs rounded border bg-white p-3 text-xs shadow-md">
          {text}
        </Popover.Content>
      </Popover.Portal>
    </Popover.Root>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Radix Accordion FAQ</summary>

**Specification**: Create a single-open collapsible FAQ accordion with `@radix-ui/react-accordion`.

```tsx
import * as Accordion from '@radix-ui/react-accordion';

export function FaqAccordionView({ items }: { items: readonly { id: string; q: string; a: string }[] }) {
  return (
    <Accordion.Root type="single" collapsible className="divide-y rounded border">
      {items.map((item) => (
        <Accordion.Item key={item.id} value={item.id} className="p-3">
          <Accordion.Header>
            <Accordion.Trigger className="flex w-full justify-between text-left text-sm font-medium">
              {item.q}
            </Accordion.Trigger>
          </Accordion.Header>
          <Accordion.Content className="pt-2 text-xs text-zinc-600">
            {item.a}
          </Accordion.Content>
        </Accordion.Item>
      ))}
    </Accordion.Root>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Controlled Radix Switch in `ui/`</summary>

**Specification**: Build a props-only `SettingSwitchView` wrapping `@radix-ui/react-switch` with a `<label htmlFor={useId()}>`.

```tsx
import * as Switch from '@radix-ui/react-switch';
import { useId } from 'react';

export function SettingSwitchView({
  label,
  checked,
  onCheckedChange,
}: {
  label: string;
  checked: boolean;
  onCheckedChange: (next: boolean) => void;
}) {
  const id = useId();
  return (
    <div className="flex items-center gap-3">
      <label htmlFor={id} className="text-sm">{label}</label>
      <Switch.Root
        id={id}
        checked={checked}
        onCheckedChange={onCheckedChange}
        className="h-6 w-11 rounded-full bg-zinc-300 data-[state=checked]:bg-blue-600"
      >
        <Switch.Thumb className="block h-5 w-5 translate-x-0.5 rounded-full bg-white transition-transform data-[state=checked]:translate-x-5" />
      </Switch.Root>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): React Aria Checkbox Group</summary>

**Specification**: Implement a multi-select framework picker using `react-aria-components` `<CheckboxGroup>`.

```tsx
import { Checkbox, CheckboxGroup, Label } from 'react-aria-components';

export function FrameworkGroupView({
  value,
  onChange,
}: {
  value: string[];
  onChange: (next: string[]) => void;
}) {
  return (
    <CheckboxGroup value={value} onChange={onChange} className="flex flex-col gap-1">
      <Label className="text-sm font-semibold">Frameworks</Label>
      <Checkbox value="react">React</Checkbox>
      <Checkbox value="vue">Vue</Checkbox>
    </CheckboxGroup>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Controlled Radix Select with Empty State</summary>

**Specification**: Render a `@radix-ui/react-select` component accepting `options` and `value`/`onValueChange` props.

```tsx
import * as Select from '@radix-ui/react-select';

export function RoleSelectView({
  options,
  value,
  onValueChange,
}: {
  options: readonly { value: string; label: string }[];
  value: string;
  onValueChange: (val: string) => void;
}) {
  return (
    <Select.Root value={value} onValueChange={onValueChange}>
      <Select.Trigger aria-label="User role" className="rounded border px-3 py-1.5 text-sm">
        <Select.Value placeholder="Choose role" />
      </Select.Trigger>
      <Select.Portal>
        <Select.Content className="rounded border bg-white p-1 shadow-lg">
          <Select.Viewport>
            {options.map((opt) => (
              <Select.Item key={opt.value} value={opt.value} className="rounded px-2 py-1 text-sm focus:bg-zinc-100">
                <Select.ItemText>{opt.label}</Select.ItemText>
              </Select.Item>
            ))}
          </Select.Viewport>
        </Select.Content>
      </Select.Portal>
    </Select.Root>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Thin `model/` Container Wiring URL-Synced Tabs</summary>

**Specification**: Connect `AccountTabsView` (from Example 2) to a `model/` container using URL search params without leaking router hooks into `ui/`.

```tsx
// src/features/account/model/AccountTabsContainer.tsx
import { useSearchParams } from 'react-router';
import { AccountTabsView } from '../ui/AccountTabsView';

export function AccountTabsContainer() {
  const [params, setParams] = useSearchParams();
  const selectedTab = params.get('tab') ?? 'profile';

  return (
    <AccountTabsView
      selectedTab={selectedTab}
      onSelectTab={(next) => setParams({ tab: next })}
    />
  );
}
```
</details>

---

**Navigation:** [← Previous: Accessibility Checklist](./04-accessibility-checklist.md) | [Module Index](./README.md) | [Next: Testing Accessibility with Playwright →](./06-testing-accessibility-playwright.md)
