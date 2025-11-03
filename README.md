❤️ Heart Disease Analysis and Prediction using R
🧩 Project Overview

This project analyzes factors contributing to heart disease using statistical methods and machine learning in R.
It follows a straightforward workflow focused on data exploration, visualization, and prediction modeling.

The dataset is loaded and cleaned, then each health variable is examined for correlation with disease risk.
Finally, a logistic regression model predicts the likelihood of heart disease for new patient profiles.

Objectives

Explore relationships between clinical and demographic factors (age, blood pressure, cholesterol, etc.) and heart disease likelihood.
Use correlation analysis and logistic regression to identify and predict key risk factors.
Build a simple predictive model for healthcare insights and decision support.

⚙️ Workflow
1. Data Import and Cleaning
Load heart_1.csv into R and inspect structure.
Remove empty or redundant columns and handle missing data.
Convert categorical variables (e.g., Sex, ChestPainType) into numeric or factor types.

2. Exploratory Analysis
Compute and visualize the correlation matrix for numerical variables.
Identify features most associated with heart disease.
Use plots (corrplot, ggplot2) to explore relationships like Age vs MaxHR.

3. Predictive Modeling
Build a logistic regression model using significant health indicators:
Age, Sex, Chest Pain Type, MaxHR, Resting BP, Fasting Blood Sugar, Exercise-Induced Angina, etc.

Evaluate model performance with:
Accuracy
Confusion Matrix
ROC Curve
AUC (Area Under Curve)

Implement an interactive function for users to input their health data and receive a predicted heart disease risk.

🧰 Technologies Used
Language: R
Libraries:
ggplot2 — Data visualization
corrplot — Correlation analysis
dplyr — Data manipulation
caret — Model training
ROCR — Model evaluation

🚀 Short Working Flow
Import heart disease dataset
Clean and preprocess data
Perform correlation analysis and visualize results
Train logistic regression model for heart disease risk prediction
Allow user input for real-time prediction

💡 Outcome

This streamlined workflow provides:
Scientific insights into heart disease risk factors
A basic predictive tool for healthcare applications
