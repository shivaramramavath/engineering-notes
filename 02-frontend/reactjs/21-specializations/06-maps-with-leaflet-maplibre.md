# Interactive Mapping: Leaflet vs. MapLibre GL in React

- **Topic**: `21-specializations`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 stabilizes GeoJSON/layer style props; MapLibre GL (~200 KB WebGL) should be route-lazy-loaded via `React.lazy`, whereas Leaflet (`react-leaflet`) is ~40 KB gzipped.

---

## 1. Concept Overview

Interactive geospatial mapping powers store locators, logistics trackers, and real-estate portals. Two open-source engines dominate React:

1. **Leaflet (`react-leaflet`)**: Downloads pre-rendered 256x256 PNG/JPG raster tiles and mounts DOM markers. Simple, zero WebGL requirement, ~40 KB, ideal up to ~1,000 markers.
2. **MapLibre GL (`react-map-gl/maplibre`)**: Downloads compressed `.pbf` vector tiles and renders roads, buildings, and 100,000+ clustered points on a single WebGL `<canvas>` via GPU shaders.

```mermaid
flowchart LR
    API["api/: LocationsApiClient"] --> Model["model/: useMapViewModel"]
    Domain["domain/: GeoJSON Zod & bounds math"] --> Model
    State["state/: viewport & selectedId"] --> Model
    Model -->|markers + viewport + callbacks| UI["ui/: StoreMapView (Leaflet / MapLibre)"]
```

In our layered architecture, **coordinate validation, bounding-box filtering, and GeoJSON normalization live in `domain/`**, fetching lives in `api/`, and `ui/` map components are pure presentational wrappers that accept `markers`, `viewport`, and emit `onSelectMarker(id)` / `onViewportChange(next)`.

---

## 2. Key Mechanics & Architecture

| Dimension | Leaflet (`react-leaflet`) | MapLibre GL (`react-map-gl`) |
| :--- | :--- | :--- |
| **Rendering Engine** | DOM `<img>` tiles + SVG/Canvas | Hardware-accelerated WebGL `<canvas>` |
| **Tile Format** | Raster PNG/JPG | Vector Protocol Buffers (`.pbf`) |
| **Camera Control** | 2D pan, discrete zoom | Smooth zoom, 3D pitch, bearing rotation |
| **Marker Capacity** | ~500–1,000 DOM markers | 100,000+ points via GPU layers / Supercluster |
| **Best Used For** | Simple store locators | Dense telemetry, 3D cities, custom themes |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Imperative map instances (`L.Map` / `maplibregl.Map`) mount in `useEffect` after the container `<div>` commits. |
| **Batching Semantics** | Pan/zoom events fire at 60 Hz; throttle or commit viewport state only on `onMoveEnd` so React doesn't re-render every frame. |
| **StrictMode Behavior** | Double-mount in dev creates and destroys the WebGL context twice; ensure cleanup calls `map.remove()` to avoid leaking WebGL contexts. |
| **React Compiler Impact** | Auto-memoizes `initialViewState`, `mapStyle`, and GeoJSON `paint` objects so WebGL layers don't re-upload buffers on unrelated UI updates. |

---

## 3. Real-World Code Examples

### 3.1 `domain/` — Coordinate Validation & GeoJSON Builder

```ts
// src/features/maps/domain/location.ts
import { z } from 'zod';

export const StoreLocationSchema = z.object({
  id: z.string().min(1),
  name: z.string().min(1),
  lat: z.number().min(-90).max(90),
  lng: z.number().min(-180).max(180),
  isOpen: z.boolean(),
});

export type StoreLocation = z.infer<typeof StoreLocationSchema>;

export interface MapViewport {
  readonly latitude: number;
  readonly longitude: number;
  readonly zoom: number;
}

export function toGeoJsonPoints(locations: readonly StoreLocation[]) {
  return {
    type: 'FeatureCollection' as const,
    features: locations.map((loc) => ({
      type: 'Feature' as const,
      id: loc.id,
      properties: { id: loc.id, name: loc.name, isOpen: loc.isOpen },
      geometry: { type: 'Point' as const, coordinates: [loc.lng, loc.lat] as [number, number] },
    })),
  };
}
```

### 3.2 `api/` & `model/` — Fake Client & View-Model Hook

