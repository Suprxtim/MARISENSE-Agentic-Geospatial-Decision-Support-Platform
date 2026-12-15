# MARISENSE / ORCA

**An AI-powered marine intelligence and geospatial decision-support platform.**

MARISENSE combines weather and ocean data, geofencing, and a conversational AI assistant to help users explore marine conditions. The React dashboard, branded **ORCA**, pairs an interactive map with streamed advisories and structured environmental metrics.

## Features

- **Multi-agent analysis:** LangGraph coordinates marine, weather, geospatial, and risk analysis, followed by language formatting and map-layer generation.
- **Context-aware conversations:** Session history and query rewriting resolve follow-up questions using earlier locations and requests.
- **Marine and weather data:** Open-Meteo integrations retrieve wind, waves, sea surface temperature, and ocean currents.
- **Ocean biology layers:** A local Copernicus NetCDF dataset supplies chlorophyll and phytoplankton values for potential fishing zone (PFZ) indicators.
- **Geofencing:** Point and bounding-box queries check restricted-zone intersections and distances using Shapely and PyProj.
- **Interactive dashboard:** React Leaflet displays map layers, selected locations and areas, and environmental metrics alongside the chat.
- **Streaming responses:** FastAPI sends model output, tool events, and generated map layers through Server-Sent Events (SSE).
- **Language selection:** English and Hindi are available in the base dashboard; the `optimizations` branch also offers Gujarati, Tamil, and Bengali.
- **Voice and PWA support:** The `optimizations` branch adds audio input, text-to-speech playback, and a Vite PWA configuration.

## Architecture

```mermaid
flowchart TD
    UI[React + Leaflet dashboard] --> API[FastAPI chat API]
    API --> Rewrite[Context-aware query rewriting]
    Rewrite --> Router{Intent routing}
    Router -->|Marine query| Marine[Marine data]
    Marine --> Weather[Weather data]
    Weather --> Geo[Geospatial checks]
    Geo --> Risk[Risk synthesis]
    Router -->|General conversation| Chat[Conversational response]
    Risk --> Language[Language formatting]
    Chat --> Language
    Language --> Vis[Map-layer generation]
    Vis --> SSE[SSE events and response]
    SSE --> UI
    Ocean[Open-Meteo + local Copernicus data] --> Marine
    Forecast[Open-Meteo weather] --> Weather
    Zones[GeoJSON zone fixtures] --> Geo
```

The marine analysis stages execute sequentially. Groq-hosted language models handle routing, tool argument extraction, synthesis, and visualization; Shapely and PyProj perform the geometric calculations.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, React Leaflet, Leaflet, Lucide React |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| AI orchestration | LangGraph, LangChain, ChatGroq |
| Geospatial processing | Shapely, PyProj, GeoJSON |
| Scientific data | NumPy, xarray, NetCDF |
| External data | Open-Meteo weather and marine APIs, local Copernicus Marine dataset |

## Local setup

You need Python 3.10 or later, Node.js with npm, and a Groq API key with access to the models configured in `src/agents/`. Internet access is required for model requests, weather data, and map tiles.

### 1. Clone the repository

```powershell
git clone --branch optimizations https://github.com/Suprxtim/MARISENSE---Agentic-AI-Powered-Marine-Intelligence-Geospatial-Decision-Support-Platform.git
cd MARISENSE---Agentic-AI-Powered-Marine-Intelligence-Geospatial-Decision-Support-Platform
```

### 2. Install backend dependencies

From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install requests numpy xarray netCDF4
```

The second install command supplies libraries used by the data loaders that are currently missing from `requirements.txt`. Dependency versions are not fully pinned.

On the `optimizations` branch, also install `geopy`, `edge-tts`, and `python-multipart` for place-name lookup and voice endpoints:

```powershell
python -m pip install geopy edge-tts python-multipart httpx
```

Create a `.env` file in the repository root:

```dotenv
GROQ_API_KEY=your_groq_api_key
```

The `.env` file is ignored by Git. Keep the key on the backend.

### 3. Add optional Copernicus data

Place your dataset at `copernicus.nc` in the repository root. The loader expects `chl` and `phyc` variables with `time`, `depth`, `latitude`, and `longitude` dimensions, and reads the first time and depth slices.

The dataset is excluded from Git and is not bundled. Without it, Copernicus-backed biology values and the chlorophyll map layer are unavailable; the weather integrations and fixture-based geofencing can still be used. Biological-data coverage depends on the supplied dataset; the code is oriented toward the Gujarat coast.

### 4. Start the API

```powershell
python -m uvicorn src.api.main:app --reload --host 127.0.0.1 --port 8000
```

API documentation is available at `http://127.0.0.1:8000/docs` and the health endpoint at `http://127.0.0.1:8000/health`.

