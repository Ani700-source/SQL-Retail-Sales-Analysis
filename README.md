# SQL-Retail-Sales-Analysis
Retail Sales Data Analysis using SQL


## 1. Project Overview
This project focuses on analyzing retail sales data using SQL. The objective is to explore customer purchasing behavior, identify sales trends, and generate meaningful business insights to support data-driven decision-making.

## 2. Tools & Technologies
- PostgreSQL
- SQL
- pgAdmin (for database management)

## 3. Dataset Description
The dataset contains retail transaction records with the following columns:

- Transaction ID
- Sale Date
- Sale Time
- Customer ID
- Gender
- Age
- Product Category
- Quantity
- Price Per Unit
- Cost of Goods Sold (COGS)
- Total Sale

## 4. Project Workflow

### Database Creation
Created a database named `sql_project_p2` and a table named `retail_sales`.

### Data Cleaning
- Checked for NULL values.
- Identified missing records.
- Removed records containing NULL values in important columns.

### Data Exploration
- Calculated total sales transactions.
- Identified the number of unique customers.
- Retrieved distinct product categories.

### Data Analysis
Solved 10 business problems using SQL queries:

1. Retrieve sales made on a specific date.
2. Identify clothing transactions with quantities greater than 4 during November 2022.
3. Calculate total sales for each product category.
4. Calculate the average age of customers purchasing beauty products.
5. Identify transactions with sales greater than 1000.
6. Analyze transactions by gender and product category.
7. Find the best-selling month in each year based on average sales.
8. Identify the top 5 customers based on total sales.
9. Calculate unique customers in each product category.
10. Categorize orders into Morning, Afternoon, and Evening shifts.

## 5. SQL Concepts Used
- CREATE DATABASE and CREATE TABLE
- SELECT, WHERE and DISTINCT
- DELETE and NULL handling
- Aggregate Functions (SUM, AVG, COUNT)
- GROUP BY and ORDER BY
- Date and Time Functions
- CASE Statements
- Common Table Expressions (CTE)
- Subqueries
- Window Functions (RANK)
- LIMIT

## 6. Key Learnings
- Learned how to clean and analyze retail datasets.
- Improved understanding of SQL aggregate functions.
- Applied window functions to identify top-performing months.
- Used CTEs and CASE statements for business analysis.
- Developed practical problem-solving skills using SQL.

## 7. Project Files
- `SQL-Retail-Sales-Analysis.sql` – Contains database creation, data cleaning, exploration, and analysis queries.
- `README.md` – Project documentation.

## 8. Conclusion
This project demonstrates the practical application of SQL in retail sales analysis. It helped transform raw transaction data into meaningful business insights and strengthened my database querying and analytical skills.
