🩺 AI Health Analyst: Predicting Heart Disease Risk

 - Classification Modeling

This project demonstrates the application of Machine Learning (ML) classification algorithms in healthcare. The goal is to build, train, and evaluate predictive models to determine the risk of heart disease in patients using clinical data.

1. Project Objective

The primary objective is to use patient-specific biomedical data to classify whether a patient is likely to have heart disease (target=1) or not (target=0).

2. Learning Skills Demonstrated

Classification Algorithms: Implemented and compared Logistic Regression and Decision Tree Classifier.

Data Preparation: Applied feature Normalization (Standardization), which is critical for optimization-based models like Logistic Regression.

Model Evaluation: Used Accuracy Score, Classification Report, and Confusion Matrices to assess model reliability.

3. Repository Structure

File

Description

heart_disease_predictor.py

The main Python script containing the entire ML workflow.

README.md

This overview document.

4. Technical Requirements

This project is implemented in Python and requires the following libraries:

# Required libraries
pip install pandas numpy scikit-learn matplotlib seaborn


5. Dataset

The project uses a Heart Disease Dataset containing 14 attributes (e.g., age, sex, chest pain type, cholesterol, maximum heart rate achieved) and a binary target variable.

Data Source: A private Google Drive link was used for direct loading.

File ID: 1CEql-OEexf9p02M5vCC1RDLXibHYE9Xz

Target Column: target (0 = No Disease, 1 = Disease)

6. Execution Steps (How to Run the Script)

The entire analysis is contained within the heart_disease_predictor.py file and can be run sequentially in a Python environment (e.g., Colab, Jupyter, or terminal).

Data Loading: The script attempts to load the CSV directly using the Google Drive direct link. A public GitHub fallback is included for robustness.

Preprocessing: Data is split (80/20) and features are scaled using StandardScaler (Normalization).

Training: Both LogisticRegression and DecisionTreeClassifier are trained on the scaled training data.

Evaluation: The script automatically calculates and prints the key metrics (Accuracy, Precision, Recall, F1-Score) and generates visualizations of the Confusion Matrices for both models.

7. Summary of Findings

The script concludes by comparing the performance of the two classification models:

Model

Typical Accuracy (approx.)

Key Strength

Logistic Regression

 accuracy(82% - 87%)

High Precision and Recall for medical classification after normalization, indicating reliability in predicting heart disease presence.

Decision Tree

75% - 85%

Simplicity and interpretability; performance may be slightly lower than Logistic Regression on this scaled dataset.

Conclusion: The Logistic Regression model is typically the recommended choice due to its stability and balanced performance metrics, which are crucial when dealing with real-world medical data where minimizing False Negatives (missing a case of heart disease) is highly important.
