🩺 Liver Disease Stage Prediction

A machine learning project that predicts five stages of liver disease using patient blood test parameters. The project includes EDA, model building, evaluation, and a Streamlit web app deployment.

🚀 Project Overview

This project aims to classify patients into the following liver disease stages:

No Disease
Suspect Disease
Hepatitis
Fibrosis
Cirrhosis

The model is trained on a dataset containing 615 records with 12 medical attributes.

📁 Project Files
File	Description
Liver_Disease_Prediction.ipynb	Complete EDA, preprocessing, model building & evaluation
liver_app.py	Streamlit application for real-time prediction
project-data.csv	Dataset used for the classification model
business_requirements.docx	Project requirements & business understanding
models/	Trained model, scaler & label encoder

🧠 Machine Learning Model

Algorithm: Classification Model (best performing model)
Input features: 12 blood test parameters
Output label: 5 liver disease categories

Preprocessing:
Scaling using StandardScaler
Categorical encoding
Missing value treatment

🧪 Features Used
Age
Sex
Albumin
Alkaline Phosphatase
ALT (Alanine Aminotransferase)
AST (Aspartate Aminotransferase)
Bilirubin
Cholinesterase
Cholesterol
Creatinine
Gamma GT
Protein

✔ Model Building

Experimented with multiple classifiers:

Logistic Regression
Decision Tree
Random Forest
Gradient Boosting
SVM
KNN
Naive Bayes


🌐 Streamlit Application

Run the app locally using:

pip install -r requirements.txt
streamlit run liver_app.py

Features:
User-friendly interface
Input validation
Scaling + prediction using saved model
Color-coded prediction results
Sidebar with normal ranges

📦 Requirements

numpy
pandas
scikit-learn
streamlit
pickle-mixin
matplotlib
seaborn

🛠️ How to Run the Notebook

Install dependencies
Open Liver_Disease_Prediction.ipynb
Run each cell to reproduce the model

📊 Outputs

The Streamlit app displays:
Patient's predicted liver disease stage
Color-coded risk levels
Easy interpretation

🏁 Conclusion

This project helps clinicians or patients understand their liver health condition using machine learning. It includes a full pipeline from business understanding → EDA → model → deployment.