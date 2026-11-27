<p align="center">
  <img src="assets/readme/hero-banner.svg" alt="THERMALIFT — Digital Twin for CSS & SRP Optimization" width="100%">
</p>

---

<p align="center">
  <strong>THERMALIFT</strong> — Digital Twin for Well-to-Surface Optimization of Cyclic Steam Stimulation (CSS) and Sucker Rod Pump (SRP) Operations for Heavy Oil Wells of Baghewala Field.
</p>

<p align="center">
  <a href="https://github.com/om-bhadauria/thermalift"><img alt="Repository" src="https://img.shields.io/badge/GitHub-om--bhadauria%2Fthermalift-181717?logo=github"></a>
  <a href="https://thermalift.netlify.app/"><img alt="Live Demo" src="https://img.shields.io/badge/Live%20Demo-thermalift.netlify.app-00D4E6?logo=netlify"></a>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.109-009688?logo=fastapi&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1.9-F7931E?logo=scikit-learn&logoColor=white">
  <img alt="Status" src="https://img.shields.io/badge/Status-Prototype%20v1.0-FF8C00">
  <img alt="Data Policy" src="https://img.shields.io/badge/Data-SYNTHETIC%2FDEMO-FF8C00">
</p>

---

## Problem Statement (SIH26120)

**Digital Twin for Well-to-Surface Optimization of Cycle Steam Stimulation (CSS) and Sucker Rod Pump (SRP) Operations for Heavy Oil Wells of Baghewala Field.**

Heavy oil production in the Baghewala field relies on Cyclic Steam Stimulation (CSS) to reduce viscosity and Sucker Rod Pumps (SRP) for artificial lift. Operating these coupled systems efficiently requires balancing steam injection parameters (rate, quality, cycle timing) against SRP operating conditions (SPM, stroke length, VFD frequency) while respecting equipment constraints and minimizing failure risks (rod float, impact loading, gas lock).

THERMALIFT provides a physics-informed digital twin that couples thermal, wellbore, and SRP models with ML-based forecasting and risk prediction to recommend optimal operating settings through constrained optimization.

> **Critical Data Policy:** All data, models, and results in this prototype are **synthetic/demo only**. No real Baghewala field measurements or Oil India operational data have been used. Physics models use analytical correlations with synthetic parameters. ML models are trained on generated data and show overfitting (negative test R²). Optimization weights and constraint bounds are prototype assumptions. **Do not use for actual field decisions.**

---

## Implemented Capabilities

| Capability | Description | Status |
|------------|-------------|--------|
| **Physics Simulation** | Coupled thermal → viscosity → wellbore → SRP pipeline (PipelineEngine) | ✅ Implemented |
| **Thermal Model** | 1D radial heat conduction + convection, analytical CSS cycle temperature response | ✅ Implemented |
| **Viscosity Model** | Modified Andrade/Arrhenius correlation μ(T) from temperature & oil API | ✅ Implemented |
| **Wellbore Model** | Multiphase flow (HEM/drift-flux), pressure drop, holdup, flow regime | ✅ Implemented |
| **SRP Model** | Wave equation rod dynamics, polished rod load, dynamometer card, fillage, efficiency | ✅ Implemented |
| **Risk Model** | Rod float probability, impact loading risk, gas lock risk from SRP state | ✅ Implemented |
| **Production Forecast (ML)** | RandomForestRegressor trained on synthetic data for Qo prediction | ✅ Implemented |
| **Risk Prediction (ML)** | Two RandomForestRegressor models for rod float & impact loading risk | ✅ Implemented |
| **Constrained Optimization** | Deterministic grid search (SciPy) over CSS + SRP parameters with multi-objective scoring | ✅ Implemented |
| **Explainable Recommendations** | Natural language explanation + baseline comparison + constraint satisfaction list | ✅ Implemented |
| **Scenario Comparison** | Baseline vs optimized metric comparison with directional change indicators | ✅ Implemented |
| **Interactive Dashboard** | Real-time simulation + optimization overview with well selection | ✅ Implemented |
| **Synthetic Data Generator** | 5 well configs (BW-001–BW-005), physics-informed ranges, reproducible seeds | ✅ Implemented |

