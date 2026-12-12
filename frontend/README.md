# AURORA
### AI Unified Renewable Optimization & Resource Allocation

**Intelligent Energy Management for Polar Research Stations ❄️**

AURORA is an AI-driven energy management platform developed under **Smart India Hackathon (SIH26061)**. It aims to make energy management in remote polar research stations smarter through machine learning-based forecasting, renewable energy monitoring, and resource optimization.

## ✨ Key Features

- **Energy Forecasting:** XGBoost-based load forecasting.
- **Renewable Prediction:** Solar and wind forecasting modules.
- **Smart Energy Dashboard:** Centralized monitoring of energy resources.
- **Energy Optimization:** Resource allocation using a rule-based dispatch system.
- **Battery & Fuel Management:** Monitoring essential energy resources.
- **System Alerts:** Operational status and alert monitoring.

## ⚙️ Tech Stack

- **Frontend:** React, Vite, JavaScript
- **Backend:** Python, FastAPI
- **Machine Learning:** XGBoost, Scikit-learn
- **Data Processing:** Pandas, NumPy
- **Tools:** Git, GitHub, Docker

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
├── ml/            # Forecasting models
├── optimizer/     # Energy dispatch
├── simulation/    # Station simulation
├── docker/        # Docker configuration
└── docs/          # API documentation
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

Backend API documentation: `http://localhost:8000/docs`

## 🔬 Current Limitations

- Load forecasting currently uses physically constrained synthetic station data, not measured Bharati/Maitri telemetry.
- Optimization currently uses a rule-based dispatch fallback.
- MILP/OR-Tools integration and validation with real station data remain future improvements.

## 🔮 Future Scope

- Integration of real polar station datasets.
- Advanced energy optimization using MILP.
- Improved renewable energy forecasting.
- Real-time monitoring and intelligent resource allocation.

---

**Project:** SIH26061  
**Team:** KAIROS | Hackathon Club G-03

*Building smarter and more sustainable energy solutions for extreme environments.*