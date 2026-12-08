# Polymorphic Components

- **Topic**: `04-typescript-with-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Compile-time only type machinery (zero runtime overhead); React 19 native `ref` prop removes `forwardRef` from polymorphic components, while `asChild` Slot composition avoids heavy generic inference.

---

## 1. Concept Overview

A **polymorphic component** can change its underlying HTML tag or custom React component via an `as` prop (e.g., `<Button as="a" href="/docs">`) while keeping design-system styling and **strictly validating** attributes for the chosen tag:

```text
<Button type="submit" disabled />          ──▶ ✅ HTMLButtonElement attributes
<Button as="a" href="/docs" target="_blank" /> ──▶ ✅ HTMLAnchorElement attributes
<Button as="a" href="/docs" disabled />    ──▶ ❌ Error: 'disabled' does not exist on <a>
```

In a layered architecture, polymorphic primitives belong in `shared/ui/` (design-system building blocks). Feature `ui/` components compose them using plain props from `model/`.

---

## 2. Key Mechanics & Architecture

### Polymorphic Type Utilities (React 19)

```ts
import type {
  ComponentPropsWithRef,
  ComponentPropsWithoutRef,
  ElementType,
  PropsWithChildren,
} from "react";

type AsProp<C extends ElementType> = { as?: C };
type PropsToOmit<C extends ElementType, P> = keyof (AsProp<C> & P);

export type PolymorphicRef<C extends ElementType> = ComponentPropsWithRef<C>["ref"];

export type PolymorphicProps<
  C extends ElementType,
  OwnProps = object
> = PropsWithChildren<OwnProps & AsProp<C>> &
  Omit<ComponentPropsWithoutRef<C>, PropsToOmit<C, OwnProps>> & {
    ref?: PolymorphicRef<C>;
  };
```

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Compile-time generic resolution (`C extends ElementType`); runtime renders `const Component = as ?? defaultTag` |
| **Batching Semantics** | N/A |
| **StrictMode Behavior** | Standard render purity; `ref` binds to the resolved host element |
| **React Compiler Impact** | React Compiler 1.0 optimizes polymorphic functions directly without `forwardRef` wrappers |

---

## 3. Real-World Code Examples

### 3.1 Basic: Polymorphic `Text` Component

```tsx
import type { ElementType, ReactNode } from "react";
import type { PolymorphicProps } from "./polymorphic";

type TextOwnProps = {
  variant?: "title" | "body" | "caption";
  children: ReactNode;
};

export function Text<C extends ElementType = "p">({
  as,
  variant = "body",
  className,
  children,
  ref,
  ...rest
}: PolymorphicProps<C, TextOwnProps>) {
  const Component: ElementType = as ?? "p";
  return (
    <Component ref={ref} data-variant={variant} className={className} {...rest}>
      {children}
    </Component>
  );
}
```

### 3.2 Realistic (Layered): `shared/ui/Button` Consumed by Feature `ui/`

```tsx
// shared/ui/Button.tsx (Design-system primitive — zero feature imports)
import type { ElementType } from "react";
import type { PolymorphicProps } from "./polymorphic";

type ButtonOwnProps = {
  tone?: "primary" | "secondary";
};

export function Button<C extends ElementType = "button">({
  as,
  tone = "primary",
  className,
  children,
  ref,
  ...rest
}: PolymorphicProps<C, ButtonOwnProps>) {
  const Component: ElementType = as ?? "button";
  return (
    <Component ref={ref} data-tone={tone} className={className} {...rest}>
      {children}
    </Component>
  );
}
```

```tsx
// features/billing/ui/UpgradeCallout.tsx (Feature UI — props in, events out)
import { Button } from "../../../shared/ui/Button";

export type UpgradeCalloutProps = {
  planName: string;
  docsUrl: string;
  onUpgrade: () => void;
};

export function UpgradeCallout({
  planName,
  docsUrl,
  onUpgrade,
}: UpgradeCalloutProps) {
  return (
    <section>
      <h3>{planName}</h3>
      <Button type="button" onClick={onUpgrade}>
        Upgrade Now
      </Button>
      <Button as="a" href={docsUrl} tone="secondary">
        Compare Plans
      </Button>
    </section>
  );
}
```

### 3.3 Edge Case: Passing a Custom Router `<Link>` Component

```tsx
type RouterLinkProps = {
  to: string;
  children: React.ReactNode;
  className?: string;
};

