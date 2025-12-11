# Retail-Sales-SQL-Project
🛒 Retail Sales Insights Using SQL

A complete SQL-based project to analyze retail sales data, perform data cleaning, and extract meaningful business insights. This project demonstrates how SQL can be used in a real-world retail environment to answer key business questions.

📌 Project Overview

This project focuses on analyzing a retail store's transactional sales dataset. It includes:

Creating database & table

Data exploration & validation

Data cleaning (handling NULL values)

Solving business queries

Generating insights using SQL

This project is excellent for showcasing SQL skills as a Data Analyst.

🗂️ Dataset Description

The dataset contains transactional data with the following columns:

Column Name	Description
transaction_id	Unique transaction identifier
sale_date	Date of sale
sale_time	Time of sale
customer_id	Customer identifier
gender	Customer gender
age	Customer age
category	Product category (Clothing, Beauty, Electronics, etc.)
quantity	Units sold
price_per_unit	Price of each item
cogs	Cost of goods sold
total_sale	Total revenue from the transaction
🛠️ Steps Performed
1. Database & Table Creation

Created database sql_project_p2

Created table retail_sales with all required columns.

2. Data Quality Checks

Checked for NULL values in key fields:

transaction_id

sale_date

sale_time

gender

category

quantity

cogs

total_sale

3. Data Cleaning

Removed rows containing NULL values in essential columns.

4. Basic EDA

Total sales count

Total unique customers

📊 Business Questions Answered Using SQL
1️⃣ Retrieve sales made on a specific date (2022-11-05)

Useful for daily performance reporting.

2️⃣ Clothing transactions with quantity > 4 in Nov-2022
3️⃣ Total sales per category

Helps identify top-performing categories.

4️⃣ Average age of customers buying Beauty products
5️⃣ High-value transactions (total_sale > 1000)
6️⃣ Transactions count by gender and category
7️⃣ Monthly average sales + Identify best-selling month per year

Used window functions (RANK()).

8️⃣ Top 5 customers by total revenue generated
9️⃣ Unique customer count per category
🔟 Order count by time-of-day shift

Shift logic:

Morning: before 12 PM

Afternoon: 12 PM to 5 PM

Evening: after 5 PM

🧠 Key Insights

Certain product categories (Clothing & Electronics) generate higher sales.

Beauty category attracts younger customers.

Significant seasonal pattern observed across months.

Evening time shows high sales activity.

Top customers contribute significantly to revenue.

🧩 Skills Demonstrated

SQL Data Cleaning

Aggregations & Grouping

Window Functions

Date & Time Functions

CASE WHEN Logic

Business Problem Solving

📁 Project Files

retail_sales_sql_project.sql → Complete SQL script with:

Table creation

Data validation

Cleaning

All business questions & answers

🚀 How to Use This Project

Clone the repository

Import the SQL file into MySQL / PostgreSQL

Run each section step-by-step

Modify or extend queries to explore deeper insights

📬 Contact

If you'd like help turning this into a portfolio project, Power BI dashboard, or interview explanation, feel free to ask!
