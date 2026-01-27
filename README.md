# Heart Attack Risk Prediction

## Project Overview
Cardiovascular diseases are a leading cause of death globally. Early detection is crucial for prevention and timely treatment. 

This project, developed as the **Final Project for the DA44 course**, aims to predict the likelihood of a heart attack based on various health attributes and lifestyle factors. By analyzing patient data, the project seeks to identify key risk factors and build a Machine Learning model that can assist in early diagnosis.

## Dataset
The dataset includes various medical and lifestyle indicators. Key features analyzed include:
* **Demographics:** Age, Gender.
* **Vital Signs & Health:** Blood Pressure, Cholesterol levels, Heart Rate, Obesity.
* **Lifestyle:** Sleep Hours, Exercise Hours, Alcohol Consumption, Smoking.
* **Medical History:** Diabetes, Family History, Previous Heart Problems.

## Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn
* **Techniques:** SMOTE (for handling imbalanced data), Feature Selection (RFE).

## Workflow
1.  **Data Collection & Discovery:** Understanding the business problem and dataset structure.
2.  **Preprocessing:** * Data cleaning and handling missing values.
    * Scaling features using `StandardScaler`.
    * Balancing the dataset using **SMOTE** (Synthetic Minority Over-sampling Technique) to improve model performance on minority classes.
3.  **Exploratory Data Analysis (EDA):** Analyzing correlations between lifestyle habits (alcohol, exercise, sleep) and heart attack risk.
4.  **Modeling:** * Tested multiple algorithms including **Logistic Regression**, **Decision Tree**, and **Random Forest**.
    * Hyperparameter tuning and feature selection.
5.  **Evaluation:** Comparing models based on Accuracy and Precision.

## Key Findings
* **Best Model:** The **Random Forest Classifier** outperformed other models, providing the most reliable predictions.
* **Feature Importance:** Feature selection techniques showed that almost all collected data points are valuable for accurate prediction.
* **The "Big 4" Indicators:** The analysis highlighted that a simple self-check based on four factors can give a strong initial indication of risk without specialized equipment:
    1.  Sleep Hours per Day
    2.  Alcohol/Beer Consumption
    3.  Obesity Status
    4.  Exercise Hours per Week

## Future Improvements
* Expand the dataset to include more diverse demographics for better generalization.
* Further fine-tune Hyperparameters for the Random Forest model.
* Develop a simple web interface (Streamlit/Flask) for users to input their data and get a prediction.

---
_**Author:** _Nguyen Hung Long__
