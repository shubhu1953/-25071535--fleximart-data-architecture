# FlexiMart Data Architecture Project

**Student Name:** Shubhankar Satkar
**Student ID:** 25071535  
**Email:** shubhu1980@gmail.com
**Date:** 2026-01-02  

## Project Overview
This project builds an end-to-end data architecture for FlexiMart, starting from raw CSV files and ending with an analytics-ready data warehouse. It includes a Python ETL pipeline into MySQL, business SQL reporting queries, MongoDB document analysis and operations, and OLAP-style queries on a star schema.

## Repository Structure
├── data/  
├── part1-database-etl/  
├── part2-nosql/  
└── part3-datawarehouse/  

## Technologies Used
- Python 3.x, pandas, mysql-connector-python
- MySQL 8.0
- MongoDB 6.0

## Setup Instructions

### 1) Place raw CSVs in `data/`
This repo already includes your uploaded files:
- `data/customers_raw.csv`
- `data/products_raw.csv`
- `data/Sales_raw.csv` (capital S preserved)

### 2) MySQL setup
```bash
mysql -u root -p -e "CREATE DATABASE fleximart;"
mysql -u root -p -e "CREATE DATABASE fleximart_dw;"
```

### 3) Run Part 1 ETL
```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r part1-database-etl/requirements.txt

export DB_HOST=localhost
export DB_PORT=3306
export DB_USER=root
export DB_PASSWORD=YOUR_PASSWORD
export DB_NAME=fleximart

python part1-database-etl/etl_pipeline.py
```

### 4) Run Part 1 business queries
```bash
mysql -u root -p fleximart < part1-database-etl/business_queries.sql
```

### 5) Data Warehouse (Part 3)
```bash
mysql -u root -p fleximart_dw < part3-datawarehouse/warehouse_schema.sql
mysql -u root -p fleximart_dw < part3-datawarehouse/warehouse_data.sql
mysql -u root -p fleximart_dw < part3-datawarehouse/analytics_queries.sql
```

### 6) MongoDB (Part 2)
```bash
mongosh < part2-nosql/mongodb_operations.js
```

## Key Learnings
- Implemented a full ETL workflow including validation, standardization, and surrogate key mapping.
- Designed normalized transactional schema (3NF) and dimensional star schema for analytics.
- Used MongoDB flexible documents and aggregations for a diverse product catalog and reviews use-case.

## Challenges Faced
1. Handling missing and inconsistent IDs in sales data → dropped invalid rows and logged data quality metrics.
2. Mapping raw IDs to surrogate keys safely → built in-memory maps during insert and validated foreign keys.


## Repository Name
25071535--fleximart-data-architecture
