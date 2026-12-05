# Credit Scoring Model using Machine Learning

## Project Overview
This project predicts customer credit risk using Machine Learning. It uses the German Credit Dataset from the UCI Machine Learning Repository.

The model classifies customers into two categories:
- Good Credit (1)
- Bad Credit (2)

## Dataset Information
- Dataset: German Credit Data
- Source: UCI Machine Learning Repository
- Total Records: 1000
- Total Features: 20
- Target Variable: Credit_Risk

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Dataset Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Feature Encoding
6. Train-Test Split
7. Model Training
8. Prediction
9. Model Evaluation

## Machine Learning Algorithm
Logistic Regression

## Model Performance
- Training Data: 80%
- Testing Data: 20%
- Accuracy: 78.5%
- Precision: 0.83 (Good), 0.66 (Bad)
- Recall: 0.87 (Good), 0.58 (Bad)
- F1-score: 0.85 (Good), 0.62 (Bad)
- ROC-AUC: [Your calculated result]

## Evaluation Metrics
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Project Files
- `CodeAlpha_Credit_Scoring_Model.ipynb` – Jupyter Notebook
- `credit_scoring_model (1).pkl` – Trained model
- `credit_scaler (1).pkl` – Feature scaler


## Conclusion
The Logistic Regression model achieved 78.5% accuracy on the test dataset. This project demonstrates the basic Machine Learning workflow for credit risk classification.

**Note:** This is an educational project and is not intended for real-world lending decisions.
