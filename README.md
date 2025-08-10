Overview
This project develops a machine learning model to predict the likelihood of a patient having diabetes based on demographic, lifestyle, and medical history features.
The dataset contains patient health records and is used to train classification algorithms for early detection of diabetes risk.

Objective
Predict diabetes presence (1) vs no diabetes (0).

Use demographic, medical, and lifestyle features for prediction.

Optimize for a good trade-off between precision (minimize false alarms) and recall (catch more actual diabetes cases).

Dataset Features
Feature	Description
gender	Patient’s gender (Male, Female, Other)
age	Patient’s age in years
hypertension	1 = Patient has hypertension, 0 = No hypertension
heart_disease	1 = Patient has heart disease, 0 = No heart disease
smoking_history	Categorical (never, former, current, ever, not current)
bmi	Body Mass Index (weight/height²)
HbA1c_level	Average blood sugar level over the past 2-3 months
blood_glucose_level	Current blood glucose level (mg/dL)

Workflow
Data Preprocessing

Handle missing values in medical and lifestyle features.

Encode categorical variables (gender, smoking_history) using one-hot encoding or label encoding.

Standardize/normalize numerical features (age, bmi, HbA1c_level, blood_glucose_level) for models that need it.

Split into training and testing sets.

Model Training

Logistic Regression

Decision Tree Classifier

Random Forest Classifier

Gradient Boosting / XGBoost (optional)

Evaluation

Classification Report (Precision, Recall, F1-score)

ROC-AUC Score

Confusion Matrix

Precision-Recall trade-off analysis for threshold tuning
