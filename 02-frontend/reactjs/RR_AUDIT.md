# React Track Pre-Rewrite Audit (`RR_AUDIT.md`)

> **Audited:** 2026-12-08 | **Notes Scanned:** 271 | **Stray `README (N).md`:** 0

## 1. Summary Findings
- **Layer Violations (Fat Components):** 31 notes mix UI JSX with `useQuery`/`useMutation`/`useForm`/`fetch`/`localStorage`/`useNavigate` without `ui/` + `model/` separation.
- **Length Out of Bounds (<120 or >900 lines):** 29 notes.
- **Broken Relative Links:** 0 notes.
- **Untagged Code Fences:** 67 notes.
- **Missing Prev/Next Footer:** 270 notes.

## 2. Per-File Audit Table (Sorted Weakest First)

| File | Lines | Missing Headings | Layer Violations | Broken Links | Pre-Score (/22) | Key Issues |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `00-setup/02-vite.md` | 113 | 13 | 0 | 0 | 6 | Needs layered rewrite & real verified output |
| `00-setup/04-react-devtools.md` | 99 | 13 | 0 | 0 | 6 | Needs layered rewrite & real verified output |
| `03-hooks/04-useRef.md` | 191 | 13 | 0 | 0 | 6 | forwardRef without legacy tag |
| `07-styling/04-theming-and-dark-mode.md` | 365 | 13 | 1 | 0 | 6 | fat-component layer violation (UI mixes data/store/form/router) |
| `00-setup/00-javascript-for-react.md` | 180 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `00-setup/03-project-structure.md` | 150 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `00-setup/05-typescript-and-linting-setup.md` | 181 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `01-fundamentals/00-thinking-in-react.md` | 137 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `01-fundamentals/01-jsx.md` | 173 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `01-fundamentals/02-components-and-props.md` | 179 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `01-fundamentals/03-children-and-composition.md` | 163 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `01-fundamentals/04-conditional-rendering.md` | 167 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `01-fundamentals/05-lists-and-keys.md` | 173 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `01-fundamentals/06-events.md` | 204 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `01-fundamentals/07-forms-basics.md` | 204 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `02-state-and-rendering/00-state-and-snapshots.md` | 170 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `02-state-and-rendering/01-state-updates-and-batching.md` | 205 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `02-state-and-rendering/02-state-structure-and-lifting.md` | 204 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `02-state-and-rendering/03-rendering.md` | 177 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `02-state-and-rendering/04-component-lifecycle.md` | 137 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `02-state-and-rendering/05-state-preservation-and-reset.md` | 203 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `03-hooks/00-hook-rules.md` | 189 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `03-hooks/01-useState.md` | 177 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `03-hooks/02-useEffect.md` | 216 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `03-hooks/03-you-might-not-need-an-effect.md` | 266 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `03-hooks/05-useContext.md` | 185 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `03-hooks/06-useReducer.md` | 214 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `03-hooks/07-useMemo-and-useCallback.md` | 174 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `03-hooks/08-useLayoutEffect.md` | 144 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `03-hooks/09-custom-hooks.md` | 194 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `03-hooks/10-hook-recipes.md` | 360 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `04-typescript-with-react/02-typing-hooks.md` | 287 | 13 | 0 | 0 | 7 | forwardRef without legacy tag |
| `04-typescript-with-react/03-generics.md` | 308 | 13 | 0 | 0 | 7 | forwardRef without legacy tag |
| `05-component-design/00-component-api-design.md` | 313 | 13 | 0 | 0 | 7 | forwardRef without legacy tag |
| `06-forms/05-form-submission-and-errors.md` | 271 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `09-ui-components/01-component-variants.md` | 175 | 13 | 0 | 0 | 7 | forwardRef without legacy tag |
| `09-ui-components/05-command-palette.md` | 222 | 13 | 1 | 0 | 7 | fat-component layer violation (UI mixes data/store/form/router) |
| `09-ui-components/06-form-controls.md` | 200 | 13 | 1 | 0 | 7 | fat-component layer violation (UI mixes data/store/form/router) |
| `09-ui-components/07-data-tables.md` | 299 | 13 | 1 | 0 | 7 | fat-component layer violation (UI mixes data/store/form/router) |
| `09-ui-components/08-toasts-and-notifications.md` | 164 | 13 | 1 | 0 | 7 | fat-component layer violation (UI mixes data/store/form/router) |
| `10-routing/02-dynamic-routes-and-params.md` | 198 | 13 | 1 | 0 | 7 | fat-component layer violation (UI mixes data/store/form/router) |
| `10-routing/04-route-protection.md` | 182 | 13 | 1 | 0 | 7 | fat-component layer violation (UI mixes data/store/form/router) |
| `11-api-integration/01-axios.md` | 183 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `11-api-integration/02-api-client.md` | 243 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `13-state-management/02-reducer-and-context-pattern.md` | 280 | 13 | 1 | 0 | 7 | fat-component layer violation (UI mixes data/store/form/router) |
| `14-performance/05-bundle-optimization.md` | 228 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `15-concurrent-and-modern-react/07-server-components-and-ssr.md` | 254 | 13 | 1 | 0 | 7 | fat-component layer violation (UI mixes data/store/form/router) |
| `17-react-internals/00-fiber-architecture.md` | 194 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `17-react-internals/03-scheduler-and-lanes.md` | 181 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `18-testing-and-debugging/01-vitest.md` | 319 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `18-testing-and-debugging/04-mocking-and-msw.md` | 305 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `18-testing-and-debugging/06-e2e-testing-playwright.md` | 379 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `18-testing-and-debugging/07-debugging.md` | 209 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `19-production/00-environment-variables.md` | 269 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `19-production/02-deployment.md` | 206 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `19-production/03-docker.md` | 156 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `19-production/04-ci-cd.md` | 273 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `19-production/07-performance-monitoring.md` | 224 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `19-production/08-production-checklist.md` | 197 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `20-frontend-architecture/01-layered-architecture.md` | 290 | 13 | 1 | 0 | 7 | fat-component layer violation (UI mixes data/store/form/router) |
| `20-frontend-architecture/02-api-architecture.md` | 236 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `20-frontend-architecture/03-error-handling-architecture.md` | 279 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `20-frontend-architecture/04-scaling-large-applications.md` | 262 | 13 | 0 | 0 | 7 | Needs layered rewrite & real verified output |
| `21-specializations/react-flow/01-custom-nodes-and-edges.md` | 233 | 13 | 1 | 0 | 7 | fat-component layer violation (UI mixes data/store/form/router) |
| `_libraries/zod.md` | 104 | 0 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `00-setup/01-node-and-npm.md` | 142 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `04-typescript-with-react/00-typing-components-and-props.md` | 259 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `04-typescript-with-react/01-typing-events.md` | 237 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `04-typescript-with-react/04-utility-types.md` | 268 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `04-typescript-with-react/05-advanced-typing-patterns.md` | 302 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `05-component-design/01-composition-patterns.md` | 255 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `05-component-design/02-compound-components.md` | 247 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `05-component-design/03-legacy-component-patterns.md` | 242 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `06-forms/00-controlled-and-uncontrolled-inputs.md` | 242 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `06-forms/01-form-validation.md` | 288 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `06-forms/02-react-hook-form.md` | 342 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `06-forms/03-dynamic-forms.md` | 305 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `06-forms/04-multi-step-forms.md` | 275 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `06-forms/06-file-upload.md` | 323 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `07-styling/00-css-essentials.md` | 323 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `07-styling/01-css-modules.md` | 273 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `07-styling/02-tailwindcss.md` | 271 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `07-styling/03-responsive-design.md` | 226 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `07-styling/05-styling-approaches-compared.md` | 286 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `08-accessibility/00-semantic-html.md` | 284 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `08-accessibility/01-aria.md` | 251 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `08-accessibility/02-keyboard-and-focus-management.md` | 333 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `08-accessibility/03-screen-readers.md` | 268 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `08-accessibility/04-accessibility-checklist.md` | 232 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `09-ui-components/00-shadcn-ui.md` | 186 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `09-ui-components/02-dialogs-and-modals.md` | 227 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `09-ui-components/03-dropdowns-and-menus.md` | 186 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `09-ui-components/04-tabs.md` | 143 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `09-ui-components/09-design-system.md` | 226 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `10-routing/00-react-router.md` | 167 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `10-routing/01-nested-routes-and-layouts.md` | 196 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `10-routing/03-navigation.md` | 209 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `10-routing/05-route-data-loading.md` | 258 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `10-routing/06-search-filter-and-url-state.md` | 201 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `11-api-integration/00-fetch.md` | 218 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `11-api-integration/03-authentication.md` | 186 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `11-api-integration/04-refresh-token-flow.md` | 218 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `11-api-integration/05-api-error-handling.md` | 212 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `11-api-integration/06-realtime-communication.md` | 253 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `11-api-integration/07-graphql-and-trpc-clients.md` | 654 | 13 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `11-api-integration/08-sse-and-streaming.md` | 672 | 13 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `11-api-integration/09-oauth-oidc-spa-flows.md` | 639 | 13 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `12-server-state/00-server-vs-client-state.md` | 123 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `12-server-state/01-fetching-data.md` | 191 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `12-server-state/02-loading-and-error-states.md` | 214 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `12-server-state/03-tanstack-query.md` | 290 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `12-server-state/04-caching-and-synchronization.md` | 238 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `12-server-state/05-mutations.md` | 222 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `12-server-state/06-optimistic-updates.md` | 228 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `12-server-state/07-pagination-and-infinite-queries.md` | 279 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `12-server-state/08-tanstack-query-v5-suspense.md` | 562 | 13 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `12-server-state/09-ssr-hydration-prefetching.md` | 501 | 13 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `13-state-management/00-choosing-state-management.md` | 150 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `13-state-management/01-context-patterns-and-performance.md` | 200 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `13-state-management/03-zustand.md` | 296 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `13-state-management/04-redux-toolkit.md` | 279 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `13-state-management/05-jotai-atomic-state.md` | 518 | 13 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `14-performance/00-profiling-and-measuring.md` | 204 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `14-performance/01-rendering-performance.md` | 222 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `14-performance/02-memoization.md` | 228 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `14-performance/03-code-splitting-and-lazy-loading.md` | 238 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `14-performance/04-virtualization.md` | 212 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `14-performance/06-network-performance.md` | 227 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `15-concurrent-and-modern-react/00-concurrent-rendering.md` | 154 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `15-concurrent-and-modern-react/01-transitions.md` | 202 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `15-concurrent-and-modern-react/02-useDeferredValue.md` | 175 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `15-concurrent-and-modern-react/03-suspense.md` | 182 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `15-concurrent-and-modern-react/04-error-boundaries.md` | 224 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `15-concurrent-and-modern-react/05-react-19-features.md` | 274 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `15-concurrent-and-modern-react/06-react-compiler.md` | 179 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `16-advanced-react/00-portals.md` | 183 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `16-advanced-react/01-refs-and-imperative-handles.md` | 275 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `16-advanced-react/02-external-stores.md` | 261 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `16-advanced-react/03-internationalization.md` | 294 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `16-advanced-react/05-flight-protocol-server-dom.md` | 455 | 13 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `17-react-internals/01-reconciliation.md` | 237 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `17-react-internals/02-how-hooks-work.md` | 283 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `17-react-internals/04-event-system.md` | 191 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `18-testing-and-debugging/00-testing-fundamentals.md` | 247 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `18-testing-and-debugging/02-component-testing-with-rtl.md` | 329 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `18-testing-and-debugging/03-hook-testing.md` | 213 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `18-testing-and-debugging/05-integration-testing.md` | 244 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `19-production/06-error-monitoring-and-logging.md` | 262 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `20-frontend-architecture/00-feature-based-architecture.md` | 273 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `20-frontend-architecture/05-cra-to-vite-migration.md` | 445 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `21-specializations/animation/00-css-transitions-and-animations.md` | 250 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `21-specializations/animation/01-framer-motion.md` | 290 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `21-specializations/animation/02-layout-animations.md` | 235 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `21-specializations/animation/03-gestures.md` | 205 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `21-specializations/animation/04-animation-performance-and-accessibility.md` | 232 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `21-specializations/react-flow/00-nodes-and-edges.md` | 249 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `21-specializations/react-flow/02-node-state.md` | 267 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `21-specializations/react-flow/03-connection-validation.md` | 293 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `21-specializations/react-flow/04-drag-and-drop.md` | 278 | 13 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `22-projects/01-todo-with-persistence.md` | 284 | 0 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `22-projects/04-movie-explorer.md` | 373 | 0 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `22-projects/12-design-system-storybook.md` | 193 | 0 | 0 | 0 | 8 | forwardRef without legacy tag |
| `23-interview/02-rendering-and-internals.md` | 100 | 0 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `23-interview/03-state-management.md` | 66 | 0 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `23-interview/06-react-router.md` | 46 | 0 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `23-interview/08-testing.md` | 31 | 0 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `23-interview/10-architecture.md` | 39 | 0 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `23-interview/11-frontend-system-design.md` | 38 | 0 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `24-cheatsheets/00-react.md` | 99 | 0 | 0 | 0 | 8 | forwardRef without legacy tag |
| `24-cheatsheets/03-react-router.md` | 70 | 0 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `24-cheatsheets/05-forms-rhf-zod.md` | 92 | 0 | 1 | 0 | 8 | fat-component layer violation (UI mixes data/store/form/router) |
| `24-cheatsheets/07-tailwind.md` | 49 | 0 | 0 | 0 | 8 | Needs layered rewrite & real verified output |
| `_libraries/date-fns.md` | 99 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `_libraries/react-hook-form.md` | 160 | 0 | 1 | 0 | 9 | fat-component layer violation (UI mixes data/store/form/router) |
| `_libraries/react-router.md` | 131 | 0 | 1 | 0 | 9 | fat-component layer violation (UI mixes data/store/form/router) |
| `_libraries/recharts.md` | 117 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `_libraries/redux-toolkit.md` | 145 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `_libraries/shadcn-ui.md` | 152 | 0 | 0 | 0 | 9 | forwardRef without legacy tag |
| `_libraries/tanstack-query.md` | 175 | 0 | 1 | 0 | 9 | fat-component layer violation (UI mixes data/store/form/router) |
| `_libraries/testing-library.md` | 119 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `_libraries/zustand.md` | 124 | 0 | 1 | 0 | 9 | fat-component layer violation (UI mixes data/store/form/router) |
| `13-state-management/06-xstate-and-state-machines.md` | 658 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `13-state-management/07-signals-vs-react-state.md` | 427 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `14-performance/07-react-compiler-in-practice.md` | 465 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `14-performance/08-web-workers-with-react.md` | 553 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `15-concurrent-and-modern-react/08-view-transitions-api.md` | 583 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `16-advanced-react/04-custom-renderers-reconciler.md` | 611 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `16-advanced-react/06-micro-frontends-module-federation.md` | 462 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `17-react-internals/05-compiler-transforms-internals.md` | 468 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `18-testing-and-debugging/08-vitest-browser-mode.md` | 526 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `19-production/01-build.md` | 215 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `19-production/05-security.md` | 242 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `19-production/09-csp-and-xss-hardening.md` | 439 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `21-specializations/05-data-visualization-recharts-visx.md` | 610 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `21-specializations/06-maps-with-leaflet-maplibre.md` | 550 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `21-specializations/07-rich-text-tiptap-lexical.md` | 588 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `21-specializations/08-pwa-and-offline-first.md` | 594 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `21-specializations/09-realtime-collaboration-crdt-yjs.md` | 560 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `21-specializations/10-ai-chat-uis-streaming.md` | 588 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `21-specializations/11-canvas-three-fiber-overview.md` | 539 | 13 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/02-kanban-board-dnd.md` | 273 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/03-expense-tracker-dashboard.md` | 209 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/05-e-commerce-storefront.md` | 310 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/06-blog-with-markdown.md` | 217 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/07-admin-dashboard.md` | 315 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/08-realtime-chat.md` | 214 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/09-notes-pwa-offline.md` | 186 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/10-form-builder.md` | 224 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/11-ai-chat-ui-streaming.md` | 170 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/13-flow-editor-react-flow.md` | 170 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/14-social-feed-infinite-scroll.md` | 232 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `22-projects/15-job-board-search-filters.md` | 208 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `23-interview/00-react-fundamentals.md` | 131 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `23-interview/01-hooks.md` | 96 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `23-interview/04-performance.md` | 58 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `23-interview/05-typescript-react.md` | 91 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `23-interview/07-tanstack-query.md` | 57 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `23-interview/09-accessibility.md` | 57 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `24-cheatsheets/01-hooks.md` | 91 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `24-cheatsheets/02-typescript-react.md` | 76 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `24-cheatsheets/04-tanstack-query.md` | 68 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `24-cheatsheets/06-zustand.md` | 72 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `24-cheatsheets/08-shadcn-ui.md` | 59 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `24-cheatsheets/09-testing.md` | 73 | 0 | 0 | 0 | 9 | Needs layered rewrite & real verified output |
| `_libraries/dnd-kit.md` | 147 | 0 | 0 | 0 | 10 | Needs layered rewrite & real verified output |
| `_libraries/framer-motion.md` | 138 | 0 | 0 | 0 | 10 | Needs layered rewrite & real verified output |
| `_libraries/i18next.md` | 148 | 0 | 0 | 0 | 10 | Needs layered rewrite & real verified output |
| `_libraries/msw.md` | 123 | 0 | 0 | 0 | 10 | Needs layered rewrite & real verified output |
| `_libraries/radix-ui.md` | 121 | 0 | 0 | 0 | 10 | Needs layered rewrite & real verified output |
| `_libraries/storybook.md` | 145 | 0 | 0 | 0 | 10 | Needs layered rewrite & real verified output |
| `_libraries/tailwind.md` | 123 | 0 | 0 | 0 | 10 | Needs layered rewrite & real verified output |
| `_libraries/tanstack-table.md` | 163 | 0 | 0 | 0 | 10 | Needs layered rewrite & real verified output |
| `23-interview/12-coding-challenges.md` | 171 | 0 | 0 | 0 | 10 | Needs layered rewrite & real verified output |
| `_libraries/socket.io-react-hook.md` | 474 | 0 | 0 | 0 | 11 | Needs layered rewrite & real verified output |
| `00-setup/08-strict-mode-and-dev-behaviours.md` | 475 | 0 | 1 | 0 | 13 | fat-component layer violation (UI mixes data/store/form/router) |
| `00-setup/09-monorepo-setup-for-react.md` | 396 | 0 | 0 | 0 | 13 | Needs layered rewrite & real verified output |
| `03-hooks/11-useId.md` | 911 | 0 | 0 | 0 | 13 | Needs layered rewrite & real verified output |
| `03-hooks/12-useSyncExternalStore.md` | 756 | 0 | 1 | 0 | 13 | fat-component layer violation (UI mixes data/store/form/router) |
| `03-hooks/15-useOptimistic.md` | 932 | 0 | 0 | 0 | 13 | Needs layered rewrite & real verified output |
| `04-typescript-with-react/07-polymorphic-components.md` | 733 | 0 | 0 | 0 | 13 | forwardRef without legacy tag |
| `05-component-design/05-slots-and-asChild-pattern.md` | 645 | 0 | 0 | 0 | 13 | forwardRef without legacy tag |
| `06-forms/08-tanstack-form-overview.md` | 872 | 0 | 1 | 0 | 13 | fat-component layer violation (UI mixes data/store/form/router) |
| `10-routing/07-react-router-v7-library-vs-framework.md` | 524 | 0 | 1 | 0 | 13 | fat-component layer violation (UI mixes data/store/form/router) |
| `10-routing/08-tanstack-router-type-safe.md` | 584 | 0 | 1 | 0 | 13 | fat-component layer violation (UI mixes data/store/form/router) |
| `00-setup/06-react-versions-and-upgrade-guide.md` | 528 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `00-setup/07-bundlers-compared-vite-rspack-turbopack.md` | 454 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `01-fundamentals/08-jsx-transform-and-compilation.md` | 415 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `01-fundamentals/09-component-purity-and-side-effects.md` | 458 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `02-state-and-rendering/06-state-colocation-and-derived-state.md` | 578 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `02-state-and-rendering/07-immutable-updates-with-immer.md` | 541 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `02-state-and-rendering/08-render-phases-render-vs-commit.md` | 499 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `02-state-and-rendering/09-strict-mode-double-rendering.md` | 511 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `03-hooks/13-useImperativeHandle.md` | 826 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `03-hooks/14-useInsertionEffect.md` | 686 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `03-hooks/16-useActionState.md` | 883 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `03-hooks/17-useFormStatus.md` | 671 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `03-hooks/18-use-hook.md` | 728 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `03-hooks/19-useEffectEvent.md` | 643 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `04-typescript-with-react/06-typing-refs-and-props-in-19.md` | 730 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `05-component-design/04-headless-and-render-props.md` | 828 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `05-component-design/06-state-reducer-pattern.md` | 812 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `05-component-design/07-hooks-as-services.md` | 715 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `06-forms/07-react-19-form-actions.md` | 745 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `06-forms/09-zod-schemas-shared-with-forms.md` | 592 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `07-styling/06-tailwind-v4-changes-and-theming.md` | 593 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `07-styling/07-css-in-js-status-zero-runtime.md` | 578 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `08-accessibility/05-accessible-radix-and-react-aria.md` | 647 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `08-accessibility/06-testing-accessibility-playwright.md` | 540 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `09-ui-components/10-tanstack-table-deep-dive.md` | 821 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `09-ui-components/11-drag-and-drop-dnd-kit.md` | 656 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
| `09-ui-components/12-floating-ui-popovers.md` | 749 | 0 | 0 | 0 | 14 | Needs layered rewrite & real verified output |
