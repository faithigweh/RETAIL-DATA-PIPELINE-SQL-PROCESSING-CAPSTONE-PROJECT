# RETAIL-DATA-PIPELINE-SQL-PROCESSING-CAPSTONE-PROJECT
## Project Overview
### This project loaded retail customer, product and order data into a PostgreSQL database.  Google Colab was used to connect to the database through Python, SQLAlchemy and psycopg2, execute SQL queries and verify the results.
Source CSV files: Customers.csv (150 records), Products_data (1).csv (20 records) and Orders_data.csv (6,000 records). A total of 6,170 records were imported.
## Database Design and Data Import
### customers: customer_id (primary key), customer_name, region, segment, signup_date.
products: product_id (primary key), product_name, category, unit_price.
orders: order_id (primary key), order_date, customer_id, product_id, quantity, unit_price, discount_rate, total_amount, order_status, sales_channel.
The orders table references customers(customer_id) and products(product_id) through foreign keys. Data was imported in dependency order: customers, products, then orders.
