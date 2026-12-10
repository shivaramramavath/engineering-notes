# Tabs

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Radix `Tabs` unmounts inactive panels by default (zero idle DOM/effect cost); React 19.2 `<Activity>` can preserve hidden panel state when needed; React Compiler 1.0 memoizes tab triggers and active panel props.

---

## 1. Concept Overview

Tabs allow users to switch between related views of the **same context** without leaving the page—such as a project's `Overview | Activity | Settings` or a package manager's `npm | pnpm | yarn` snippet.

Radix UI `Tabs` handles full WAI-ARIA `tablist` / `tab` / `tabpanel` semantics, `aria-selected` / `aria-controls` wiring, and roving `tabIndex` keyboard navigation. In our layered architecture:
- **Tab selection and URL synchronization** (`nuqs` or `useSearchParams` + Zod validation) live in `domain/` + `model/` (or `state/`).
- **The tab bar and panel layout** live in `ui/` as a purely presentational component accepting `{ activeTab, onTabChange, overviewNode, activityNode }`.

```text
  URL (?tab=activity) ──▶ domain/ (parseTabParam) ──▶ model/ (useProjectTabsViewModel)
                                                            │
                                                            ▼ (props: activeTab, onTabChange)
                                                      ui/ (ProjectTabsView) ──▶ Radix Tabs
```

---

## 2. Key Mechanics & Architecture

### Tabs vs. Route-Based Navigation

| Dimension | `Tabs` Component (`role="tablist"`) | Route-Based Tabs (`<NavLink>`) |
| :--- | :--- | :--- |
| **Switching** | Client state on the same route | Navigates to a distinct URL |
| **Deep-linkable** | Only when synced to search params | Yes, natively |
| **Code splitting** | Manual (`React.lazy`) | Automatic per-route chunking |
| **Data loading** | Conditional queries in `model/` | Route loaders (`ensureQueryData`) |
| **Semantics** | Interactive widget (`tablist`) | Navigation links (`nav > a`) |

Rule of thumb: **If each tab is a full page with its own data and URL, use [nested routes](../10-routing/01-nested-routes-and-layouts.md)**. If it is an in-page view switcher, use `Tabs`.

### Technical Characteristics Table

| Characteristic | Behavior in Radix Tabs + React 19 |
| :--- | :--- |
| **Execution Phase** | Active `TabsContent` mounts during render/commit; inactive panels unmount unless `forceMount` is set. |
| **Batching Semantics** | `onValueChange` updates `model/` or URL state in a single batched React 19 commit. |
| **StrictMode Behavior** | Safe under double-invocation; Radix `useId()` keeps `aria-controls` deterministic. |
| **React Compiler Impact** | Compiler 1.0 memoizes `TabsTrigger` elements and `onValueChange` handlers automatically. |

---

## 3. Real-World Code Examples

### Basic: Presentational `Tabs` Component (`ui/`)

Zero router or store imports in `ui/`: `ProjectTabsView` receives `activeTab`, `onTabChange`, and slot content as props.

```tsx
// src/features/projects/ui/ProjectTabsView.tsx
import type { ReactNode } from "react";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "../../../shared/ui/Tabs";

export type ProjectTab = "overview" | "activity" | "settings";

export interface ProjectTabsViewProps {
  activeTab: ProjectTab;
  onTabChange: (tab: ProjectTab) => void;
  overview: ReactNode;
  activity: ReactNode;
  settings: ReactNode;
}

export function ProjectTabsView({
  activeTab,
  onTabChange,
  overview,
  activity,
  settings,
}: ProjectTabsViewProps) {
  return (
    <Tabs value={activeTab} onValueChange={(v) => onTabChange(v as ProjectTab)}>
      <TabsList>
        <TabsTrigger value="overview">Overview</TabsTrigger>
        <TabsTrigger value="activity">Activity</TabsTrigger>
        <TabsTrigger value="settings">Settings</TabsTrigger>
      </TabsList>

      <TabsContent value="overview">{overview}</TabsContent>
      <TabsContent value="activity">{activity}</TabsContent>
      <TabsContent value="settings">{settings}</TabsContent>
    </Tabs>
  );
}
```

### Realistic: URL-Synced Tab State (`domain/` + `model/`)

Validate URL query params in `domain/` so `?tab=invalid` safely falls back to `"overview"` (see [Search, Filter & URL State](../10-routing/06-search-filter-and-url-state.md)).

