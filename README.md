<p align="center">
  <img src="assets/readme/hero-banner.svg" alt="THERMALIFT — Digital Twin for CSS & SRP Optimization" width="100%">
</p>

<p align="center">
  <strong>🚀 Live Demo: <a href="https://thermalift.netlify.app/">Open THERMALIFT</a></strong>
</p>

---

<p align="center">
  <strong>THERMALIFT</strong> — Digital Twin for Well-to-Surface Optimization of Cyclic Steam Stimulation (CSS) and Sucker Rod Pump (SRP) Operations for Heavy Oil Wells of Baghewala Field.
</p>

<p align="center">
  <a href="https://github.com/om-bhadauria/thermalift"><img alt="Repository" src="https://img.shields.io/badge/GitHub-om--bhadauria%2Fthermalift-181717?logo=github"></a>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.109-009688?logo=fastapi&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1.3-F7931E?logo=scikit-learn&logoColor=white">
  <img alt="Status" src="https://img.shields.io/badge/Status-Prototype%20v1.0-FF8C00">
  <img alt="Data Policy" src="https://img.shields.io/badge/Data-SYNTHETIC%2FDEMO-FF8C00">
</p>

---

## Problem Statement (SIH26120)

**Digital Twin for Well-to-Surface Optimization of Cyclic Steam Stimulation (CSS) and Sucker Rod Pump (SRP) Operations for Heavy Oil Wells of Baghewala Field.**

Heavy oil production in the Baghewala field relies on Cyclic Steam Stimulation (CSS) to reduce in-situ crude viscosity and Sucker Rod Pumps (SRP) for artificial lift. Efficiently operating these coupled systems requires balancing cyclic thermal injection parameters (steam rate, steam quality, injection/soak/production schedule) against mechanical pump conditions (strokes per minute [SPM], stroke length, VFD motor frequency) while strictly adhering to equipment operating limits and mitigating operational failure modes (rod float, impact loading / fluid pounding, downhole gas lock).

THERMALIFT implements a physics-informed digital twin that couples analytical thermal, wellbore hydraulics, and SRP rod dynamics models with machine learning forecasters and risk predictors to provide constrained parameter recommendations through deterministic multi-objective optimization.

> [!CAUTION]
> **Critical Data Policy — Synthetic / Demo Prototype:**
> All data, reservoir configurations, training datasets, and simulation outputs in this project are **synthetic and demo-only**. No actual Baghewala field measurements, proprietary Oil India Limited (OIL) operational records, or measured production histories were used. Physics engines employ analytical approximations with synthetic reservoir parameters. Machine learning models were trained on generated data and exhibit overfitting (negative test $R^2$). Optimization bounds and objective weights represent prototype engineering assumptions. **Do not use this system for field operations, capital decisions, or production engineering without validation against measured field data.**

---

## Key Features

| Feature | Description |
|---|---|
| **Coupled Physics Pipeline** | End-to-end forward simulation via `PipelineEngine`: thermal response → oil viscosity → multiphase wellbore hydraulics → SRP rod dynamics |
| **Thermal Reservoir Model** | 1D semi-analytical heat transfer and thermal response modeling CSS injection, soak, and production cycle temperatures |
| **Viscosity Model** | Modified Andrade / Arrhenius temperature-dependent viscosity correlation $\mu(T)$ parameterized by API gravity and reservoir temperature |
| **Wellbore Hydraulics Model** | Multiphase flow simulation (homogeneous equilibrium / drift-flux approximation) evaluating pressure drops, holdup, and flow regimes |
| **SRP Rod Dynamics Model** | Wave equation rod dynamics modeling polished rod load (PRL), surface dynamometer card, pump fillage, and mechanical efficiency |
| **Operational Risk Models** | Physics-derived risk estimation for rod float, fluid pounding / impact loading, and downhole gas interference |
| **Production Forecasting (ML)** | `RandomForestRegressor` trained on synthetic multi-well cyclic datasets to forecast gross fluid rate ($Q_o$) |
| **Risk Prediction (ML)** | Dedicated `RandomForestRegressor` models for continuous probability estimation of rod float risk and impact loading risk |
| **Constrained Grid Optimization** | Deterministic multi-parameter grid search across CSS and SRP spaces evaluating feasibility against operating limits |
| **Multi-Objective Scoring** | Weighted objective function balancing production maximization against steam consumption penalty, mechanical risk, and operational cost |
| **Explainable Recommendations** | Automated natural language generation detailing optimization trade-offs, constraint compliance status, and baseline comparison |
| **Interactive Dashboard & Studio** | High-performance React 19 dashboard featuring real-time simulation parameter manipulation, metric visualizations, and model inspection |
| **Synthetic Dataset Engine** | Configurable generator providing 5 representative Baghewala well prototypes (BW-001 through BW-005) with reproducible seeds |

