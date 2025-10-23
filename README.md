# ARIMA Time Series Forecasting for Seasonal Demand Prediction

A comprehensive econometric analysis pipeline implementing the **ARIMA** (AutoRegressive Integrated Moving Average) and **SARIMA** (Seasonal ARIMA) models to forecast future values of the classic **Air Passengers** dataset.

---

## Project Title & Short Description

**Title:** ARIMA Time Series Forecasting for Seasonal Demand Prediction

**Description:** This project provides a robust framework for classic **Time Series Analysis**. It involves data stationarity transformation, model parameter identification (p, d, q) via ACF/PACF plots, model training using the **SARIMA** model from `statsmodels`, and rigorous diagnostic testing of residuals to ensure model validity.

---

## Problem Statement / Goal

The primary goal is to accurately forecast future passenger volume by developing a model that captures **trend**, **seasonality**, and **autocorrelation** inherent in the time series data. This is achieved by:
1.  Transforming the non-stationary time series into a stationary one (e.g., using log and differencing transformations).
2.  Selecting the optimal SARIMA parameters (p, d, q, P, D, Q, s).
3.  Validating the final model through the analysis of residuals (e.g., Ljung-Box test, Q-Q plot).

---

## Tech Stack / Tools Used

The solution is implemented entirely in Python, using specialized libraries for time series and statistical modeling:

| Category | Tool / Library | Purpose |
| :--- | :--- | :--- |
| **Statistical Modeling** | Statsmodels | Core library for implementing **ARIMA** and **SARIMA** models |
| **Data Handling** | Pandas NumPy | Time series manipulation and numerical operations |
| **Visualization** | Matplotlib | Plotting the time series, ACF/PACF, and residual diagnostics (Q-Q Plot) |
| **Diagnostics** | Statsmodels Diagnostics | Performing the **Ljung-Box Test** for residual white noise |

---

## Approach / Methodology

1.  **Exploratory Data Analysis (EDA)**: The time series is loaded and inspected for trend and seasonality, confirming its non-stationary nature.
2.  **Stationarity Enforcement**: A combination of **log transformation** and **seasonal and non-seasonal differencing** is applied to stabilize the variance and remove both trend and seasonality.
3.  **Model Identification**: The **ACF** and **PACF** plots of the stationary data are used to identify the tentative orders (p, q, P, Q) of the AR and MA terms for the final **SARIMA** model.
4.  **Model Training**: The SARIMA model is fitted to the historical data using the identified orders.
5.  **Model Diagnostics**: The residuals of the fitted model are analyzed:
    * **Visual Inspection**: Histogram and Time Series Plot of residuals.
    * **Normality Check**: **Q-Q Plot** to verify if residuals are normally distributed.
    * **Independence Check**: **Ljung-Box Test** and **ACF of Residuals** to confirm that the residuals are **white noise** (i.e., independent and uncorrelated).

---

## Results / Key Findings

* The project successfully demonstrates the necessary steps to convert a non-stationary, seasonal time series into a stationary format suitable for modeling.
* The final SARIMA model is trained and validated. The diagnostic tests confirm that the residuals are **white noise (p > 0.05)**, indicating the model has captured all the relevant structure (autocorrelation) in the original time series.
* The model can be used to generate reliable, multi-step-ahead forecasts of the Air Passenger volume.

---

## Topic Tags

Time Series Forecasting ARIMA SARIMA Statsmodels Econometrics SeasonalData TimeSeriesAnalysis Python

---

## How to Run the Project

### 1. Install Requirements

Install all necessary packages using the provided `requirements.txt` file:

```bash
pip install -r requirements.txt
