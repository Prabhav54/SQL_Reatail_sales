# Retail Sales Analysis — SQL Project

## Project Overview

| Field | Details |
|---|---|
| **Title** | Retail Sales Analysis |
| **Level** | Beginner–Intermediate |
| **Database** | `p1_retail_db` |
| **Tool** | PostgreSQL |
| **Dataset** | 2,000 transactions · 3 categories · 155 customers · Jan 2022 – Dec 2023 |

This project demonstrates practical SQL skills used in data analysis workflows — from database setup and data cleaning to exploratory analysis and business-driven querying. The dataset covers retail sales transactions across three product categories: **Clothing**, **Beauty**, and **Electronics**.

---

## Objectives

1. **Database Setup** — Design and populate a relational schema for retail sales data.
2. **Data Cleaning** — Identify and remove records with missing or null values.
3. **Exploratory Data Analysis (EDA)** — Profile the dataset to understand its structure and distributions.
4. **Business Analysis** — Answer 10 targeted business questions using SQL.

---

## Dataset Schema

```sql
CREATE TABLE retail_sales (
    transactions_id  INT PRIMARY KEY,
    sale_date        DATE,
    sale_time        TIME,
    customer_id      INT,
    gender           VARCHAR(15),
    age              INT,
    category         VARCHAR(15),
    quantity         INT,
    price_per_unit   FLOAT,
    cogs             FLOAT,
    total_sale       FLOAT
);
```

**Key dataset facts:**
- 2,000 total records; 13 rows contain nulls (removed during cleaning)
- 155 unique customers
- 3 product categories: Clothing (₹3,11,070), Electronics (₹3,13,810), Beauty (₹2,86,840)
- Date range: 1 Jan 2022 – 31 Dec 2023

---

## Project Structure

### 1. Database Setup

```sql
CREATE DATABASE p1_retail_db;

DROP TABLE IF EXISTS retail_sales;
CREATE TABLE retail_sales (
    transactions_id  INT PRIMARY KEY,
    sale_date        DATE,
    sale_time        TIME,
    customer_id      INT,
    gender           VARCHAR(15),
    age              INT,
    category         VARCHAR(15),
    quantity         INT,
    price_per_unit   FLOAT,
    cogs             FLOAT,
    total_sale       FLOAT
);
```

---

### 2. Data Cleaning & EDA

```sql
-- Null check
SELECT * FROM retail_sales
WHERE
    transactions_id IS NULL OR sale_date IS NULL OR sale_time IS NULL
    OR gender IS NULL OR category IS NULL OR quantity IS NULL
    OR cogs IS NULL OR total_sale IS NULL;

-- Remove null records
DELETE FROM retail_sales
WHERE
    transactions_id IS NULL OR sale_date IS NULL OR sale_time IS NULL
    OR gender IS NULL OR category IS NULL OR quantity IS NULL
    OR cogs IS NULL OR total_sale IS NULL;

-- Record count
SELECT COUNT(*) AS total_records FROM retail_sales;

-- Unique customers
SELECT COUNT(DISTINCT customer_id) AS unique_customers FROM retail_sales;

-- Product categories
SELECT DISTINCT category FROM retail_sales;
```

---

### 3. Business Questions & SQL Queries

#### Q1. Sales on a specific date

```sql
SELECT *
FROM retail_sales
WHERE sale_date = '2022-11-05';
```

#### Q2. Clothing transactions with quantity ≥ 4 in November 2022

```sql
SELECT *
FROM retail_sales
WHERE
    category = 'Clothing'
    AND TO_CHAR(sale_date, 'YYYY-MM') = '2022-11'
    AND quantity >= 4;
```

#### Q3. Total sales and order count per category

```sql
SELECT
    category,
    SUM(total_sale)  AS net_sales,
    COUNT(*)         AS total_orders
FROM retail_sales
GROUP BY category;
```

#### Q4. Average customer age for Beauty category

```sql
SELECT ROUND(AVG(age), 2) AS avg_age
FROM retail_sales
WHERE category = 'Beauty';
```

#### Q5. High-value transactions (total_sale > 1000)

```sql
SELECT *
FROM retail_sales
WHERE total_sale > 1000;
```

#### Q6. Transaction count by gender and category

```sql
SELECT
    category,
    gender,
    COUNT(*) AS total_transactions
FROM retail_sales
GROUP BY category, gender
ORDER BY category;
```

#### Q7. Best-selling month per year (by average sale)

```sql
SELECT year, month, avg_sale
FROM (
    SELECT
        EXTRACT(YEAR  FROM sale_date) AS year,
        EXTRACT(MONTH FROM sale_date) AS month,
        AVG(total_sale)               AS avg_sale,
        RANK() OVER (
            PARTITION BY EXTRACT(YEAR FROM sale_date)
            ORDER BY AVG(total_sale) DESC
        )                             AS rank
    FROM retail_sales
    GROUP BY 1, 2
) AS ranked
WHERE rank = 1;
```

#### Q8. Top 5 customers by total spend

```sql
SELECT
    customer_id,
    SUM(total_sale) AS total_spent
FROM retail_sales
GROUP BY customer_id
ORDER BY total_spent DESC
LIMIT 5;
```

#### Q9. Unique customers per category

```sql
SELECT
    category,
    COUNT(DISTINCT customer_id) AS unique_customers
FROM retail_sales
GROUP BY category;
```

#### Q10. Order volume by time-of-day shift

```sql
WITH hourly_sales AS (
    SELECT *,
        CASE
            WHEN EXTRACT(HOUR FROM sale_time) < 12              THEN 'Morning'
            WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
            ELSE 'Evening'
        END AS shift
    FROM retail_sales
)
SELECT
    shift,
    COUNT(*) AS total_orders
FROM hourly_sales
GROUP BY shift
ORDER BY total_orders DESC;
```

---

## Key Findings

| Area | Insight |
|---|---|
| **Top Category** | Electronics leads in revenue (₹3,13,810), closely followed by Clothing |
| **Customer Base** | 155 unique customers; top customer (ID 3) spent ₹38,440 |
| **High-Value Transactions** | Multiple transactions exceed ₹1,000, pointing to premium buying behaviour |
| **Seasonal Trends** | Monthly average sales vary across the two-year window — peak months differ by year |
| **Shift Analysis** | Afternoon shift typically sees the highest order volume |
| **Beauty Shoppers** | Relatively older demographic on average compared to other categories |

---

## How to Use

1. Clone this repository.
2. Run the DDL block in `sql_query_p1.sql` to create the database and table.
3. Import `SQL_-_Retail_Sales_Analysis_utf_.csv` into the `retail_sales` table.
4. Execute the queries in order — cleaning first, then analysis.

---

## Tech Stack

- **Database:** PostgreSQL
- **Language:** SQL (window functions, CTEs, aggregations)
- **Dataset Size:** 2,000 rows × 11 columns

---

## Author

**Prabhav** | Pre-Final Year, Chemical Engineering, NIT Rourkela  
Interests: Data Science · Machine Learning · Data Analytics
