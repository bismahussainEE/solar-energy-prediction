# IoT-Driven Machine Learning Framework for Solar Energy Prediction

An IoT-enabled machine learning framework for real-time solar monitoring
and 30-minute-ahead solar power forecasting using ESP32,
electrical/environmental sensors, cloud/CSV data logging, and multiple
machine learning models.

## 📌 Project Overview

Solar power output varies continuously with changes in light intensity,
temperature, weather conditions, and time of day. Real-time monitoring
provides the current operating condition, but short-term forecasting can
support better planning of solar energy utilization.

This project combines a low-cost IoT sensing system with machine
learning to collect solar and environmental data, prepare a reliable
time-series dataset, and predict solar power approximately 30 minutes
ahead.

## 🎯 Objectives

-   Develop an ESP32-based IoT monitoring system for solar and
    environmental parameters.
-   Measure solar voltage, current, and power in real time.
-   Monitor temperature, humidity, pressure, light intensity, and
    rain-related conditions.
-   Build a clean and reliable machine-learning dataset from sensor
    measurements.
-   Develop a 30-minute-ahead solar power forecasting system.
-   Compare multiple machine learning models.
-   Select the final forecasting model based on validation performance
    and evaluate it on an untouched test period.

## ⚙️ System Architecture

``` text
Solar Panel + Sensors
        ↓
      ESP32
        ↓
ThingSpeak / CSV Logging
        ↓
Python / Jupyter Notebook
        ↓
Data Cleaning & Validation
        ↓
Continuity Segmentation
        ↓
Feature Engineering
        ↓
30-Minute Target Creation
        ↓
Chronological Train / Validation / Test Split
        ↓
Machine Learning Models
        ↓
Model Comparison
        ↓
Random Forest Selection
        ↓
30-Minute-Ahead Solar Power Prediction
```

## 🔧 Hardware and Sensors

### ESP32

ESP32 is the main controller. It receives measurements from the
connected sensors and supports Wi-Fi-based data transmission/logging.

### INA219

INA219 is used for electrical measurements: - Solar voltage - Solar
current - Solar power

Power is verified using:

`P = V × I`

### BME280 / DHT22

Environmental sensing is used for: - Temperature - Humidity - Pressure
(where supported by the selected sensor)

### BH1750

BH1750 measures light intensity and provides an environmental input
related to solar generation.

### FC-37

FC-37 is included for rain detection.

### Solar Panel

The solar panel provides the electrical source whose output is monitored
and forecast.

## ☁️ Data Logging

The ESP32-based system collects sensor measurements and sends/logs the
data through the project data-logging pipeline. The recorded data is
then processed in Python/Jupyter for cleaning, validation, feature
engineering, model training, and evaluation.

## 📊 Dataset

  Parameter                  Value
  -------------------------- ---------------------------
  Data period                October 2025 -- June 2026
  Filtered records           39,166
  Median sampling interval   10 minutes
  Forecast horizon           30 minutes
  Target creation            3 valid steps ahead
  Continuity breaks          21
  Continuous segments        22
  Final modeling rows        38,845
  Input features             37

The accepted actual target horizon ranged from approximately 27 minutes
36 seconds to 32 minutes 33 seconds because the system used real sensor
sampling intervals.

## 🧹 Data Preprocessing

The raw data was not directly used for machine learning. The following
preprocessing steps were applied:

1.  Timestamp conversion and validation
2.  Chronological sorting
3.  Duplicate checking
4.  Missing-value checking
5.  Physical-value validation
6.  Continuity analysis
7.  Gap-aware segmentation
8.  Feature engineering
9.  Future-target creation

The dataset contained no original missing values, invalid timestamps,
duplicate timestamps, duplicate complete rows, or negative
voltage/current/power/light readings in the audited original columns.

The dataset contained 21 continuity breaks and was divided into 22
continuous segments. Features were generated separately within
continuous segments so that unrelated measurements across large data
gaps were not connected.

## 🧠 Feature Engineering

A total of 37 input features were used in the final modeling dataset.

Feature groups included:

-   Electrical measurements
-   Environmental measurements
-   Time-based features
-   Cyclic time features
-   Lag features
-   Rolling statistical features
-   Power-delta features
-   Daylight-related information

Lag and rolling features were generated using the continuous time-series
segments to avoid crossing data gaps.

## ⏱️ Forecasting Target

The project uses a nominal **30-minute forecasting horizon**.

Because the median sampling interval is approximately 10 minutes:

`30 minutes = 3 valid future steps`

The machine learning target is the future solar power value:

**Target: `solar_power_mW`**

This makes the task a supervised **regression problem**.

## 🔀 Time-Series Data Split

A random train-test split was avoided because it can mix future and past
observations in time-series forecasting.

The chronological split was:

  Dataset          Period                         Records
  ---------------- ---------------------------- ---------
  Development      October 2025 -- April 2026      30,474
  Validation       May 2026                         4,249
  Final Training   October 2025 -- May 2026        34,726
  Final Test       June 2026                        4,116

June 2026 was kept as an untouched final test period.