---

## Architecture

<p align="center">
  <img src="assets/readme/architecture.svg" alt="THERMALIFT System Architecture" width="100%">
</p>

### System Layers

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           FRONTEND (React 19 + TS)                          │
│  Dashboard • Simulation • Prediction • Optimization • Models • About        │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │ REST API (JSON)
                                   ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            BACKEND (FastAPI + Python)                       │
│  /health • /simulation • /prediction • /optimization • /models/status       │
│  PipelineEngine • ML Models • GridSearchOptimizer • Synthetic Data Gen      │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │
                ┌──────────────────┼──────────────────┐
                ▼                  ▼                  ▼
         ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
         │   PHYSICS   │    │     ML      │    │  OPTIMIZER  │
         │  PIPELINE   │    │   MODELS    │    │ (Grid Search)│
         └─────────────┘    └─────────────┘    └─────────────┘
```

### Physics Pipeline (Causal Chain)

```
CSS Injection Parameters (Rate, Quality, Timing)
       │
       ▼
Thermal Reservoir Response ──► Temperature Profile T(z, t)
                                       │
                                       ▼
Modified Andrade Model    ──► Dynamic Viscosity μ(T) = A · exp(B / (T − C))
                                       │
                                       ▼
Wellbore Hydraulics       ──► Multiphase Pressure Gradient, Holdup, Flow Regime
                                       │
                                       ▼
SRP Wave Dynamics         ──► Polished Rod Load (PRL), Dynamometer Card, Fillage
                                       │
                                       ▼
Operational Diagnostics   ──► Production Rate (STB/d) + Mechanical Failure Risks
                                       │
                                       ▼
