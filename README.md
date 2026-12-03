
Project Overview: E-Commerce Profit Optimization & Customer Retention
This project analyzes 51,290 e-commerce transactions across 38,997 customers in FY 2018 ($7.81M in total sales and $3.61M in profit, at a 46.2% blended order margin) to uncover where profit leaks and how retention can scale revenue.   
E-commerce Dataset.csv.zip


Data & Feature Engineering: Cleaned the transaction log (handling a handful of missing fields and an undefined payment label) and engineered Profit_Margin and Gross_Revenue metrics across 4 product categories and 42 SKUs.   
E-commerce Dataset.csv.zip


Seasonality & Category Economics: Found that H2 generates 58.3% of annual profit (peaking in May, July, and November), with Fashion driving 57.4% of total profit ($2.07M) while Electronics accounts for just 4.8% ($174K) and faces tighter SKU margins.   
E-commerce Dataset.csv.zip

Discount Elasticity: Showed that order volume peaks at 20%–30% discounts (48.1% of orders at 41.5%–43.8% margin), whereas pushing discounts to 40%–50% cuts order volume by 25.8% from the 30% tier and compresses margin to 40.9% without lifting average basket size.   
E-commerce Dataset.csv.zip


RFM Customer Segmentation & Profit Modeling: Used K-Means clustering on Recency, Frequency, and Monetary profit to group customers into 4 tiers—highlighting that 74.5% of buyers order only once (including 15,688 Recent Single-Buyers who represent a prime second-order conversion pool)—and trained a Random Forest model (
R
2
=
1.00
R 
2
 =1.00, 
MAE
=
$
0.01
MAE=$0.01) to pinpoint Shipping_Cost as a primary order-profit lever.   
E-commerce Dataset.csv.zip
