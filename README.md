# RealWorldDatasetAnalysis
This project analyzes a real-world dataset using Python, focusing on data preprocessing, exploratory data analysis, and statistical techniques. The goal is to identify trends, relationships, and key insights through visualization and data-driven methods.
🚴 Bike Rental Demand Prediction & Clustering

This project explores and models bike rental demand using machine learning techniques. It combines data preprocessing, visualization, regression modeling, and clustering to better understand patterns in bike-sharing data.

📌 Project Overview

The goal of this project is to:

Predict bike rental demand using Linear Regression
Analyze feature relationships through visualization
Segment rental behavior using K-Means Clustering
Evaluate model performance using standard regression metrics

📂 Dataset

The dataset (day.csv) contains daily aggregated bike rental data with features such as:

season – Season of the year
yr – Year indicator
mnth – Month
holiday – Whether the day is a holiday
weekday – Day of the week
workingday – Workday vs weekend/holiday
weathersit – Weather condition
temp, atemp – Temperature metrics
hum – Humidity
windspeed – Wind speed
cnt – Total bike rentals (target variable)

⚙️ Technologies Used
Python
Pandas & NumPy
Matplotlib & Seaborn
Scikit-learn
Joblib

🔄 Workflow
1. Data Preprocessing
Removed irrelevant columns: instant, dteday, casual, registered
Converted season values into readable labels
Checked for missing values
One-hot encoded categorical variables
Standardized numerical features

2. Exploratory Data Analysis (EDA)
📊 Correlation heatmap to identify relationships
📦 Boxplot of rentals across seasons

These visualizations help reveal patterns such as seasonal demand fluctuations and feature correlations.

3. Regression Model

A Linear Regression model is used to predict bike rental counts.

Evaluation Metrics:
MAE (Mean Absolute Error)
RMSE (Root Mean Squared Error)
R² Score
Visualization:
Scatter plot comparing actual vs predicted values


4. Clustering Analysis

Applied K-Means Clustering to group similar rental patterns.

Number of clusters: 3
Features used: temp, hum, windspeed, cnt
Evaluation:
Silhouette Score to measure clustering quality
Visualization:
PCA used to reduce dimensions for cluster plotting


📊 Results
Linear regression provides a baseline prediction model
Clustering reveals distinct rental behavior patterns
Seasonal and weather-related features significantly influence demand
