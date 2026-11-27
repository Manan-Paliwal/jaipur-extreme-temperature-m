# Jaipur Extreme Summer Temperature Modeling

A time-aware machine learning project for **next-day maximum temperature prediction in Jaipur, Rajasthan** using historical weather data.

The project was developed as a Weeks 1–6 end-to-end ML study covering data preparation, exploratory analysis, feature engineering, model comparison, chronological validation, ensemble selection, and high-temperature event analysis.

> **Scope:** Educational weather-prediction project. It is not an official heat-warning system or a long-term climate projection.

## Project Objective

Predict Jaipur's **next-day maximum temperature** from historical weather observations while preserving the time order of the data during training and evaluation.

The workflow also explores high-temperature days using **45°C** as a candidate extreme-heat threshold.

## Data

The project uses historical Jaipur weather data derived from **NASA POWER**, including meteorological variables such as:

- Temperature
- Relative humidity
- Rainfall / precipitation
- Wind
- Atmospheric pressure
- Solar radiation

## Machine Learning Workflow

1. Data loading and quality checks
2. Exploratory data analysis
3. Time-based feature engineering
4. Lag and rolling-window features
5. Chronological train / validation / test split
6. Baseline and tree-based model comparison
7. Validation-based model selection
8. Ensemble evaluation
9. High-temperature event analysis

## Feature Engineering

The notebook builds time-aware predictors from the historical weather series, including:

- Lag features
- Rolling statistics
- Seasonal / calendar features
- Weather-variable interactions

These features are constructed using past information only to reduce leakage into future predictions.

## Selected Model

The validation-selected final predictor is an ensemble of:

- **55% Random Forest**
- **45% Gradient Boosting**

The ensemble combines the stability of Random Forest with the stronger sequential error-correction behavior of Gradient Boosting.

## Test Results

Evaluated on **1,096 chronological test days**:

| Metric | Result |
|---|---:|
| MAE | **0.954°C** |
| RMSE | **1.293°C** |
| R² | **0.959** |

These results indicate that the model explains most of the variation in next-day maximum temperature on the held-out period while maintaining an average absolute error below 1°C.

## High-Temperature Analysis

The project also evaluates the model around very hot days.

- Candidate high-heat threshold: **45°C**
- Intended use: exploratory event detection and model-behavior analysis

This threshold analysis is part of the academic project and should not be interpreted as an operational public-warning system.

## Repository Structure

```text
jaipur-temperature-prediction/
├── Jaipur_Extreme_Temperature_Weeks_1_to_6.ipynb
├── README.md
└── .gitignore
```

## Tech Stack

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn

## How to Explore the Project

Open:

`Jaipur_Extreme_Temperature_Weeks_1_to_6.ipynb`

The notebook contains the complete workflow, analysis, model training, validation, evaluation, and conclusions.

## Key Skills Demonstrated

- Time-aware machine learning
- Regression
- Feature engineering
- Random Forest
- Gradient Boosting
- Ensemble modeling
- Chronological validation
- Weather-data analysis
- Model evaluation and interpretation

## Future Improvements

- Add additional local weather-station observations where available
- Compare stronger boosting models such as XGBoost / LightGBM
- Add uncertainty intervals around temperature forecasts
- Evaluate performance separately across seasons and extreme-heat periods
- Build a small inference dashboard or API

---

**Author:** Manan Paliwal  
B.Tech Computer Science Engineering — Artificial Intelligence & Machine Learning
