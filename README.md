# Predictive Maintenance for Aircraft Engine (Data Science Project)

## Overview
This project focuses on predicting the Remaining Useful Life (RUL) of aircraft engines using
data science and machine learning techniques. The goal is to enable predictive maintenance
by analyzing multivariate time-series sensor data from aircraft engines.

## Dataset
- NASA C-MAPSS (Commercial Modular Aero-Propulsion System Simulation)
- Multivariate time-series sensor data
- Simulated run-to-failure engine data

## Problem Statement
To predict the Remaining Useful Life (RUL) of an aircraft engine and proactively identify
potential failures to reduce downtime and maintenance cost.

## Approach
- Data preprocessing and cleaning
- Feature selection using correlation analysis
- Exploratory Data Analysis (EDA)
- Machine Learning models:
  - Random Forest Regressor
  - XGBoost Regressor
  - LSTM (for time-series modeling)
- Model evaluation using MAE, RMSE, and R² score

## Results
The models were evaluated using multiple training strategies, and the approach using
averaged predictions over recent cycles showed improved accuracy for RUL estimation.

## Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib, Seaborn
- Jupyter Notebook

## Use Case
Predictive Maintenance, Data Science, Machine Learning, Industrial Analytics

## Author
Raguram M
