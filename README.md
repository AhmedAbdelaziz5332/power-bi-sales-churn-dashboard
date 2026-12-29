# Power BI Sales and Customer Churn Dashboard

A two-page Power BI report on an AdventureWorks-style internet sales model.

## The model

`orders data.xlsx` holds the source tables:

- `fact_InternetSales`: about 60,400 sales rows.
- `dim_Customer`: 18,484 customers.
- `dim_Product`, `dim_SalesTeritory`, `dim_Currency`: the product, territory and currency dimensions.

`sales-and-customer-churn-dashboard.pbix` is the report file.

## Page 1: customers and churn

Total users, churned customers and the churn rate; order segments; sales by currency; product sales; weekend sales against business-day sales.

## Page 2: sales performance

Monthly sales trend; sales by territory and by country; KPIs for orders, product cost and sales quantity; the best month by sales and orders.
