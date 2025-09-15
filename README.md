# SQL Sample Databases  

📊 **SQL Practice Databases | Invoicing · Store · HR · Inventory**  

This repository contains multiple **sample SQL databases** that I used for practicing **data analysis, queries, and reporting**. Each schema includes pre-loaded tables with sample data, designed for **hands-on SQL learning** and **BI use cases**.  

---

## 📂 Databases Included  

### 🧾 Invoicing Database  
**File:** [invoicing_sample.sql](./invoicing_sample.sql)  
- **Tables**: `clients`, `invoices`, `payments`, `payment_methods`  
- **Use Cases**:  
  - Calculate outstanding invoices  
  - Track payments by method (credit card, cash, PayPal, wire transfer)  
  - Join clients with invoices to analyze revenue per customer  

---

### 🏬 Store Database  
**File:** [store_sample.sql](./store_sample.sql)  
- **Tables**: `customers`, `orders`, `order_items`, `products`, `shippers`, `order_statuses`  
- **Use Cases**:  
  - Customer segmentation (points, location, demographics)  
  - Analyze sales by product and order status  
  - Calculate revenue per shipper and delivery trends  

---

### 🗃️ HR Database  
**File:** [hr_sample.sql](./hr_sample.sql)  
- **Tables**: `employees`, `offices`  
- **Use Cases**:  
  - Employee reporting hierarchy (`reports_to`)  
  - Salary analysis across departments/offices  
  - Join employees with office locations  

---

### 📦 Inventory Database  
**File:** [inventory_sample.sql](./inventory_sample.sql)  
- **Tables**: `products` (stock, price)  
- **Use Cases**:  
  - Track stock levels  
  - Calculate inventory valuation  
  - Identify low-stock items  

---

## 🚀 How to Use  
**1. Clone this repository:**  
   ```bash
   git clone https://github.com/your-username/sql-sample-databases.git

2. Import any .sql file into MySQL (Workbench or CLI)

    mysql -u root -p < invoicing_sample.sql
    mysql -u root -p < store_sample.sql
    mysql -u root -p < hr_sample.sql
    mysql -u root -p < inventory_sample.sql

  
3. Example Queries
      1. Top 5 Customers by Revenue (Invoicing DB)
      SELECT c.name, SUM(i.invoice_total) AS total_revenue
      FROM clients c
      JOIN invoices i ON c.client_id = i.client_id
      GROUP BY c.name
      ORDER BY total_revenue DESC
      LIMIT 5;

      2. Orders by Status (Store DB)
      SELECT s.name AS status, COUNT(*) AS order_count
      FROM orders o
      JOIN order_statuses s ON o.status = s.order_status_id
      GROUP BY s.name;

   
