# Heart Disease Classification

A comprehensive machine learning project to analyze and predict heart disease using clinical data.

## Overview
This project explores the heart disease dataset, performs data cleaning, exploratory data analysis (EDA), and applies several machine learning models to classify the presence of heart disease. The workflow includes model comparison, feature importance analysis, and automated reporting.

## Dataset
- **File:** `heart.csv`
- **Description:** Contains patient health metrics and a target variable indicating the presence of heart disease.

## Features
- **EDA:** Visualizes data distributions and relationships.
- **Data Cleaning:** Handles missing values and scales numeric features.
- **Modeling:** Logistic Regression, Decision Tree, and Random Forest classifiers.
- **Model Comparison:** Evaluates models using accuracy, confusion matrix, and ROC curves.
- **Feature Importance:** Highlights key predictors for heart disease.
- **Reporting:** Generates summary reports and visualizations.

## Usage
1. Clone this repository and navigate to the project directory.
2. Install Python dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn xgboost pypandoc
   ```
3. (Optional) For PDF export, install Pandoc and LaTeX:
   ```bash
   sudo apt-get update
   sudo apt-get install -y pandoc texlive-full
   ```
4. Open `Heart-Disease-Clasification.ipynb` and run all cells.

## Results
- Outputs include model performance metrics, visualizations, and a summary report.
- The best model is selected automatically based on accuracy.

## License
MIT License
