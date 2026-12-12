# E-Commerce Intelligence Lakehouse

## 1. Introduction

The E-Commerce Intelligence Lakehouse is an end-to-end Data Engineering project built using Databricks, PySpark, SQL and Delta Lake.

The project uses the Olist Brazilian E-Commerce Public Dataset to transform raw e-commerce data into structured, business-ready information using the Medallion Architecture.

## 2. Problem Statement

E-commerce platforms generate large amounts of data related to customers, orders, products, payments, sellers and deliveries.

Analyzing raw data directly can be challenging because it may contain duplicate records, missing values and inconsistent formats.

This project organizes and processes the data through multiple layers to support business analysis and decision-making.

## 3. Project Objectives

- Ingest multiple raw e-commerce datasets into Databricks.
- Organize data using the Medallion Architecture.
- Clean and transform raw data using PySpark.
- Store processed data in Delta tables.
- Create business-oriented Gold analytics tables.
- Perform SQL-based business analysis.
- Develop an interactive Databricks AI/BI Dashboard.

## 4. Dataset Description

**Dataset:** Olist Brazilian E-Commerce Public Dataset

**Source:** Kaggle  
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The project uses the following 9 CSV datasets:

1. Customers
2. Orders
3. Order Items
4. Order Payments
5. Products
6. Sellers
7. Order Reviews
8. Geolocation
9. Product Category Translation

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Databricks Free Edition | Data engineering platform |
| Apache Spark | Distributed data processing |
| PySpark | Data ingestion and transformation |
| SQL | Business analytics |
| Delta Lake | Data storage |
| Databricks AI/BI Dashboard | Data visualization |
| GitHub | Version control and project hosting |
| VS Code | Local project organization |

## 6. Project Architecture

The project follows the Medallion Architecture, which consists of three layers.

### 6.1 Bronze Layer

- Loads the 9 raw CSV datasets into Databricks.
- Stores the ingested data as Delta tables.
- Maintains the raw data structure for further processing.

**Tables created:**
- bronze_customers
- bronze_orders
- bronze_order_items
- bronze_payments
- bronze_products
- bronze_sellers
- bronze_reviews
- bronze_geolocation
- bronze_category_translation

### 6.2 Silver Layer

- Processes data from the Bronze layer.
- Removes duplicate records.
- Filters records with null primary keys.
- Prepares cleaned datasets for analytics.

**Tables created:**
- silver_customers
- silver_orders
- silver_order_items
- silver_payments
- silver_products
- silver_sellers
- silver_reviews
- silver_geolocation
- silver_category_translation

### 6.3 Gold Layer

The Gold layer contains business-oriented analytics tables created using transformed Silver data.

**Tables created:**

1. `gold_sales` – Sales and order item information.
2. `gold_customer_analytics` – Customer spending and purchasing analysis.
3. `gold_seller_analytics` – Seller performance and revenue analysis.
4. `gold_delivery_analytics` – Delivery duration and delay analysis.
5. `gold_category_analytics` – Product category performance analysis.

## 7. Data Processing

The project uses PySpark for data ingestion and transformation.

Major processing activities include:

- Reading CSV datasets from the Databricks Volume.
- Creating Bronze Delta tables.
- Removing duplicate records.
- Filtering records with missing primary keys.
- Transforming and joining datasets.
- Creating Gold analytics tables.

## 8. SQL Business Analytics

SQL queries are used to analyze the processed data and answer business questions.

The project includes 8 analytical queries:

1. Top 10 product categories by revenue.
2. Monthly revenue trend.
3. Top sellers by revenue.
4. Delivery performance analysis.
5. Top customers by spending.
6. Overall business performance KPIs.
7. Payment method analysis.
8. Customer review distribution.

## 9. Dashboard Development

An interactive E-Commerce Intelligence Dashboard was developed using Databricks AI/BI Dashboards.

It contains 8 visualizations:

1. Top 10 Customers by Total Spending
2. Monthly Revenue Trend
3. Top 10 Product Categories by Revenue
4. Top 10 Sellers by Revenue
5. Delivery Performance Analysis
6. Payment Method Analysis
7. Customer Review Distribution
8. Overall Business Performance

## 10. Key Business Metrics

The following metrics were obtained from the project's overall KPI analysis:

| Metric | Result |
|---|---:|
| Total Orders | 98,666 |
| Total Items Sold | 112,650 |
| Total Revenue | 13,591,643.70 |
| Average Item Price | 120.65 |
| Average Order Value | 137.75 |

*Note: Revenue and price values are in the dataset's currency (Brazilian Real).*

## 11. Project Structure

```text
ecommerce-intelligence-lakehouse/
│
├── architecture/
├── dashboard/
├── docs/
│   └── project_documentation.md
├── notebooks/
│   └── 01_data_ingestion.ipynb
├── sql/
│   └── business_analytics.sql
└── README.md
```

## 12. Conclusion

The E-Commerce Intelligence Lakehouse demonstrates an end-to-end Data Engineering workflow using Databricks, PySpark, SQL and Delta Lake.

By implementing the Medallion Architecture, the project transforms raw e-commerce datasets into structured analytics tables and business insights.

The dashboard helps understand sales performance, customer behavior, seller performance, payment methods and delivery operations.

## 13. Future Enhancements

- Implement automated data ingestion using Databricks Workflows.
- Add incremental data processing.
- Introduce data quality validation checks.
- Implement advanced customer segmentation.
- Develop sales forecasting models.
- Enhance dashboard reporting and monitoring.

---

**Project:** E-Commerce Intelligence Lakehouse  
**Architecture:** Medallion Architecture (Bronze, Silver and Gold)  
**Execution:** Batch processing using Databricks notebooks