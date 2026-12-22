# Customer Churn Analysis

## Project Overview

This project explores customer churn using Python and SQLite. I analysed customer, subscription and support data to understand churn patterns across plans, locations and customer support activity.

## Objectives

- Calculate churn and retention rates
- Compare churn across subscription plans
- Analyse monthly cancellation trends
- Calculate average customer tenure and ARPU
- Examine the relationship between support escalations and churn
- Segment customers using existing churn scores

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite
- Jupyter Notebook

## Dataset

The SQLite database contains three tables

- `db_customer` — Customer information
- `db_subscription` — Subscription details
- `db_support` — Complaint and support records

## Project Workflow

1. Load data from SQLite.
2. Clean and standardise the data.
3. Convert date columns into datetime format.
4. Create the churn flag using cancellation dates.
5. Merge customer, subscription and support tables.
6. Calculate churn and retention metrics.
7. Analyse churn by plan and location.
8. Visualise trends and correlations.
9. Categorise customers using existing churn scores.

## Key Insights

| Metric | Result |
|---|---|
| Churn Rate | 28.57% |
| Retention Rate | 71.43% |
| Basic Plan Churn | 60.00% |
| Standard Plan Churn | 22.22% |
| Premium Plan Churn | 14.29% |
| ARPU | 18.85 |
| Average Tenure | 1,609 days |
| Escalation Rate | 19.05% |
| Average Complaints per User | 0.43 |
| Escalation and Churn Correlation | 0.77 |

## Findings

- Basic had the highest churn rate among the three plans.
- Karnataka had the highest state-wise churn rate at 100%, based on two customers.
- September 2024 had the highest cancellation count with two cancellations.
- Escalation and churn showed a positive correlation of 0.77.
- Monthly charges for churned customers totalled 73.94.


## Project Files

- `Customer Churn Analysis.ipynb` — Python analysis notebook
- `Customer_Churn_Notebook_Report.docx` — Analysis report
- `README.md` — Project documentation

## Conclusion

The analysis highlights differences in churn across subscription plans and locations. Support escalations also showed a positive relationship with churn.

The dataset contains 21 customers, so the findings should be interpreted with this sample size in mind. Average tenure may change depending on the notebook run date.