---

## Architecture

<p align="center">
  <img src="assets/readme/architecture.svg" alt="THERMALIFT System Architecture" width="100%">
</p>

### System Layers

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           FRONTEND (React 19 + TS)                          │
│  Dashboard • Simulation • Prediction • Optimization • Models • Data Policy  │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │ REST API (JSON)
                                   ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            BACKEND (FastAPI + Python)                       │
│  /health • /simulation • /prediction • /optimization • /models/status       │
│  PipelineEngine • ML Models • GridSearchOptimizer • Synthetic Data Gen      │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │
               ┌───────────────────┼───────────────────┐
               ▼                   ▼                   ▼
        ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
        │   PHYSICS   │    │     ML      │    │  OPTIMIZER  │
        │  PIPELINE   │    │   MODELS    │    │ (Grid Search)│
        └─────────────┘    └─────────────┘    └─────────────┘
```

### Physics Pipeline (Causal Chain)

```
CSS Parameters → Thermal Response → Temperature Field T(z,t)
                            → Viscosity μ(T) = A·exp(B/(T−C))
                            → Wellbore Fluid State (ρ, P, flow regime)
                            → SRP Load (Polished Rod Load, Fillage, Efficiency)
                            → Production Rate + Risk (Rod Float, Impact Loading)
                            → Optimization Objective → Recommended Settings
```

---

## Product Workflow

<p align="center">
  <img src="assets/readme/product-overview.svg" alt="THERMALIFT Product Workflow" width="100%">
</p>

1. **Select Well** — Choose from 5 synthetic Baghewala wells (BW-001 to BW-005) with distinct reservoir properties, geometry, and pump configurations.
2. **Configure CSS** — Set steam rate (100–350 m³/d), quality (0.65–0.90), injection/soak/production day counts.
3. **Configure SRP** — Set SPM (2–8), stroke length (1.5–4.0 m), VFD frequency (20–55 Hz), wellhead pressure.
4. **Run Physics Simulation** — Deterministic forward pass through coupled models returns complete well state.
5. **ML Prediction** (optional) — Production forecast + risk scores from trained RandomForest models.
6. **Constrained Optimization** — Grid search over parameter space, evaluates candidates via physics + ML, returns best feasible candidate with explanation and baseline comparison.

---

## Screenshots

### Dashboard — Real-time Simulation & Optimization Overview
<p align="center">
  <img src="assets/readme/screenshots/dashboard.png" alt="Dashboard Screenshot" width="100%">
</p>

### Well Simulation — Interactive Physics Parameter Configuration
<p align="center">
  <img src="assets/readme/screenshots/simulation.png" alt="Simulation Screenshot" width="100%">
</p>

### ML Prediction — Production Forecasting & Risk Scores
<p align="center">
  <img src="assets/readme/screenshots/prediction.png" alt="Prediction Screenshot" width="100%">
</p>

### Constrained Optimization — Grid Search with Baseline Comparison
<p align="center">
  <img src="assets/readme/screenshots/optimization.png" alt="Optimization Screenshot" width="100%">
</p>

### Model Status — ML Model Health & Training Metrics
<p align="center">
  <img src="assets/readme/screenshots/models.png" alt="Models Screenshot" width="100%">
</p>

### Data Policy — Explicit Synthetic Data Disclosure
<p align="center">
  <img src="assets/readme/screenshots/about.png" alt="About/Data Policy Screenshot" width="100%">
</p>

---

## Technology Stack

| Layer | Technology | Version |
|-------|------------|---------|
| **Backend Framework** | FastAPI | 0.109 |
| **ASGI Server** | Uvicorn | 0.27 |
| **Validation/Serialization** | Pydantic | 2.5 |
| **Scientific Computing** | NumPy, SciPy, pandas | 2.5, 1.18, 3.0 |
| **Machine Learning** | scikit-learn | 1.9 |
| **Model Persistence** | joblib | 1.6 |
| **Frontend Framework** | React | 19 |
| **Language** | TypeScript | 5.0 |
| **Build Tool** | Vite | 8.3 |
| **Styling** | Tailwind CSS | 4.3 |
| **State/Data Fetching** | TanStack Query | 5.104 |
| **HTTP Client** | Axios | 1.20 |
| **Charts** | Recharts | 3.10 |
| **Icons** | Lucide React | 1.52 |
| **Database (dev)** | SQLite | — |
| **Database (planned)** | PostgreSQL | — |

---

## Local Setup

### Prerequisites
- Python 3.11+
- Node.js 18+
- Git

### Backend
```bash
cd backend
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate

