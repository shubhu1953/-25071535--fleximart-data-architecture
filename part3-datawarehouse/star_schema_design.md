# FlexiMart Star Schema Design

## Section 1: Schema Overview

### FACT TABLE: fact_sales
**Grain:** One row per product per order line item  
**Business Process:** Sales transactions (line item level)

**Measures (Numeric Facts):**
- quantity_sold: Number of units sold
- unit_price: Price per unit at time of sale
- discount_amount: Discount applied
- total_amount: Final amount (quantity × unit_price - discount)

**Foreign Keys:**
- date_key → dim_date
- product_key → dim_product
- customer_key → dim_customer

---

### DIMENSION TABLE: dim_date
**Purpose:** Date dimension for time-based analysis  
**Type:** Conformed dimension  
**Attributes:**
- date_key (PK): Surrogate key integer (YYYYMMDD)
- full_date: Actual date
- day_of_week: Monday, Tuesday, etc.
- day_of_month: 1–31
- month: 1–12
- month_name: January, February, etc.
- quarter: Q1–Q4
- year: 2023, 2024, etc.
- is_weekend: Boolean

---

### DIMENSION TABLE: dim_product
**Purpose:** Product attributes for slicing sales  
**Attributes:**
- product_key (PK): Surrogate key
- product_id: Business/natural product identifier
- product_name: Name
- category: Category
- subcategory: Subcategory
- unit_price: Current list price (for reference)

---

### DIMENSION TABLE: dim_customer
**Purpose:** Customer attributes for segmentation  
**Attributes:**
- customer_key (PK): Surrogate key
- customer_id: Business/natural customer identifier
- customer_name: Full name
- city: City
- state: State
- customer_segment: Segment label (e.g., Retail, Corporate)

---

## Section 2: Design Decisions (≈150 words)
The grain is set to the transaction line-item level because it preserves the most detail and supports flexible analytics such as product-level trends, basket analysis, and category performance. Higher-level grains (like one row per order) would lose detail about individual items and limit drill-down. Surrogate keys are used in dimensions to ensure stability even if operational identifiers change, and to provide integer join keys that improve warehouse performance. This design supports drill-down and roll-up operations because the fact table connects to conformed dimensions; users can roll up revenue by month, quarter, year via dim_date attributes, or drill down from category to specific products via dim_product. Similarly, dim_customer enables segmentation and geographic rollups (city/state) without changing the fact table structure.

---

## Section 3: Sample Data Flow

**Source Transaction:**  
Order #101, Customer "John Doe", Product "Laptop", Qty: 2, Price: 50000

**Becomes in Data Warehouse:**
fact_sales:
```json
{
  "date_key": 20240115,
  "product_key": 5,
  "customer_key": 12,
  "quantity_sold": 2,
  "unit_price": 50000,
  "total_amount": 100000
}
```

dim_date: {date_key: 20240115, full_date: "2024-01-15", month: 1, quarter: "Q1", ...}  
dim_product: {product_key: 5, product_name: "Laptop", category: "Electronics", ...}  
dim_customer: {customer_key: 12, customer_name: "John Doe", city: "Mumbai", ...}
