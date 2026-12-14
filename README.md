# Business Sales & Customer Analysis Using SQL

## Project Overview
This beginner-friendly SQL project analyzes sample business data to understand sales performance, customer spending, product revenue, and category performance. It uses MySQL to create relational tables and answer business questions with SQL queries.

## Objectives
- Create and connect customer, product, and order tables.
- Insert sample business data.
- Filter and sort records.
- Use aggregate functions such as `COUNT()`, `AVG()`, and `SUM()`.
- Group data using `GROUP BY`.
- Combine related tables using `JOIN`.
- Analyze product revenue, customer spending, and monthly sales.

## Tools and Technologies
- MySQL
- MySQL Workbench
- SQL

## Database Structure
The database is named `business_analysis` and contains three tables:

| Table | Description | Sample records |
|---|---|---:|
| `customers` | Customer details such as name, city, and signup date | 5 |
| `products` | Product name, category, price, and stock | 5 |
| `orders` | Customer purchases, quantities, and order dates | 10 |

## SQL Concepts Practiced
- `CREATE DATABASE` and `CREATE TABLE`
- `INSERT`
- `SELECT`
- `WHERE`
- `ORDER BY`
- `COUNT()`, `AVG()`, and `SUM()`
- `GROUP BY`
- `JOIN`
- `MONTHNAME()`
- `LIMIT`

## Business Questions Answered
1. Which products cost more than ₹10,000?
2. How many customers are in the database?
3. What is the average product price?
4. How much total stock is available?
5. How many products are in each category?
6. Which products generate the highest revenue?
7. Which customers spend the most?
8. Which month has the highest sales?
9. Which product category generates the most revenue?
10. What is the total revenue from the sample orders?
11. Which single product is the highest revenue generator?

## How to Run
1. Install MySQL Community Server and MySQL Workbench.
2. Open MySQL Workbench and connect to your local MySQL server.
3. Open `Business_Sales_Customer_Analysis.sql`.
4. Execute the script in MySQL Workbench.
5. Review the result grids for the table previews and analysis queries.

The script uses `CREATE DATABASE IF NOT EXISTS`, `CREATE TABLE IF NOT EXISTS`, and `INSERT IGNORE` so it can be run again without duplicating the sample primary-key records.

## Dataset Note
This project uses small, manually created sample data for learning SQL. It is not real company or customer data, and the results are illustrative.

## Key Result
Based on the sample orders and product prices, the total calculated business revenue is **₹2,41,500**.

## Project Files
- `Business_Sales_Customer_Analysis.sql` — database setup, sample data, and analysis queries.
- `README.md` — project description and instructions.

## Author
Created as a Week 3 Business Data Analysis Using SQL learning project.
