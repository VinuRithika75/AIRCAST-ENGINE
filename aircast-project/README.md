# AirCast Engine — Complete Project Guide

## ══════════════════════════════════════════════
## ★  WHERE TO PLACE YOUR TRAINED MODEL FILES
## ══════════════════════════════════════════════

After Colab training you downloaded 2 files.
Paste BOTH into exactly this location:

  aircast-project/
  └── backend/
      └── models/
          ├── xgboost_model.pkl   ← paste here
          └── scaler.pkl          ← paste here

Verify it worked after starting server:
  Open http://localhost:8000/health
  Look for: "model_loaded": true   ✅

## ══════════════════════════════════════════════
## PROJECT STRUCTURE (VS Code sidebar will show)
## ══════════════════════════════════════════════

aircast-project/
├── README.md
│
├── backend/                     ← Python FastAPI server
│   ├── main.py                  ← all API logic lives here
│   ├── requirements.txt         ← pip dependencies
│   └── models/
│       ├── xgboost_model.pkl    ← ★ YOUR MODEL FILE
│       └── scaler.pkl           ← ★ YOUR SCALER FILE
│
└── frontend/                    ← React UI
    ├── package.json             ← npm dependencies
    ├── public/
    │   └── index.html           ← HTML shell + Google Fonts
    └── src/
        ├── index.js             ← React entry point
        ├── App.js               ← main page + layout
        └── components/
            ├── AqiGauge.js      ← animated circular gauge
            ├── WeatherStrip.js  ← weather metric chips
            ├── ForecastChart.js ← Recharts area chart
            ├── HourlyBars.js    ← scrollable bar breakdown
            ├── AdvisoryCard.js  ← health advice section
            └── StatsStrip.js    ← 4 summary stat cards

## ══════════════════════════════════════════════
## COMMANDS TO RUN THE PROJECT IN VS CODE
## ══════════════════════════════════════════════

Open VS Code → File → Open Folder → select  aircast-project/
Then open TWO terminal panels (Terminal → New Terminal):

─── TERMINAL 1  (Backend) ───────────────────────
  cd backend
  python -m venv venv

  Windows:      venv\Scripts\activate
  Mac / Linux:  source venv/bin/activate

  pip install -r requirements.txt
  uvicorn main:app --reload --port 8000

  ✅ You should see:
     xgboost_model.pkl loaded
     scaler.pkl loaded
     AirCast running → http://localhost:8000

─── TERMINAL 2  (Frontend) ──────────────────────
  cd frontend
  npm install
  npm start

  ✅ Browser opens automatically at http://localhost:3000

## ══════════════════════════════════════════════
## API ENDPOINTS
## ══════════════════════════════════════════════

POST  /forecast          body: {"city":"Delhi","hours":24}
GET   /forecast/{city}   quick test: /forecast/Delhi?hours=12
GET   /cities            list all cities
GET   /health            check if model is loaded
GET   /docs              Swagger interactive API docs