Constrained Optimization  ──► Feasible Parameter Space & Recommended Setpoints
```

---

## Product Workflow

<p align="center">
  <img src="assets/readme/product-overview.svg" alt="THERMALIFT Product Workflow" width="100%">
</p>

1. **Select Well Prototype** — Choose from 5 synthetic Baghewala well configurations (BW-001 through BW-005) with predefined reservoir depths, pay thicknesses, permeabilities, and initial temperatures.
2. **Configure CSS Schedule** — Define steam injection rate (100–350 $\text{m}^3/\text{d}$), steam quality fraction (0.65–0.90), and cycle durations (injection, soak, and production days).
3. **Configure SRP Parameters** — Adjust pumping speed (2–8 SPM), stroke length (1.5–4.0 m), VFD motor frequency (20–55 Hz), and wellhead backpressure.
4. **Execute Physics Simulation** — Perform deterministic forward-pass evaluation through the coupled thermal, wellbore, and pump dynamics models to obtain complete well state telemetry.
5. **Evaluate ML Predictions** — Optional inference step leveraging trained `RandomForest` forecasters to predict production and evaluate rod float and impact loading risks from well state features.
6. **Execute Constrained Optimization** — Run multi-parameter grid search across CSS and SRP candidate envelopes; filter out infeasible operational violations, rank feasible candidates by objective score, and review recommended setpoints with baseline comparisons.

---

## Application Screenshots

<p align="center">
  <img src="assets/readme/screenshots/dashboard.png" alt="Dashboard — Real-time Simulation & Optimization Overview" width="800">
</p>
<p align="center"><em>Dashboard — Real-time Simulation & Optimization Overview</em></p>

<p align="center">
  <img src="assets/readme/screenshots/simulation.png" alt="Well Simulation — Interactive Physics Parameter Configuration" width="800">
</p>
<p align="center"><em>Well Simulation — Interactive Physics Parameter Configuration</em></p>

<p align="center">
  <img src="assets/readme/screenshots/prediction.png" alt="ML Prediction — Production Forecasting & Risk Scores" width="800">
</p>
<p align="center"><em>ML Prediction — Production Forecasting & Risk Scores</em></p>

<p align="center">
  <img src="assets/readme/screenshots/optimization.png" alt="Constrained Optimization — Grid Search with Baseline Comparison" width="800">
</p>
<p align="center"><em>Constrained Optimization — Grid Search with Baseline Comparison</em></p>

<p align="center">
  <img src="assets/readme/screenshots/models.png" alt="Model Status — ML Model Health & Training Metrics" width="800">
</p>
<p align="center"><em>Model Status — ML Model Health & Training Metrics</em></p>

<p align="center">
  <img src="assets/readme/screenshots/about.png" alt="About / Data Policy — Explicit Synthetic Data Disclosure" width="800">
</p>
<p align="center"><em>About / Data Policy — Explicit Synthetic Data Disclosure</em></p>

---

## Technology Stack

| Layer | Technology | Declared Version | Notes |
|---|---|---|---|
| **Backend Framework** | FastAPI | `0.109.0` | Async REST API framework with Pydantic serialization |
| **ASGI Server** | Uvicorn | `0.27.0` | Standard ASGI server with reload capabilities |
| **Data Validation** | Pydantic | `2.5.3` | Request/response schema validation |
| **Configuration** | Pydantic Settings | `2.1.0` | Environment settings management with fallback defaults |
| **Data Science / Math** | NumPy, SciPy, pandas | `>=2.0.0`, `1.12.0`, `2.1.4` | *Declared dependencies — see compatibility warning below* |
| **Machine Learning** | scikit-learn | `1.3.2` | Random forest regressors for production and risk forecasting |
| **Model Persistence** | joblib | `>=1.3.0` | Serialization for trained `.joblib` model artifacts |
| **Database ORM** | SQLAlchemy | `2.0.25` | Relational database abstraction layer |
| **Database Migrations**| Alembic | `1.13.1` | Schema migration tracking |
| **Frontend Framework** | React | `^19.2.8` | Client UI library with modern hook architecture |
| **Language** | TypeScript | `~6.0.2` | Strongly typed JavaScript client codebase |
| **Build Tool** | Vite | `^8.3.0` | Frontend bundler (requires Node.js 20.19+ or 22.12+) |
| **Styling** | Tailwind CSS | `^4.3.3` | Utility-first CSS styling engine |
| **Data Fetching** | TanStack Query | `^5.104.1` | Server state management, querying, and caching |
| **HTTP Client** | Axios | `^1.20.0` | REST API communication client |
| **Data Visualization** | Recharts | `^3.10.1` | Dynamometer cards and telemetry chart rendering |
| **Icons** | Lucide React | `^1.52.0` | UI icon set |
| **Routing** | React Router | `^7.18.4` | Client-side routing |
| **Database (Dev)** | SQLite | — | Development database (`thermalift.db`) |
| **Database (Planned)**| PostgreSQL | — | Production database engine via `psycopg2-binary==2.9.9` |

---

## Local Setup

### Prerequisites
- **Python:** 3.11+
- **Node.js:** Node.js 20.19+ or 22.12+ (strictly required by Vite 8; local installation was not independently tested in this review)
- **Package Manager:** npm or pnpm
- **Version Control:** Git

> [!WARNING]
> **Python Dependency Compatibility Conflict (`requirements.txt`):**
> `backend/requirements.txt` specifies `numpy>=2.0.0` alongside `scipy==1.12.0`. SciPy 1.12.0 was compiled against the NumPy 1.x C-API and strictly requires `numpy<2.0.0`. Installing these requirements as declared without modification causes package manager resolution errors or binary incompatibilities. In practice, the declared dependencies need alignment (e.g. upgrading to `scipy>=1.13.0` for NumPy 2.0+ support, or pinning `numpy<2.0.0`). Additionally, note that SciPy is not currently imported by active backend modules (`GridSearchOptimizer` is implemented natively in pure Python and NumPy). Neither backend nor frontend installation was executed or verified in this review environment; dependencies are documented as declared in the project files.

### Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Windows (cmd):
venv\Scripts\activate.bat
# Linux / macOS:
source venv/bin/activate

# Install dependencies (requires addressing declared numpy/scipy version alignment)
pip install -r requirements.txt

# Train ML models on synthetic data (generates models/*.joblib and training_metrics.json)
python -m app.ml.train_models --train-both-risks --output-dir models

# Start FastAPI development server
uvicorn app.api.main:app --reload --port 8000
```

