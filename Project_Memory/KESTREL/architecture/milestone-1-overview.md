# Kestrel Dispatch — Milestone 1 Architecture

## Routes
- `/` and `/track` (`src/components/TrackingView.tsx` wrapped in `<Suspense>`): Public no-login seal lookup (`?seal=KD-XXXXX`), full-width live Leaflet map, chain-of-custody card (seal, cargo badge, courier, live ETA, 4-digit handover PIN), timestamped audit timeline, and WhatsApp tracking link copy.
- `/dispatch` (`src/app/dispatch/page.tsx`): Dispatcher Console with New Sealed Dispatch form (preset Harare hubs + custom lat/lng), immediate one-click WhatsApp share card, live fleet map, online courier roster, and manifests table.
- `/rider` (`src/app/rider/page.tsx`): Mobile-first Rider Console with courier switcher, `navigator.geolocation.watchPosition` GPS broadcaster (4s throttle), OSRM-backed "Simulate Harare Route" mode, and one-tap milestone controls gated by 4-digit Handover PIN on delivery.

## Data & Realtime Layer
- `supabase/migrations/20261209000001_kestrel_milestone_1.sql`: Defines `couriers`, `shipments`, and `shipment_events` tables, indexes, constraints, RLS policies, Realtime publication, and Harare seed data (`KD-84920`, `KD-84921`).
- `src/lib/store.tsx` (`KestrelProvider`): Single context providing queries and mutations. Uses Supabase (`src/lib/supabase.ts`) + `postgres_changes` subscriptions when `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are configured; otherwise persists to `localStorage` and broadcasts updates across tabs via `BroadcastChannel('kestrel-dispatch-realtime')`.
- `src/lib/osrm.ts`: Queries `router.project-osrm.org` for street-snapped GeoJSON routes and ETA (with 1.2x Harare inner-city traffic buffer), caching results and falling back to interpolated Haversine routes if offline.
