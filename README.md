# ☀️ Solar Thermal Power Forecasting System

An AI-powered forecasting system that predicts **electrical power output** of a solar thermal plant for the **next 48 hours**, using real-time weather data from the [Open-Meteo API](https://open-meteo.com/) and a trained **Random Forest Regressor** model.

The project ships with three interfaces:

| Interface | File | Description |
|-----------|------|-------------|
| **Flask Web App** | `app.py` + `index.html` | A premium dark-themed dashboard with glassmorphism design, animated backgrounds, and interactive Chart.js visualizations |
| **Streamlit App** | `streamlit_app.py` | A lightweight, interactive dashboard built with Streamlit for rapid prototyping |
| **CLI Pipeline** | `dataset_gen.py` → `model_train.py` | Scripts for dataset generation and model training from scratch |

---

## 📐 Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                        DATA PIPELINE                             │
│                                                                  │
│  Open-Meteo Archive API ──► dataset_gen.py ──► CSV Dataset       │
│        (5 yrs hourly)          (physics model)   (22k+ rows)     │
│                                                                  │
│  CSV Dataset ──► model_train.py ──► Trained Model (.pkl)         │
│                    (Random Forest)    + Metrics (.json)           │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│                      SERVING LAYER                               │
│                                                                  │
│  Open-Meteo Forecast API ──► app.py / streamlit_app.py           │
│     (next 48 hrs weather)       │                                │
│                                 ▼                                │
│                          Trained Model ──► Power Predictions      │
│                                               │                  │
│                                               ▼                  │
│                              Dashboard (Chart + Metrics)         │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🔬 How It Works

### 1. Dataset Generation (`dataset_gen.py`)

Fetches **5 years** (2019–2023) of hourly weather data for a configurable location (default: Tamil Nadu, India — `13.08°N, 80.27°E`) from the Open-Meteo Archive API. The raw weather variables collected are:

| Variable | Description |
|----------|-------------|
| `direct_normal_irradiance` | DNI in W/m² |
| `temperature_2m` | Ambient temperature in °C |
| `windspeed_10m` | Wind speed in m/s |

A **solar thermal physics model** then computes synthetic target labels:

- **Thermal Power (kW)** = `DNI × Collector Area (600 m²) × Thermal Efficiency (0.55) / 1000`
- **Electrical Power (kW)** = `Thermal Power × Turbine Efficiency (0.35)`

Night-time rows (DNI = 0) are filtered out, resulting in **~22,000 daytime samples**.

### 2. Model Training (`model_train.py`)

Trains a **Random Forest Regressor** (`scikit-learn`) on the generated dataset:

- **Features**: `DNI_W_m2`, `Ambient_Temp_C`, `Wind_Speed_mps`, `Hour`, `DayOfYear`
- **Target**: `Electrical_Power_kW`
- **Split**: 80/20 train-test (no shuffle — time-series safe)
- **Hyperparameters**: 300 estimators, max depth 20, min samples split 5, min samples leaf 2

#### Model Performance

| Metric | Value |
|--------|-------|
| R² Score | **1.0000** |
| MAE | **0.004 kW** |
| RMSE | **0.007 kW** |

> **Note:** The near-perfect metrics result from the deterministic physics-based label generation. In a real-world deployment with actual sensor readings, expect lower R² values.

Outputs:
- `solar_thermal_random_forest_model.pkl` — serialized trained model
- `model_performance_metrics.json` — evaluation metrics for dashboard display

### 3. Prediction & Visualization

Both the Flask and Streamlit apps:

1. Accept **latitude/longitude** coordinates from the user
2. Fetch the **next 48 hours** of weather forecast from Open-Meteo
3. Engineer time features (`Hour`, `DayOfYear`)
4. Run the forecast through the trained model
5. Display predictions as an interactive chart with summary statistics

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.8+**
- **pip** (Python package manager)

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/solar-thermal-streamlit-app.git
cd solar-thermal-streamlit-app

# Install dependencies
pip install -r requirements.txt
```

### Generate the Dataset (Optional — CSV is included)

```bash
python dataset_gen.py
```

### Train the Model

> ⚠️ The trained `.pkl` model file is **not included** in the repo due to its size. You must run this step before launching the app.

```bash
python model_train.py
```

This generates:
- `solar_thermal_random_forest_model.pkl`
- `model_performance_metrics.json`

### Run the Flask App

```bash
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

### Run the Streamlit App

```bash
streamlit run streamlit_app.py
```

Open the URL shown in your terminal (typically [http://localhost:8501](http://localhost:8501)).

---

## 📁 Project Structure

```
solar-thermal-streamlit-app/
├── app.py                                  # Flask backend (REST API + page serving)
├── index.html                              # Flask frontend (premium dark dashboard)
├── streamlit_app.py                        # Streamlit-based dashboard
├── dataset_gen.py                          # Dataset generation script (Open-Meteo Archive)
├── model_train.py                          # Random Forest training & evaluation
├── requirements.txt                        # Python dependencies
├── solar_thermal_time_series_openmeteo.csv # Pre-generated dataset (22k+ rows)
├── model_performance_metrics.json          # Saved model metrics (R², MAE, RMSE)
└── README.md                              # This file
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **ML Model** | scikit-learn (Random Forest Regressor) |
| **Data Processing** | pandas, NumPy |
| **Web Backend** | Flask |
| **Web Frontend** | HTML5, CSS3, JavaScript, Chart.js |
| **Dashboard** | Streamlit |
| **Weather API** | [Open-Meteo](https://open-meteo.com/) (free, no API key required) |
| **Model Serialization** | joblib |
| **Visualization** | Matplotlib (training), Chart.js (web) |

---

## 🌐 API Reference

### `POST /predict` (Flask app)

Fetches weather forecast and returns 48-hour power predictions.

**Request Body:**

```json
{
  "latitude": 13.08,
  "longitude": 80.27
}
```

**Response:**

```json
[
  {
    "time": "2025-05-25 06:00:00",
    "Predicted_Electrical_Power_kW": 42.735
  },
  ...
]
```

---

## ⚙️ Configuration

Key constants in `dataset_gen.py` can be modified to simulate different solar thermal systems:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `COLLECTOR_AREA` | 600 m² | Parabolic trough collector area |
| `THERMAL_EFF` | 0.55 | Solar-to-thermal conversion efficiency |
| `TURBINE_EFF` | 0.35 | Steam turbine electrical efficiency |
| `LATITUDE` | 13.08 | Data collection latitude |
| `LONGITUDE` | 80.27 | Data collection longitude |
| `START_DATE` | 2019-01-01 | Historical data start |
| `END_DATE` | 2023-12-31 | Historical data end |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