function RouterLink({ to, children, className }: RouterLinkProps) {
  return (
    <a href={to} className={className}>
      {children}
    </a>
  );
}

// TypeScript validates `to="/settings"` and rejects `href`
export function NavAction() {
  return (
    <Button as={RouterLink} to="/settings" tone="secondary">
      Settings
    </Button>
  );
}
```

### 3.4 Failure Mode & Fix: Prop Collision Without `Omit`

```tsx
import type { ComponentPropsWithoutRef, ElementType, ReactNode } from "react";

// ❌ BAD: Native HTML `title?: string` collides with `title: ReactNode`
// type BadCardProps<C extends ElementType> = { title: ReactNode } & ComponentPropsWithoutRef<C>;

// ✅ GOOD: Omit conflicting keys from `ComponentPropsWithoutRef<C>`
export type SafeCardProps<C extends ElementType> = {
  as?: C;
  title: ReactNode;
} & Omit<ComponentPropsWithoutRef<C>, "as" | "title">;
```

### 3.5 Modern Alternative: `asChild` Slot Pattern

For complex design systems, `asChild` (popularized by Radix UI `<Slot>`) avoids generic `as` type complexity and deep TypeScript instantiation overhead:

```tsx
import { cloneElement, isValidElement, type ReactElement, type ReactNode } from "react";

type SlotProps = {
  children: ReactNode;
  className?: string;
};

export function Slot({ children, className }: SlotProps) {
  if (!isValidElement<{ className?: string }>(children)) return null;
  const merged = [className, children.props.className].filter(Boolean).join(" ");
  return cloneElement(children as ReactElement<{ className?: string }>, {
    className: merged,
  });
}

// Usage: <Button asChild><a href="/docs">Docs</a></Button>
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Intersecting `OwnProps & ComponentPropsWithoutRef<C>` | Conflicting native props (`title`, `color`, `size`) collapse to `never` | Use `Omit<ComponentPropsWithoutRef<C>, keyof OwnProps \| "as">` |
| Typing `ref` as `Ref<HTMLElement>` regardless of `as` | Loses `HTMLAnchorElement` or `HTMLButtonElement` specificity | Use `ComponentPropsWithRef<C>["ref"]` |
| Wrapping polymorphic components in `forwardRef` | Deprecated in React 19 and breaks generic `<C>` inference | Accept `ref?: PolymorphicRef<C>` as a regular React 19 prop |
| Using `as` everywhere when tag never changes | Adds unnecessary generic complexity to simple components | Use standard `variant` props unless tag swapping is required |
| Missing `Component: ElementType` annotation inside body | Causes TS "union type too complex to represent" on JSX `<Component {...rest} />` | Annotate `const Component: ElementType = as ?? "button"` |
| Importing `api/` or `model/` in `shared/ui/` | Violates dependency direction (`shared/` must have zero feature imports) | Keep polymorphic primitives strictly in `shared/ui/` |

---

## 5. React Internals: Beneath the Abstraction

- **JSX Tag Resolution**: When `as="a"`, React receives `"a"` as the element `type` in `_jsx("a", props)`, creating a host Fiber for `HTMLAnchorElement`. When `as={RouterLink}`, React creates a function component Fiber.
- **TypeScript `ElementType` Cost**: `ElementType` is a large union of all `JSX.IntrinsicElements` keys plus `ComponentType<any>`. TypeScript 7.0 (`tsgo`) handles `Omit<ComponentPropsWithoutRef<C>, ...>` much faster than TS 5.x, though `asChild` remains even lighter for large design systems.

---

## 6. Performance, Bundling & React Compiler

- **Zero Runtime Overhead**: `PolymorphicProps<C, P>` is erased at compile time; at runtime, `Button` is a single function.
- **Compiler Optimization**: Without `forwardRef`, React Compiler 1.0 can inspect and memoize `Button` directly.

---

## 7. Accessibility (a11y) & Usability

- **Semantic Tag Selection**: Polymorphic `<Text as="h1">` vs `<Text as="p">` lets teams maintain visual consistency while preserving proper document heading hierarchy (`h1` -> `h2` -> `h3`) for screen readers (WCAG 2.2 Info and Relationships).
- **Button vs Link Semantics**: Rendering `<Button as="a" href="...">` for navigation ensures right-click "Open in new tab", Cmd/Ctrl+click, and screen reader link lists work natively, while `<Button type="button">` handles in-page actions.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from "@testing-library/react";
import { createRef } from "react";
import { describe, expect, it } from "vitest";
import { Button } from "./Button";

