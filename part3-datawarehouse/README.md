# Part 3: Data Warehouse & Analytics

## Contents
- `star_schema_design.md`: star schema explanation + design decisions + sample flow.
- `warehouse_schema.sql`: schema creation.
- `warehouse_data.sql`: sample data meeting minimum counts.
- `analytics_queries.sql`: OLAP analytics queries.

## Run (MySQL)
```bash
mysql -u root -p fleximart_dw < warehouse_schema.sql
mysql -u root -p fleximart_dw < warehouse_data.sql
mysql -u root -p fleximart_dw < analytics_queries.sql
```