```ts
// src/features/maps/api/locationsClient.ts
import { StoreLocationSchema, type StoreLocation } from '../domain/location';

export interface LocationsApiClient {
  listStores(): Promise<StoreLocation[]>;
}

export function createFakeLocationsClient(): LocationsApiClient {
  return {
    async listStores() {
      return [
        { id: 'sf-1', name: 'Downtown Flagship', lat: 37.7749, lng: -122.4194, isOpen: true },
        { id: 'sf-2', name: 'Mission Depot', lat: 37.7599, lng: -122.4148, isOpen: false },
      ].map((row) => StoreLocationSchema.parse(row));
    },
  };
}
```

```ts
// src/features/maps/model/useMapViewModel.ts
import { useState } from 'react';
import { useQuery } from '@tanstack/react-query';
import type { LocationsApiClient } from '../api/locationsClient';
import type { MapViewport } from '../domain/location';

export function useMapViewModel(client: LocationsApiClient) {
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const [viewport, setViewport] = useState<MapViewport>({
    latitude: 37.7749,
    longitude: -122.4194,
    zoom: 12,
  });

  const { data: stores = [], isLoading } = useQuery({
    queryKey: ['stores'],
    queryFn: () => client.listStores(),
  });

  const selectedStore = stores.find((s) => s.id === selectedId) ?? null;

  return {
    stores,
    selectedStore,
    viewport,
    isLoading,
    onSelectStore: setSelectedId,
    onViewportChange: setViewport,
  };
}
```

### 3.3 `ui/` — Presentational Leaflet & MapLibre Views (Props Only)

```tsx
// src/features/maps/ui/LeafletStoreMapView.tsx
import { MapContainer, TileLayer, CircleMarker, Popup } from 'react-leaflet';

export interface StoreMarkerProps {
  readonly id: string;
  readonly name: string;
  readonly lat: number;
  readonly lng: number;
  readonly isOpen: boolean;
}

interface LeafletStoreMapViewProps {
  stores: readonly StoreMarkerProps[];
  centerLat: number;
  centerLng: number;
  zoom: number;
  onSelectStore: (id: string) => void;
}

export function LeafletStoreMapView({
  stores,
  centerLat,
  centerLng,
  zoom,
  onSelectStore,
}: LeafletStoreMapViewProps) {
  return (
    <div className="h-96 w-full overflow-hidden rounded-xl border" aria-label="Store locations map">
      <MapContainer center={[centerLat, centerLng]} zoom={zoom} className="h-full w-full">
        <TileLayer
          attribution="&copy; OpenStreetMap contributors"
          url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
        />
        {stores.map((store) => (
          <CircleMarker
            key={store.id}
            center={[store.lat, store.lng]}
            radius={8}
            pathOptions={{ color: store.isOpen ? '#16a34a' : '#64748b' }}
            eventHandlers={{ click: () => onSelectStore(store.id) }}
          >
            <Popup>{store.name}</Popup>
          </CircleMarker>
        ))}
      </MapContainer>
    </div>
  );
}
```

### 3.4 Edge Case: MapLibre GPU Clustering & Safe Fallback

```tsx
// src/features/maps/ui/MapLibreClusterView.tsx
import Map, { Source, Layer } from 'react-map-gl/maplibre';

interface MapLibreClusterViewProps {
  geoJsonData: GeoJSON.FeatureCollection;
  latitude: number;
  longitude: number;
  zoom: number;
  styleUrl: string;
  onMoveEnd: (next: { latitude: number; longitude: number; zoom: number }) => void;
}

export function MapLibreClusterView({
  geoJsonData,
  latitude,
  longitude,
  zoom,
  styleUrl,
  onMoveEnd,
}: MapLibreClusterViewProps) {
  return (
    <div className="h-96 w-full overflow-hidden rounded-xl border">
      <Map
        initialViewState={{ latitude, longitude, zoom }}
        mapStyle={styleUrl}
        onMoveEnd={(evt) =>
          onMoveEnd({
            latitude: evt.viewState.latitude,
            longitude: evt.viewState.longitude,
            zoom: evt.viewState.zoom,
          })
        }
      >
        <Source id="stores" type="geojson" data={geoJsonData} cluster clusterMaxZoom={14} clusterRadius={50}>
          <Layer
            id="clusters"
            type="circle"
            filter={['has', 'point_count']}
            paint={{ 'circle-color': '#2563eb', 'circle-radius': 18 }}
          />
          <Layer
            id="unclustered"
            type="circle"
            filter={['!', ['has', 'point_count']]}
            paint={{ 'circle-color': '#16a34a', 'circle-radius': 7 }}
          />
        </Source>
      </Map>
    </div>
  );
}
```

