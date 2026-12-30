# Telecom Customer Churn & Retention Dashboard

An interactive Power BI dashboard exploring customer churn, service and contract patterns, and opportunities for retention.

## Dashboard pages

### 1. Overview
- Total customers, churned customers, churn rate, and retention rate
- Churn rate by contract and tenure group
- Customer status breakdown and interactive filters

### 2. Churn Drivers
- Compare churn rates by internet service and payment method
- Explore differences by tech support and online security

### 3. Retention Opportunities
- Heatmap of churn rate by contract and tenure group
- Monthly charges of retained customers by contract
- Filters to explore customer segments

## Key findings

- **7,043** customers in the dataset
- **1,869** churned customers
- **26.54%** overall churn rate
- **73.46%** non-churn rate

These figures describe the full dataset. Segment comparisons show historical patterns and do not predict individual churn.

## Tools

- Power BI Desktop
- DAX for measures and calculated columns
- Power Query for data preparation

## Dataset

The report uses the Telco Customer Churn dataset (`WA_Fn-UseC_-Telco-Customer-Churn.csv`). It includes customer demographics, tenure, services, contracts, payment methods, charges, and churn status.

## Open the dashboard

1. Install Power BI Desktop.
2. Open the submitted `.pbix` report.
3. Use the page tabs to explore the three pages.
4. In Power BI Desktop editing mode, use **Ctrl + Click** on navigation buttons.

If refreshing data, update the CSV path in **Transform data → Data source settings** to your local copy of the dataset.

## Metric definitions

| Metric | Definition |
| --- | --- |
| Total customers | Distinct customer IDs |
| Churned customers | Customers with Churn = Yes |
| Churn rate | Churned customers / total customers |
| Retention rate | Customers with Churn = No / total customers |

## Project structure

The `.pbix` file is the standalone report. If included, the `.pbip` file and its matching `.Report` and `.SemanticModel` folders form the editable Power BI project and should be kept together.
