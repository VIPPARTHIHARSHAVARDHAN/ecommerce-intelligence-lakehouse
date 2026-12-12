# E-Commerce Intelligence Lakehouse

An end-to-end Data Engineering project built using Databricks, PySpark, SQL and Delta Lake, based on the Olist Brazilian E-Commerce dataset.

## Project Overview

This project transforms raw e-commerce data into business-ready analytics using the Medallion Architecture.

## Technology Stack

- Databricks Free Edition
- Apache Spark (PySpark)
- Python
- SQL
- Delta Lake
- Databricks AI/BI Dashboards
- Kaggle Olist Dataset

## Architecture

The project follows three layers:

1. **Bronze:** Raw CSV data stored as Delta tables.
2. **Silver:** Cleaned data with duplicate and null-key filtering.
3. **Gold:** Business analytics tables for sales, customers, sellers, categories and delivery.

## Key Implementations

- Ingested 9 CSV datasets.
- Created 9 Bronze tables.
- Created 9 Silver tables.
- Created 5 Gold analytics tables.
- Performed SQL-based business analysis.
- Developed an interactive dashboard with 8 visualizations.

## Business Analytics

- Monthly revenue trends
- Top product categories
- Top sellers
- Customer spending
- Delivery performance
- Payment method analysis
- Customer review distribution
- Overall business KPIs

## Dataset

Olist Brazilian E-Commerce Public Dataset:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Project Status

Completed as an end-to-end learning project using batch ingestion and notebook-based execution.