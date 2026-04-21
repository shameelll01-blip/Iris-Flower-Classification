# Iris Flower Classification

 ### Project Overview

This project focuses on classifying iris flowers into different species using machine learning algorithms. The dataset is taken from sklearn and contains measurements of flower features.

## Objective

The objective of this project is to:

Understand classification algorithms
Apply them to a real dataset
Compare model performance
## Dataset

The dataset used is the Iris dataset, which includes:

Sepal length
Sepal width
Petal length
Petal width

Target classes:

Setosa
Versicolor
Virginica
## Steps Performed
1. Data Loading and Preprocessing
Loaded dataset using sklearn
Checked for missing values (none found)
Scaled features using StandardScaler
Detected outliers using boxplots
2. Exploratory Data Analysis (EDA)
Used pairplot to visualize relationships
Used boxplot to detect outliers
Checked skewness of data
3. Model Building

Implemented the following models:

Logistic Regression
Decision Tree
K-Nearest Neighbors (KNN)
4. Model Evaluation
Calculated accuracy for each model
Used confusion matrix for performance analysis
Compared all models
## Results
All models achieved high accuracy
Logistic Regression, Decision Tree, and KNN performed similarly
Dataset is simple and well-structured
## Conclusion
Machine learning models can effectively classify iris flowers
Logistic Regression is simple and efficient
KNN and Decision Tree are easy to understand and interpret
## Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
