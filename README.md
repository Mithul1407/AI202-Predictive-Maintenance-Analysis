
# Predictive Maintenance Analysis Using Machine Learning

## 1. Project Overview

This project focuses on analysing industrial machine data to understand failure patterns and identify machines that may be at risk of failure.

The goal is to use data analysis and machine learning to support preventive maintenance, reduce unexpected downtime, and improve machine reliability.

## 2. Business Problem

Unexpected machine failures can interrupt production and increase maintenance costs.

This project explores how machine sensor data can help identify failure-related patterns and support better maintenance decisions.

## 3. Dataset

- **Dataset:** AI4I 2020 Predictive Maintenance Dataset
- **Source:** UCI Machine Learning Repository
- **Records:** 10,000
- **Features:** 14
- **Target:** Machine Failure

The dataset contains machine operating information such as:
- Air Temperature
- Process Temperature
- Rotational Speed
- Torque
- Tool Wear
- Machine Type

## 4. Tools & Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Data Analysis & Implementation

### Data Cleaning
- Checked missing values.
- Checked duplicate records.
- Examined data types and statistical summaries.

### Exploratory Data Analysis
- Analysed machine failure distribution.
- Compared failed and non-failed machines.
- Studied different failure types.
- Examined failure rates across machine types.
- Analysed numerical features and correlations.
- Identified outliers and failure-related patterns.

### Feature Engineering & Machine Learning
- Selected relevant input features.
- Encoded categorical machine types.
- Split data into training and testing sets.
- Applied StandardScaler.
- Built a Logistic Regression classification model.
- Evaluated predictions using accuracy, confusion matrix, precision, recall and F1-score.

## 6. Key Findings

- The dataset contains 10,000 records with no missing or duplicate values.
- 339 machines (3.39%) experienced failures.
- Tool wear and torque showed important relationships with machine failures.
- Failure rates varied across machine types.
- Machine failures were highly imbalanced in the dataset.

## 7. Model Performance

**Algorithm:** Logistic Regression

**Test Accuracy:** 96.75%

| Metric | No Failure | Failure |
|---|---:|---:|
| Precision | 0.97 | 0.64 |
| Recall | 1.00 | 0.10 |
| F1-score | 0.98 | 0.18 |

Although the model achieved 96.75% accuracy, it detected only 10% of actual machine failures.

This highlights the impact of class imbalance and the need for further model improvement.

## 8. Business Recommendations

- Monitor machines with increasing tool wear.
- Pay attention to machines operating under high torque.
- Prioritize machines with higher observed failure rates.
- Improve failure detection by addressing class imbalance.
- Use machine sensor data to support preventive maintenance planning.

## 9. Conclusion

This project provided practical experience in data cleaning, exploratory data analysis, feature engineering and machine learning.

It helped identify patterns associated with industrial machine failures and demonstrated how data analysis can support maintenance decisions.

Future improvements can focus on handling class imbalance and developing models with better failure detection performance.

## 10. Project File

The complete Python notebook is available in this repository:

`PM_PROJ.ipynb`

## Project Screenshots

### Failure Type Analysis
![Failure Type Analysis](images/failure_type_analysis.png)

### Machine Failure Analysis
![Machine Failure Analysis](images/machine_failure_analysis.png)

### Correlation Analysis
![Correlation Analysis](images/correlation_analysis.png)