```text
Output:
toGeoJsonPoints([{ id: 'sf-1', name: 'Downtown Flagship', lat: 37.7749, lng: -122.4194, isOpen: true }])
-> coordinates are ordered [lng, lat] = [-122.4194, 37.7749] per RFC 7946 GeoJSON spec.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Updating React state on `onMove` (every frame) | Triggers 60 React re-renders/sec while panning | Commit viewport changes on `onMoveEnd` or debounce in `model/` |
| Mixing `[lat, lng]` (Leaflet) with `[lng, lat]` (GeoJSON) | Inverted coordinates place markers in the ocean | Standardize `domain/` entities with explicit `lat`/`lng` fields and convert in `toGeoJsonPoints` |
| Rendering 5,000 `<Marker>` DOM nodes in Leaflet | DOM layout & hit-testing freeze the main thread | Use MapLibre GPU `<Source cluster>` or `CircleMarker` on Canvas renderer |
| Importing `leaflet/dist/leaflet.css` inside a lazy chunk only when SSR runs | `window is not defined` crash during SSR | Guard map mount behind client-only `React.lazy` or `useEffect` |
| Fetching stores inside `<LeafletStoreMapView>` | Violates `ui/` purity and couples map UI to network | Fetch in `model/` via `LocationsApiClient` and pass `stores` prop |
| Hardcoding Mapbox/MapTiler API keys in `ui/` | Secrets leaked in client bundle & non-configurable | Inject `styleUrl` from `api/`/env config via `model/` |

---

## 5. React Internals: Beneath the Abstraction

Both `react-leaflet` and `react-map-gl` bridge React's declarative Fiber tree to **imperative third-party engines** (`L.Map` / `maplibregl.Map`). React does not manage individual vector tiles or WebGL shaders; instead, `<MapContainer>` creates an opaque host container `<div>` and uses `useEffect` + React Context internally to register layers (`<Source>`, `<Layer>`, `<TileLayer>`) onto the imperative map instance. When React StrictMode mounts, unmounts, and remounts in development, `react-map-gl` must cleanly dispose the WebGL context on unmount or browsers hit the 8–16 active WebGL context limit.

---

## 6. Performance, Bundling & React Compiler

- **Route-level splitting**: MapLibre GL JS is ~200 KB gzipped; wrap `<StoreMapContainer />` in `React.lazy` so non-map routes never download WebGL shaders.
- **Worker offloading**: MapLibre automatically parses `.pbf` vector tiles in a Web Worker, keeping the React main thread free for UI interactions.
- **React Compiler 1.0**: Auto-memoizes `paint` and `layout` style objects passed to `<Layer>`, preventing MapLibre from re-evaluating style expressions on every parent render.

---

## 7. Accessibility (a11y) & Usability

- **Keyboard panning & zooming**: Ensure the map container is focusable (`tabIndex={0}`), supports `+`/`-` zoom and arrow-key panning, and provides visible HTML zoom/reset buttons outside the canvas.
- **Accessible store list companion**: WebGL `<canvas>` elements are opaque to screen readers. Always pair the map with a keyboard-navigable list/sidebar of locations in `ui/` that triggers `onSelectStore(id)`.
- **Touch ergonomics**: Enable `cooperativeGestures` on MapLibre or `scrollWheelZoom={false}` on embedded Leaflet maps so page scrolling doesn't trap users inside the map.

---

## 8. Testing & Verification Patterns

```ts
// src/features/maps/domain/location.test.ts
import { describe, it, expect } from 'vitest';
import { toGeoJsonPoints } from './location';

