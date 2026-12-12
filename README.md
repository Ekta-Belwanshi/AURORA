# AURORA
### AI Unified Renewable Optimization & Resource Allocation

**Intelligent Energy Management for Polar Research Stations ❄️**

AURORA is an AI-driven energy management platform developed under **Smart India Hackathon (SIH26061)**. It combines machine learning-based forecasting, renewable energy monitoring, and resource optimization to support smarter energy management in remote polar research stations.

## ✨ Key Features

- **Energy Forecasting:** XGBoost-based load forecasting.
- **Renewable Prediction:** Solar and wind forecasting modules.
- **Smart Dashboard:** Centralized energy monitoring.
- **Energy Optimization:** Rule-based energy dispatch.
- **Battery & Fuel Management:** Monitoring essential energy resources.
- **System Alerts:** Operational status and alert monitoring.

## ⚙️ Tech Stack

React • Vite • JavaScript • Python • FastAPI • XGBoost • Scikit-learn • Pandas • NumPy • Docker

## 🏗️ Architecture

```text
Energy & Weather Data
        ↓
ML Forecasting Models
        ↓
FastAPI Backend
        ↓
Forecasting & Optimization APIs
        ↓
React Dashboard
```

## 📁 Project Structure

```text
AURORA/
├── backend/       # FastAPI backend
├── frontend/      # React dashboard
├── ml/            # ML forecasting models
├── optimizer/     # Energy dispatch
├── simulation/    # Station simulation
├── docker/        # Docker configuration
└── docs/          # Documentation
```

## 🚀 Getting Started

**Backend**
```bash
cd backend
python -m venv .venv
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```

API Documentation: `http://localhost:8000/docs`

## 🔬 Current Limitations

- Load forecasting uses physically constrained synthetic station data, not measured Bharati/Maitri telemetry.
- Optimization currently uses a rule-based dispatch fallback.
- Real station data validation and MILP/OR-Tools integration remain future improvements.

## 🔮 Future Scope

- Integration of real polar station datasets.
- Advanced MILP-based energy optimization.
- Improved renewable forecasting.
- Real-time monitoring and intelligent resource allocation.

---

**SIH26061 | Team KAIROS | Hackathon Club G-03**

*Building smarter and more sustainable energy solutions for extreme environments.*