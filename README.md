# E-Commerce Sales Analytics & Data Engineering Pipeline

## Project Overview

An end-to-end e-commerce analytics project that demonstrates data engineering and business intelligence capabilities using **Databricks, PySpark, Delta Lake, and Power BI**.

The project transforms raw e-commerce data into clean, structured analytical datasets and presents business insights through an interactive Power BI dashboard.

## Technology Stack

- **Data Engineering:** Databricks, PySpark, Python
- **Data Storage:** Delta Lake
- **Data Analytics:** SQL, Python
- **Data Visualization:** Microsoft Power BI
- **Data Processing Architecture:** Medallion Architecture (Bronze, Silver, Gold)

## Project Architecture

Raw CSV Files → Bronze Layer → Silver Layer → Gold Layer → Power BI Dashboard

### 1. Bronze Layer – Raw Data Ingestion

- Ingested four raw CSV datasets into Databricks.
- Created Delta tables for customers, products, orders, and order items.
- Preserved source file information and ingestion timestamps.

### 2. Silver Layer – Data Cleaning and Transformation

- Removed duplicate records.
- Handled missing and invalid values.
- Standardized customer, product, and order information.
- Validated data types and date formats.
- Checked referential integrity between related datasets.
- Created calculated line-item revenue.

### 3. Gold Layer – Business Analytics

Created analytical tables for:

- Detailed sales transactions.
- Product performance.
- Monthly sales performance.
- Category performance.
- City-wise sales performance.

## Dashboard Preview

![E-Commerce Sales Analytics Dashboard](powerbi/dashboard_screenshot.png)

### Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Revenue | ₹19,39,139 |
| Total Orders | 195 |
| Total Customers | 89 |
| Total Units Sold | 1,211 |

### Project Notebooks

| Layer | Notebook |
|---|---|
| Bronze | [01_Read_Raw_Data](databricks/01_Read_Raw_Data.ipynb) |
| Silver | [02_Silver_Data_Cleaning](databricks/02_Silver_Data_Cleaning.ipynb) |
| Gold | [03_Gold_Layer_Analytics](databricks/03_Gold_Layer_Analytics.ipynb) |

### Project Documentation

- [Project Architecture](documentation/project_architecture.md)
- [Power BI Dashboard](powerbi/Ecommerce_Sales_Analytics_Dashboard.pbix)

### Business Insights

- Electronics generated the highest category revenue.
- Coimbatore was the highest-revenue city.
- Bookshelf was the highest-revenue product.
- November recorded the highest monthly revenue.

## Power BI Dashboard

The interactive dashboard provides insights into:

- Total Revenue
- Total Orders
- Total Customers
- Total Units Sold
- Monthly Revenue Trends
- Top 10 Products by Revenue
- Revenue by Category
- Revenue by City

Interactive filters include Month-Year, Category, City, and Order Status.

## Key Business Insights

- Total Revenue: ₹19,39,139
- Total Orders: 195
- Total Customers: 89
- Total Units Sold: 1,211
- Highest-revenue category: Electronics
- Highest-revenue city: Coimbatore
- Highest-revenue product: Bookshelf

## Project Objectives

- Develop an end-to-end data processing pipeline.
- Apply data cleaning and validation techniques.
- Implement the Medallion Architecture.
- Build analytical datasets using PySpark and Delta Lake.
- Develop an interactive business intelligence dashboard.

## Author

Ajai Arumugam

**Project Focus:** Data Engineering | Data Analytics | Business Intelligence