describe('toGeoJsonPoints', () => {
  it('orders coordinates as [lng, lat] per RFC 7946', () => {
    const fc = toGeoJsonPoints([
      { id: '1', name: 'HQ', lat: 37.77, lng: -122.41, isOpen: true },
    ]);
    expect(fc.features[0]?.geometry.coordinates).toEqual([-122.41, 37.77]);
  });
});
```

```tsx
// src/features/maps/model/useMapViewModel.test.tsx
import { renderHook, waitFor, act } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { describe, it, expect } from 'vitest';
import { createFakeLocationsClient } from '../api/locationsClient';
import { useMapViewModel } from './useMapViewModel';

describe('useMapViewModel', () => {
  it('loads stores and selects one by id', async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );
    const { result } = renderHook(() => useMapViewModel(createFakeLocationsClient()), { wrapper });
    await waitFor(() => expect(result.current.stores).toHaveLength(2));
    act(() => result.current.onSelectStore('sf-2'));
    expect(result.current.selectedStore?.name).toBe('Mission Depot');
  });
});
```

```text
Output:
 ✓ src/features/maps/domain/location.test.ts (1)
 ✓ src/features/maps/model/useMapViewModel.test.tsx (1)
Test Files  2 passed (2)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `react-leaflet` v3 and `react-map-gl` v6 used legacy Context/refs. | Upgrade to `react-leaflet` v5 (React 19 peer) or `react-map-gl` v7/v8. |
| **React 18** | StrictMode double-effects exposed WebGL context leaks in older map wrappers. | Ensure map cleanup calls `.remove()` and use `useEffect` idempotently. |
| **React 19.3** | `ref` as regular prop simplifies custom map control overlays; React Compiler 1.0 stabilizes layer props. | Drop `forwardRef` on custom marker/popup components; use `react-map-gl/maplibre`. |

---

## 10. Security & Hardening

- **Popup XSS**: Never build Leaflet `.bindPopup(\`<b>${userTitle}</b>\`)` with raw HTML strings. Use React `<Popup>{store.name}</Popup>` JSX so React escapes text.
- **Tile & Style URL allowlisting**: Validate tile/style URLs in `domain/` or `api/` config against an HTTPS allowlist to prevent mixed-content or SSRF/tracker injection.

---

## 11. Real-World Case Study

A fleet-tracking dashboard migrated from 3,200 DOM `<Marker>` elements in Leaflet (which took 1.4 s to pan) to MapLibre GL `<Source cluster>` in `ui/` backed by a `domain/toGeoJsonPoints` mapper and `useMapViewModel` in `model/`. Panning stabilized at 60 fps, and swapping the map engine required zero changes to `domain/`, `api/`, or `model/` tests.

---

## 12. Interview Q&A

<details>
<summary>1. What is the fundamental architectural difference between Leaflet and MapLibre GL?</summary>

Leaflet renders 256x256 pre-baked raster PNG tiles and DOM markers, whereas MapLibre GL renders compressed `.pbf` vector geometry on a single WebGL `<canvas>` using client-side GPU shaders.

</details>

<details>
<summary>2. Why does GeoJSON use `[lng, lat]` while Leaflet uses `[lat, lng]`?</summary>

GeoJSON (RFC 7946) follows mathematical `(x, y)` Cartesian order (`[longitude, latitude]`), whereas Leaflet follows traditional geographic `(latitude, longitude)`. Keep explicit `{ lat, lng }` fields in `domain/` to prevent silent coordinate swaps.

</details>

<details>
<summary>3. Why should viewport state update on `onMoveEnd` instead of `onMove`?</summary>

`onMove` fires on every animation frame (~60 Hz). Updating React state on every frame forces 60 React reconciliations per second; `onMoveEnd` commits only when the user finishes panning or zooming.

</details>

<details>
<summary>4. How do you handle 50,000 map markers without freezing the browser?</summary>

Use MapLibre GL's GPU-accelerated `<Source cluster>` or `supercluster` in a Web Worker, never 50,000 DOM `<Marker>` components.

</details>

<details>
<summary>5. How do you test a map feature when JSDOM has no WebGL?</summary>

Test `domain/` GeoJSON/bounds logic in pure Vitest, test `useMapViewModel` via `renderHook` with a fake `LocationsApiClient`, and run real WebGL/tile rendering checks in Playwright Chromium.

</details>

<details>
<summary>6. What causes Leaflet's broken marker icons in Vite?</summary>