pip install -r requirements.txt
# Or with modern versions (some pinned versions unavailable on Python 3.14):
pip install fastapi uvicorn pydantic pydantic-settings numpy scipy pandas scikit-learn joblib python-dotenv

# Train ML models (generates models/*.joblib)
python -m app.ml.train_models --train-both-risks --output-dir models

# Start API server
uvicorn app.api.main:app --reload --port 8000
```

API will be available at `http://localhost:8000` with docs at `/docs`.

### Frontend
```bash
cd frontend
npm install
npm run dev
```

Frontend will be available at `http://localhost:5173` (proxies API calls to `http://localhost:8000`).

### Verify Installation
```bash
# Health check
curl http://localhost:8000/api/v1/health

# List wells
curl http://localhost:8000/api/v1/simulation/wells

# Run simulation
curl -X POST http://localhost:8000/api/v1/simulation \
  -H "Content-Type: application/json" \
  -d '{"well_id":"BW-001","css_params":{"steam_rate_m3_d":200,"steam_quality":0.8,"injection_days":10,"soak_days":5,"production_days":90},"srp_params":{"spm":5.0,"stroke_length_m":3.0,"vfd_frequency_hz":40.0},"day_in_cycle":5.0,"cycle_num":1,"wellhead_pressure_kpa":500.0}'
```

---

## API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/health` | GET | Service status & data policy |
| `/api/v1/simulation/wells` | GET | List available well configurations |
| `/api/v1/simulation` | POST | Run physics simulation for given parameters |
| `/api/v1/prediction` | POST | ML production forecast & risk prediction |
| `/api/v1/prediction/models/status` | GET | ML model initialization status & metrics |
| `/api/v1/optimization` | POST | Run constrained grid search optimization |
| `/api/v1/optimization/constraints/default` | GET | Default constraint bounds (DEMO) |
| `/api/v1/optimization/weights/default` | GET | Default objective weights (PROTOTYPE) |

All request/response bodies include `"data_source": "SYNTHETIC"` or `"SYNTHETIC_DEMO"` and a disclaimer field.

---

## Synthetic Data & Model Metrics

### Well Configurations (Baghewala Field Typical)

| Well | Depth (m) | Reservoir Temp (°C) | Oil API | Pay Thickness (m) | Permeability (mD) |
|------|-----------|---------------------|---------|-------------------|-------------------|
| BW-001 | 950 | 95 | 12.5 | 18 | 1200 |
| BW-002 | 1100 | 105 | 11.0 | 22 | 800 |
| BW-003 | 850 | 88 | 14.0 | 15 | 1500 |
| BW-004 | 1200 | 110 | 10.5 | 25 | 600 |
| BW-005 | 900 | 92 | 13.0 | 20 | 1000 |

### ML Training Metrics (Synthetic Data, 60 days @ 12hr frequency)

| Model | Train R² | Test R² | Train MAE | Test MAE | Samples | Features |
|-------|----------|---------|-----------|----------|---------|----------|
| Production Forecaster | 0.979 | **−0.206** | 1.81 | 4.71 | 960/240 | 22 |
| Rod Float Risk | 0.714 | **−0.315** | 0.018 | 0.030 | 960/240 | 22 |
| Impact Loading Risk | 0.814 | **−0.088** | 0.022 | 0.044 | 960/240 | 22 |

