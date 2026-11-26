# Food_Delivery_time_Prediction
🛵 Food Delivery Time Prediction (Simple vs. Multiple Linear Regression)
In delivery logistics, accurately estimating order completion times is critical for customer satisfaction, rider dispatch efficiency, and operational planning.

In this project, I explored a 1,000-order food delivery dataset and built a comparative regression workflow in Python to analyze how order and operational factors relate to Delivery_Time_min, contrasting a Simple Linear Regression baseline against a Multiple Linear Regression model.

📂 Project Overview
🎯 Objective
Predict Delivery_Time_min using customer, rider, and operational attributes.

Compare Simple Linear Regression against Multiple Linear Regression to see how adding multiple variables improves explanatory power and prediction accuracy.

🧾 Dataset
The project uses a 1,000-row food delivery dataset containing order, environmental, and courier attributes along with the continuous target Delivery_Time_min, processed with:

Missing-value imputation (mode for categoricals and median for numericals)

Feature encoding (ordinal encoding for ordered categories and one-hot encoding for nominal features)

Exploratory Data Analysis (EDA) using pandas, seaborn, and scikit-learn

🛠️ Workflow & Methodology
Data Loading & Inspection: Reviewed dataset shape (1,000 rows), data types, summary statistics, and missing-value counts.

Data Cleaning & Encoding: Applied mode/median imputation and converted categorical columns into numeric representations via ordinal and one-hot encoding.

Exploratory Data Analysis (EDA): Examined the distribution of Delivery_Time_min, checked feature relationships, and explored operational drivers such as weather, traffic conditions, time of day, and courier experience.

Model Comparison: Trained and compared Simple Linear Regression and Multiple Linear Regression models in scikit-learn to evaluate how multi-feature modeling performs relative to a single-variable baseline.
