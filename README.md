# SmartTour Backend POC

This repository tracks the backend and related assets for a proof-of-concept (POC) smart tourism platform. The goal of the POC is to demonstrate an end-to-end flow across data collection, analytics, and user experiences within four to six weeks.

## Key Results
- **KR-1 Digital Twin (lite):** Static city map with simulated crowd heatmap and a simple visitor surge slider.
- **KR-2 Forecasting (lite):** Baseline daily visitor forecast using sample historical data and events.
- **KR-3 Unified Mobile App (MVP):** React tourist app with onboarding, interest selection, itinerary stub, badges, and alerts.
- **KR-4 IoT Integration (simulated):** Ingest mock footfall and air-quality data into BigQuery and surface near real-time tiles on the dashboard.
- **KR-5 Pilot Narrative:** Stakeholder click-through demo script.

## Architecture Overview
### Data Collection Layer
- React Tourist App → Flask API (`/auth`, `/profile`, `/itinerary`, `/events`, `/badges`, `/telemetry`)
- IoT Simulator → Flask `/ingest/telemetry` (JSON batch)

### Data Integration & Storage (GCP)
- Cloud Run (Flask API), Cloud Load Balancer, Cloud CDN (React static hosting)
- Cloud SQL (Postgres) for app entities; BigQuery for telemetry and analytics
- Optional Pub/Sub streaming; Cloud Storage for assets
- Secret Manager, Cloud IAM, VPC Serverless Connector

### AI & Analytics Layer
- Forecast: BigQuery SQL plus a basic Python model
- Itinerary/Reco: Rule-based plus popularity score
- Digital Twin: Hourly crowd density tiles

### Engagement & Experience Layer
- Tourist React App: itinerary, map, alerts, rewards
- Admin React Dashboard: map with crowd density, forecast panel, events, and "nudge" suggestions

## GCP Resource Plan
- 2× Cloud Run services (`api-poc`, `admin-backend`)
- 1× Cloud Storage bucket (`tourism-poc-web`)
- 1× Cloud SQL (Postgres)
- 1× BigQuery dataset `poc_telemetry`
- Secret Manager (DB credentials, API keys)
- Maps/Places API for base maps and POIs

## Repository Structure
```
phoenix-poc/
  backend/ (Flask)
    app.py
    routes/
      auth.py, itinerary.py, events.py, badges.py, telemetry.py
    models/ (SQLAlchemy)
    services/ (forecast.py, reco.py, tiles.py)
    db/ (migrations)
    tests/
  web-app/ (React - Tourist UI)
    src/pages/{Home,Itinerary,Map,Rewards,Profile}
    src/components/{AttractionCard,MapView,BadgeList}
  admin-dashboard/ (React - Admin UI)
    src/pages/{Overview,Forecast,Crowd,Events}
    src/components/{DensityMap,KPIBar,ScenarioPanel}
  infra/
    cloudbuild.yaml (optional), run.tf (if using Terraform)
  data/
    samples/{telemetry.csv, events.json, attractions.json}
```

## Data Model Summary
### Postgres Tables
- `users(id, name, lang, interests[])`
- `attractions(id, name, lat, lng, category, popularity_score)`
- `events(id, title, start_time, end_time, venue, category)`
- `badges(id, name, rule_json)`
- `user_badges(user_id, badge_id, earned_at)`
- `itineraries(id, user_id, day, plan_json)`

### BigQuery Tables
- `telemetry(device_id, ts, lat, lng, aqi, footfall)`
- `daily_visitors(date, site_id, visitors)`
- `forecasts(date, site_id, yhat, yhat_lower, yhat_upper)`

## API Endpoints (v0)
- `POST /auth/login`
- `GET /attractions`
- `GET /events?date=...`
- `POST /itinerary/generate`
- `GET /badges`
- `POST /badges/claim`
- `POST /ingest/telemetry`
- `GET /analytics/heatmap?window=1h`
- `GET /forecast/daily?site_id=...`

## Frontend Features
- **Tourist App:** Home, Itinerary, Map with live density overlay, Rewards, Alerts
- **Admin Dashboard:** KPIs, Crowd density map, Forecast panel, Scenario slider, Nudges

## Sprint Plan
1. **Sprint 0 – Foundations:** Repos, CI, environments, service accounts, DB schema, sample data.
2. **Sprint 1 – Backend Core:** Flask scaffolding, telemetry ingest, heatmap aggregation.
3. **Sprint 2 – Tourist App MVP:** React app shell, itinerary generator, badges.
4. **Sprint 3 – Admin Dashboard MVP:** Dashboard shell, forecast, scenario slider.
5. **Sprint 4 – Polish & Demo:** Crowd avoidance nudges, content seeding, security pass, demo dry-run.

## Demo Highlights
- Tourist selects interests and receives a one-day itinerary.
- Live crowd alert suggests alternative with discount.
- Badge earned for visiting eco-trail.
- Admin sees surge on heatmap, applies `+20%` scenario, and publishes diversion nudge.
- Forecast panel highlights upcoming festival surge.

## Risks & Mitigations
- **Data availability for forecasts:** Seed with public data and synthetic baselines.
- **Maps API quota/costs:** Cache tiles and restrict geofences.
- **Security & PII:** No PII in POC; use Secrets Manager and role scoping.
- **IoT feed unavailable:** Simulator with realistic bursts or pre-baked replay files.
- **Stakeholder alignment on KPIs:** Confirm KPIs upfront.

## KPIs for POC
- TTFI < 2s (cached)
- Itinerary generation < 800ms
- Alert CTR > 25% (demo cohort)
- API p95 < 300ms; heatmap API < 1s
- Forecast MAPE < 20%
- ≥3 badges earned per demo user

## Next Steps
- Stand up Cloud Run service with Flask `/healthz`
- Initialize Postgres and BigQuery; load sample telemetry
- Push React app shell to Cloud Storage
- Deliver wireframes for sign-off
- Share `.env.example` and onboarding instructions

## Approvals Needed
- Confirm POC city and hotspots
- Branding and logo pack
- Maps/Places API key
- Initial events list (next 30–60 days)
- Data governance stance (no PII)

