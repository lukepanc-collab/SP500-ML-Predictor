# S&P 500 Market Predictor 📈

A machine learning project that predicts the directional movement of the S&P 500 index (up or down) for the next trading day. This project uses historical data fetched via the Yahoo Finance API and applies a Random Forest Classifier to identify market trends.

## 🚀 Project Overview

The goal of this project is to outperform a standard "buy and hold" strategy by using rolling averages and trend ratios to predict market sentiment.

- **Data Source:** `yfinance` (Yahoo Finance API).
- **Target Asset:** S&P 500 Index (`^GSPC`).
- **Model:** Random Forest Classifier (Ensemble Learning).
- **Metric:** Precision Score (Focusing on minimizing false positives).

## ⚙️ Features

- **Dynamic Data Fetching:** Automatically downloads the maximum available historical data for the S&P 500.
- **Custom Backtesting Engine:** Includes a robust backtesting function that walks forward through time (using a growing training window) to simulate real-world trading performance without look-ahead bias.
- **Feature Engineering:**
  - Calculates rolling averages for various horizons (2 days, 1 week, 3 months, 1 year, 4 years).
  - Generates "Trend" and "Close Ratio" predictors to capture momentum.
- **Probability Thresholding:** The model only executes a "Buy" signal if the prediction confidence exceeds 60%, reducing risky trades.
- **The model gave correct predictions ~54% of the time, beating out the bbaseline market accuracy of 50/50.
