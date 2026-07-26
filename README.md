# 🚲 Bike Sharing Demand Prediction using Machine Learning

## 📌 Project Overview

Bike Sharing Demand Prediction is a Machine Learning project that predicts the number of bike rentals based on weather conditions, season, time, humidity, wind speed, and other environmental factors. The project includes data preprocessing, exploratory data analysis (EDA), feature engineering, feature selection, and building a Linear Regression model to accurately predict bike rental demand.

---

## 🎯 Objectives

## 🎯 Objectives

- Analyze the Bike Sharing dataset to understand rental demand patterns.
- Perform data preprocessing, data cleaning, and feature engineering.
- Conduct Exploratory Data Analysis (EDA) to identify relationships between features using visualizations.
- Build a Linear Regression model for predicting bike rental demand.
- Apply Recursive Feature Elimination (RFE) to select important features.
- Perform statistical analysis using OLS Regression.
- Evaluate model performance using R² Score, MAE, RMSE, and residual analysis.

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

---

## 📂 Dataset

This project uses the Bike Sharing Dataset, which contains hourly bike rental records along with weather, seasonal, and time-related information.

**Dataset Name:** Bike Sharing Dataset

**Original Dataset Source:**  
https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset

**Dataset File Used:** [hour.csv](hour.csv)

**Number of Records:** 17,379

**Number of Features:** 17

**Target Variable:** `cnt`

---
## 📊 Dataset Features

- Season
- Year
- Month
- Hour
- Holiday
- Weekday
- Working Day
- Weather Situation
- Temperature
- Feeling Temperature
- Humidity
- Wind Speed
- Casual Users
- Registered Users
- Total Bike Rentals (Target Variable)

---

# 📊 Exploratory Data Analysis (EDA)
Exploratory Data Analysis (EDA) was performed to understand the distribution of the data, identify relationships between different features, and analyze how weather conditions, seasons, and working days influence bike rental demand. Various visualizations were created to uncover patterns, detect trends, and support feature selection before building the machine learning model.


## 📌 Feature Distribution

![Feature Distribution](images/distribution.png)

---

## 📌 Bike Rentals by Season

![Bike Rentals by Season](images/season_boxplot.png)

---

## 📌 Bike Rentals by Weather

![Bike Rentals by Weather](images/weather_boxplot.png)

---

## 📌 Bike Rentals on Working Days

![Bike Rentals on Working Days](images/workingday_boxplot.png)

---

## 📌 Pair Plot

![Pair Plot](images/pairplot.png)

---

## 📌 Correlation Heatmap

![Correlation Heatmap](images/heatmap.png)

---

## 🔄 Project Workflow

- Import Libraries
- Load Dataset
- Data Exploration
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Dummy Variable Creation
- Train-Test Split
- Feature Scaling
- Linear Regression Model
- Recursive Feature Elimination (RFE)
- OLS Regression Analysis
- Feature Selection
- Model Prediction
- Model Evaluation
- Residual Analysis

---

## 📈 Model Evaluation

The model was evaluated using the following metrics:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Residual Distribution Analysis

---

# 📷 Project Output
The following visualizations present the performance and evaluation of the Linear Regression model. These outputs help assess prediction accuracy, analyze residual errors, and understand how well the model fits the bike sharing dataset.

## 📌 Actual vs Predicted Values

![Actual vs Predicted](images/prediction.png)

---

## 📌 Residual Plot

![Residual Plot](images/residual_plot.png)

---

## 📌 Residual Distribution

![Residual Distribution](images/residual_distribution.png)

---

## 📌 Results

- Successfully predicted bike rental demand using a Linear Regression model.
- Performed data preprocessing and feature engineering.
- Selected the most significant features using Recursive Feature Elimination (RFE).
- Built an OLS Regression model for statistical analysis.
- Evaluated the model using R² Score, MAE, RMSE, and residual analysis.
- Visualized prediction accuracy and residual distribution using graphs.

---

## 🚀 Future Improvements

- Implement Random Forest Regressor.
- Implement XGBoost Regressor.
- Apply Hyperparameter Tuning.
- Perform Cross Validation.
- Deploy the model using Flask or FastAPI.

---

## 👩‍💻 Author

**Y. Jaya Mounika**

B.Tech – Artificial Intelligence & Machine Learning

**GitHub Profile:** https://github.com/Jayamounika26