```ts
// src/features/projects/domain/projectTab.ts
import { z } from "zod";

export const ProjectTabSchema = z.enum(["overview", "activity", "settings"]);
export type ProjectTab = z.infer<typeof ProjectTabSchema>;

export function parseProjectTab(raw: string | null | undefined): ProjectTab {
  const result = ProjectTabSchema.safeParse(raw);
  return result.success ? result.data : "overview";
}
```

```ts
// src/features/projects/model/useProjectTabsViewModel.ts
import { useSearchParams } from "react-router";
import { parseProjectTab, type ProjectTab } from "../domain/projectTab";

export function useProjectTabsViewModel() {
  const [params, setParams] = useSearchParams();
  const activeTab = parseProjectTab(params.get("tab"));

  const onTabChange = (nextTab: ProjectTab) => {
    setParams({ tab: nextTab }, { replace: true });
  };

  return { activeTab, onTabChange };
}
```

### Edge Case: Preserving Expensive Panel State Across Switches

By default, Radix unmounts inactive `TabsContent` panels, resetting local scroll or form state. You have two clean options:
1. **Lift state to `model/` / `state/`** (preferred—keeps DOM light).
2. **React 19.2 `<Activity>` + `forceMount`** when DOM/scroll state must stay alive without running visible-only effects:

```tsx
import { Activity } from "react";

<TabsContent value="settings" forceMount className="data-[state=inactive]:hidden">
  <Activity mode={activeTab === "settings" ? "visible" : "hidden"}>
    {settings}
  </Activity>
</TabsContent>
```

### Failure Mode & Fix: Unvalidated URL Param Producing Empty Panel

```tsx
// Failure: "?tab=banana" matches no TabsContent, rendering a blank area!
const tab = params.get("tab") ?? "overview"; // "banana" !== "overview"

// Fix: parseProjectTab("banana") falls back to "overview".
const safeTab = parseProjectTab(params.get("tab"));
```

```text
Output:
tab ("?tab=banana")     -> "banana"   (no matching TabsContent!)
safeTab ("?tab=banana") -> "overview" (always renders valid panel)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `useSearchParams` or `useQueryState` inside `ui/ProjectTabs.tsx` | Violates `ui/` layer boundary; couples component to router | Keep URL state in `model/`/`state/` and pass `activeTab` + `onTabChange` props |
| Using `Tabs` for sequential multi-step wizards | Users can jump arbitrarily to Step 4 without validating Steps 1–3 | Use a state-machine stepper ([multi-step forms](../06-forms/04-multi-step-forms.md)) |
| Using `Tabs` as primary top-level site navigation | Breaks browser middle-click, link previews, and route-level code splitting | Use React Router / TanStack Router `<NavLink>` routes |
| Tracking `isActive` in separate `useState` for styling | Duplicates Radix's internal state and can drift out of sync | Style with Tailwind `data-[state=active]:bg-background` |
| Automatic activation on heavy data-fetching tabs | Arrow-keying past a tab triggers unnecessary network requests | Set `activationMode="manual"` so users press `Enter`/`Space` to activate |
| Putting headings or non-trigger elements directly inside `TabsList` | Breaks WAI-ARIA `tablist` child ownership rules | Place only `TabsTrigger` elements inside `TabsList` |

---

## 5. React Internals: Beneath the Abstraction

Radix `Tabs` uses roving `tabIndex` inside `TabsList`: only the currently active `TabsTrigger` has `tabIndex={0}`, while all other triggers have `tabIndex={-1}`. Pressing `Tab` moves focus directly from the active trigger **into the active `TabsContent` panel**, not to the next tab button. Arrow keys (`ArrowLeft`/`ArrowRight`, or `ArrowUp`/`ArrowDown` when `orientation="vertical"`) move between triggers.

---

## 6. Performance, Bundling & React Compiler

- **Automatic lazy panel mounting**: Unmounted inactive `TabsContent` panels do not execute child hooks or queries until the user activates that tab.
- **Animated pill indicators**: Using `motion/react`'s `<motion.div layoutId="tab-pill" />` inside `ui/` animates the active indicator smoothly without layout thrashing.
- **React Compiler 1.0**: Auto-memoizes `onValueChange` callbacks and static `TabsTrigger` subtrees.

---

## 7. Accessibility (a11y) & Usability

- Radix automatically binds `role="tablist"`, `role="tab"`, `role="tabpanel"`, `aria-selected`, `aria-controls`, and `aria-labelledby`.
- **Automatic vs. manual activation**: Default `activationMode="automatic"` activates tabs as you arrow through them. Use `activationMode="manual"` when switching tabs triggers expensive renders or fetches (WCAG 2.2 APG Tabs Pattern).
- **Overflow**: Keep tab counts to 2–6 concise labels; on narrow viewports, allow horizontal scroll or switch to a `Select`.

---

## 8. Testing & Verification Patterns

Test `domain/` URL parsing and `ui/` tab switching independently:

```tsx
// src/features/projects/ui/ProjectTabsView.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { ProjectTabsView } from "./ProjectTabsView";

