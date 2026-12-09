# Standing Decisions — Milestone 1

## 1. Direct Leaflet Imperative Wrapper over `react-leaflet`
- **Context:** Next.js 16.5.1 uses React 19.3.1; `react-leaflet` has historically had React 19 peer-dependency friction and awkward imperative animation for smoothly updating a single courier marker without re-rendering polylines.
- **Decision:** Use `leaflet` directly inside a dynamically imported (`ssr: false`) client component (`src/components/LiveMapClient.tsx`) with dedicated layer groups for static pins/routes vs. the moving courier marker.
- **Trade-off:** Slightly more imperative Leaflet code (~230 lines), in exchange for zero React 19 peer warnings, instant marker position updates via `setLatLng`, and clean support for both single-shipment and fleet overview modes.

## 2. `BroadcastChannel` + `localStorage` Fallback for Out-of-the-Box Live Sync
- **Context:** The app must work immediately before Supabase keys are added, including watching a courier move live on `/track` while simulating a Harare route in `/rider`.
- **Decision:** When Supabase env vars are absent (or tables aren't migrated yet), `KestrelProvider` hydrates from `localStorage` and syncs state across open browser tabs via `BroadcastChannel`.
- **Trade-off:** Cross-device sync requires Supabase credentials, but single-machine multi-tab demos work with real-time fidelity immediately.

## 3. Client-Side Seal/PIN Generation for Next.js 16.5 Prerender Compatibility
- **Context:** Next.js 16.5.1 Cache Components / prerendering rejects `Math.random()` called during initial render of client components (`/dispatch`).
- **Decision:** Initialize `/dispatch` form state with deterministic defaults and refresh random seal/PIN values asynchronously on client mount and after submission.
