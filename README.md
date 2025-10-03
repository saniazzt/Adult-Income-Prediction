# Adult Income Prediction

Predict whether a person earns more than \$50K/year using the **Adult Income dataset** from [UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/adult).

This project was developed for Artificial Intelligence course at Amirkabir University of Technology.

---

## Overview

This project follows a standard ML workflow:

- Load, clean, and explore the dataset  
- Handle missing values and encode categorical features  
- Scale numerical features  
- Address class imbalance (SMOTE / oversampling)  
- Train and evaluate multiple models: KNN, Decision Trees, Random Forest, XGBoost, Logistic Regression, SVM, Neural Networks  
- Optimize performance with hyperparameter tuning  

---

## Features

- Numerical & categorical feature preprocessing
- Visualizing data using several plots such as bar plots, Histograms, Violin Plots, ect.
- Exploratory data analysis (correlations, distributions)  
- Class imbalance handling  
- Model comparison based on accuracy, F1-score, and ROC-AUC  

---

## Technologies

Python, Pandas, NumPy, Scikit-learn, XGBoost, LightGBM, Matplotlib, Seaborn  

---

## Conclusion

A complete pipeline for predicting income class with machine learning, demonstrating preprocessing, feature engineering, modeling, and evaluation.

![model scoring](image.png)
*The result of model comparison based on 4 performance metrics* 