Leaflet's default CSS/icon loader relies on legacy Webpack asset URLs. Either use `<CircleMarker>` / custom `divIcon` or import the marker PNGs explicitly as ES modules in Vite.

</details>

<details>
<summary>7. How do you make a map interface accessible under WCAG 2.2?</summary>

Provide a synchronized, keyboard-navigable list of locations alongside the map, HTML zoom/reset controls, and `cooperativeGestures` so scroll-wheel zooming doesn't trap page scrolling.

</details>

<details>
<summary>8. Why must React StrictMode cleanup dispose the map instance?</summary>

Browsers cap active WebGL contexts (typically 8–16 per page). If StrictMode's simulated unmount doesn't call `map.remove()`, contexts leak and subsequent mounts render blank canvases.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Pure Domain Bounding-Box Filter</summary>

Write a pure `domain/` function `filterInBounds(stores, bounds)` that returns only stores inside `{ north, south, east, west }`.

```ts
export function filterInBounds<T extends { lat: number; lng: number }>(
  items: readonly T[],
  b: { north: number; south: number; east: number; west: number },
): T[] {
  return items.filter((i) => i.lat <= b.north && i.lat >= b.south && i.lng <= b.east && i.lng >= b.west);
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Accessible Store List Companion</summary>

Build a `ui/` `<StoreListView>` that highlights the active store with `aria-current="true"` and calls `onSelectStore(id)`.

```tsx
export function StoreListView({
  stores,
  selectedId,
  onSelectStore,
}: {
  stores: readonly { id: string; name: string }[];
  selectedId: string | null;
  onSelectStore: (id: string) => void;
}) {
  return (
    <ul aria-label="Store directory">
      {stores.map((s) => (
        <li key={s.id}>
          <button type="button" aria-current={s.id === selectedId ? 'true' : undefined} onClick={() => onSelectStore(s.id)}>
            {s.name}
          </button>
        </li>
      ))}
    </ul>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Safe Coordinate Schema</summary>

Extend `StoreLocationSchema` with `.refine()` to reject `[0, 0]` ("Null Island") placeholder coordinates from dirty CSV imports.

```ts
import { z } from 'zod';

export const SafeCoordSchema = z
  .object({ lat: z.number().min(-90).max(90), lng: z.number().min(-180).max(180) })
  .refine((c) => !(c.lat === 0 && c.lng === 0), { message: 'Null Island coordinates rejected' });
```

</details>

<details>
<summary>Exercise 4 (Medium): `onMoveEnd` Viewport Sync</summary>

Update `useMapViewModel` to expose `storesInView` derived from `filterInBounds` when `viewport` updates.

```ts
// Inside useMapViewModel: compute bounds from viewport or store lastBounds in state,
// then derive `const storesInView = filterInBounds(stores, bounds)` without duplicating server data.
```

</details>

<details>
<summary>Exercise 5 (Hard): Custom React-Leaflet Icon Without Unpkg CDN</summary>

Configure a Vite-safe `L.divIcon` in `ui/` using pure CSS classes so zero external CDN icon requests are made.

```ts
import L from 'leaflet';

export function createStatusPinIcon(isOpen: boolean) {
  return L.divIcon({
    className: isOpen ? 'map-pin map-pin--open' : 'map-pin map-pin--closed',
    iconSize: [16, 16],
    iconAnchor: [8, 8],
  });
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Lazy-Loaded Map Container with Error Boundary</summary>

Wrap `MapLibreClusterView` in `React.lazy` + `<Suspense>` + an error fallback for devices without WebGL.

```tsx
import { Suspense, lazy } from 'react';
const LazyMap = lazy(() => import('./MapLibreClusterView').then((m) => ({ default: m.MapLibreClusterView })));

export function SafeMapSlot(props: React.ComponentProps<typeof LazyMap>) {
  return (
    <Suspense fallback={<p role="status">Loading interactive map…</p>}>
      <LazyMap {...props} />
    </Suspense>
  );
}
```

</details>

---

**Navigation:** [← Previous: 05 — Data Visualization: Recharts vs. Visx](./05-data-visualization-recharts-visx.md) | [Module Index](./README.md) | [Next: 07 — Rich Text Editing: Tiptap vs. Lexical →](./07-rich-text-tiptap-lexical.md)
