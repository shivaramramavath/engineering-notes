# 21 — Specializations & Domain Architectures

The earlier modules cover what nearly every React application needs. **Specializations** are deep architectural guides for specialized product domains that carry heavy bundle, GPU, network, or editor-engine complexity. Adopt them only when the domain is core to your product.

> **Architecture Rule:** Every specialization in this module follows strict 6-layer separation (`domain/`, `api/`, `state/`, `model/`, `ui/`, `shared/`). Heavy SDKs (Yjs, MapLibre, Tiptap, Dexie, streaming clients, or React Flow stores) live behind `api/` + `model/`, while `ui/` components remain **strictly presentational** (props in, events out).

---

## Sub-Modules & Domain Notes

### Sub-Module 1: Animation & Gesture Systems (`animation/` — 19 Notes)

Full syllabus in [animation/README.md](./animation/README.md) covering **Motion v15 (`motion/react`)** and **React 19.3 `<ViewTransition>`**:

| Range | Topics Covered | Entry Point |
| :--- | :--- | :--- |
| `00`–`05` | `motion/react` setup, primitives, springs, variants, `layoutId`, `AnimatePresence` | [00-motion-overview-and-package-names.md](./animation/00-motion-overview-and-package-names.md) |
| `06`–`11` | Gestures (`drag`, `whileHover`), `useScroll`, `useAnimate`, `MotionValue`, SVG paths, `Reorder` | [06-gestures-hover-tap-drag.md](./animation/06-gestures-hover-tap-drag.md) |
| `12`–`18` | `<ViewTransition>`, GPU/layout thrash, `reducedMotion`, `ui/`-only Motion, FSMs, testing, CSS vs Motion vs GSAP | [12-page-transitions-vs-the-view-transitions-api.md](./animation/12-page-transitions-vs-the-view-transitions-api.md) |

---

### Sub-Module 2: Node-Based Workflow Editors (`react-flow/` — 5 Notes)

Full syllabus in [react-flow/README.md](./react-flow/README.md) covering **React Flow v12 (`@xyflow/react`)**:

| # | Note | Focus |
| :---: | :--- | :--- |
| 00 | [00-nodes-and-edges.md](./react-flow/00-nodes-and-edges.md) | Core graph data model, viewport, `<ReactFlow>` setup |
| 01 | [01-custom-nodes-and-edges.md](./react-flow/01-custom-nodes-and-edges.md) | Custom React node components, handles, SVG edge paths |
| 02 | [02-node-state.md](./react-flow/02-node-state.md) | Controlled graph state, serialization, undo/redo |
| 03 | [03-connection-validation.md](./react-flow/03-connection-validation.md) | Cycle prevention, port type validation (`isValidConnection`) |
| 04 | [04-drag-and-drop.md](./react-flow/04-drag-and-drop.md) | Palette drag-and-drop with `screenToFlowPosition()` |

---

### Standalone Domain Guides (`05`–`11`)

| # | Specialization Area | Description | Industry Standard Tooling |
| :---: | :--- | :--- | :--- |
| 05 | [Data Visualization](./05-data-visualization-recharts-visx.md) | Declarative charts vs low-level D3 SVG primitives, responsive containers, a11y | Recharts / Visx |
| 06 | [Geospatial Mapping](./06-maps-with-leaflet-maplibre.md) | Raster tiles vs WebGL vector tiles, marker clustering, GeoJSON layers | Leaflet / MapLibre GL |
| 07 | [Rich Text Editing](./07-rich-text-tiptap-lexical.md) | Headless document models, custom React node views, schema validation | Tiptap / Lexical |
| 08 | [Progressive Web Apps (PWA)](./08-pwa-and-offline-first.md) | Service Workers, Workbox caching, IndexedDB offline-first sync | `vite-plugin-pwa` / Dexie.js |
| 09 | [Real-Time Collaboration](./09-realtime-collaboration-crdt-yjs.md) | CRDTs (`Y.Map`, `Y.Array`), `Awareness` cursors, offline partition merge | Yjs / `y-websocket` |
| 10 | [Generative AI Chat UIs](./10-ai-chat-uis-streaming.md) | Token streaming, incomplete markdown recovery, `AbortController`, Generative UI | Vercel AI SDK (`@ai-sdk/react`) / `ReadableStream` |
| 11 | [3D Graphics & WebGL](./11-canvas-three-fiber-overview.md) | Custom R3F reconciler, `useFrame`, `<Suspense>` GLTF loading, `<instancedMesh>` | React Three Fiber / `@react-three/drei` |

---

## Decision Framework: When to Adopt a Specialization

1. **Core product vs cosmetic decoration**: A workflow builder justifies `@xyflow/react`; a button hover needs 2 lines of CSS.
2. **Platform capabilities first**: Native CSS `@starting-style`, `<ViewTransition>`, and `<progress>` often replace heavy dependencies.
3. **Hidden costs**: Evaluate bundle size (`three` ~170 KB gzipped), WebGL/Canvas accessibility obligations, and testing complexity.
4. **React 19.3 compatibility**: Every library indexed above is verified compatible with React 19.3, Vite 8.4, and TypeScript 7.0.

---

## Prerequisites

- [Performance Engineering](../14-performance/README.md) — frame budgets, memoization, and bundle splitting
- [Accessibility Guidelines](../08-accessibility/README.md) — WCAG 2.2 obligations for canvases, 3D scenes, and live streams
- [Custom Renderers & Reconcilers](../16-advanced-react/04-custom-renderers-reconciler.md) — foundation for React Three Fiber and Tiptap node views