describe("ProjectTabsView", () => {
  it("switches tab via keyboard arrow and emits onTabChange", async () => {
    const user = userEvent.setup();
    const onTabChange = vi.fn();

    render(
      <ProjectTabsView
        activeTab="overview"
        onTabChange={onTabChange}
        overview={<div>Overview body</div>}
        activity={<div>Activity body</div>}
        settings={<div>Settings body</div>}
      />,
    );

    const overviewTab = screen.getByRole("tab", { name: "Overview" });
    overviewTab.focus();
    await user.keyboard("{ArrowRight}");

    expect(onTabChange).toHaveBeenCalledWith("activity");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required on `TabsList`, `TabsTrigger`, `TabsContent` | Manual IDs needed for SSR ARIA linkage |
| **React 18** | `useId()` solved SSR hydration mismatches for `aria-controls` | Same `forwardRef` wrappers |
| **React 19** | `ref` prop replaces `forwardRef`; `<Activity>` (19.2) preserves hidden tab state | Clean up `shared/ui/Tabs.tsx` to use React 19 `ref` prop |

---

## 10. Security & Hardening

- **URL param tampering**: Never pass raw `searchParams.get("tab")` into dynamic imports or API paths. Always validate against a strict `z.enum([...])` allowlist in `domain/`.

---

## 11. Real-World Case Study

A project dashboard initially rendered all 4 heavy chart tabs inside `TabsContent forceMount`, firing 12 API queries on initial page load. Removing `forceMount`, lifting the active tab state to URL search params in `model/`, and letting React mount only the active panel reduced initial load requests by 75% and made every tab shareable via URL.

---

## 12. Interview Q&A

<details>
<summary>1. When should you use `Tabs` vs. route-based navigation?</summary>
Use `Tabs` for in-page view switches sharing the same context. Use route-based `<NavLink>` tabs when each view represents a distinct page with its own URL, code-split bundle, and route loader.
</details>

<details>
<summary>2. How does keyboard navigation work in a WAI-ARIA `tablist`?</summary>
Only the active tab is in the `Tab` order (`tabIndex={0}`). Arrow keys move between tabs, `Home`/`End` jump to first/last, and pressing `Tab` moves focus directly into the active `tabpanel`.
</details>

<details>
<summary>3. What happens to local component state when a user switches tabs in Radix `Tabs`?</summary>
Inactive `TabsContent` panels unmount by default, resetting local state. Either lift state to `model/`/`state/` or use `forceMount` (optionally paired with React 19.2 `<Activity>`).
</details>

<details>
<summary>4. Why must URL-synced tab values be validated?</summary>
Users can edit query strings manually (e.g., `?tab=invalid`). Without allowlist validation in `domain/`, no `TabsContent` matches and the panel renders empty.
</details>

<details>
<summary>5. When should you set `activationMode="manual"` on `Tabs`?</summary>
When switching tabs triggers expensive network requests or heavy re-renders, so arrow-keying past intermediate tabs does not trigger unwanted side effects until `Enter` or `Space` is pressed.
</details>

<details>
<summary>6. How should you style the active tab in Tailwind + Radix?</summary>
Use Radix's `data-[state=active]:` variant (e.g., `data-[state=active]:bg-background`) instead of duplicating active state in React.
</details>

<details>
<summary>7. Why should `Tabs` not be used for a multi-step checkout wizard?</summary>
Tabs allow random-access switching between panels, whereas wizards enforce sequential validation and step progression.
</details>

<details>
<summary>8. Where does `useSearchParams` or `nuqs` live when syncing tabs to the URL?</summary>
In `model/` or `state/`, never inside the presentational `ui/` component, keeping `ui/` testable with plain props.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Presentational `CodePackageTabs` Component</summary>
Create a props-only tab switcher for `npm | pnpm | yarn`.

```tsx
import { Tabs, TabsContent, TabsList, TabsTrigger } from "../shared/ui/Tabs";

export function CodePackageTabs({
  pkgName,
  activeTool,
  onToolChange,
}: {
  pkgName: string;
  activeTool: "npm" | "pnpm" | "yarn";
  onToolChange: (tool: "npm" | "pnpm" | "yarn") => void;
}) {
  return (
    <Tabs value={activeTool} onValueChange={(v) => onToolChange(v as "npm" | "pnpm" | "yarn")}>
      <TabsList>
        <TabsTrigger value="npm">npm</TabsTrigger>
        <TabsTrigger value="pnpm">pnpm</TabsTrigger>
        <TabsTrigger value="yarn">yarn</TabsTrigger>
      </TabsList>
      <TabsContent value="npm"><code>npm install {pkgName}</code></TabsContent>
      <TabsContent value="pnpm"><code>pnpm add {pkgName}</code></TabsContent>
      <TabsContent value="yarn"><code>yarn add {pkgName}</code></TabsContent>
    </Tabs>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add Vertical Orientation Styling</summary>
Configure `Tabs` with `orientation="vertical"` and flex layout.

```tsx
import { Tabs, TabsContent, TabsList, TabsTrigger } from "../shared/ui/Tabs";

export function VerticalSettingsTabs() {
  return (
    <Tabs defaultValue="profile" orientation="vertical" className="flex gap-6">
      <TabsList className="flex-col h-auto items-stretch">
        <TabsTrigger value="profile">Profile</TabsTrigger>
        <TabsTrigger value="security">Security</TabsTrigger>
      </TabsList>
      <TabsContent value="profile" className="flex-1">Profile settings</TabsContent>
      <TabsContent value="security" className="flex-1">Security settings</TabsContent>
    </Tabs>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Write a Pure Zod URL Tab Parser in `domain/`</summary>
Ensure invalid query values fall back to `"overview"`.

```ts
import { z } from "zod";

const TabSchema = z.enum(["overview", "billing", "members"]);
export type WorkspaceTab = z.infer<typeof TabSchema>;

export function parseWorkspaceTab(raw: unknown): WorkspaceTab {
  const res = TabSchema.safeParse(raw);
  return res.success ? res.data : "overview";
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Configure `activationMode="manual"` for Heavy Analytics Tabs</summary>
Prevent arrow keys from triggering expensive tab switches until `Enter`/`Space` is pressed.

```tsx
import { Tabs, TabsContent, TabsList, TabsTrigger } from "../shared/ui/Tabs";

export function AnalyticsTabs({
  activeTab,
  onTabChange,
}: {
  activeTab: string;
  onTabChange: (tab: string) => void;
}) {
  return (
    <Tabs value={activeTab} onValueChange={onTabChange} activationMode="manual">
      <TabsList>
        <TabsTrigger value="traffic">Traffic</TabsTrigger>
        <TabsTrigger value="revenue">Revenue</TabsTrigger>
      </TabsList>
      <TabsContent value="traffic">Traffic charts</TabsContent>
      <TabsContent value="revenue">Revenue charts</TabsContent>
    </Tabs>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Preserve Hidden Tab State with React 19.2 `&lt;Activity&gt;`</summary>
Combine `forceMount` with `<Activity>` so hidden panels retain DOM state without running active effects.

```tsx
import { Activity, type ReactNode } from "react";
import { TabsContent } from "../shared/ui/Tabs";

export function PersistentTabPanel({
  value,
  activeValue,
  children,
}: {
  value: string;
  activeValue: string;
  children: ReactNode;
}) {
  const isActive = value === activeValue;
  return (
    <TabsContent value={value} forceMount className="data-[state=inactive]:hidden">
      <Activity mode={isActive ? "visible" : "hidden"}>{children}</Activity>
    </TabsContent>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test Manual Activation Keyboard Behavior in Vitest</summary>
Verify `onTabChange` does not fire on `ArrowRight` alone when `activationMode="manual"`, and fires on `Enter`.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { AnalyticsTabs } from "./AnalyticsTabs";

describe("AnalyticsTabs manual activation", () => {
  it("waits for Enter before calling onTabChange", async () => {
    const user = userEvent.setup();
    const onTabChange = vi.fn();
    render(<AnalyticsTabs activeTab="traffic" onTabChange={onTabChange} />);

    screen.getByRole("tab", { name: "Traffic" }).focus();
    await user.keyboard("{ArrowRight}");
    expect(onTabChange).not.toHaveBeenCalled();

    await user.keyboard("{Enter}");
    expect(onTabChange).toHaveBeenCalledWith("revenue");
  });
});
```
</details>

---

**Navigation:** [← Previous: Dropdowns and Menus](./03-dropdowns-and-menus.md) | [Module Index](./README.md) | [Next: Command Palette →](./05-command-palette.md)