The interactive OpenAPI documentation will be accessible at `http://localhost:8000/docs` and ReDoc at `http://localhost:8000/redoc`.

### Frontend Setup

```bash
cd frontend

# Install frontend dependencies (requires Node.js 20.19+ or 22.12+)
npm install

# Start Vite development server
npm run dev
```

The client web interface will be available at `http://localhost:5173` (proxies `/api` calls to `http://localhost:8000`).

### Verification Checks

```bash
# 1. API Health Check
curl http://localhost:8000/api/v1/health

# 2. Query Available Well Configurations
curl http://localhost:8000/api/v1/simulation/wells

# 3. Execute Sample Physics Simulation
curl -X POST http://localhost:8000/api/v1/simulation \
  -H "Content-Type: application/json" \
  -d '{
    "well_id": "BW-001",
    "css_params": {
      "steam_rate_m3_d": 200,
      "steam_quality": 0.8,
      "injection_days": 10,
      "soak_days": 5,
      "production_days": 90
    },
    "srp_params": {
      "spm": 5.0,
      "stroke_length_m": 3.0,
      "vfd_frequency_hz": 40.0
    },
    "day_in_cycle": 5.0,
    "cycle_num": 1,
    "wellhead_pressure_kpa": 500.0
  }'

# 4. Check ML Model Initialization Status
curl http://localhost:8000/api/v1/prediction/models/status
```

---

## API Reference

The backend exposes a structured REST API under the `/api/v1` namespace. Every request and response payload strictly includes explicit provenance metadata (`data_source: "SYNTHETIC"` or `"SYNTHETIC_DEMO"`) and a disclaimer.

| Endpoint | Method | Request Payload Summary | Key Response Fields | Description |
|---|---|---|---|---|
| `/api/v1/health` | `GET` | None | `status`, `service`, `data_policy`, `version` | Service operational health check & data disclaimer |
| `/api/v1/simulation/wells` | `GET` | None | `wells` (array of 5 configs: depth, temp, API, pay thickness, perm) | Retrieve default synthetic Baghewala well configurations |
| `/api/v1/simulation` | `POST` | `well_id`, `css_params`, `srp_params`, `day_in_cycle`, `cycle_num`, `wellhead_pressure_kpa` | `temperature_c`, `viscosity_cp`, `production_rate_stb_d`, `pump_load_kn`, `fillage`, `pump_efficiency`, `rod_float_risk`, `impact_loading_risk` | Run deterministic coupled physics simulation pipeline |
| `/api/v1/prediction` | `POST` | `well_id`, `state` (dictionary of operating and physics parameters) | `predicted_production_stb_d`, `predicted_rod_float_risk`, `predicted_impact_loading_risk`, `model_info` | Run ML inference using trained random forest models |
| `/api/v1/prediction/models/status` | `GET` | None | `initialized`, `production_forecaster`, `rod_float_predictor`, `impact_loading_predictor` | Query ML model initialization status and artifact availability |
| `/api/v1/optimization` | `POST` | `well_id`, `grid_resolution`, `day_in_cycle`, `cycle_num`, `constraints` (optional), `weights` (optional) | `best_candidate`, `baseline_comparison`, `recommendation`, `total_evaluated`, `feasible_count`, `execution_time_seconds` | Run constrained multi-parameter grid search optimization |
| `/api/v1/optimization/constraints/default` | `GET` | None | `constraints` (min/max bounds for CSS, SRP, risks, fillage, efficiency) | Retrieve default prototype constraint boundary values |
| `/api/v1/optimization/weights/default` | `GET` | None | `weights` (`production_weight`, `steam_weight`, `risk_weight`, `operating_weight`) | Retrieve default prototype objective function weights |

---

## Synthetic Data & Model Metrics

### Well Configurations (Baghewala Field Synthetic Archetypes)

