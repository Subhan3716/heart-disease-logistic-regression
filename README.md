# Heart Disease Logistic Regression

This is a beginner-friendly machine learning project where I used Logistic Regression to predict heart disease from a medical dataset.

The main goal was to practice a complete classification workflow: checking the data, doing basic EDA, splitting the data, training a Logistic Regression model, evaluating the results, and comparing the model before and after scaling.

## What This Notebook Covers

- Loading and checking the heart disease dataset
- Null value check
- Target distribution check
- Basic EDA plots
- Train/test split
- Logistic Regression without scaling
- Model evaluation using accuracy, precision, recall, F1-score, and classification report
- Confusion matrix print and plot
- Scaling with `StandardScaler`
- Logistic Regression with scaling
- Final comparison of both results

## File

- `heart_disease_logistic_regression_project.ipynb` - final cleaned notebook

## Dataset Note

The notebook uses `heart.csv`. To run the notebook locally, keep `heart.csv` in the same folder as the notebook.

## Results

The Logistic Regression model performed well on the test data.

| Model | Accuracy |
| --- | ---: |
| Without Scaling | 88.52% |
| With Scaling | 85.25% |

In this run, the model without scaling performed slightly better.

## Main Learning

This project helped me understand how Logistic Regression is used for binary classification and how different evaluation metrics are used to judge a classification model.
