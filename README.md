# Air Quality Analysis and PM2.5 Prediction

## 1. Project Overview

This project analyzes air quality data to understand the factors affecting PM2.5 concentrations and predict PM2.5 levels using Linear Regression.

## 2. Dataset

The dataset contains 10,000 records and 10 columns, including traffic volume, NO2, population density, industrial activity, wind speed, humidity, green cover, temperature, and PM2.5.

## 3. Data Cleaning

Missing values were handled using:
- Median imputation for NO2.
- Mean imputation for humidity.
- Mean imputation for green cover.

After data cleaning, no missing values remained.

Outliers were identified using the IQR method and were retained for analysis because extreme values may represent real environmental conditions.

## 4. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed using statistical summaries and visualizations to investigate the relationships between environmental variables and PM2.5 concentrations.

## 5. Machine Learning

A Linear Regression model was developed to predict PM2.5 concentrations.

The dataset was divided into:
- 80% training data.
- 20% testing data.

### Model Evaluation

- MAE: 5.19
- RMSE: 19.15
- R²: 0.218

The results indicate limited predictive performance.

## 6. Power BI Dashboard

An interactive dashboard was created using Power BI to explore air quality indicators across monitoring stations.

It includes key performance indicators, charts, and interactive filters.

## 7. Project Files

This repository contains:
- The cleaned dataset.
- The final project report in PDF format.
- The Linear Regression analysis.
- The residual plot.
- The Power BI dashboard.

## 8. Conclusion

This project demonstrates the application of Python, data analysis, machine learning, and Power BI to an environmental dataset.

The results show that further improvements are needed to increase the accuracy of PM2.5 prediction.
