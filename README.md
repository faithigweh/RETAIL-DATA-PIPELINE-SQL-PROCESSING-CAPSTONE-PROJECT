# RETAIL-DATA-PIPELINE-SQL-PROCESSING-CAPSTONE-PROJECT

## SQL DATA ENGINEERING CAPSTONE PROJECT
Retail Data Pipeline & SQL Processing
Platform: PostgreSQL / pgAdmin

## PROJECT SCENARIO
You are working as a Junior Data Engineer for a retail company.
The company has provided three raw CSV files:
1. Project_Customers.csv
2. Project_Products.csv
3. Project_Orders.csv
4. 
## Project Overview
This project loaded retail customer, product and order data into a PostgreSQL database.  Google Colab was used to connect to the database through Python, SQLAlchemy and psycopg2, execute SQL queries and verify the results.
Source CSV files: Customers.csv (150 records), Products_data (1).csv (20 records) and Orders_data.csv (6,000 records). A total of 6,170 records were imported.
## Database Design and Data Import
 customers: customer_id (primary key), customer_name, region, segment, signup_date.
products: product_id (primary key), product_name, category, unit_price.
orders: order_id (primary key), order_date, customer_id, product_id, quantity, unit_price, discount_rate, total_amount, order_status, sales_channel.
The orders table references customers(customer_id) and products(product_id) through foreign keys. Data was imported in dependency order: customers, products, then orders.

Table
Rows imported

customers
150

products
20

orders
6,000

Total
6,170

3. SQL Analysis and Results
3.1 Completed Online Sales in Lagos and Abuja
The analysis filtered completed orders from Lagos and Abuja between 1 January and 30 June 2026, using Web or Mobile sales channels.
SELECT SUM(o.total_amount) AS total_sales, COUNT(o.order_id) AS total_orders
FROM orders o JOIN customers c ON o.customer_id = c.customer_id
WHERE o.order_status = 'Completed'
  AND c.region IN ('Lagos', 'Abuja')
  AND o.order_date BETWEEN '2026-01-01' AND '2026-06-30'
  AND o.sales_channel IN ('Web', 'Mobile');
Result: Total sales = ₦118,392,967.67; completed orders = 303.
3.2 Customer Spending and Segmentation

Completed orders were aggregated by customer. Segmentation rules: High = spending greater than ₦1,500,000; Medium = ₦500,000 through ₦1,500,000; Low = below ₦500,000.
SELECT c.customer_id, c.customer_name,
       COUNT(o.order_id) AS completed_orders,
       COALESCE(SUM(o.total_amount), 0) AS total_spending,
       CASE
         WHEN COALESCE(SUM(o.total_amount), 0) > 1500000 THEN 'High'
         WHEN COALESCE(SUM(o.total_amount), 0) >= 500000 THEN 'Medium'
         ELSE 'Low'
       END AS customer_segment
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
  AND o.order_status = 'Completed'
GROUP BY c.customer_id, c.customer_name
ORDER BY total_spending DESC;
Customers analysed: 150.
Customers with at least 5 completed orders and spending above ₦1,500,000: 150.
Highest spender: Grace Wilson (Customer ID 1011).
Grace Wilson: 40 completed orders; total spending ₦32,870,570.67; segment High.
3.3 Average Order Value by Product Category
SELECT p.category, ROUND(AVG(o.total_amount), 2) AS average_order_value,
       COUNT(o.order_id) AS total_orders
FROM orders o JOIN products p ON o.product_id = p.product_id
WHERE o.order_status = 'Completed'
GROUP BY p.category
ORDER BY average_order_value DESC;
Category
Average order value
Orders

Technology
₦717,582.74
2,186

Furniture
₦525,573.69
1,312

Accessories
₦103,454.11
1,287

Office Supplies
₦25,968.80
499


Finding: Technology had the highest average order value, ₦717,582.74.

3.4 Completed Sales by Region

SELECT c.region, ROUND(SUM(o.total_amount), 2) AS total_sales,
       COUNT(o.order_id) AS total_orders
FROM orders o JOIN customers c ON o.customer_id = c.customer_id
WHERE o.order_status = 'Completed'
GROUP BY c.region
ORDER BY total_sales DESC;
Rank
Region
Total sales
Orders

1
Accra
₦521,590,675.19
1,085

2
Lagos
₦466,903,695.80
1,099

3
Abuja
₦410,006,856.52
936

4
London
₦346,007,257.55
767

5
Nairobi
₦332,300,805.30
720

6
Manchester
₦327,483,138.93
677


Finding: Lagos ranked second, with completed sales of ₦466,903,695.80 from 1,099 completed orders.
4. Advanced SQL Tasks
4.1 Create the vw_completed_sales View

CREATE OR REPLACE VIEW vw_completed_sales AS
SELECT o.order_id, o.order_date, c.customer_name, c.region, c.segment,
       p.product_name, p.category, o.quantity, o.total_amount, o.sales_channel
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN products p ON o.product_id = p.product_id
WHERE o.order_status = 'Completed';
Execution confirmed: View vw_completed_sales created successfully.
4.2 Highest-Selling Product by Completed Sales
SELECT product_name, category, SUM(quantity) AS total_quantity_sold,
       ROUND(SUM(total_amount), 2) AS total_sales
FROM vw_completed_sales
GROUP BY product_name, category
ORDER BY total_sales DESC
LIMIT 1;
Result: Laptop (Technology), 907 units sold, with total completed sales of ₦735,268,212.72.
4.3 Create the Required Index
CREATE INDEX IF NOT EXISTS idx_orders_customer_id ON orders(customer_id);
Execution confirmed: Index idx_orders_customer_id created successfully.
4.4 UPDATE and ROLLBACK Demonstration
Customer 1011 was temporarily updated to 'Test Customer'. The transaction was rolled back, restoring the original name.
Observed output: Name after UPDATE: Test Customer. Name after ROLLBACK: Grace Wilson.
This verified that the temporary update was not permanently committed.
4.5 Create and Test fn_customer_order_summary
CREATE OR REPLACE FUNCTION fn_customer_order_summary(p_customer_id INTEGER)
RETURNS TABLE (
  customer_id INTEGER, customer_name VARCHAR,
  completed_orders BIGINT, total_spending NUMERIC
)
LANGUAGE SQL
AS $$
  SELECT c.customer_id, c.customer_name,
         COUNT(o.order_id), COALESCE(SUM(o.total_amount), 0)
  FROM customers c
  LEFT JOIN orders o ON c.customer_id = o.customer_id
    AND o.order_status = 'Completed'
  WHERE c.customer_id = p_customer_id
  GROUP BY c.customer_id, c.customer_name;
$$;
The function was created successfully and tested with customer ID 1011.
Verified function output: (1011, 'Grace Wilson', 40, 32870570.67).
5. Conclusion
The project successfully imported 6,170 records into a relational PostgreSQL database and used SQL to analyse sales, customer spending, product-category averages and regional performance. The advanced database tasks were also completed: a view and index were created, an UPDATE was rolled back, and the customer order-summary function was created and tested.
## Key findings: 
Technology had the highest average order value; Lagos was the second-ranked region by completed sales; Laptop generated the highest total completed sales among products; and Grace Wilson was the highest-spending customer.
