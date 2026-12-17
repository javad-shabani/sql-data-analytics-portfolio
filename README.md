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
6. Oracle SQL window functions for analytical reporting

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
```

*Note: The table and column names in this example represent an assumed schema. They can be replaced with the names used in a real database.*

---

## Sample Query 2: Oracle SQL Window Functions

This section demonstrates practical use of Oracle SQL window functions for analytical reporting. The queries below use Common Table Expressions (CTEs) and analytical functions like `LAG` and `ROW_NUMBER()`.

**Assumed schema:** These queries assume a table named `transactions` with columns `customer_id`, `tx_id`, `tx_date` (DATE), and `amount` (NUMBER), and a `customers` table with `customer_id` and `customer_name`. Table and column names are placeholders and should be replaced with actual names.

### Monthly Transaction Volume & Month-over-Month Growth

This query calculates total transaction volume per month and computes the growth percentage compared to the previous month.

```sql
WITH monthly_volume AS (
    SELECT
        TRUNC(tx_date, 'MM') AS transaction_month,
        SUM(amount) AS monthly_total,
        COUNT(tx_id) AS transaction_count
    FROM transactions
    GROUP BY TRUNC(tx_date, 'MM')
)
SELECT
    TO_CHAR(transaction_month, 'YYYY-MM') AS month_label,
    monthly_total,
    transaction_count,
    LAG(monthly_total) OVER (ORDER BY transaction_month) AS prev_month_total,
    CASE
        WHEN LAG(monthly_total) OVER (ORDER BY transaction_month) IS NOT NULL
             AND LAG(monthly_total) OVER (ORDER BY transaction_month) <> 0
        THEN ROUND(
            (monthly_total - LAG(monthly_total) OVER (ORDER BY transaction_month))
            / LAG(monthly_total) OVER (ORDER BY transaction_month) * 100,
            2
        )
        ELSE NULL
    END AS mom_growth_pct
FROM monthly_volume
ORDER BY transaction_month;
```

**Notes:**
- The CTE (`WITH monthly_volume AS ...`) pre-aggregates monthly totals before applying `LAG`.
- `LAG` retrieves the previous month's total; growth is computed as a percentage.
- Division is protected against zero using a `CASE` check (alternative: `NULLIF(LAG(...), 0)`).
- This query compares adjacent months **present in the data** — it does not generate or fill in missing calendar months.
- For the first month in the dataset, the previous month's value and growth percentage are `NULL`.

### Latest Transaction Per Customer

This query retrieves the most recent transaction for each customer, using `ROW_NUMBER()` with `PARTITION BY` and a deterministic tie-break order.

```sql
SELECT
    customer_id,
    tx_id,
    tx_date,
    amount
FROM (
    SELECT
        t.customer_id,
        c.customer_name,
        t.tx_id,
        t.tx_date,
        t.amount,
        ROW_NUMBER() OVER (
            PARTITION BY t.customer_id
            ORDER BY t.tx_date DESC, t.tx_id DESC
        ) AS rn
    FROM transactions t
    JOIN customers c ON t.customer_id = c.customer_id
)
WHERE rn = 1
ORDER BY customer_id;
```

**Notes:**
- `ROW_NUMBER()` assigns a sequential number within each `PARTITION BY` group (customer).
- `ORDER BY tx_date DESC, tx_id DESC` provides a deterministic tie-break: if two transactions share the same date, the higher `tx_id` wins.
- Filtering on `rn = 1` returns only the latest transaction per customer.

---

## Skills and Focus Areas

| Area | Level / Status |
| --- | --- |
| Oracle SQL | Basic query writing, joins, filtering, aggregations, and reporting; currently learning window functions |
| Banking Domain | 13 years of IT management and administrative experience in banking |
| Data Analytics | Learning and building portfolio projects with SQL and Python |
| Python | Developing skills for data analysis and automation |
| Machine Learning | Familiar with basic concepts and continuing practical study |

---

## Current Learning Goals

- Improve analytical SQL skills step by step, including window functions and query optimization
- Practice data cleaning and reporting with sample datasets
- Build small projects using Python and pandas
- Connect banking domain knowledge with data analysis
- Document each project clearly and accurately

---

## How to Use This Repository

The examples can be reviewed as practice exercises. To run a query, create tables that match the assumed schema or adapt the column names to an available sample database.

Each project will be expanded as the related queries, sample data, explanations, and results are completed and reviewed.

---

## Contact

**Javad Shabani**

Open to remote opportunities related to SQL, reporting, data analysis, and banking technology.

---

*This README is written in GitHub-flavored Markdown. GitHub automatically renders headings, lists, tables, and fenced SQL code blocks in a README file. For more information, see the [GitHub README documentation](https://docs.github.com/en/repository/managing-your-project/readmes).*
