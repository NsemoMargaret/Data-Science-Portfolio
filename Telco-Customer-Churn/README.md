# Telco Customer Churn Analysis

## Project Overview
This project explores customer churn in a telecommunications company. The aim is to understand customer behaviour, identify patterns associated with churn, and explore how data analysis and machine learning can support customer retention.

## Objectives
- Explore the dataset and understand its structure.
- Clean and prepare the data for analysis.
- Perform exploratory data analysis (EDA).
- Identify patterns and factors associated with customer churn.
- Build a machine learning model to predict customer churn.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow
1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Data visualization
5. Model preparation and training
6. Model evaluation

## Key Findings

- The dataset contained 7,043 customer records and 21 original columns.
- Approximately 26.54% of customers had churned, while 73.46% remained.
- Customers who churned had an average tenure of approximately 18 months.
- Customers who stayed had an average tenure of approximately 38 months.
- The analysis revealed a noticeable difference in customer tenure between the two groups.

## Model Evaluation

A Random Forest Classifier was trained using an 80/20 train-test split.

Evaluation results:

- Accuracy: 80.62%
- Churn precision: 67%
- Churn recall: 53%
- Churn F1-score: 59%

The model performed better at identifying customers who stayed than customers who churned. This indicates room for improvement, particularly in identifying potential churn cases.

## Business Recommendations

Based on the exploratory findings:

- Prioritise customer retention during the early stages of the customer relationship.
- Investigate factors contributing to shorter customer tenure.
- Consider targeted retention strategies for customers showing signs of disengagement.
- Further improve the predictive model to increase its ability to identify customers likely to churn.
- `Telco_Customer_Churn.ipynb` — Jupyter Notebook containing the analysis and model development.

## Project Visualizations

The visualizations below provide a graphical view of customer churn patterns identified during the exploratory data analysis.

![Customer Churn Bar Plot and Box Plot](churn-barplot.png)

## Author
Margaret Nsemo
