# AgriOS: crop health, from leaf photo to hotspot map

AgriOS helps farmers and extension officers spot crop disease early. A farmer logs a field or photographs a leaf, a model suggests what is wrong, and every case lands on a shared map with safe next steps. An officer makes the final call.

It is a team prototype built for Smart India Hackathon 2026.

![AgriOS map of farms, cases and pest traps across Tamil Nadu](docs/gis-map.jpg)
<sub>The field app's map with its built-in sample data. Map data © OpenStreetMap contributors.</sub>

## What it does

- **Records the field:** farms, symptoms, photos and pest-trap counts, each with a GPS position.
- **Checks leaf photos:** an EfficientNet-B0 model covers 15 classes across cotton, grape, onion and tomato. The web app runs it inside the browser, so the photo stays on the device.
- **Maps cases:** farms, observations and traps are colour-coded by severity. The API groups nearby cases of the same disease into hotspots.
- **Estimates risk:** rule-based checks combine weather, crop and field history for each disease. They report how suitable conditions are, not a probability.
- **Advises safely:** integrated pest management steps come first, in English and Tamil. Chemical treatment always waits for an officer's approval.
- **Follows up:** officers can approve advice, ask for a field visit or refer a sample to a lab, then track recovery.

## How it fits together

```mermaid
flowchart LR
  F[Farmer app<br/>English and Tamil] --> M
  W[Field and GIS web app] --> M[EfficientNet-B0<br/>ONNX, in the browser]
  C[API clients] --> A[FastAPI server]
  A --> P[EfficientNet-B0<br/>PyTorch]
  A --> K[Treatment knowledge base<br/>and risk rules]
  A --> D[(PostgreSQL + PostGIS)]
```

The two web apps work on their own today and keep their data in the browser. Connecting them to the API is the next step.

## Tech stack

Python · FastAPI · SQLAlchemy · PostgreSQL + PostGIS · PyTorch · ONNX Runtime Web · Leaflet · HTML, CSS and JavaScript · Docker

## Try it

### Web apps (no setup beyond Python)

```bash
git clone https://github.com/PranayViswaraj/AgriOS-Sample.git
cd AgriOS-Sample
python -m http.server 5500
```

- Field and GIS app: http://127.0.0.1:5500/frontend/ (choose **Load sample data** to fill the map)
- Farmer app: http://127.0.0.1:5500/farmer_mobile_app/

### API server

Needs Python 3.11 or 3.12 and Docker. The server looks for its model files one folder above the code, so clone it into a `backend` folder and copy `John's work` beside it (PowerShell):

```powershell
mkdir agrios
cd agrios
git clone https://github.com/PranayViswaraj/AgriOS-Sample.git backend
Copy-Item -Recurse "backend\John's work" .
cd backend
docker compose up -d
py -3.11 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

The API runs at http://127.0.0.1:8000, with interactive docs at http://127.0.0.1:8000/docs.

## API

| Endpoint | What it does |
| :-- | :-- |
| `GET` `POST` `/farms` | List or register farms |
| `GET` `POST` `/field-observations` | List or add field observations |
| `POST /field-observations/with-image` | Add an observation with a photo |
| `GET` `POST` `/pest-traps` | List or add pest-trap counts |
| `GET /hotspots` | Nearby cases grouped by disease |
| `GET /statistics` | Totals by disease and severity |
| `POST /ai/classify-image` | Diagnose a photo and return guidance |
| `POST /ai/forecast-and-case` | Diagnose a photo and open a case for officer review |
| `POST /john-model2/preview` | Run the disease-risk rules on a forecast |

## Model

| | |
| :-- | :-- |
| Architecture | EfficientNet-B0, 224 × 224 input |
| Classes | 15, including a healthy class for each crop |
| Test accuracy | 98.5% |
| Macro F1 | 0.967 |

These are the test results saved with the model in [`model_config.json`](John's%20work/model_config.json). Photos from real fields are usually harder than a test set, which is why an officer reviews each diagnosis.

## Project structure

```
main.py                 FastAPI server: farms, observations, traps, hotspots, AI
john_integration.py     connects the server to the disease-risk rules
predict_mobile1.py      classify one photo from the command line
export_browser_model.py export the model to ONNX for the browser
frontend/               field and GIS web app
farmer_mobile_app/      farmer app (English and Tamil)
John's work/            model weights, risk rules and treatment knowledge base
Thanushka's work/       officer dashboard designs
docker-compose.yml      PostGIS database
```

## Status

This is a prototype, not a production service.

- The API has no login yet, and the database password is for local use only.
- The tiles at the top of the field app, and the officer dashboard designs, show sample numbers.
- Hotspots use a simple distance check. PostGIS spatial queries would be more accurate.

## Team

| | |
| :-- | :-- |
| **Pranay** | GIS map, field and pest inputs, hotspot API |
| **Jothi** | Disease detection model |
| **Sanjana** | Risk forecasting |
| **Sanjay** | Pest management advice |
| **John** | Sign-in, roles and integration |
| **Thanushka** | Officer dashboard |
