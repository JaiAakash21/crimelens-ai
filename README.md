# CrimeLens AI

[![CI](https://github.com/JaiAakash21/crimelens-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/JaiAakash21/crimelens-ai/actions/workflows/ci.yml)

A hackathon prototype for reporting incidents, visualizing reported events, classifying incident descriptions, identifying geographic concentrations and estimating route-level risk. The risk scores and route suggestions are decision-support estimates, not verified crime predictions or guarantees of personal safety.

## What it contains

- **Mobile app:** Expo / React Native interface for incident reporting, history and a map.
- **Dashboard:** Next.js, React Query and Leaflet/CARTO for reported incidents, hotspots, trends and user management.
- **API:** FastAPI with Pydantic schemas and service/route separation, Supabase authentication/database/storage, Gemini classification, DBSCAN hotspot clustering, a historical risk engine and OSRM routing.
- **Database:** SQL schema, storage setup and demo seed scripts in `packages/database/`.

```mermaid
flowchart LR
    M[Expo mobile] --> A[FastAPI REST API]
    D[Next.js dashboard] --> A
    A --> S[Supabase auth / database / storage]
    A --> G[Gemini classification]
    A --> H[Hotspot clustering / risk scoring]
    A --> O[OSRM routing]
```

## Run locally

Use Python 3.12, [uv](https://docs.astral.sh/uv/), and Node.js 24. The backend test suite does not require real credentials. To run the interactive application, create a development Supabase project, run the schema and storage migrations in order, and obtain a development Gemini API key. Seed data is optional; do not use production or personal incident records for a demo.

### Backend

```bash
cd backend
uv sync --locked --no-install-project
cp .env.example .env
# Fill in your development keys in .env.
uv run --no-sync uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp` if needed. The documented `DEBUG=true` development setting enables [Swagger UI](http://localhost:8000/docs). The health endpoint is `/api/v1/health`. Never expose the Supabase service key or Gemini key in frontend environment files.

### Dashboard

```bash
cd apps/dashboard
npm ci
npm run dev
```

Open http://localhost:3000. The default backend is `http://localhost:8000/api/v1`; set `NEXT_PUBLIC_API_URL` locally if the API is hosted elsewhere.

### Mobile

```bash
cd apps/mobile
npm ci
cp .env.example .env
npx expo start
```

Set `EXPO_PUBLIC_API_URL` to your reachable development backend (including `/api/v1`). For an Android emulator use the emulator's host alias; for a physical device, use the development computer's LAN address and a trusted local network. Restart Expo after changing the environment. Do not put secrets in an Expo public environment variable.

## Tests and CI

```bash
cd backend
uv sync --locked --no-install-project
uv run --no-sync pytest -q
```

The backend suite exercises incident reporting, classification, geospatial utilities, hotspot clustering and risk scoring. It mocks authentication and external services where required. CI also typechecks both frontend apps against their committed npm lockfiles (`npm ci`, then `npx tsc --noEmit`), audits the dashboard production dependencies, and builds the dashboard.

CI does not validate a live Supabase project, real Gemini responses, mobile builds or real-world route safety. Deployment and operational security are not implied by a passing test suite.

## Repository layout

```text
backend/
  api/
    routers/            HTTP endpoints
    services/           Classification, clustering, scoring, routing
    models/             Pydantic schemas
  tests/
apps/
  dashboard/            Next.js admin interface
  mobile/               Expo app
packages/
  database/              SQL migrations and seed data
```
