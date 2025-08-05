# Brent Oil Change Point Detection

This project analyzes historical Brent crude oil prices and detects change points in volatility using Bayesian time series modeling. It also aligns these change points with known geopolitical and economic events.

## 📁 Project Structure

```bash
brent-oil-change-point/
├── data/
│   ├── raw/
│   │   ├── brent_prices.csv
│   │   └── event_data.csv
│   └── processed/
│       └── brent_returns.csv
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_log_returns_and_stationarity.ipynb
│   └── 03_bayesian_change_point_model.ipynb
├── reports/
│   └── interim_report.md
├── dashboard/
│   ├── backend/
│   │   └── app.py
│   └── frontend/
│       └── src/
│           └── App.jsx
├── src/
│   ├── preprocessing.py
│   ├── event_alignment.py
│   └── change_point_model.py
├── requirements.txt
├── .gitignore
└── README.md
```
---
