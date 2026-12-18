# Customer Churn Prediction – Task 04

## 1. Project Overview

This project focuses on documenting model limitations, validating a customer churn dataset, evaluating model performance, and recommending customer retention experiments.

The project uses a synthetic customer dataset for educational purposes.

## 2. Dataset Information

- **Dataset:** `practice-data (1).csv`
- **Total Records:** 160
- **Total Columns:** 6
- **Unique Customer IDs:** 8
- **Target Variable:** `churn`

### Features Used

- `tenure_months`
- `monthly_charge`
- `tickets`
- `contract`

The target variable is `churn`, where 0 represents no churn and 1 represents churn.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

No scikit-learn library was used. Logistic Regression was implemented manually using NumPy and Gradient Descent.

## 4. Model Information

- **Algorithm:** Logistic Regression
- **Learning Rate:** 0.01
- **Training Epochs:** 3000
- **Classification Threshold:** 0.20
- **Training Records:** 120
- **Testing Records:** 40

The dataset was divided by customer ID to avoid placing records from the same customer ID in both training and testing sets.

## 5. Model Evaluation Results

The final test results using a threshold of 0.20 are:

| Metric | Result |
|---|---:|
| Accuracy | 72.50% |
| Precision | 44.44% |
| Recall | 40.00% |
| F1 Score | 42.11% |

### Confusion Matrix

| | Predicted No Churn | Predicted Churn |
|---|---:|---:|
| Actual No Churn | 25 | 5 |
| Actual Churn | 6 | 4 |

The model correctly identified 4 out of 10 actual churn records. Its churn detection performance is limited.

## 6. Data Validation

Three validation cases were performed:

1. **Normal Dataset:** Confirmed that the original dataset passed validation.
2. **Empty Dataset:** Successfully detected an empty input.
3. **Invalid Churn Value:** Successfully detected a churn value outside the permitted 0 and 1 range.

All three validation cases passed.

## 7. Customer Retention Experiments

Three possible retention experiments were recommended:

### Experiment 1: Customer Support Follow-up
- Target: Customers with multiple support tickets.
- Action: Provide proactive support follow-ups.
- Success Measure: Churn rate and customer satisfaction.

### Experiment 2: New Customer Engagement
- Target: Newer customers.
- Action: Provide onboarding guidance and regular check-ins.
- Success Measure: 30-day and 60-day retention.

### Experiment 3: Contract Experience
- Target: Quarterly-contract customers.
- Action: Explain renewal options and collect customer feedback.
- Success Measure: Renewal rate and churn rate.

These experiments are recommendations that require controlled testing.

## 8. Model Limitations

- The dataset contains only 160 records and 8 unique customer IDs.
- The test set contains records from only 2 customer IDs.
- Multiple records exist for each customer ID.
- The chronological meaning of repeated records is not documented.
- The model has limited churn detection performance.
- The results may not generalize to real-world customers.
- Observed relationships do not establish causation.
- The threshold was selected using a small training sample.

## 9. How to Run the Project

1. Install Python and Jupyter Notebook.
2. Install the required libraries: Pandas, NumPy, Matplotlib and Seaborn.
3. Place the dataset files in the project folder.
4. Open the Jupyter Notebook.
5. Run the notebook cells in sequence.
6. Review the model evaluation, validation results and retention recommendations.

## 10. Project Deliverables

- `model-card.txt` – Model information, evaluation and limitations.
- `retention-memo.txt` – Customer retention recommendations.
- `validation-results.csv` – Validation test results.
- `retention-experiments.csv` – Proposed retention experiments.
- `README.md` – Project overview and execution instructions
