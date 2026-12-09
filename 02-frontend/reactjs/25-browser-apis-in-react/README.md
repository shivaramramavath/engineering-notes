# 25 — Browser APIs in React

Modern React applications constantly synchronize with external browser systems—DOM observers (`IntersectionObserver`, `ResizeObserver`, `MutationObserver`), media queries, storage, clipboard, URL history, Web Workers, Top Layer dialogs/popovers, `inert` focus management, and high-frequency scroll/pointer events.

This module teaches how to wrap every major Browser API into **SSR-safe, StrictMode-safe, tear-free** hooks in `shared/dom-hooks/` (using `useSyncExternalStore` for external stores and `useEffect` + cleanups for imperative resources), wire them cleanly in `model/` view-models, keep `ui/` components 100% pure (props in, events out), and verify them across both **Vitest 5.1** and **Playwright Chromium**.

---

## What You'll Be Able to Do After This Module

- **Subscribe Tear-Free to Browser State**: Use `useSyncExternalStore` with `getServerSnapshot` for `online`, `matchMedia`, `visibilityState`, `fullscreenElement`, `localStorage`, and `BroadcastChannel`.
- **Use Observers & Performance Primitives Properly**: Wrap `IntersectionObserver`, `ResizeObserver`, `MutationObserver`, passive listeners, `requestAnimationFrame`, `requestIdleCallback`, and `scheduler.yield()` without leaks or jank.
- **Offload Heavy Work**: Run TypeScript Web Workers and `OffscreenCanvas` safely in Vite 8 and React 19 StrictMode.
- **Master Modern Native UI & Input APIs**: Build accessible experiences with `react-dropzone`, `nuqs` v2.10.3 URL state, Pointer Events (`setPointerCapture`), `useHotkey` (`useEffectEvent`), React 19 boolean `inert`, `<dialog>.showModal()`, `popover="auto"`, and CSS Anchor Positioning.
- **Test Across Boundaries**: Separate fast Vitest unit/hook tests (`ui/` props-only, `renderHook` with fakes) from Playwright real-browser verification.

---

## Module Syllabus