> **Note:** Negative test R² indicates overfitting on synthetic data. Models are prototypes only.

### Optimization Defaults (DEMO/PROTOTYPE)

| Parameter | Range |
|-----------|-------|
| Steam Rate | 100–350 m³/d |
| Steam Quality | 0.65–0.90 |
| Injection Days | 5–20 |
| Soak Days | 1–10 |
| Production Days | 30–150 |
| SPM | 2.0–8.0 |
| Stroke Length | 1.5–4.0 m |
| VFD Frequency | 20–55 Hz |
| Max Rod Float Risk | 0.70 |
| Max Impact Loading Risk | 0.70 |
| Min Fillage | 0.30 |
| Min Pump Efficiency | 0.40 |

**Objective Weights:** Production (1.0), Steam Penalty (0.3), Risk Penalty (0.5), Operating Cost (0.2) — *prototype assumptions*

---

## Current Limitations & Roadmap

### Known Limitations
- All data is synthetic/demo — no real field validation
- ML models overfit (negative test R²) due to synthetic training data
- Grid search optimization: resolution >3 becomes slow (exponential combinations)
- Physics model uses random noise — results vary between runs
- No authentication, rate limiting, or production hardening
- Optimization weights and constraint bounds are prototype assumptions
- Database persistence (PostgreSQL) not fully wired — currently SQLite dev file
- Prediction endpoint requires complete feature set including target variables

### Planned Extensions (from ARCHITECTURE.md)
- Real SCADA ingestion adapter
- ML surrogate models for faster optimization
- Multi-well optimization
- Uncertainty quantification (UQ)
- Real-time digital twin synchronization
- Advanced economic modeling
- 3D reservoir coupling

---

## Project Structure

```
THERMALIFT/
├── README.md
├── ARCHITECTURE.md
├── render.yaml
├── assets/
│   └── readme/
│       ├── hero-banner.svg
│       ├── architecture.svg
│       ├── product-overview.svg
│       └── screenshots/
├── backend/
│   ├── app/
│   │   ├── api/routes/        # health, simulation, prediction, optimization
│   │   ├── core/config.py     # Pydantic settings
│   │   ├── data/              # Synthetic data generation
│   │   ├── ml/                # ProductionForecaster, RiskPredictor, model_registry
│   │   ├── models/            # Pydantic schemas (WellConfig, WellState, etc.)
│   │   ├── optimization/      # GridSearchOptimizer, constraints, objectives, schemas
│   │   ├── services/          # PipelineEngine, physics models
│   │   └── tests/             # Pytest suite
│   ├── data/synthetic/        # Parquet files (BW-001..BW-005)
│   ├── models/                # Trained .joblib models + training_metrics.json
│   ├── requirements.txt
│   └── pyproject.toml
├── frontend/
│   ├── src/
│   │   ├── pages/             # Dashboard, Simulation, Prediction, Optimization, Models, About
│   │   ├── components/        # Layout, Dashboard, Common UI
│   │   ├── contexts/          # WellsContext
│   │   ├── hooks/             # useWells
│   │   ├── api/               # Axios client
│   │   └── types/             # TypeScript API types
│   ├── package.json
│   └── vite.config.ts
└── docs/                      # (planned)
```

---

## Team & Acknowledgements

Developed for **SIH 2026 (Problem Statement SIH26120)** — *Digital Twin for Well-to-Surface Optimization of Cycle Steam Stimulation (CSS) and Sucker Rod Pump (SRP) Operations for Heavy Oil Wells of Baghewala Field.*

**Repository:** https://github.com/om-bhadauria/thermalift
**Live Demo:** https://thermalift.netlify.app/

---

## License

This project is a prototype developed for a hackathon/academic competition. No license file is currently included. All code and assets are provided as-is for demonstration purposes.

---

<p align="center">
  <strong>THERMALIFT v1.0 — Prototype</strong><br>
  <em>Synthetic/Demo Data Only — Not Validated Against Real Field Operations</em>
</p>