| Well | Depth (m) | Reservoir Temp (°C) | Oil API | Pay Thickness (m) | Permeability (mD) | Pump Intake Depth (m) | Pump Diameter (mm) |
|---|---|---|---|---|---|---|---|
| **BW-001** | 950 | 95 | 12.5 | 18 | 1200 | 880 | 75 |
| **BW-002** | 1100 | 105 | 11.0 | 22 | 800 | 1020 | 85 |
| **BW-003** | 850 | 88 | 14.0 | 15 | 1500 | 780 | 65 |
| **BW-004** | 1200 | 110 | 10.5 | 25 | 600 | 1120 | 95 |
| **BW-005** | 900 | 92 | 13.0 | 20 | 1000 | 840 | 70 |

### ML Training Metrics (Synthetic Data, 180 days @ 6hr frequency)

The machine learning models were trained on synthetic multi-well time-series data generated across all 5 wells over a 180-day cycle with 6-hour logging intervals (3,600 total samples; 80% train / 20% test split). Metrics are reported exactly as calculated in `backend/models/training_metrics.json`:

| Model | Train $R^2$ | Test $R^2$ | Train MAE | Test MAE | Train RMSE | Test RMSE | Samples (Train / Test) | Features | Target |
|---|---|---|---|---|---|---|---|---|---|
| **Production Forecaster** | 0.974 | **−0.728** | 1.67 | 7.09 | 2.21 | 8.28 | 2880 / 720 | 22 | `production_rate_stb_d` |
| **Rod Float Risk** | 0.634 | **−0.115** | 0.020 | 0.027 | 0.025 | 0.032 | 2880 / 720 | 22 | `rod_float_risk` |
| **Impact Loading Risk** | 0.767 | **0.070** | 0.025 | 0.043 | 0.032 | 0.054 | 2880 / 720 | 22 | `impact_loading_risk` |

> [!WARNING]
> **Critical ML Assessment — Model Overfitting & Prototype Status:**
> - Negative test $R^2$ values indicate severe overfitting on synthetic training data. The models perform worse on out-of-sample data than a simple horizontal line predicting the mean of the test set.
> - $R^2$ is the coefficient of determination and must **never** be conflated with or labeled as classification accuracy.
> - While Impact Loading Risk achieved a marginally positive test $R^2$ (0.070), it remains an exploratory baseline.
> - In active inference, target leakage is prevented via `FeatureBuilder.get_inference_features()`, which explicitly strips all target variables (`production_rate_stb_d`, `rod_float_risk`, `impact_loading_risk`, `gas_lock_risk`).
> - These models serve strictly as pipeline placeholders and architectural demonstrators, **not** production-ready predictive systems.

### Optimization Defaults (DEMO / PROTOTYPE Bounds)

| Parameter | Allowed Range / Constraint Bound | Type |
|---|---|---|
| Steam Injection Rate | 100–350 $\text{m}^3/\text{d}$ | CSS Operating Boundary |
| Steam Quality Fraction | 0.65–0.90 | CSS Operating Boundary |
| Injection Phase Duration | 5–20 days | CSS Schedule Boundary |
| Soak Phase Duration | 1–10 days | CSS Schedule Boundary |
| Production Phase Duration | 30–150 days | CSS Schedule Boundary |
| Pumping Speed (SPM) | 2.0–8.0 SPM | SRP Operating Boundary |
| Stroke Length | 1.5–4.0 m | SRP Operating Boundary |
| VFD Motor Frequency | 20–55 Hz | SRP Operating Boundary |
| Maximum Rod Float Risk | $\le 0.70$ | Mechanical Safety Constraint |
| Maximum Impact Loading Risk | $\le 0.70$ | Mechanical Safety Constraint |
| Minimum Pump Fillage | $\ge 0.30$ | Volumetric Efficiency Constraint |
| Minimum Pump Efficiency | $\ge 0.40$ | System Efficiency Constraint |

**Multi-Objective Function Weights:**
- Production Maximization Weight: `1.0`
- Steam Consumption Penalty Weight: `0.3`
- Mechanical Risk Penalty Weight: `0.5`
- Operating Cost Penalty Weight: `0.2`

*(All objective weights and constraint limits represent prototype engineering assumptions, not field-calibrated operational policies.)*

---

## Current Limitations & Roadmap

