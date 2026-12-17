README.md — SQL & Data Analytics Portfolio
2026-12-17
README content
# SQL & Data Analytics Portfolio

**Javad Shabani** — Banking IT Management & SQL Data Practice

> Practicing and showcasing practical Oracle SQL queries for business reporting, data extraction, and analytical work.

---

## About Me

IT management professional with **13 years of experience at Bank Maskan**, with a background in banking operations, administrative coordination, and practical reporting needs.

I have experience writing basic and practical **Oracle SQL queries** for data extraction, filtering, joins, and reporting. I am currently expanding my skills in **Data Analytics, Python, and Machine Learning** and building a portfolio through structured practice projects.

My banking background helps me understand business processes and ask practical questions about financial and operational data.

---

## What You'll Find Here

This repository contains practice queries and small portfolio projects based on standard database and business scenarios, including:

1. Customer and transaction aggregations
2. Basic reporting queries using `GROUP BY`, `HAVING`, and `CASE`
3. Data filtering and verification
4. Monthly reporting and simple trend analysis
5. SQL and Python exercises for data analytics

The examples in this repository are learning and portfolio projects. They are based on sample or assumed data structures and are intended to demonstrate the logic of each query clearly.

---

## Sample Query: Customer Spending and Tiering

This example uses basic SQL aggregation and conditional logic to group customer orders and assign simple customer tiers.

```sql
SELECT
    c.customer_id,
    c.customer_name,
    COUNT(o.order_id)       AS order_count,
    SUM(o.amount)           AS total_spend,
    ROUND(AVG(o.amount), 2) AS avg_order_value,
    CASE
        WHEN SUM(o.amount) >= 50000000 THEN 'GOLD'
        WHEN SUM(o.amount) >= 10000000 THEN 'SILVER'
        ELSE 'STANDARD'
    END AS customer_tier
FROM customers c
JOIN orders o
  ON o.customer_id = c.customer_id
WHERE o.status = 'COMPLETED'
GROUP BY
    c.customer_id,
    c.customer_name
HAVING SUM(o.amount) >= 10000000
ORDER BY total_spend DESC;
The table and column names in this example represent an assumed schema. They can be replaced with the names used in a real database.

Skills and Focus Areas
Area
Level / Status
Oracle SQL
Basic query writing, joins, filtering, aggregations, and reporting
Banking Domain
13 years of IT management and administrative experience in banking
Data Analytics
Learning and building portfolio projects with SQL and Python
Python
Developing skills for data analysis and automation
Machine Learning
Familiar with basic concepts and continuing practical study

Current Learning Goals
Improve analytical SQL skills step by step
Practice data cleaning and reporting with sample datasets
Build small projects using Python and pandas
Connect banking domain knowledge with data analysis
Document each project clearly and accurately

How to Use This Repository
The examples can be reviewed as practice exercises. To run a query, create tables that match the assumed schema or adapt the column names to an available sample database.
Each project will be expanded as the related queries, sample data, explanations, and results are completed and reviewed.

Contact
Javad Shabani
Open to remote opportunities related to SQL, reporting, data analysis, and banking technology.
```
This README is written in GitHub-flavored Markdown. GitHub automatically renders headings, lists, tables, and fenced SQL code blocks in a README file. For more information, see the GitHub README documentation.