### 5. Start the frontend

The current repository does not include a frontend `package.json` or lockfile: the root `.gitignore` excludes JSON files except the marine and weather fixtures. For a local setup, initialize the frontend manifest and install its imported packages:

```powershell
cd frontend
npm init -y
npm install react react-dom leaflet react-leaflet lucide-react
npm install --save-dev vite @vitejs/plugin-react
npm install --save-dev vite-plugin-pwa
npx vite
```

Open the local URL printed by Vite, typically `http://localhost:5173`. The frontend currently calls `http://127.0.0.1:8000` directly. The locally generated manifest and lockfile remain ignored under the existing Git rules.

## Example queries

- "What are the marine conditions at latitude 22.5, longitude 69.2?"
- "Check whether 22.4, 67.6 is near a restricted zone."
- "Analyze the area from latitude 22.0 to 22.8 and longitude 68.5 to 69.5."
- Follow up with "What is the wave height there?" to reuse the conversation's location.

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/chat` | Return a completed assistant response |
| `POST` | `/api/chat/stream` | Stream model output, tool events, and map layers over SSE |
| `POST` | `/api/transcribe` | Process uploaded audio on the `optimizations` branch |
| `POST` | `/api/tts` | Generate speech on the `optimizations` branch |
| `GET` | `/api/map-data/chlorophyll` | Return points from the local chlorophyll grid |
| `GET` | `/health` | Return API service status |

Example chat request body:

```json
{
  "query": "What are the marine conditions at 22.5, 69.2?",
  "target_language": "English",
  "session_id": "demo-session"
}
```

Reuse `session_id` for follow-up questions. Conversation history is stored in process memory, retains up to 10 messages per session, and resets when the API restarts. The streaming endpoint emits `data:` events and finishes with `data: [DONE]`.

## Project structure

```text
frontend/                    React dashboard and interactive map
src/api/main.py              FastAPI routes and SSE streaming
src/agents/orchestrator.py   LangGraph workflow and intent routing
src/agents/                  Domain analysis, language, and visualization
src/tools/data_tools.py      Marine and weather retrieval tools
src/tools/copernicus_loader.py
                             Local NetCDF loading and spatial lookup
mock_geofence_data.geojson   Demonstration restricted-zone geometries
mock_marine_data.json        Reference marine locations
mock_weather_data.json       Reference weather fixtures
test_geospatial.py          Model-backed geospatial smoke checks
netcdf_to_json.py            NetCDF conversion utility
geotiff_to_json.py           GeoTIFF conversion utility
```

## Validation and current limitations

Run `python test_geospatial.py` from the root for the existing geospatial smoke checks. This script calls Groq models, requires an API key, and prints results for three locations; it is not an automated assertion-based test suite. The GeoTIFF conversion utility additionally requires `rasterio`.

- Restricted-zone geometries are demonstration fixtures, not an authoritative boundary dataset.
- PFZ indicators use chlorophyll thresholds and are heuristic, rather than validated catch predictions.
- Follow-up rewriting preserves time references, but the data tools currently retrieve current conditions rather than date-specific forecasts.
- Live data availability depends on upstream APIs, geographic coverage, and network connectivity.
- Authentication, persistent session storage, and production deployment configuration are not implemented. CORS currently permits all origins.
- No latency, accuracy, or user-impact benchmark is published in this repository.

This project is a decision-support prototype. Its generated advisories and fixture boundaries should not be used as the sole basis for navigation or fishing safety decisions.

## License

[MIT](LICENSE) — Copyright (c) 2026 SUPRATIM HALDAR.
