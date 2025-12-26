Road Safety App — Comprehensive 
Handover (Dec 2025)
This document is meant to let a new developer (or a new chat/LLM) continue the project with minimal 
context loss.
1) Project Identity
Project name: Road Safety Map Overlay
Tagline: “Google Maps + safety overlay” (risk polygons + reports + crime signals)
Core goal: Show safety context on a map (and later routes) so users can make safer driving decisions.
Core app pillars:
 Risk overlay (polygons; day/night weighting)
 Reports (user pins + moderation)
 Crime signals (seed dataset from articles; plotted as markers via geocoding)
 Search (Google Places Autocomplete)
 Routing (Directions alternatives + route scoring; external navigation fallback)
 Emergency shortcuts (SOS + nearby police/hospital/fuel)
2) Repo + Environment
Repo paths (WSL)
Repo root: ~/projects/road-safety-app
Mobile app: ~/projects/road-safety-app/apps/mobile
Start Supabase local (from repo root)
cd ~/projects/road-safety-app
supabase start
Local URLs:
 Studio: http://127.0.0.1:54323
 API: http://127.0.0.1:54321
Run the mobile app
cd ~/projects/road-safety-app/apps/mobile
pnpm install
pnpm expo start
Important: after route/file structure changes (Expo Router caches routes):
pnpm expo start -c
Editing preference (must follow)
When giving code changes, always provide the exact PowerShell Notepad open command for the file path, 
for example:
$path="\\wsl.localhost\Ubuntu-24.04\home\gw\projects\road-safety
app\apps\mobile\app\(tabs)\map\index.tsx"
notepad $path
Preferred patch style:
 Full-file replacement when things are messy
 Or BLOCK START / BLOCK END replacements (no line-number hunting)
3) Tech Stack (Current)
Mobile
 Expo + React Native + TypeScript
 Expo Router (file-based routing)
 react-native-maps (Google provider)
 TanStack Query (React Query)
Backend
 Supabase (Postgres + REST via /rest/v1)
 Supabase local (via supabase start)
 RLS used on key tables
Google APIs used (must be enabled in Google Cloud)
 Maps SDK for Android
 Maps SDK for iOS
 Places API (Autocomplete + Text Search)
 Directions API
 Optional later: Geocoding, Distance Matrix, Roads
4) Current Directory Structure (with file purposes)
Notes:
 The Map screen was refactored from one massive file to a modular folder.
 Do NOT re-introduce a single huge map file; it breaks maintainability and LLM context.
Monorepo overview (key locations)
road-safety-app/
├── apps/
│   └── mobile/
│       ├── app/                         # Expo Router routes
│       ├── src/                         # libs + helpers used by screens
│       ├── assets/                      # images/fonts if present
│       ├── app.json / eas.json          # expo + build configs (if present)
│       └── package.json                 # pnpm workspace dependency root for 
mobile
├── supabase/
│   ├── migrations/                      # SQL migrations (schema + seed)
│   └── config.toml                      # Supabase local config
└── HANDOVER.md                          # this file
Mobile routing (Expo Router)
apps/mobile/app/
└── (tabs)/
    ├── _layout.tsx                      # Bottom tabs definitions + titles/icons
    ├── safety.tsx                       # Safety screen (summary + explanations)
    ├── report.tsx                       # Create/report incident UI
    ├── settings.tsx                     # Settings screen (toggles etc)
    └── map/
        ├── index.tsx                    # Map screen orchestrator (state wiring)
        ├── styles.ts                    # Centralized styles for map UI
        ├── types/
        │   └── index.ts                 # Shared types for map module (LatLng, 
MapPoly, RouteOption...)
        ├── utils/
        │   ├── mapHelpers.ts            # riskFill/riskLabel + pin colors 
(reports/signals)
        │   ├── geometryHelpers.ts       # 
haversine/pointInPolygon/findAreaRisk/withTimeout/clamp
        │   ├── routeHelpers.ts          # route sampling + scoring helpers
        │   └── scoreHelpers.ts          # scoreLabel + scoreEmoji helpers
        ├── hooks/
        │   ├── useLocation.tsx          # permissions + current position + 
recenter
        │   ├── useMapData.tsx           # React Query: polygons/reports/signals 
fetch
        │   ├── useSignalsGeocoding.tsx  # resolves crime_signals text -> coords 
via Places Text Search
        │   ├── useSafetyScore.tsx       # safety score calc at focus point
        │   └── useRouting.tsx           # directions alt routes + scoring + open 
external nav
        └── components/
            ├── SafetyMapView.tsx        # MapView + polygons + markers + route 
polyline
            ├── SearchBar.tsx            # GooglePlacesAutocomplete wrapper
            ├── TopPills.tsx             # Controls pill + Score pill
            ├── ControlsPanel.tsx        # Overlay toggles + report window + 
pending toggle + debug
            ├── SafetyScorePanel.tsx     # Score breakdown panel
            ├── EmergencyFab.tsx         # SOS + nearby shortcuts + recenter 
button
            ├── RouteSheet.tsx           # Bottom sheet route options + 
navigate/clear/reroute
            └── InfoCard.tsx             # Bottom info card for selected 