describe("Polymorphic Button", () => {
  it("renders as button by default and anchor when as='a'", () => {
    const anchorRef = createRef<HTMLAnchorElement>();
    const { rerender } = render(<Button type="submit">Save</Button>);
    expect(screen.getByRole("button", { name: "Save" })).toHaveAttribute("type", "submit");

    rerender(
      <Button as="a" ref={anchorRef} href="/pricing">
        Pricing
      </Button>
    );
    const link = screen.getByRole("link", { name: "Pricing" });
    expect(link).toHaveAttribute("href", "/pricing");
    expect(anchorRef.current).toBeInstanceOf(HTMLAnchorElement);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Required `forwardRef` + manual generic component interface casts | Complex `PolymorphicComponentWithRef` wrapper types |
| **React 18** | Same `forwardRef` generic workaround; Radix `asChild` gained popularity | Many teams adopted `asChild` to avoid `forwardRef` + generics |
| **React 19** | `ref` is a standard prop; `PolymorphicProps` works on plain generic functions | Drop `forwardRef` wrappers and pass `ref?: PolymorphicRef<C>` directly |

---

## 10. Security & Hardening

- **Safe `href` on `<Button as="a">`**: Validate dynamic URLs in `domain/` (`https://` or `/`) before passing `docsUrl` to `UpgradeCallout` so `javascript:` payloads cannot be rendered.
- **Avoid Spreading Unvalidated `...rest` from Server Data**: Only spread props originating from TypeScript-checked JSX call sites.

---

## 11. Real-World Case Study

A design system team maintained separate `<Button>`, `<LinkButton>`, and `<RouterLinkButton>` components with duplicated CSS classes. Refactoring:
1. Built `shared/ui/Button.tsx` using `PolymorphicProps<C, ButtonOwnProps>` with React 19 native `ref`.
2. Feature `ui/` components use `<Button type="button">` for actions, `<Button as="a" href="...">` for external links, and `<Button as={RouterLink} to="...">` for internal navigation.
3. `tsc --noEmit` immediately flagged 4 places where `disabled` had been mistakenly passed to anchor links.

---

## 12. Interview Q&A

<details>
<summary>1. What problem do polymorphic components solve in React + TypeScript?</summary>

They let a single styled component render different underlying tags or components (e.g., `<button>`, `<a>`, `<RouterLink>`) via an `as` prop while dynamically type-checking the valid HTML/component attributes and `ref` type for that target.
</details>

<details>
<summary>2. Why must you `Omit` own prop keys from `ComponentPropsWithoutRef&lt;C&gt;`?</summary>

If your component defines a prop whose name matches a native HTML attribute with a different type (like `title: ReactNode` vs native `title?: string`), intersecting them creates an impossible `never` or conflicting type. Omitting `keyof OwnProps | "as"` avoids collisions.
</details>

<details>
<summary>3. How does React 19 simplify polymorphic `ref` typing?</summary>

Before React 19, polymorphic components with `ref` required `React.forwardRef` plus complex type assertions because `forwardRef` erased generic `<C>`. In React 19, `ref?: ComponentPropsWithRef<C>["ref"]` is just a prop on a normal generic function.
</details>

<details>
<summary>4. Why annotate `const Component: ElementType = as ?? "button"` inside the component body?</summary>

Without an explicit `ElementType` annotation, TypeScript tries to resolve `<Component {...rest} />` across an unresolved generic `C`, often triggering a "union type that is too complex to represent" error.
</details>

<details>
<summary>5. What is the `asChild` Slot pattern and when should you prefer it over `as`?</summary>

`asChild` merges props onto the immediate child element (via Radix `<Slot>` or `cloneElement`) instead of taking an `as` prop. It avoids heavy generic TypeScript types and composes cleanly when wrapping third-party components.
</details>

<details>
<summary>6. How does TypeScript reject `&lt;Button as="a" disabled /&gt;`?</summary>

When `as="a"`, `C` is inferred as `"a"`, so `ComponentPropsWithoutRef<"a">` is `AnchorHTMLAttributes<HTMLAnchorElement>`, which does not contain `disabled`. TypeScript reports a compile error.
</details>

<details>
<summary>7. Where do polymorphic components belong in a layered architecture?</summary>

In `shared/ui/` as pure design-system primitives. Feature `ui/` components consume them with domain-mapped props from `model/`.
</details>

<details>
<summary>8. Can polymorphic components hurt TypeScript compiler performance?</summary>

Yes, if overused on deeply nested trees with large prop unions, because `Omit<ComponentPropsWithoutRef<C>, ...>` instantiates for every usage. Reserve polymorphism for core primitives (`Button`, `Text`, `Box`) or use `asChild`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Polymorphic `Heading` Component</summary>

Build a `Heading` defaulting to `"h2"` that accepts `as?: "h1" | "h2" | "h3" | "h4"` and `children: ReactNode`.

```tsx
import type { ComponentPropsWithoutRef, ReactNode } from "react";

type HeadingTag = "h1" | "h2" | "h3" | "h4";
type HeadingProps<C extends HeadingTag = "h2"> = {
  as?: C;
  children: ReactNode;
} & Omit<ComponentPropsWithoutRef<C>, "as" | "children">;

export function Heading<C extends HeadingTag = "h2">({
  as,
  children,
  ...rest
}: HeadingProps<C>) {
  const Tag: HeadingTag = as ?? "h2";
  return <Tag {...rest}>{children}</Tag>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): `PolymorphicRef&lt;C&gt;` Type Helper</summary>

Write and test `PolymorphicRef<"button">` and `PolymorphicRef<"a">` to confirm their inferred ref types.

```ts
import type { ComponentPropsWithRef, ElementType } from "react";

export type PolymorphicRef<C extends ElementType> = ComponentPropsWithRef<C>["ref"];
type BtnRef = PolymorphicRef<"button">; // React.Ref<HTMLButtonElement> | undefined
type LinkRef = PolymorphicRef<"a">;     // React.Ref<HTMLAnchorElement> | undefined
```
</details>

<details>
<summary>Exercise 3 (Medium): Collision-Safe `Badge` Component</summary>

Create a polymorphic `Badge` with `color: "neutral" | "brand"` that safely omits native `color` from `ComponentPropsWithoutRef<C>`.

```tsx
import type { ComponentPropsWithoutRef, ElementType, ReactNode } from "react";

type BadgeOwnProps = { color?: "neutral" | "brand"; children: ReactNode };
type BadgeProps<C extends ElementType> = BadgeOwnProps & { as?: C } &
  Omit<ComponentPropsWithoutRef<C>, keyof BadgeOwnProps | "as">;

export function Badge<C extends ElementType = "span">({
  as,
  color = "neutral",
  children,
  ...rest
}: BadgeProps<C>) {
  const Tag: ElementType = as ?? "span";
  return <Tag data-color={color} {...rest}>{children}</Tag>;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Polymorphic `Button` with Custom `RouterLink`</summary>

Render `<Button as={RouterLink} to="/billing">` and verify that `to` is required while `href` is rejected.

```tsx
import type { ReactNode } from "react";

function RouterLink({ to, children }: { to: string; children: ReactNode }) {
  return <a href={to}>{children}</a>;
}

// <Button as={RouterLink} to="/billing">Billing</Button>  // ✅
// <Button as={RouterLink} href="/billing">Billing</Button> // ❌ 'to' missing, 'href' invalid
```
</details>

<details>
<summary>Exercise 5 (Hard): Minimal `asChild` Slot Component</summary>

Implement a `Box` component supporting `asChild?: boolean` that merges `className` onto its single child element when `asChild` is `true`.

```tsx
import { cloneElement, isValidElement, type ReactElement, type ReactNode } from "react";

export function Box({
  asChild = false,
  className,
  children,
}: {
  asChild?: boolean;
  className?: string;
  children: ReactNode;
}) {
  if (asChild && isValidElement<{ className?: string }>(children)) {
    return cloneElement(children as ReactElement<{ className?: string }>, {
      className: [className, children.props.className].filter(Boolean).join(" "),
    });
  }
  return <div className={className}>{children}</div>;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Vitest Polymorphic Ref & Role Test</summary>

Write a Vitest test verifying that `<Text as="label" htmlFor="name-id">Name</Text>` renders a `<label>` with `for="name-id"`.

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { Text } from "./Text";

describe("Text", () => {
  it("renders semantic label with htmlFor", () => {
    render(
      <>
        <Text as="label" htmlFor="name-id">Name</Text>
        <input id="name-id" />
      </>
    );
    expect(screen.getByLabelText("Name")).toBeInTheDocument();
  });
});
```
</details>

---

**Navigation:** [← Previous: Typing Refs and Props in React 19](./06-typing-refs-and-props-in-19.md) | [Module Index](./README.md) | Next: —
