# Telecom Customer Churn Analysis

End-to-end churn analysis of a telecom customer dataset using **Python (cleaning and EDA)**, **SQL (MySQL Workbench)** and **Power BI**.

## Business Problem
A telecom company is losing customers. This project finds how many customers leave and which customer groups, services and billing patterns are linked to churn, so retention efforts can be targeted.

## Dataset
- **File:** `data/WA_Fn-UseC_-Telco-Customer-Churn.csv` (IBM Telco Customer Churn dataset)
- **Size:** 7,043 customers, 21 columns
- **Target column:** `Churn` (Yes / No)
- **Cleaned file:** `data/cleaned_telco_churn.csv` (output of the Python notebook, with an added `tenuregroup` column)

| Group | Columns |
|---|---|
| Customer profile | customerID, gender, SeniorCitizen, Partner, Dependents, tenure |
| Services | PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies |
| Account | Contract, PaperlessBilling, PaymentMethod, MonthlyCharges, TotalCharges |
| Target | Churn |

## Tools Used
- Python (pandas, Google Colab): data cleaning and exploratory data analysis (`python/churn_analysis.ipynb`)
- MySQL Workbench: SQL churn analysis (`sql/churn_analysis.sql`)
- Power BI: interactive dashboard (`powerbi/churn_dashboard.pbix`)

## Project Workflow
1. **Data cleaning (Python):** found 11 blank values in `TotalCharges` (stored as text), converted them to null and changed the column to numeric. These are customers with 0 months of tenure.
2. **Feature creation (Python):** grouped tenure into `new` (0-12 months), `mid` (13-48 months) and `long` (49+ months).
3. **EDA (Python):** calculated churn rate by contract, demographics, tenure, services, billing and payment method.
4. **SQL analysis:** loaded the data into MySQL (`telecom_churn`, table `customers`) and wrote queries for overall, gender-wise and senior-citizen-wise churn.
5. **Dashboard:** built a Power BI dashboard to visualise churn.

## Key Insights
- Overall churn rate is **26.54%** (1,869 of 7,043 customers churned).
- **Contract:** month-to-month customers churn at **42.71%**, versus 11.27% for one-year and 2.83% for two-year contracts.
- **Tenure:** new customers (0-12 months) churn at **47.44%**, versus 23.64% for mid and 9.51% for long-tenure customers. In the first 3 months churn reaches **56.21%**.
- **Demographics:** senior citizens churn at **41.68%** (non-seniors 23.61%). Customers without a partner (32.96%) or without dependents (31.28%) churn more. Gender makes little difference (female 26.92%, male 26.16%).
- **Internet service:** fiber optic customers churn at **41.89%**, versus 18.96% for DSL and 7.40% for no internet.
- **Add-on services:** customers without online security (41.77%) or tech support (41.64%) churn far more than those with them (14.61% and 15.17%).
- **Billing:** electronic check users churn at **45.29%**, versus 15-19% for other payment methods. Paperless billing customers churn at 33.57% (16.33% without).
- **Charges:** churned customers pay more per month on average (74.44 vs 61.27).

## Recommendations
- Push new customers towards one-year or two-year contracts with discounts, and focus retention in the first 3 months.
- Bundle online security and tech support with fiber optic plans.
- Encourage customers to move from electronic check to automatic payments.
- Offer targeted plans and support to senior citizens.
- Do not base retention strategy on gender, because the gap is small.

## Dashboard
![Dashboard]<img width="1920" height="950" alt="Screenshot (230)" src="https://github.com/user-attachments/assets/ce451d17-78a7-4fcd-9e83-b84f137b0db7" />
<img width="1920" height="971" alt="Screenshot (231)" src="https://github.com/user-attachments/assets/689b7702-ba93-4137-9920-080eac2c7bff" />
<img width="1920" height="970" alt="Screenshot (232)" src="https://github.com/user-attachments/assets/031ae50c-40c2-482d-8c85-c817707810a4" />


## How to Run
1. **Python:** open `python/churn_analysis.ipynb` in Google Colab or Jupyter, upload `WA_Fn-UseC_-Telco-Customer-Churn.csv` when asked, and run all cells.
2. **SQL:** create the database with `CREATE DATABASE telecom_churn;`, import the CSV into a table named `customers`, then run `sql/churn_analysis.sql`.
3. **Power BI:** open `powerbi/churn_dashboard.pbix` in Power BI Desktop.

## Repository Structure
```
telecom-customer-churn-analysis/
├── data/      WA_Fn-UseC_-Telco-Customer-Churn.csv, cleaned_telco_churn.csv
├── python/    churn_analysis.ipynb
├── sql/       churn_analysis.sql
├── powerbi/   churn_dashboard.pbix
└── README.md
```