### Known Limitations
- **Synthetic Data Only:** All physics parameterizations, well geometries, and training samples are synthetically generated. No validation against real Baghewala field logs or Oil India operating records has occurred.
- **ML Overfitting:** Models demonstrate negative or near-zero test $R^2$ scores, indicating poor generalization outside the generated synthetic training distributions.
- **Grid Search Scaling:** `GridSearchOptimizer` computational complexity grows exponentially with grid resolution ($O(R^N)$ combinations). Resolutions $> 3$ become computationally expensive.
- **Physics Engine Stochasticity:** Analytical physics routines introduce pseudo-random Gaussian perturbation, causing slight variations between successive runs unless fixed random seeds are passed.
- **Dependency Specification Conflict:** `backend/requirements.txt` specifies `numpy>=2.0.0` and `scipy==1.12.0`, creating a version resolution conflict requiring alignment during deployment.
- **Database Persistence Not Wired:** Relational persistence models are defined using SQLAlchemy/Alembic, but the application operates by default against an unmigrated local SQLite development file (`thermalift.db`).
- **Security & Multi-Tenancy:** The prototype does not include authentication, authorization, API rate limiting, or tenant isolation.

### Planned Roadmap
- **SCADA Ingestion Layer:** Develop edge adapters for streaming real-time sensor data from wellhead RTUs and downhole gauges.
- **Surrogate Neural Models:** Replace exhaustive grid search with physics-informed neural network (PINN) surrogates to achieve sub-second global optimization.
- **Surface Network & Multi-Well Optimization:** Extend optimization across multiple coupled wells sharing centralized steam generator capacity and manifold backpressures.
- **Uncertainty Quantification (UQ):** Integrate Bayesian neural networks or conformal prediction bands to quantify uncertainty in production forecasts and failure probabilities.
- **Full-Physics 3D Reservoir Coupling:** Bridge digital twin setpoints into commercial or open-source reservoir simulators (e.g. CMG STARS or OPM Flow) for deep thermal recovery forecasting.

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
│           ├── dashboard.png
│           ├── simulation.png
│           ├── prediction.png
│           ├── optimization.png
│           ├── models.png
│           └── about.png
├── backend/
│   ├── app/
│   │   ├── api/routes/        # health, simulation, prediction, optimization
│   │   ├── core/config.py     # Pydantic application settings
│   │   ├── data/              # Synthetic well configurations and data generator
│   │   ├── ml/                # ProductionForecaster, RiskPredictor, model_registry
│   │   ├── models/            # Pydantic schemas (WellConfig, WellState, etc.)
│   │   ├── optimization/      # GridSearchOptimizer, constraints, objectives, schemas
│   │   ├── services/          # PipelineEngine, coupled physics models
│   │   └── tests/             # Pytest test suite
│   ├── data/synthetic/        # Generated synthetic datasets (BW-001..BW-005.parquet)
│   ├── models/                # Serialized .joblib artifacts + training_metrics.json
│   ├── requirements.txt
│   └── pyproject.toml
├── frontend/
│   ├── src/
│   │   ├── pages/             # Dashboard, Simulation, Prediction, Optimization, Models, About
│   │   ├── components/        # UI layout, panels, modal dialogs, charts
│   │   ├── contexts/          # WellsContext state provider
│   │   ├── hooks/             # Custom React query hooks (useWells, etc.)
│   │   ├── api/               # Axios HTTP client configuration
│   │   └── types/             # TypeScript API schema interfaces
│   ├── package.json
│   └── vite.config.ts
└── docs/                      # Architectural and technical documentation
```

---

## Team & Acknowledgements

Developed for **Smart India Hackathon (SIH 2026)** — **Problem Statement SIH26120**:
*Digital Twin for Well-to-Surface Optimization of Cyclic Steam Stimulation (CSS) and Sucker Rod Pump (SRP) Operations for Heavy Oil Wells of Baghewala Field.*

- **Repository:** [https://github.com/om-bhadauria/thermalift](https://github.com/om-bhadauria/thermalift)
- **Live Demo:** [https://thermalift.netlify.app/](https://thermalift.netlify.app/)

---

## License

This project is an academic prototype developed for a hackathon competition. All code, synthetic datasets, and visual assets are provided as-is for demonstration and educational purposes.

---

<p align="center">
  <strong>THERMALIFT v1.0 — Prototype</strong><br>
  <em>Synthetic / Demo Data Only — Not Validated Against Real Field Operations</em>
</p>
