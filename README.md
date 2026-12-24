# Predicting Recipe Website Traffic Using Machine Learning

## Project Background

This project was completed as part of my preparation for the **DataCamp Data Scientist in Python certification** (Practical Exam DS601P). It involved applying Python-based data science techniques to a practical business-oriented classification problem, covering data validation, exploratory data analysis, machine learning, model evaluation, and communication of analytical findings.

The analysis and implementation presented in this repository are my own work. DataCamp's original assessment instructions and proprietary materials are not reproduced here. 

## Project Overview

This project investigates whether recipe characteristics can be used to predict high website traffic.

The objective is to develop classification models that identify recipes likely to generate high traffic, while minimizing the number of low-traffic recipes incorrectly classified as high-traffic. 

The analysis explores recipe nutritional information and categorical features, followed by the development and evaluation of two machine learning classification models. 

## Business Objective

The primary business objective is to identify recipes that are more likely to attract website traffic.

The target performance criterion is **at least 80% precision** for high-traffic predictions. This helps reduce the likelihood of promoting recipes that do not generate the expected traffic. 

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Analytical Approach

The project follows a typical data science workflow:

1. **Data Validation and Cleaning**
   - Examined data types, missing values, and inconsistent categorical values.
   - Cleaned and prepared variables for subsequent analysis.

2. **Exploratory Data Analysis**
   - Examined distributions of numerical and categorical variables.
   - Investigated relationships between recipe characteristics and website traffic.
   - Applied logarithmic transformations to skewed numerical variables.

3. **Model Development**
   - Formulated the problem as a binary classification task.
   - Developed a Logistic Regression classifier as the primary model.
   - Developed a Decision Tree classifier as a comparison model.
   - Applied feature encoding, scaling, and model tuning where appropriate.

4. **Model Evaluation**
   - Evaluated models using precision, recall, F1-score, accuracy, and ROC-AUC.
   - Compared predictive performance using a held-out test set. 
   - Examined feature importance using permutation importance. 

## Key Findings

The Logistic Regression classifier achieved better overall performance than the Decision Tree classifier on the test set.

The Logistic Regression model achieved the business target of at least 80% precision on the test set.

Feature importance analysis also indicated that recipe categories contributed substantially to predictive performance.

## Recommendations and Future Work

- Validate the selected model using additional unseen recipe data.
- Monitor precision and other performance metrics as new data become available.
- Investigate additional recipe characteristics that may improve predictive performance.
- Explore further model optimization and alternative classification algorithms.
- Evaluate the model's performance in a real-world deployment setting before production use.

## Repository Contents

- `recipe_traffic_analysis.ipynb`: Data cleaning, exploratory analysis, model development, and evaluation.

## Reproducibility

The analysis was conducted using Python and Jupyter Notebook.

See `requirements.txt` for the required Python packages.

**Data availability:** The dataset is not included in this repository. 

## Acknowledgements

This project was developed as an independent portfolio exercise following preparation for the DataCamp Data Scientist in Python certification.

This is an independently prepared analysis and is not affiliated with or endorsed by DataCamp. 

