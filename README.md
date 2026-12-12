# Egyptian Real Estate AI Platform

[![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12%20%7C%203.13-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9.1-F7931E.svg?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-Ensemble-EB5424.svg)](https://xgboost.readthedocs.io/)
[![Gemini](https://img.shields.io/badge/Google--GenAI-Gemini%20Flash-4285F4.svg?logo=google&logoColor=white)](https://ai.google.dev/)

An end-to-end, AI-powered real estate platform for the Egyptian market. It combines **ML regression ensembles**, a **hybrid recommendation engine**, a **bilingual AI conversational assistant** (Egyptian Arabic & English), and a **single-page web application** served from a unified FastAPI host.

---

## Platform Demo

https://github.com/user-attachments/assets/6f63497b-9668-41f3-9ddb-b15a5e73e1cf


---

## Table of Contents

1. [Platform Architecture](#platform-architecture)
2. [Key Features](#key-features)
3. [Project Structure](#project-structure)
4. [Dataset & Machine Learning Track](#dataset--machine-learning-track)
   - [Data Cleaning & Feature Engineering](#data-cleaning--feature-engineering)
   - [Price Prediction (Stacking Regressor)](#price-prediction-stacking-regressor)
   - [Hybrid Recommendation System](#hybrid-recommendation-system)
   - [AI Conversational Assistant](#ai-conversational-assistant)
   - [Deep Learning Price Regression (Experimental Extension)](#deep-learning-price-regression-experimental-extension)
5. [Frontend Single-Page Application](#frontend-single-page-application)
6. [Installation & Setup](#installation--setup)
7. [Running the Application](#running-the-application)
8. [Troubleshooting](#troubleshooting)

---

## Platform Architecture

The platform runs from a single FastAPI host on port `8000`, serving both the REST APIs and the frontend SPA without CORS friction:

```text
Browser (Client SPA)
  │
  ├──► GET  /                      ──► Serves Front/index.html & static assets
  ├──► POST /api/chat              ──► Async Chatbot Router (SessionManager + Gemini / Groq)
  ├──► POST /api/predict           ──► Price Valuation Router (StackingRegressor + expm1)
  ├──► GET|POST /api/recommendations/* ──► Hybrid Search & Similar-Property Retrieval
  └──► GET  /api/health            ──► System Health & Operational Status Monitor
```

```text
                                ┌────────────────────────┐
                                │    FastAPI Service     │
                                │        (app.py)        │
                                └───────────┬────────────┘
                                            │
            ┌───────────────────────────────┼───────────────────────────────┐
            ▼                               ▼                               ▼
 ┌──────────────────────┐       ┌──────────────────────┐       ┌──────────────────────┐
 │     api/chat.py      │       │    api/predict.py    │       │api/recommendations.py│
 │  (Non-blocking I/O)  │       │  (Offloaded Thread)  │       │ (Hybrid Catalog/CBF) │
 └──────────┬───────────┘       └──────────┬───────────┘       └──────────┬───────────┘
            ▼                              ▼                              ▼
 ┌──────────────────────┐       ┌──────────────────────┐       ┌──────────────────────┐
 │     ChatSession      │       │  StackingRegressor   │       │ RecommendationEngine │
 │   (Gemini / Groq)    │       │  (XGBoost + Sklearn) │       │  (K-Means + Cosine)  │
 │   + 6 Domain Tools   │       │   Target: expm1()    │       │    62,977 Listings   │
 └──────────────────────┘       └──────────────────────┘       └──────────────────────┘
```

---

## Key Features

1. **Bilingual AI Real Estate Chatbot**
   - Fluent in **Egyptian Arabic** and **English**, powered by Gemini Function Calling (with Groq / OpenRouter fallback).
   - Executes **6 domain tools**: property search, aggregations, similarity lookups, Arabic location resolution, and dynamic prompt suggestions, with strict grounding checks against numerical hallucinations.
   - Thread-safe, TTL-bounded (`30m`) multi-turn conversation memory.

2. **Market Price Valuation (Stacking Ensemble)**
   - Predicts property prices from `size`, `bedrooms`, `bathrooms`, `latitude`, `longitude`, `property_type`, and `category`.
   - **Stacking Regressor** combining Ridge, Lasso, ElasticNet, Gradient Boosting, and XGBoost with a Linear Regression meta-learner ($R^2 = 0.9298$).
   - Outputs point estimates alongside realistic $\pm 8\%$ market confidence bands rounded to market-standard increments.

3. **Hybrid Recommendation Engine**
   - Two-stage cascade combining **K-Means segmentation** ($K = 19$, pruning ~95% of candidates) with precomputed **Content-Based Cosine Similarity** across **191** engineered features.
   - Sub-millisecond similarity retrieval across **62,977** property listings.

4. **Unified Web Service & Responsive SPA**
   - Modular FastAPI backend (`core/`, `api/`, `schemas.py`) with lifespan model preloading, latency logging middleware, and zero-build vanilla HTML/CSS/JS frontend.

---

## Project Structure

```text
ADV_ML_02/
├── app.py                              # FastAPI entry point, lifespan, middleware & SPA mount
├── schemas.py                          # Pydantic request/response contracts
├── requirements.txt                    # Python dependencies
├── Dockerfile                          # Production container definition
├── .dockerignore                       # Docker build exclusions
├── .env.example                        # Environment variable template
│
├── core/                               # Application core & singletons
│   ├── config.py                       # Centralized pydantic-settings configuration
│   ├── startup.py                      # Model preloading & LLM client factory
│   ├── sessions.py                     # Thread-safe in-memory session manager (30m TTL)
│   ├── recommendation_engine.py        # Hybrid K-Means + CBF search & similarity engine
│   └── dns_fallback.py                 # Resilient DNS resolver for Google APIs
│
├── api/                                # REST API routers
│   ├── chat.py                         # POST /api/chat
│   ├── predict.py                      # POST /api/predict
│   └── recommendations.py              # /api/recommendations/*
│
├── Front/                              # Bilingual Single-Page Application (AR RTL / EN LTR)
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── assets/
│
├── models/                             # Serialized ML artifacts
│   ├── regression/                     # StackingRegressor & benchmark results
│   ├── recommendation/                 # Precomputed CBF matrices & encoders
│   ├── clustering/                     # K-Means (K=19), PCA & scalers
│   └── hybrid/                         # Hybrid config & cluster mappings
│
├── src/                                # ML pipeline & chatbot modules
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   ├── evaluation.py
│   ├── utils.py
│   └── chatbot/                        # ChatSession, Gemini/OpenAI clients, tools & prompts
│
├── notebooks/                          # Experimentation & modeling notebooks
│   ├── 01_Preprocessing/
│   ├── 02_Price_Regression/
│   ├── 03_Recommendation/
│   ├── 04_Chat_bot/                    # Chatbot & RAG track (4 notebooks)
│   │   ├── 01_Chatbot_Data_Preparation.ipynb
│   │   ├── 02_Chatbot_Tools.ipynb
│   │   ├── 03_RAG_System.ipynb         # Multilingual FAISS + FastEmbed RAG index
│   │   └── 04_LLMClient_Groq.ipynb     # Groq client + Hybrid RAG integration
│   └── 05_Deep_Learning/               # Category-specialized ANN track (4 notebooks)
│       ├── 01_Data_Preparation.ipynb
│       ├── 02_ANN_Baseline.ipynb
│       ├── 03_ANN_Improvement.ipynb
│       ├── 04_Final_Evaluation.ipynb
│       └── artifacts/                  # Saved evaluation CSVs & feature-set configs
│
├── reports/
│   └── recommendation_dataset_summary.md
│
└── data/
    ├── raw/all_egypt.csv
    └── processed/                      # Cleaned CSVs, Parquet catalogs & chatbot assets
```

---

## Dataset & Machine Learning Track

### Data Cleaning & Feature Engineering
- Processed **62,977 listings** from [Kaggle](https://www.kaggle.com/datasets/mohammedhassan1112/egypt-property-finder) across 4 categories: `buy`, `rent`, `commercial_buy`, and `commercial_rent`.
- Cleaned skewed distributions, unified currencies, parsed canonical Egyptian governorates/cities/districts, and engineered spatial and amenity features.

### Price Prediction (Stacking Regressor)
- **Target Transformation**: Trained on $\log(1 + \text{price})$ and mapped back via $\text{expm1}(y)$ to handle heavy right-skewed price distributions.
- **Input Features**: `size`, `bedrooms`, `bathrooms`, `latitude`, `longitude`, `property_type`, `category`.
- **Held-Out Test Metrics** ($\log(1 + \text{price})$ scale): **$R^2 = 0.9298$** ($\approx 0.930$) | **$\text{RMSE} = 0.7239$** | **$\text{MAE} = 0.4011$**.

### Hybrid Recommendation System
- **Stage 1 (Retrieval)**: K-Means clustering ($K = 19$) prunes the search space by ~95%.
- **Stage 2 (Ranking)**: Precomputed cosine similarity over **191-dimensional** feature vectors (amenities, location, price, dimensions).

### AI Conversational Assistant
- **Dual Backend**: Supports Google Gemini (`gemini-3.5-flash-lite`, `gemini-2.0-flash`) and OpenAI-compatible gateways (Groq / OpenRouter).
- **Tool Calling**: Integrates 6 custom real estate tools with automatic `thought_signature` retention for reasoning models.
- **Hybrid RAG (Notebooks)**: Multilingual vector search (`FAISS` + `FastEmbed` `potion-multilingual-128M` over 62,977 listings) in `notebooks/04_Chat_bot/03_RAG_System.ipynb`, integrated with Groq in `04_LLMClient_Groq.ipynb`.

### Deep Learning Price Regression (Experimental Extension)
A standalone Deep Learning track under `notebooks/05_Deep_Learning/` investigating **category-specialized Artificial Neural Networks (ANN)** across Egypt's 4 real estate segments (`buy`, `rent`, `commercial_buy`, `commercial_rent`):

1. **`01_Data_Preparation.ipynb`** — *Domain-Aware Cleaning & Leak-Free Features*
   - Cleans the **62,977** listings in `cleaned_all_egypt.csv`: removes **85** out-of-bounds Egypt coordinates, **966** invalid sizes, fixes **1,423** `commercial_rent` per-m² prices mixed into total price, removes **128** invalid/mislabeled prices, and drops **2,687** duplicates $\rightarrow$ **59,111** clean unique rows.
   - Zero-overlap stratified 70% / 15% / 15% split: **Train = 41,377** | **Validation = 8,867** | **Test = 8,867**.
   - Engineers 4 feature groups: **Core** (numeric + derived ratios + 7 Egyptian city-hub distances + `property_type` OHE), **Location** (governorate/city/district OHE + 5-fold Out-of-Fold smoothed Target Encoding & log-frequency on `compound`, `district`, `city`, `sub_loc`), **22 Multi-Hot Amenities**, and **9 Title Signals**.

   | Split | Train | Val | Test | Core | Loc | Amenities | Title | Total Features |
   |---|---:|---:|---:|---:|---:|---:|---:|---:|
   | `buy` | 13,205 | 2,830 | 2,830 | 31 | 148 | 22 | 9 | 210 |
   | `rent` | 13,303 | 2,851 | 2,851 | 28 | 92 | 22 | 9 | 151 |
   | `commercial_buy` | 5,828 | 1,248 | 1,249 | 34 | 116 | 22 | 9 | 181 |
   | `commercial_rent` | 9,041 | 1,938 | 1,937 | 33 | 105 | 22 | 9 | 169 |
   | `unified` (ref.) | 41,377 | 8,867 | 8,867 | 53 | 285 | 22 | 9 | 369 |

2. **`02_ANN_Baseline.ipynb`** — *Specialized Baselines & Feature Ablation*
   - Trains 4 independent ANNs (`StandardScaler` target scaling) and selects optimal feature subsets strictly on Validation metrics:
     - `buy` (`4_Core+Loc+Tit`, 188 features): Val $R^2 = 0.8392$ | MAE = `4,987,183` EGP | RMSE = `11,370,121` EGP
     - `rent` (`5_All`, 151 features): Val $R^2 = 0.6684$ | MAE = `22,654` EGP | RMSE = `51,123` EGP
     - `commercial_buy` (`3_Core+Loc+Am`, 172 features): Val $R^2 = 0.7431$ | MAE = `16,072,420` EGP | RMSE = `51,027,061` EGP
     - `commercial_rent` (`5_All`, 169 features): Val $R^2 = 0.8742$ | MAE = `160,536` EGP | RMSE = `431,077` EGP

3. **`03_ANN_Improvement.ipynb`** — *Targeted Tuning, 3-Seed Stability & Unified Comparison*
   - Applies targeted `Dropout`, `L2` regularization, `Huber` vs. `MSE` loss, `EarlyStopping`, and `ReduceLROnPlateau`, verified across 3 seeds (`42`, `123`, `2024`) on the exact same **8,867** Validation samples:
     - **Combined 4 Specialized ANNs**: **$R^2 = 0.7945$** | MAE = **`3,434,076` EGP** | RMSE = **`19,437,506` EGP**
     - **Single Unified ANN (Ref.)**: $R^2 = 0.2799$ | MAE = `6,642,507` EGP | RMSE = `36,389,769` EGP

   | Category | Winning Configuration | Val $R^2$ | 3-Seed Mean $R^2$ | Val MAE (EGP) | Val RMSE (EGP) |
   |---|---|---:|---:|---:|---:|
   | `buy` | `T1: (128, 64) Drop 0.15 + L2` | `0.8633` | `0.8551` | `4,544,390` | `10,480,719` |
   | `rent` | `(128, 64) Drop 0.25 + Huber` | `0.6860` | `0.6842` | `19,395` | `49,749` |
   | `commercial_buy` | `(128, 64) Drop 0.30 + Huber` | `0.7598` | `0.7555` | `13,823,311` | `49,345,854` |
   | `commercial_rent` | `T4: (256, 128, 64) Drop 0.20 + Huber` | `0.8834` | `0.8822` | `145,789` | `414,951` |

4. **`04_Final_Evaluation.ipynb`** — *Held-Out Test Evaluation & Post-Hoc Data Quality Audit*
   - **Original Test Evaluation** (all **8,867** Test samples unmodified):

   | Category | $N$ | Test $R^2$ | MAE (EGP) | MedAE (EGP) | RMSE (EGP) | WAPE |
   |---|---:|---:|---:|---:|---:|---:|
   | `buy` | 2,830 | `0.5999` | `4,841,386` | `2,132,113` | `18,426,522` | `29.50%` |
   | `rent` | 2,851 | `0.7114` | `19,504` | `9,810` | `48,255` | `23.60%` |
   | `commercial_buy` | 1,249 | `0.7214` | `12,018,766` | `3,154,576` | `45,809,546` | `36.40%` |
   | `commercial_rent` | 1,937 | `0.8391` | `170,665` | `49,074` | `562,800` | `29.07%` |
   | **Combined (All 4)** | **8,867** | **`0.7253`** | **`3,281,690`** | **`132,797`** | **`20,100,553`** | **`32.67%`** |

   - **Audited Test Evaluation** (post-hoc diagnostic on **8,829** valid listings — excluding only **38** objectively invalid ads such as buyer requests, `999,999,999` placeholders, foreign-currency/non-monthly rent, mislabeled categories, and quarterly installments, while preserving legitimate luxury properties):

   | Category | $N$ | Audited $R^2$ | MAE (EGP) | MedAE (EGP) | RMSE (EGP) | WAPE |
   |---|---:|---:|---:|---:|---:|---:|
   | `buy` | 2,825 | `0.7066` | `4,612,513` | `2,129,200` | `13,906,605` | `28.52%` |
   | `rent` | 2,836 | `0.7124` | `19,439` | `9,809` | `48,158` | `23.52%` |
   | `commercial_buy` | 1,239 | `0.7228` | `11,937,937` | `3,148,740` | `45,801,758` | `36.22%` |
   | `commercial_rent` | 1,929 | `0.8713` | `164,732` | `49,319` | `495,897` | `28.27%` |
   | **Combined (All 4)** | **8,829** | **`0.7474`** | **`3,193,380`** | **`132,823`** | **`18,876,573`** | **`32.08%`** |

> **Note:** This Deep Learning track is a standalone academic experiment and is neither integrated into nor required by the production FastAPI application or deployment pipeline.

---

## Frontend Single-Page Application

Located under `Front/`, built with vanilla HTML5, CSS3, and JavaScript (Arabic RTL / English LTR):
- **AI Chat Interface**: Connects to `/api/chat` with typing indicators, property cards, prompt suggestions, and `sessionStorage` persistence.
- **Price Valuation Form**: Connects to `/api/predict` with instant EGP range estimation and validation.
- **Smart Recommendations**: Connects to `/api/recommendations/*` for multi-criteria filtering and similar-property browsing.

---

## Installation & Setup

### Prerequisites
- Python `3.11`, `3.12`, or `3.13`
- Git

### 1. Clone & Create Virtual Environment

```bash
git clone <repo-url>
cd ADV_ML_02

python -m venv .venv

# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Windows (CMD):
.venv\Scripts\activate.bat
# Linux / macOS:
source .venv/bin/activate
```

### 2. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env     # Linux / macOS
copy .env.example .env   # Windows
```

Edit `.env` with your API keys:

```ini
# Gemini API Key (recommended)
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-3.5-flash-lite

# Groq / OpenRouter fallback (optional)
LLM_PROVIDER=groq
LLM_MODEL=openai/gpt-oss-120b
GROQ_API_KEY=your_groq_api_key_here
```

---

## Running the Application

### Start Development Server

```bash
# Windows:
.venv\Scripts\uvicorn app:app --reload --host 127.0.0.1 --port 8000

# Linux / macOS:
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

### Access Endpoints
- **Web Application**: http://127.0.0.1:8000
- **Interactive API Docs (Swagger)**: http://127.0.0.1:8000/docs
- **Health Check**: http://127.0.0.1:8000/api/health

---

## Troubleshooting

| Issue | Cause | Resolution |
|---|---|---|
| `ModuleNotFoundError: No module named 'xgboost'` | Model requires XGBoost inside scikit-learn. | Run using the project `.venv` (`.venv\Scripts\python.exe`), not global Python. |
| `400 INVALID_ARGUMENT: thought_signature` | Gemini 3.x+ requires thought signatures across multi-turn tool calls. | Handled automatically in `src/chatbot/chat_engine.py` via `p.thought_signature`. |
| `503 Service Unavailable: Model not loaded` | Missing or corrupted `.joblib` model file. | Verify `models/regression/final_price_prediction_model.joblib` exists on disk. |
| Chat replies take 10–15 seconds | Complex queries invoke multiple sequential tool rounds. | Expected behavior when chaining `resolve_location` and `search_properties`. |
| Browser CORS errors | Calling the API from a different origin/port. | Open the SPA directly via http://127.0.0.1:8000. |

---

## Author & Acknowledgments

- **Project:** Egyptian Real Estate AI Platform (Machine Learning Graduation Project).
- **Dataset:** Real-world property listings sourced from [Kaggle](https://www.kaggle.com/datasets/mohammedhassan1112/egypt-property-finder).
- **Technologies:** Scikit-learn, XGBoost, TensorFlow/Keras, Groq, Google Gemini, FAISS, FastAPI, Uvicorn.

### Author

**Samah Elmenady**  
Generative AI Engineer | Machine Learning & Data Science  
B.Sc. in Artificial Intelligence — New Mansoura University

- **GitHub:** [samahelmenady](https://github.com/samahelmenady)
- **LinkedIn:** [Samah Elmenady](https://linkedin.com/in/samah-elmenady)
- **Portfolio:** [samahelmenady.vercel.app](https://samahelmenady.vercel.app)
- **Email:** [samahelmenady@gmail.com](mailto:samahelmenady@gmail.com)
