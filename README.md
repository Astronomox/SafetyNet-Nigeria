# SafetyNet Nigeria

An AI-powered disaster response platform that connects citizens, responders and government agencies during floods, fires, building collapses and other emergencies. Citizens report incidents from their phones, responders see them on a live map, and an AI assistant gives safety guidance in the moment.

## The problem

When disaster hits in Nigeria, information moves through WhatsApp forwards and phone calls. Reports are scattered, unverified and hard to act on, and the people who need help cannot see who is coming or what to do while they wait. SafetyNet puts reporting, verification, alerts and guidance in one place.

## Features

| Area | What it does |
|------|--------------|
| **Report** | Submit an incident with type, description, photos and your location. Uses the camera, microphone and geolocation |
| **Map dashboard** | Live map of incidents and responders around you (Leaflet and Mapbox) |
| **Alerts** | Filterable feed of official and community alerts, with an urgent banner for critical ones |
| **AI chat** | Gemini 2.5 Flash safety assistant for first aid steps, evacuation advice and what to do next |
| **Responder console** | For verified responders to view, verify and update incidents |
| **Library** | Safety guides for common emergencies |
| **Donate** | Support relief efforts |
| **Impact** | Platform statistics and outcomes |
| **History** | Your past reports and their status |
| **Profile** | Operator card, settings and sign out |
| **Auth** | Email and password sign up, Google OAuth, password reset and protected routes |

## Design

The interface uses a "National Ops Console" design system: near black panels, a mint and Nigerian green palette with flare red and amber for severity, Archivo display type, IBM Plex Sans and Mono, sharp corners and corner bracket details. The landing and auth screens sit on a custom WebGL shader (`components/SignalField.tsx`) that draws terrain contours and radar pings. It pauses when off screen, respects reduced motion settings and falls back to a static frame if the GPU cannot compile it.

Navigation is a bottom dock on phones and a 240px side rail on large screens.

## Database

PostgreSQL on Supabase with PostGIS for location queries. The main ideas:

- Every major record (profiles, incidents, reports) has a `geography(Point, 4326)` location, so "alert everyone within 5 km" is a single query
- Raw citizen `incident_reports` are kept apart from verified `incidents`
- Row level security separates citizens, responders and admins
- Tables are ready for Supabase Realtime, so new incidents appear on the map without a refresh

Full details in [`DATABASE_DESIGN.md`](DATABASE_DESIGN.md). Schema and seed files are in `supabase/` and `supa.sql`.

## Run it locally

```bash
git clone https://github.com/Astronomox/SafetyNet-Nigeria.git
cd SafetyNet-Nigeria
pnpm install          # or npm install
```

Create `.env.local`:

```
VITE_GEMINI_API_KEY=your_gemini_key
VITE_MAPBOX_ACCESS_TOKEN=your_mapbox_token
```

Then:

```bash
pnpm dev
```

The Supabase project URL and anon key are set in `services/supabaseClient.ts`. Point them at your own project and run the schema from `supabase/schema.sql`. Auth provider setup is covered in [`AUTH_SETUP.MD`](AUTH_SETUP.MD), and the release checklist in [`DEPLOYMENT_CHECKLIST.md`](DEPLOYMENT_CHECKLIST.md).

## Project structure

```
├── App.tsx               routes and layouts (shell vs full screen)
├── pages/                Landing, Login, Signup, ForgotPassword, Home, Alerts,
│                         Report, MapDashboard, Chat, Responder, Library,
│                         Donate, Impact, History, Profile
├── components/           Shell, SignalField, AuthPanel, Icons
├── services/             authService, geminiService, supabaseClient
├── supabase/             schema.sql, seed.sql
└── types.ts
```

## Stack

React 18, TypeScript, Vite, React Router, Supabase (Auth, Postgres, PostGIS, Realtime), Google Gemini, Leaflet, React Leaflet and Mapbox GL.

Built by [Abdullahi Oriola](https://github.com/Astronomox).
