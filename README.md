# ⚽ FIFA World Cup Match Predictor

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue)](https://www.python.org)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-green)](https://fastapi.tiangolo.com)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-red)](https://streamlit.io)
[![ML](https://img.shields.io/badge/ML-XGBoost%20%7C%20LightGBM-orange)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An end-to-end data science pipeline and predictive modeling suite forecasting the outcomes of the FIFA 2026 World Cup. The system leverages historical match datasets, player performance records, and squad metrics to train gradient boosting ensemble classifiers.

The platform provides a responsive, interactive Streamlit portal driven by a FastAPI backend. Users can run predictions for head-to-head matches, explore team features, analyze statistical correlations, and simulate entire tournament brackets to calculate winner probability distributions.

---

## 🏗️ System Architecture & Data Flow

```mermaid
graph TD
    Client[Streamlit Dashboard] <-->|HTTP REST API| API[FastAPI Server]
    API <-->|Model Inference| Model[Ensemble Predictors]
    
    Data[Data Ingestion Pipelines] -->|Historical Elo & Squad Strength| API
```

### Architectural Decisions
* **Decoupled Architecture**: Features a clean separation between the user interface layer (Streamlit) and the analytics server (FastAPI), enabling low-latency model inference and flexible deployment patterns.
* **Gradient Boosting Ensembles**: Trains and cross-validates prediction models using leading machine learning frameworks (XGBoost and LightGBM). The model ingests engineered features such as rolling goal averages, historical Elo discrepancies, and travel-distance fatigue.
* **Resilient Data Ingestion**: Incorporates automated ETL scripts designed to harvest, clean, and structure historical team data, Transfermarkt market valuations, and live news feeds.

---

## ✨ Key Features

* **🔮 Head-to-Head Match Predictor**: Calculates probability distributions (win, loss, draw) and projected scorelines for any two matching countries.
* **🏆 Monte Carlo Bracket Simulator**: Simulates the entire FIFA 2026 World Cup tournament layout from group stages to the final to calculate historical win paths.
* **📊 Feature Importance Explorers**: Highlights top metrics (e.g., Elo rating, current goal ratio, midfield market valuation) driving model outcomes.
* **🔌 RESTful Prediction APIs**: Exposed FastAPI endpoints allowing third-party services to query predicted scorelines and team stats.

---

## 📂 Project Structure

```
├── app.py                      # Streamlit dashboard interface
├── main.py                     # FastAPI application server entry point
├── api_utils.py               # REST API client & helpers for FastAPI
├── pyproject.toml              # Project dependencies configuration
├── uv.lock                     # Python package lock file
├── local_requirements.txt      # Dependency list for standard environments
└── README_backup.md            # Archived project documentation
```

---

## ⚙️ Installation & Execution

### Prerequisites
* Python 3.11+

### Setup
1. Clone the repository and navigate to the directory:
   ```bash
   cd world-cup-match-predictor
   ```
2. Install dependencies:
   ```bash
   # Using pip
   pip install -r local_requirements.txt
   
   # Or using uv (recommended)
   uv sync
   ```
3. Start the FastAPI backend server:
   ```bash
   python main.py
   ```
   The backend API will run on `http://127.0.0.1:8000`.
4. In a separate terminal session, start the Streamlit UI dashboard:
   ```bash
   streamlit run app.py
   ```
   The interactive dashboard will be accessible at `http://localhost:8501`.
