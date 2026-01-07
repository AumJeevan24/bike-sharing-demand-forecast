# 🚲 Bike Sharing Demand Forecasting

This project implements **time-series forecasting and machine learning models** to predict hourly bike rental demand using the **Bike Sharing Dataset** from the UCI Machine Learning Repository.

---

## 📌 Project Overview

Bike-sharing systems require accurate demand forecasting to optimize bike availability and operational planning. This project explores:

- Time-series analysis of bike rental data  
- Feature engineering for temporal data  
- Forecasting using ARIMA, SARIMAX, and Random Forest  
- Model evaluation using standard regression metrics  
- Visual comparison of model predictions  

---

## 📂 Dataset Information

- **Source**: UCI Machine Learning Repository  
- **Dataset**: Bike Sharing Dataset (ID: 275)  
- **Period Covered**: 2011–2012  
- **Frequency**: Hourly  

---

## 🛠️ Environment Setup

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn pmdarima ucimlrepo
```

---

## ⚙️ Feature Engineering

Feature engineering plays a crucial role in improving forecasting accuracy by enabling models to capture temporal patterns, seasonality, and historical demand dependencies.

### Temporal Features
The following time-based features are extracted from the datetime index:

- **Hour** – Captures daily usage patterns, particularly peak commuting periods.
- **Day of Week** – Differentiates weekday and weekend rental behavior.
- **Month** – Accounts for seasonal demand variations across the year.
- **Week of Year** – Helps model longer-term seasonal cycles.

These features allow machine learning models to learn recurring temporal trends in bike rental demand.

### Binary Indicators
To explicitly represent high-impact temporal behaviors, binary variables are introduced:

- **Weekend Indicator** – Flags weekends, where rental patterns differ from weekdays.
- **Rush Hour Indicator** – Identifies peak demand periods (7–9 AM and 5–7 PM).

Binary indicators simplify categorical temporal effects and improve model interpretability.

### Lag Variables
Lag features are created to incorporate historical rental demand into the models:

- **Short-term lags**: 1 hour, 2 hours, 3 hours  
- **Daily lag**: 24 hours  
- **Weekly lag**: 168 hours  

These lag variables help capture autocorrelation and repeating daily and weekly usage cycles, which are essential for accurate time-series forecasting.

---

## 🤖 Models

Three different modeling approaches are implemented to compare statistical and machine learning methods.

### ARIMA (AutoRegressive Integrated Moving Average)
- A univariate time-series forecasting model
- Uses only historical rental counts
- Captures trend and autocorrelation patterns
- Serves as a baseline forecasting approach

### SARIMAX (Seasonal ARIMA with Exogenous Variables)
- Extends ARIMA by incorporating:
  - Seasonal components (24-hour cycle)
  - Exogenous variables such as weather conditions and temporal indicators
- Well-suited for structured and seasonal time-series data

### Random Forest Regressor
- A supervised machine learning model based on ensemble learning
- Trained using engineered temporal, binary, and lag features
- Captures complex non-linear relationships between features and demand
- Performs well when sufficient historical data is available

---

## 📏 Evaluation Metrics

Model performance is evaluated using standard regression metrics:

- **RMSE (Root Mean Squared Error)**  
  Measures the average magnitude of prediction errors, penalizing larger errors more heavily.

- **MAPE (Mean Absolute Percentage Error)**  
  Represents prediction error as a percentage, making it easier to interpret across different demand scales.

These metrics enable objective comparison of forecasting accuracy across models.

---

## 📄 License

This project is intended for **academic and educational use only**.  
The dataset is sourced from the **UCI Machine Learning Repository** and is used in accordance with its original licensing terms.