| # | Note | Key Topics & APIs | Layer Focus |
| :---: | :--- | :--- | :--- |
| 00 | [00-browser-apis-and-the-external-system-model.md](./00-browser-apis-and-the-external-system-model.md) | External system mental model, `useSyncExternalStore` vs `useEffect`, SSR & StrictMode | `shared/dom-hooks/` & `model/` |
| 01 | [01-intersection-observer.md](./01-intersection-observer.md) | `IntersectionObserver`, lazy loading, infinite scroll sentinels, `rootMargin` | `shared/dom-hooks/` + `ui/` |
| 02 | [02-react-intersection-observer-library.md](./02-react-intersection-observer-library.md) | `react-intersection-observer` v11, `useInView`, `<InView>`, triggerOnce | `shared/dom-hooks/` + `model/` |
| 03 | [03-resize-observer.md](./03-resize-observer.md) | `ResizeObserver`, container queries vs JS sizing, `react-resize-detector` | `shared/dom-hooks/` + `ui/` |
| 04 | [04-mutation-observer-use-cases.md](./04-mutation-observer-use-cases.md) | `MutationObserver`, third-party DOM widgets, attribute/subtree observation | `shared/dom-hooks/` |
| 05 | [05-matchmedia-and-user-preference-hooks.md](./05-matchmedia-and-user-preference-hooks.md) | `window.matchMedia`, `prefers-color-scheme`, `prefers-reduced-motion`, hydration | `shared/dom-hooks/` + `state/` |
| 06 | [06-page-visibility-and-window-focus.md](./06-page-visibility-and-window-focus.md) | `document.visibilityState`, `visibilitychange`, `focus`/`blur`, pausing polling | `shared/dom-hooks/` + `model/` |
| 07 | [07-online-offline-and-network-information.md](./07-online-offline-and-network-information.md) | `navigator.onLine`, `online`/`offline` events, `NetworkInformation` progressive enhancement | `shared/dom-hooks/` + `ui/` |
| 08 | [08-storage-hooks-with-usesyncexternalstore.md](./08-storage-hooks-with-usesyncexternalstore.md) | `localStorage` / `sessionStorage`, `storage` event, Zod validation, SSR safety | `shared/dom-hooks/` + `domain/` |
| 09 | [09-broadcastchannel-and-multi-tab-sync.md](./09-broadcastchannel-and-multi-tab-sync.md) | `BroadcastChannel`, cross-tab auth/cart sync, echo prevention | `state/` + `model/` |
| 10 | [10-clipboard-and-web-share.md](./10-clipboard-and-web-share.md) | `navigator.clipboard.writeText`, `navigator.share`, user-gesture & HTTPS rules | `shared/dom-hooks/` + `ui/` |
| 11 | [11-geolocation-and-the-permissions-api.md](./11-geolocation-and-the-permissions-api.md) | `navigator.geolocation`, `navigator.permissions.query`, cleanup & error states | `shared/dom-hooks/` + `model/` |
| 12 | [12-notifications-and-push-overview.md](./12-notifications-and-push-overview.md) | `Notification.requestPermission`, Service Worker Push overview, permission UX | `model/` + `ui/` |
| 13 | [13-fullscreen-and-pointer-lock.md](./13-fullscreen-and-pointer-lock.md) | `requestFullscreen`, `requestPointerLock`, `Escape` sync via `useSyncExternalStore` | `shared/dom-hooks/` + `ui/` |
| 14 | [14-idle-callbacks-and-scheduler-apis.md](./14-idle-callbacks-and-scheduler-apis.md) | `requestIdleCallback`, `scheduler.postTask`, `scheduler.yield`, Safari fallback | `shared/dom-hooks/` + `model/` |
| 15 | [15-web-workers-and-offscreencanvas-in-react.md](./15-web-workers-and-offscreencanvas-in-react.md) | Vite 8 module workers, transferables, `OffscreenCanvas` StrictMode `WeakSet` guard | `shared/dom-hooks/` + `domain/` |
| 16 | [16-file-api-drag-and-drop-and-react-dropzone.md](./16-file-api-drag-and-drop-and-react-dropzone.md) | `File`, `URL.createObjectURL` + `revokeObjectURL`, HTML5 DnD, `react-dropzone` | `domain/` + `model/` + `ui/` |
| 17 | [17-history-url-state-and-nuqs.md](./17-history-url-state-and-nuqs.md) | History API (`pushState`/`replaceState`/`popstate`), `nuqs` v2.10.3 parsers & testing | `state/` + `model/` + `ui/` |
| 18 | [18-pointer-events-and-gesture-hooks.md](./18-pointer-events-and-gesture-hooks.md) | Pointer Events, `setPointerCapture`, `touch-action: none`, `pointercancel` | `shared/dom-hooks/` + `ui/` |
| 19 | [19-keyboard-shortcuts-and-hotkeys.md](./19-keyboard-shortcuts-and-hotkeys.md) | `useHotkey`, `useEffectEvent`, `e.isComposing` IME guard, editable-target guard | `shared/dom-hooks/` + `model/` |
| 20 | [20-focus-management-and-inert.md](./20-focus-management-and-inert.md) | React 19 boolean `inert`, `useFocusReturn`, roving `tabIndex`, `preventScroll` | `shared/dom-hooks/` + `ui/` |
| 21 | [21-popover-dialog-and-anchor-positioning.md](./21-popover-dialog-and-anchor-positioning.md) | `<dialog>.showModal()`, `popover="auto"`, `onToggle`, CSS Anchor Positioning | `shared/dom-hooks/` + `ui/` |
| 22 | [22-scroll-and-resize-performance.md](./22-scroll-and-resize-performance.md) | `{ passive: true }` listeners, `requestAnimationFrame` coalescing, `ResizeObserver` | `shared/dom-hooks/` + `ui/` |
| 23 | [23-writing-a-browser-hook-checklist.md](./23-writing-a-browser-hook-checklist.md) | 10-point checklist: SSR, hydration, StrictMode, cached snapshots, layer rules | `shared/dom-hooks/` |
| 24 | [24-testing-browser-api-hooks.md](./24-testing-browser-api-hooks.md) | Vitest (`renderHook`, `vi.stubGlobal`, `StrictMode`) vs Playwright Chromium matrix | `tests/` + `e2e/` |

---

## Architectural Layer Placement

```text
src/
├── shared/
│   ├── dom-hooks/   ◀── Neutral browser-API hooks (0 feature/domain imports)
│   └── ui/          ◀── Pure design-system components (props in, events out)
└── features/<feature>/
    ├── domain/      ◀── Pure TS validation (file rules, URL/storage Zod schemas)
    ├── state/       ◀── URL state (nuqs), BroadcastChannel sync
    ├── model/       ◀── View-models composing dom-hooks + state + domain
    └── ui/          ◀── Pure presentational views (0 browser-hook/store imports)
```

---

## Related Modules

- **Hook Primitives & `useSyncExternalStore`**: [`03-hooks/`](../03-hooks/README.md)
- **Accessibility & WCAG 2.2**: [`08-accessibility/`](../08-accessibility/README.md)
- **Performance & INP**: [`14-performance/`](../14-performance/README.md)
- **Testing & Playwright**: [`18-testing-and-debugging/`](../18-testing-and-debugging/README.md)
