.# PhonePe Pulse Data Visualization and Exploration

## Problem Statement
Analyse PhonePe Pulse data and build an interactive geo-visualization dashboard with growth rate (YoY, CAGR) and KPIs.

## Tools
Power BI, Power Query, DAX

## Data
Cleaned PhonePe Pulse CSV files (aggregated, map and top tables for transactions and users).

## Dashboard File
PhonePe_Dashboard.pbix (open with Power BI Desktop)

## Dashboard Pages
Overview, Growth, Users, Transactions, Districts

## Features
- Filled geo map of state-wise transaction amount
- Dropdown slicers (states, year, quarter, transaction type, district, brand, period)
- KPIs: Total Transactions, Total Amount, Avg Transaction Value, YoY Growth %, CAGR
- Top 10 states, districts and brands

## Key Insights
- Overall Performance: Between Q1 2018 and Q4 2022, the platform recorded a total of 72 billion transactions worth ₹121.41 trillion, with an average transaction value of roughly ₹1.69K.
- Payment Categories: Peer-to-peer (P2P) payments dominate the overall transaction value with an 80.11% share, followed by Merchant payments at 15.84% and Recharge & bill payments at 3.91%.
- Top Performing States: In terms of total transaction amount, Telangana, Maharashtra, and Karnataka lead all other states.
- Quarterly Growth Trend: Transaction volumes and values grew steadily from 2018 to 2022, with a noticeable spike in adoption after 2020.
- Annual Growth (YoY & CAGR): The sharpest year-over-year (YoY) growth occurred in 2022 at 64,266,322,910,904.33%, while the overall Compound Annual Growth Rate (CAGR) stands at 150.85%.
- User Device Demographics: Out of 373 million registered users, Xiaomi is the most popular brand (23.71%), closely followed by Vivo (20.71%) and Samsung (17.67%).
- District-Level Leaders: At the district level, Bengaluru Urban and Hyderabad top the charts in transaction activity.
- Data Limitations: User registration data is only available up to Q1 2022, and district-level figures are best used for relative comparison rather than exact totals

## Screenshots
![Map](map_v1.png.png)
![Growth](4_growth.png.png)
![Districts](5_districts.png)
![Top](6_top.png)
![Overview](1_overview.png)
![Transaction](2_transactions.png)
![Users](3_users.png)
