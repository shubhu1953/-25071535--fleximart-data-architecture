# FlexiMart Database Schema Documentation

## 1) Entity-Relationship Description (Text Format)
The FlexiMart transactional database contains four entities:
- **customers**: stores customer master data.
- **products**: stores product master data.
- **orders**: stores order header information placed by customers.
- **order_items**: stores line-item details for each order and links orders to products.

Relationships:
- One **customer** can place **many orders** (customers 1:M orders).
- One **order** can contain **many order_items** (orders 1:M order_items).
- One **product** can appear in **many order_items** (products 1:M order_items).

---

## 2) ENTITY: customers
**Purpose:** Stores customer information.

**Attributes:**
- customer_id: Unique identifier (Primary Key)
- first_name: Customer’s first name
- last_name: Customer’s last name
- email: Unique email address (Unique, Not Null)
- phone: Standardized phone number
- city: Customer city
- registration_date: Date the customer registered

**Relationships:**
- One customer can place MANY orders (1:M with orders table)

---

## 3) ENTITY: products
**Purpose:** Stores product catalog information.

**Attributes:**
- product_id: Unique identifier (Primary Key)
- product_name: Name of product
- category: Standardized category name
- price: Product price
- stock_quantity: Available stock (default 0)

**Relationships:**
- One product can appear in MANY order_items (1:M)

---

## 4) ENTITY: orders
**Purpose:** Stores order header and customer-level order info.

**Attributes:**
- order_id: Unique identifier (Primary Key)
- customer_id: Customer placing the order (Foreign Key → customers.customer_id)
- order_date: Order date
- total_amount: Total amount for the order
- status: Order status (default Pending)

**Relationships:**
- Many orders belong to one customer (M:1)
- One order has many order_items (1:M)

---

## 5) ENTITY: order_items
**Purpose:** Stores line items per order (product-level details).

**Attributes:**
- order_item_id: Unique identifier (Primary Key)
- order_id: Order header reference (Foreign Key → orders.order_id)
- product_id: Product reference (Foreign Key → products.product_id)
- quantity: Units purchased
- unit_price: Price at purchase time
- subtotal: quantity × unit_price

**Relationships:**
- Many order_items belong to one order (M:1)
- Many order_items reference one product (M:1)

---

## 6) Normalization Explanation (3NF) (≈200–250 words)
This database design satisfies Third Normal Form (3NF) because each table stores facts about a single entity and every non-key attribute depends only on the primary key, with no partial or transitive dependencies. In the **customers** table, attributes such as first_name, last_name, phone, city, and registration_date are functionally dependent on customer_id (customer_id → first_name, last_name, email, phone, city, registration_date). In the **products** table, product_id determines product_name, category, price, and stock_quantity (product_id → product_name, category, price, stock_quantity). In **orders**, order_id determines customer_id, order_date, total_amount, and status (order_id → customer_id, order_date, total_amount, status). In **order_items**, order_item_id determines the associated order_id, product_id, quantity, unit_price, and subtotal (order_item_id → order_id, product_id, quantity, unit_price, subtotal).  
Update anomalies are avoided because customer contact data is not duplicated across orders; changing a customer email happens once in customers. Insert anomalies are reduced because new products/customers can be inserted independently of sales. Delete anomalies are avoided because deleting an order does not remove customer or product master data. The many-to-many relationship between orders and products is correctly resolved via order_items, preventing repeated groups and keeping the schema normalized.

---

## 7) Sample Data Representation (2–3 rows each)

### customers
| customer_id | first_name | last_name | email              | phone          | city    | registration_date |
|------------|------------|-----------|--------------------|----------------|---------|------------------|
| 1          | Asha       | Mehta     | asha@example.com   | +91-9876543210 | Mumbai  | 2024-01-05       |
| 2          | Rahul      | Verma     | rahul@example.com  | +91-9123456780 | Delhi   | 2024-02-12       |

### products
| product_id | product_name     | category     | price    | stock_quantity |
|-----------|-------------------|--------------|----------|----------------|
| 1         | Laptop Pro        | Electronics  | 75000.00 | 25             |
| 2         | Running Shoes     | Fashion      | 2999.00  | 120            |

### orders
| order_id | customer_id | order_date  | total_amount | status   |
|---------|-------------|-------------|--------------|----------|
| 1       | 1           | 2024-01-15  | 77999.00     | Shipped  |
| 2       | 2           | 2024-02-10  | 2999.00      | Pending  |

### order_items
| order_item_id | order_id | product_id | quantity | unit_price | subtotal  |
|--------------|----------|------------|----------|-----------|----------|
| 1            | 1        | 1          | 1        | 75000.00  | 75000.00 |
| 2            | 1        | 2          | 1        | 2999.00   | 2999.00  |
