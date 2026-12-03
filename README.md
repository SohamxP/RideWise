# RideWise

An Android app for comparing ride options using traffic-aware routing and historical fare estimates. It helps users decide whether to ride now, wait or walk to an alternate pickup point.

**RideWise estimates historical NYC base passenger fares, not live Uber or Lyft quotes.** Final prices are shown in the provider apps.

## App Screenshots

<p align="center">
  <img src="screenshots/Welcome.png" width="230" />
  <img src="screenshots/Compare Rides - NYC.png" width="230" />
  <img src="screenshots/Wait And Save.png" width="230" />
</p>

<p align="center">
  <img src="screenshots/Walk Nearby.png" width="230" />
  <img src="screenshots/Profile.png" width="230" />
  <img src="screenshots/Non-NYC Fallback.png" width="230" />
</p>

## Features

- Compare Uber and Lyft fare estimates, route distance and traffic-aware duration.
- Compare later departure times using historical temporal patterns.
- Evaluate nearby pickup points using walking and driving routes.
- Save comparisons with Firebase Authentication and Firestore.
- Outside supported NYC zones, provide routing information and provider links without ML predictions.

## Architecture

```text
Android app (Java)
    -> FastAPI backend (Python / Cloud Run)
        -> Google Routes API
        -> NYC taxi-zone resolver
        -> Uber and Lyft XGBoost models
    -> Firebase Authentication / Firestore
```

## Machine Learning Pipeline

The models use public NYC TLC High Volume For-Hire Vehicle trip records. Provider identifiers are HV0003 (Uber) and HV0005 (Lyft).

1. Clean records and derive route, duration, speed, time and taxi-zone features.
2. Sort records chronologically and split each provider's data into 80% training and 20% validation.
3. Train separate XGBoost regression pipelines and save the models and metrics.

Separate models allow for provider-specific fare patterns. The target is base passenger fare.

## Model Validation Results

The committed metrics contain 1,497,327 total cleaned records and 299,466 held-out validation records.

| Provider | Total rows | Validation rows | MAE | RMSE | R² |
| --- | ---: | ---: | ---: | ---: | ---: |
| Uber | 1,127,859 | 225,572 | $4.90 | $8.95 | 0.835 |
| Lyft | 369,468 | 73,894 | $3.15 | $5.83 | 0.894 |

[Uber metrics](backend/ml/artifacts/uber_metrics.json) · [Lyft metrics](backend/ml/artifacts/lyft_metrics.json)

Displayed prediction ranges use the 80th-percentile absolute error ($7.10 for Uber, $4.22 for Lyft). They are not confidence intervals or guaranteed price bounds.

## Core API Endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Backend and model availability |
| `POST /v1/analyze-trip` | Route and historical fare estimates |
| `POST /v1/wait-and-save` | Compare later departures |
| `POST /v1/walk-nearby` | Compare alternate pickups |

## Tech Stack

- Mobile: Java, Android SDK, Retrofit, Google Places, Firebase.
- Backend: Python, FastAPI, HTTPX, Pydantic.
- ML: XGBoost, scikit-learn, pandas, joblib.
- Geospatial: GeoPandas, Shapely, NYC TLC taxi zones.
- Cloud: Docker, Google Cloud Run, Google Routes API.

## Local Backend Setup

From the repository root:

```bash
cd backend
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python scripts/download_taxi_zones.py
uvicorn app.main:app --reload
```

Configure `GOOGLE_ROUTES_API_KEY` in `backend/.env` before making routing requests. See [backend README](backend/README.md) for data download, training and tests.

## Android Setup

Use Java 17 and Android Studio/SDK. Configure root `local.properties`:

```properties
sdk.dir=/path/to/Android/sdk
MAPS_API_KEY=YOUR_ANDROID_GOOGLE_API_KEY
BACKEND_BASE_URL=https://your-backend-url/
```

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Do not commit real API keys.

## Deployment

The Dockerized FastAPI backend is designed for Google Cloud Run. The fitted model artifacts are in `backend/ml/artifacts/`; raw TLC parquet files are excluded. The Docker build downloads the taxi-zone geometry.

Run backend tests with `pytest -q` in the configured environment.

## Limitations

- Models are calibrated to NYC; other markets receive routing-only results.
- Wait & Save uses historical patterns, not live surge forecasts.
- Alternate pickup savings may differ from the actual provider price.
- Provider apps are the source of truth for booking prices.

Independent educational project; not affiliated with Uber, Lyft, Google or NYC TLC.
