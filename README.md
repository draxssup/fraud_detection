# Fraud Detection using Logistic Regression

## Overview
This project implements a **fraud detection system** for financial transactions. It uses exploratory data analysis (EDA), feature engineering, and a machine learning pipeline to classify transactions as fraudulent or legitimate. The model is built using **Logistic Regression** with class weighting to address the data imbalance.

## Features
- Exploratory Data Analysis (EDA) with visualizations using **Seaborn** and **Matplotlib**.
- Feature engineering for transaction balance differences.
- Handling class imbalance 
- Preprocessing with **StandardScaler** for numerical features and **OneHotEncoder** for categorical features via `ColumnTransformer`.
- Model training and evaluation using **Logistic Regression**.
- Pipeline saving for deployment using `joblib`.

## Technology Used
- Python 3.x
- Pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn
- joblib
