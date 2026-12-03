# CivicLens

A phone-as-dashcam pothole reporter that also **verifies repairs**: a "Fixed" claim from an authority becomes *verified* only when later drives, with image quality good enough to see the road, saw no pothole. A later detection reopens the case with before/after evidence.

## Repository Structure

| Path | Purpose |
|---|---|
| `android/` | Native Kotlin Android app for pothole detection, pass quality sampling, and offline Room outbox |
| `backend/` | FastAPI service for ingest, duplicate merge, severity calculation, verification state machine, and API |
| `core/` | Python package `civiclens_core` (detector wrapper, tracker, gate, signing, replay tool) |
| `ml/` | Datasets, training/export scripts, and evaluation metrics |
| `web/` | Next.js + MapLibre GL frontend for map, evidence, authority claims, and demo mode |
| `db/`, `config/` | Database schema (`db/schema.sql`) and tunable thresholds (`config/thresholds.yaml`) |
| `tools/` | Utility scripts (`export_thresholds.py`, `make_scenario.py`) |
| `openapi.yaml`, `docker-compose.yml`, `Makefile` | API contract and local container/dev setup |

## Quick start

```bash
cp .env.example .env          # fill TEST_INBOX and RESEND_API_KEY (or set EMAIL_PROVIDER=console)
make up                       # PostGIS + MinIO
# backend
cd backend && pip install -e . && uvicorn app.main:app --reload --port 8000
# web
cd web && npm install && npm run dev
# replay a recorded drive as a device
make replay VIDEO=data/drive1.mp4 GPS=data/drive1.gpx
```

Demo mode (`DEMO_MODE=true`) enables `/demo` on the website, `POST /v1/admin/simulate-time` and `POST /v1/admin/reset`.

## Safety and honesty

- Emails go to a test inbox only.
- Replayed or seeded data is labelled as such in the UI.
- Severity is a graded band, never a measurement.
