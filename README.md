# Time Series Energy Forecasting using ARIMA

## Project Overview
This project focuses on forecasting energy demand and solar power generation using time series analysis. Accurate forecasting of energy load and renewable energy generation is essential for efficient energy management and grid stability.

Using historical energy data, the ARIMA (AutoRegressive Integrated Moving Average) model was implemented to predict future values of electricity load (`IT_load_new`) and solar generation (`IT_solar_generation`).

The project demonstrates the use of time series modeling techniques to analyze patterns in energy consumption and renewable energy production.

---

## Problem Statement
Energy providers need accurate predictions of electricity demand and renewable energy generation to optimize energy distribution and reduce operational costs.

The objective of this project is to forecast:
- Electricity load demand
- Solar energy generation

using historical time series data.

---

## Dataset

Dataset: `TimeSeries_TotalSolarGen_and_Load_IT_2016.csv`

Features include:

- **utc_timestamp** – Timestamp of the observation
- **IT_load_new** – Electricity load demand
- **IT_solar_generation** – Solar power generation

The dataset contains historical time-series energy data used for forecasting.

---

## Methodology

### Data Loading and Visualization
The dataset was first loaded and visualized to understand trends and cyclical patterns in energy demand and solar generation.

### Data Preprocessing
- Converted timestamps to datetime format
- Handled missing values using forward fill
- Ensured continuous time-series data

### Stationarity Testing
The **Augmented Dickey-Fuller (ADF) test** was used to verify stationarity of the time series.

Both load demand and solar generation series showed **p-values < 0.05**, indicating stationarity.

### ARIMA Parameter Identification
ACF and PACF plots were used to determine suitable ARIMA parameters.

Model parameters selected:
ARIMA (2,0,2)


### Model Training
The dataset was split into:

- **80% training data**
- **20% testing data**

The ARIMA model was trained on historical energy load data.

### Model Evaluation
Model performance was evaluated using **Root Mean Squared Error (RMSE)**.

Results:

| Variable | RMSE |
|--------|------|
| Energy Load | ~7715 |
| Solar Generation | ~2486 |

---

## Results
The ARIMA model was able to capture overall trends in both energy demand and solar generation.

Key observations:

- Energy demand shows strong cyclical patterns
- Solar generation varies depending on sunlight availability
- Predictions follow the general trend but may diverge in high variability periods

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- Time Series Analysis
- ARIMA Model

---

## Conclusion
The project demonstrates how ARIMA can be applied to forecast energy demand and renewable energy generation.

Accurate forecasting can help improve energy planning, reduce costs, and support efficient integration of renewable energy sources.

Future improvements may include:

- Seasonal ARIMA (SARIMA)
- Incorporating weather data
- Multi-year forecasting models

---

## Skills Demonstrated

- Time Series Analysis
- Forecasting Models
- ARIMA Modeling
- Data Preprocessing
- Stationarity Testing (ADF Test)
- Model Evaluation (RMSE)
- Data Visualization
