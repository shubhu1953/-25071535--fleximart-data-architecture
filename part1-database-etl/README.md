# Part 1: Database Design & ETL

## What this part includes
- `etl_pipeline.py`: Reads raw CSVs, cleans issues, loads into MySQL.
- `schema_documentation.md`: ER description + 3NF justification + sample rows.
- `business_queries.sql`: Required business reporting queries.
- `data_quality_report.txt`: Auto-generated metrics after ETL run.

## How to run
```bash
export DB_HOST=localhost
export DB_PORT=3306
export DB_USER=root
export DB_PASSWORD=YOUR_PASSWORD
export DB_NAME=fleximart

python etl_pipeline.py
```
