Credit Card Fraud Risk Command Center

An end-to-end interactive Excel dashboard built with **Power Query, PivotTables, PivotCharts, and Slicers** to analyze credit card fraud patterns across merchant categories, payment methods, transaction channels, devices, and geographies.


Business Problem

Manual fraud monitoring is slow, reactive, and lacks systematic visibility across transaction dimensions. This project builds a dynamic Excel dashboard that identifies high-risk fraud segments and enables instant filtering for decision-making.


Dataset

- Source: Kaggle — Credit Card Fraud Detection (500K Transactions)
- Link: https://www.kaggle.com/datasets/kuldeepjangra/credit-card-fraud-detection-500k-transactions
- Records Analyzed: 99,267 transactions
- Features Used: transaction_id, customer_id, transaction_time, transaction_amount, merchant_category, transaction_type, payment_method, city, country, device_type, operating_system, browser, card_type, is_fraud, risk_score, merchant_risk_level, Hour
- Target Variable: 'is_fraud' (0 = Legitimate, 1 = Fraudulent)


Approach

1.Power Query (Data Cleaning): Imported raw CSV, promoted headers, standardized data types, removed duplicates on `transaction_id`, and engineered derived columns (`Hour`, `DayOfWeek`, `IsLateNight`, `IsOnline`, `HighRiskMerchant`, `RiskScore`).
2.Rule-Based Fraud Logic: Combined high-risk merchant categories, online channels, cross-border transactions, and late-night hours into a `RiskScore`.
3.PivotTables + PivotCharts: Built 8 analytical views across merchant category, transaction type, payment method, device type, country, risk score, merchant risk level, and hour.
4.Interactive Dashboard: 4 KPI cards + 4 Slicers (`payment_method`, `transaction_type`, `device_type`, `country`) connected via Report Connections to all charts.


Key KPIs

| Metric | Value |
|---|---|
| Total Transactions | 99,267 |
| Overall Fraud Rate | 2.31% |
| Fraud Count | 2,292 |
| Total Fraud Amount | ₹ 3,29,461.03 |


<details>
<summary>Click to view Key Insights</summary>
    
Key Insights

- Payment Method: Credit Card has the highest fraud rate at 2.51%, while Digital Wallet is safest at 2.18%.
- Merchant Category: Luxury merchants show the highest fraud rate at 2.69%, followed by Restaurants at 2.40%.
- Transaction Type: POS transactions have the highest fraud rate at 2.4%, slightly above Online and ATM (~2.3%).
- Device Type: Desktop transactions show the highest fraud rate at 2.42%, followed by Tablet (2.30%) and Mobile (2.21%).
- Country: France has the highest fraud rate at 2.64%, followed by UK (2.33%) and USA (2.30%).
- Risk Score: Transactions with risk score 80+ show fraud rates above 12%, validating the rule-based scoring logic.
- Merchant Risk Level: High-risk merchants show 3.87% fraud rate vs Low-risk at 2.11%.
- Hour: Late-night hours (0–5 AM) show elevated fraud rates up to 3.05%.
</details>


Dashboard Preview

![Dashboard Full](screenshots/03_dashboard_full.png)

Filtered View (Credit Card / Online)
![Dashboard Filtered](screenshots/04_dashboard_filtered.png)

Power Query Cleaning
![Power Query](screenshots/02_power_query_cleaning.png)


Repository Structure

'text'
credit-card-fraud-command-center/
├── README.md
├── .gitignore
├── data/
│   ├── raw/                # Original Kaggle CSV
│   └── processed/          # Cleaned data (cleaned_fraud_data.xlsx)
├── dashboard/
│   └── fraud_risk_command_center.xlsx
├── screenshots/
│   ├── 01_raw_data_preview.png
│   ├── 02_power_query_cleaning.png
│   ├── 03_dashboard_full.png
│   └── 04_dashboard_filtered.png
└── docs/
    └── methodology.md

How to Use
1. Open `fraud_risk_command_center.xlsx`
2. If prompted to update the data source path, point it to `data/raw/credit_card_fraud_500k.csv`
3. Click Data → Refresh All to refresh Power Query
4. Use the 4 slicers on the Dashboard sheet to filter all charts interactively
