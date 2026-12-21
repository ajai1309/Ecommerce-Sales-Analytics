# Project Architecture

## Overview

This project follows the Medallion Architecture to transform raw e-commerce data into business-ready analytical datasets.

## Data Flow

### Source Data
Four CSV files:
- customers.csv
- products.csv
- orders.csv
- order_items.csv

### Bronze Layer
- Ingest raw CSV files into Databricks.
- Store source data as Delta tables.
- Capture ingestion metadata.

### Silver Layer
- Remove duplicate records.
- Handle missing and invalid values.
- Standardize data formats.
- Validate customer, order and product relationships.
- Calculate order-item revenue.

### Gold Layer
Create five analytical tables:
- gold_sales_detail
- gold_product_performance
- gold_monthly_sales
- gold_category_performance
- gold_city_performance

### Visualization Layer
Connect Gold tables to Power BI and build an interactive dashboard with:
- Revenue and order KPIs
- Monthly revenue trend
- Top 10 products
- Category performance
- City performance
- Month, category, city and order-status filters

## Technology Stack

Databricks | PySpark | Delta Lake | Power BI | Python