poly/report/signal
Mobile src libs (data access + Google integrations)
These are the “API layer” used by the map module and other screens.
apps/mobile/src/lib/
├── crimeSignals.ts                      # fetch crime_signals from Supabase REST 
(public read)
├── directions.ts                        # fetch directions + decode polyline 
(routes)
└── places.ts                            # nearby places + place utilities
Other libs likely exist (depending on repo state):
 riskPolygons.ts (fetch polygons from Supabase)
 reports.ts (fetch reports from Supabase)
 If present, they are used by useMapData.tsx.
5) What Works Right Now (Feature Inventory)
Map + overlay
 Map renders reliably with Google provider
 Polygons overlay renders (Supabase polygons preferred; demo fallback if DB has none)
 Day/Night toggle affects risk weighting
Reports
 Reports markers show on map
 Filter window: 7d / 30d / All
 Moderation filter: verified only OR verified + pending (pending pins are purple)
 Selecting a report shows InfoCard
Search (Places Autocomplete)
 Search suggestions show
 Selecting a place sets destination and triggers routing
 Second/third selection works (search focus/list state controlled in SearchBar component)
Routing (usable, not final)
 Fetches route alternatives via Directions
 Scores routes using polygons + report proximity
 Shows route cards + reroute + clear
 Navigate opens external Google Maps
Signals overlay (crime_signals)
 Toggle Show Signals
 Fetches crime_signals only when enabled
 Resolves signal coords via Google Places Text Search
 Adds markers to map and auto-fits once resolved
 Selecting a signal shows InfoCard details
Emergency shortcuts
 SOS button (placeholder alert)
 Nearby: police / hospital / fuel -> shows POIs and routes to selected
6) Database (Supabase)
Running local Supabase
Start: supabase start
Studio: http://127.0.0.1:54323
Tables (core)
 risk_polygons — Used by map overlay (risk areas).
 reports — Pins with severity + status (pending/verified/hidden) and created_at for window filtering.
 crime_signals — Seed dataset (text-only locations). Geocoded client-side.
crime_signals data model (what’s important)
Typical columns: id, category, area_level, area_name, province, period; metric fields; 
source/source_date/notes; created_at.
Rows with area_level = national_pattern are not mapped (no local coords).
Migrations + seed data
Location: supabase/migrations/
There is a migration that creates and seeds crime_signals:
 RLS enabled
 Public read policy
 UPSERT seed rows by id
7) Environment Variables & Keys
Mobile env file location
apps/mobile/.env
Required:
 EXPO_PUBLIC_SUPABASE_URL
 EXPO_PUBLIC_SUPABASE_ANON_KEY
 EXPO_PUBLIC_GOOGLE_MAPS_API_KEY
Common Google failure modes (and symptoms)
Signals toggled ON but no pins appear:
 Controls show Signals: X, Resolved: 0
 Logs show Places Text Search response REQUEST_DENIED or empty results
Root causes:
 Places API not enabled
 Billing not enabled
 Key restrictions incorrect for Text Search endpoint
 Quota exceeded
Directions failing:
 Errors or empty routes
Root causes:
 Directions API not enabled
 Key restriction wrong
 Billing/quota
Key restriction guidance (practical)
 Mobile key restricted by: Android (package name + SHA1), iOS (bundle ID)
 Server key (future) can be restricted by IP
 Text Search + Directions are web-service endpoints; restrictions must allow them
8) Known Issues & Debug Playbook
I don’t see signals on the map
Checklist:
1.
Toggle Show Signals ON
2. Look at Controls debug line: Signals: X and Resolved: Y
3. If X > 0 and Y = 0: open Expo logs and search for 'Signal geocode failed'
4. If status is REQUEST_DENIED: Google key/API/billing issue
5. If Y > 0 but still not visible: confirm the auto-fit effect exists in map/index.tsx
Emulator location weirdness
 Ensure emulator location services are on
 Set a fixed GPS point in emulator controls
 Relaunch the app after granting permissions
Expo Router route caching
After moving files (like map.tsx -> map/index.tsx):
pnpm expo start -c
9) Tabs Layout Notes (important)
Tabs config file: apps/mobile/app/(tabs)/_layout.tsx
Because Map is a folder route (map/index.tsx), the screen name for Tabs is often: map/index (working 
config).
The title should be forced to “Map” so you don’t see “map/index” in the UI.
10) Development Workflow (daily loop)
From repo root:
supabase start
From apps/mobile:
pnpm install
pnpm expo start
When things look wrong after refactors:
pnpm expo start -c
11) LLM / AI Workflow Rules (non-negotiable)
 Never assume file contents; always edit the file the user actually has.
 Prefer full-file replacements for large refactors.
 Always provide Notepad open commands with WSL path.
 If context drift happens: ask for the real file content or re-sync from the repo.
12) Next Cleanup Tasks (recommended)
 Add .env.example in apps/mobile/ (no secrets; just variable names)
 Document Google Cloud API enablement + restriction checklist
 Confirm Supabase policies for reports create/update (security pass)
 Optional: add 'Signals geocode failures count' debug in ControlsPanel