## 🤖 Machine Learning Models

The following models/approaches were compared:

### 1. Naive Persistence Baseline

Uses the current/recent solar power as a simple estimate of future
power. It provides a baseline against which machine learning models can
be evaluated.

### 2. Ridge Regression

A regularized linear regression model used to establish a linear
benchmark.

### 3. Random Forest

An ensemble of decision trees capable of learning nonlinear
relationships and interactions among electrical, environmental, and
time-series features.

### 4. Histogram Gradient Boosting

A gradient-boosting model that builds an ensemble sequentially to reduce
prediction errors.

### 5. XGBoost

An advanced gradient-boosting algorithm used to model complex nonlinear
relationships in the engineered dataset.

## 📏 Evaluation Metrics

The models were evaluated using several metrics:

-   **MAE** --- Mean Absolute Error
-   **RMSE** --- Root Mean Square Error
-   **R²** --- Coefficient of Determination
-   **nRMSE** --- Normalized RMSE
-   **Active MAPE** --- MAPE calculated on the active-power region
-   **MBE** --- Mean Bias Error
-   **Skill vs Naive** --- improvement relative to the Naive Persistence
    baseline

## 🏆 Final Results

The final evaluation was performed on the untouched June 2026 test set.

### Random Forest Performance

  Metric                     Result
  ---------------- ----------------
  MAE                **18.9868 mW**
  RMSE               **43.3493 mW**
  R²                    **0.96768**
  nRMSE                 **3.4507%**
  Active MAPE          **14.2133%**
  MBE                **-3.9440 mW**
  Skill vs Naive       **35.7452%**

Random Forest was selected as the final model based on the lowest MAE
during the May validation period and also achieved the lowest MAE on the
final June test set.

> Note: Random Forest was not the best model for every individual
> metric. Histogram Gradient Boosting achieved slightly better RMSE/R²,
> while XGBoost achieved slightly better active MAPE. Random Forest was
> selected because MAE was the primary selection criterion.

## 📈 Model Comparison

The final test results showed that machine learning models improved over
the Naive Persistence baseline.

  Model                             MAE (mW)    RMSE (mW)           R²
  ----------------------------- ------------ ------------ ------------
  **Random Forest**               **18.987**       43.349       0.9677
  Histogram Gradient Boosting         19.053   **42.349**   **0.9692**
  XGBoost                             19.440       43.023       0.9682
  Ridge Regression                    26.363       54.046       0.9498
  Naive Persistence                   29.549       62.835       0.9321

## 🔍 Feature Importance

Random Forest feature-importance analysis showed that the most
influential feature groups included:

-   Current solar power
-   Solar voltage
-   Solar current
-   Light intensity
-   Rolling power features
-   Lagged power information

These results indicate that recent electrical behavior and
light/environmental conditions provide useful information for short-term
solar power forecasting.

## 📷 Project Files

The repository contains project material such as:

-   Jupyter Notebook
-   Final dataset
-   Block diagram
-   Field/data charts
-   Actual vs. predicted solar power plot
-   Project overview
-   README documentation

## 🚧 Limitations

The current implementation has several limitations:

-   Single-location, small-scale prototype setup
-   No dedicated pyranometer/direct irradiance measurement
-   No direct future weather forecast input
-   Some data continuity gaps
-   Full live embedded machine-learning deployment was not completed
-   Dataset covers October 2025 to June 2026 rather than a complete
    multi-year period

## 🚀 Future Work

Future development can include:

-   Integration of a calibrated pyranometer
-   Dedicated weather-station measurements
-   Local SD-card data backup
-   Full-year and multi-year datasets
-   Multi-location data collection
-   Rolling/expanding time-series validation
-   Edge deployment of the trained model
-   Real-time web/mobile dashboard
-   Automated live forecasting and alerts

## 🛠️ Software

The project workflow uses:

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Scikit-learn
-   XGBoost
-   Matplotlib
-   IoT/cloud data logging tools

## 📁 Recommended Repository Structure

``` text
solar-energy-prediction/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   └── FYPD_REV-04_Corrected_Final.ipynb
│
├── datasets/
│   └── Final_Datasets.xlsx
│
├── results/
│   ├── Actual_vs_Predicted_Solar_Energy.jpeg
│   └── Field_Chart.jpeg
│
├── diagrams/
│   └── Block_Diagram.jpeg
│
├── src/
│   └── ESP32_and_Python_Code
│
└── docs/
    └── Project_Overview
```

## 👩💻 Project

**Project:** IoT-Driven Machine Learning Framework for Solar Energy
Prediction\
**Field:** Electrical Engineering / Power Systems / Renewable Energy /
Machine Learning / IoT\
**Forecasting Horizon:** 30 minutes ahead\
**Final Selected Model:** Random Forest

------------------------------------------------------------------------

### Keywords

`Solar Energy Prediction` `Solar Power Forecasting` `Machine Learning`
`IoT` `ESP32` `Renewable Energy` `Random Forest` `XGBoost`
`Time Series Forecasting` `Python` `Solar Monitoring`


