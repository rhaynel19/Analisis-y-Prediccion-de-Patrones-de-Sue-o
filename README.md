Sleep Quality Prediction Using Machine Learning

Author: Fraimel TM — Data Science Portfolio

Project Description

This project aims to analyze the factors that affect sleep quality and to build a Machine Learning model capable of predicting how well a person will sleep based on health and lifestyle features.

The project uses the Sleep Health and Lifestyle dataset, which contains 374 records with information on sleep habits, physical activity, stress levels, daily steps, age, heart rate, and other related variables.

Project Objectives

Identify the most influential factors affecting sleep quality

Perform a complete Exploratory Data Analysis (EDA)

Clean, transform, and prepare the dataset

Train classification models

Select the best-performing model and evaluate its performance

Generate a final model for real-world predictions

Technologies and Tools

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Jupyter Notebooks

Random Forest, Logistic Regression

Joblib (model persistence)

📁 Project Structure
sleep_quality_project/
├── data_understanding.ipynb
├── cleaning_data.ipynb
├── eda_data.ipynb
├── feature_data.ipynb
├── data_modeling.ipynb
├── test_model.ipynb
├── cleaned_sleep_health_and_lifestyle_dataset.csv
├── feature_engineered_sleep_health_and_lifestyle_dataset.csv
├── quality_sleep_model.pkl
└── README.md

Methodology (CRISP-DM)
1. Data Understanding

Variable exploration

Pattern identification

Distributions, correlations, and initial analysis

2. Data Cleaning

Data type correction

Inconsistent value handling

Normalization and standardization

3. Feature Engineering

One-Hot Encoding

Selection of the most relevant features:

Sleep Duration

Physical Activity Level

Stress Level

Heart Rate

Daily Steps

Age

4. Exploratory Data Analysis (EDA)

Distribution visualizations

Correlation heatmaps

Identification of key relationships

5. Modeling

Models evaluated:

Model	Accuracy
Random Forest	0.9867
Logistic Regression	0.96

➡️ Best model: Random Forest

🎯 Key Results
⭐ Most important factors influencing sleep quality:

Stress Level

Physical Activity Level

Sleep Duration

Daily Steps

Heart Rate

Age

⭐ Achieved accuracy:

✔ 98.6% (Random Forest)

📈 Results Interpretation

Stress level is the most significant factor affecting sleep quality

Physical activity has a positive impact on sleep

Individuals with higher daily steps and more stable heart rates tend to sleep better

The model performs well distinguishing between sleep quality categories 6, 7, 8, and 9

📦 Saved Model

The final trained model is available at:

➡️ quality_sleep_model.pkl

Example usage:
import joblib
import pandas as pd

model = joblib.load("quality_sleep_model.pkl")

new_data = pd.DataFrame({
    "Sleep Duration": [7],
    "Physical Activity Level": [60],
    "Stress Level": [3],
    "Heart Rate": [70],
    "Daily Steps": [8000],
    "Age": [28]
})

print("Prediction:", model.predict(new_data))

📝 Conclusion

This project demonstrates how simple lifestyle-related features can be used to predict sleep quality with high accuracy.
The model can be extended to real-world applications such as health apps, dashboards, or personalized recommendation systems.

📬 Contact

Fraimel — Data Analyst & Data Scientist
📧 Open to projects, collaborations, and professional opportunities.
