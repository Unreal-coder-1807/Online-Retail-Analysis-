# Online Retail: Data Warehouse, OLAP and Churn Prediction

End-to-end analysis of the UCI Online Retail data (December 2010 to December 2011): cleaning, a star schema, OLAP, customer segmentation, market basket analysis and churn prediction.

**[Visual report (PDF)](reports/Online_Retail_Report.pdf)**

![Monthly net revenue](images/monthly_revenue.png)

## Key results

| Measure | Value |
|---|---|
| Net product revenue | 9.80M |
| Identified customers | 4,324 |
| Peak month | November 2011 (1.44M) |
| Churn rate (90-day window) | 43% (1,448 of 3,363) |
| Logistic Regression test accuracy | 67.2% (baseline 56.9%) |
| Logistic Regression test ROC-AUC | 0.738 (later-period check 0.743) |

## Pipeline

1. Exploration and cleaning: duplicates, data types, descriptions, non-product codes
2. Netting of cancellations against earlier purchases
3. Outlier flagging (IQR)
4. Star schema: `fact_sales` with customer, product, date and country dimensions
5. OLAP: roll-up, drill-down, slice, dice, pivot
6. Sales analysis
7. RFM scoring, K-Means clustering, cohort retention
8. Market basket analysis
9. Churn prediction: baseline, Logistic Regression, Random Forest, Gradient Boosting

## Repository layout

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── customer-churn-and-analysis.ipynb
├── reports/
│   └── Online_Retail_Report.pdf
└── images/
```

## Dataset

The data is not included. Get the data from the [UCI Machine Learning Repository: Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) and save it as `data.csv` (convert to CSV if you download the Excel file). The notebook expects dates like `12/1/2010 8:26`.

## How to run

**Kaggle:** upload the notebook, attach the dataset above, then choose *Restart & Run All*.

**Locally:**

```bash
pip install -r requirements.txt
DATA_PATH=/full/path/to/data.csv jupyter notebook notebooks/customer-churn-and-analysis.ipynb
```

## Outputs

CSV files are written to `/kaggle/working` on Kaggle. Locally they go to an `output/` folder in the notebook's working directory.

`fact_sales`, `dim_customer`, `dim_product`, `dim_date`, `dim_country`, `customer_rfm`, `market_basket_rules`, `churn_scores`

## Highlights

![Cohort retention](images/cohort_retention.png)

![Confusion matrix and ROC curves](images/confusion_roc.png)

## Limitations

- One year of data, and December 2011 ends on the 9th.
- Cancellations that cannot be matched to a purchase are not subtracted.
- Churn performance is moderate.
