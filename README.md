# SQL & Data Analytics Portfolio (Oracle / SQL)

**Javad Shabani** — Oracle Database & Data Analytics Specialist

> Production-grade Oracle SQL for reporting, retention analysis, revenue trending, and safe data cleanup.

---

## 👨‍💻 Professional Bio

IT and banking database professional with hands-on experience in **Oracle Database (11g / 19c), PL/SQL, SQL query development, reporting, and automation** in production banking environments.

My work focuses on:

- Writing clean, efficient, and maintainable Oracle SQL queries for business reporting and analysis
- Building automated data processes and recurring reports to reduce manual effort and error
- Analyzing customer, transactional, and revenue data to support retention and growth decisions
- Performing safe production data cleanup and deduplication with controlled, auditable SQL
- Normalizing and structuring raw transactional data into reliable analytical datasets

**Core principle:** every query in production must be readable, testable, and safe to re-run.

---

## 🗂️ Table of Contents

1. [Project Scenario 1: Customer Segmentation & VIP Retention](#-project-scenario-1-customer-segmentation--vip-retention)
2. [Project Scenario 2: Monthly Revenue & Trend Analysis](#-project-scenario-2-monthly-revenue--trend-analysis)
3. [Project Scenario 3: Production Data Deduplication & Cleanup](#-project-scenario-3-production-data-deduplication--cleanup)
4. [Skills](#-skills)
5. [How to Use This Portfolio](#-how-to-use-this-portfolio)

---

## 📌 Project Scenario 1: Customer Segmentation & VIP Retention

### Business objective

Identify the most valuable customers, segment them by purchase behaviour, and flag VIP accounts at churn/retention risk so the business can target retention campaigns instead of contacting everyone.

### Concepts used

- `GROUP BY` aggregation per customer
- `HAVING` to filter on aggregated values (e.g. total spend, order count)
- `CASE` expressions for segmentation rules
- `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `EXTRACT` for customer metrics

### Assumed schema

```sql
customers (
  customer_id    NUMBER PRIMARY KEY,
  customer_name  VARCHAR2(100),
  segment        VARCHAR2(30)          -- e.g. RETAIL, CORPORATE
);

orders (
  order_id       NUMBER PRIMARY KEY,
  customer_id    NUMBER REFERENCES customers(customer_id),
  order_date     DATE,
  amount         NUMBER(14,2),
  status         VARCHAR2(20)          -- COMPLETED / CANCELLED / ...
);
```

### Query

```sql
-- VIP & high-value customer segmentation
SELECT
    c.customer_id,
    c.customer_name,
    c.segment,
    COUNT(o.order_id)                    AS order_count,
    SUM(o.amount)                        AS total_spend,
    ROUND(AVG(o.amount), 2)              AS avg_order_value,
    MIN(o.order_date)                    AS first_order_date,
    MAX(o.order_date)                    AS last_order_date,
    months_between(SYSDATE, MAX(o.order_date)) AS months_since_last_order,
    CASE
        WHEN SUM(o.amount) >= 100000000 THEN 'PLATINUM'
        WHEN SUM(o.amount) >=  50000000 THEN 'GOLD'
        WHEN SUM(o.amount) >=  10000000 THEN 'SILVER'
        ELSE 'STANDARD'
    END                                  AS vip_tier
FROM customers c
JOIN orders o
  ON o.customer_id = c.customer_id
WHERE o.status = 'COMPLETED'
GROUP BY
    c.customer_id,
    c.customer_name,
    c.segment
HAVING
    COUNT(o.order_id) >= 5
    AND SUM(o.amount) >= 10000000
ORDER BY total_spend DESC;
```

### Retention-risk variant

High-value customers who have gone quiet — candidates for a retention campaign:

```sql
SELECT
    c.customer_id,
    c.customer_name,
    COUNT(o.order_id)        AS order_count,
    SUM(o.amount)            AS total_spend,
    MAX(o.order_date)        AS last_order_date
FROM customers c
JOIN orders o
  ON o.customer_id = c.customer_id
WHERE o.status = 'COMPLETED'
GROUP BY c.customer_id, c.customer_name
HAVING SUM(o.amount) >= 10000000
   AND months_between(SYSDATE, MAX(o.order_date)) > 6
ORDER BY total_spend DESC;
```

### ✅ Business value

- Prioritises retention effort on proven high-value customers
- Gives marketing a ready-made, ranked VIP list with tier labels
- Surfaces silent-but-valuable accounts before they churn

---

## 📌 Project Scenario 2: Monthly Revenue & Trend Analysis

### Business objective

Report monthly revenue, compare it with the previous month, and quantify month-over-month (MoM) growth to track trends and spot drops early.

### Concepts used

- Oracle `CTE` (`WITH ... AS`) for a readable, step-by-step aggregation
- `TO_CHAR(order_date, 'YYYY-MM')` for monthly bucketing
- `LAG()` window function to fetch the previous month's revenue
- MoM change and percentage calculation in a final SELECT layer

### Query

```sql
WITH monthly_revenue AS (
    SELECT
        TO_CHAR(order_date, 'YYYY-MM')   AS revenue_month,
        SUM(amount)                      AS monthly_revenue
    FROM orders
    WHERE status = 'COMPLETED'
    GROUP BY TO_CHAR(order_date, 'YYYY-MM')
),
with_previous AS (
    SELECT
        revenue_month,
        monthly_revenue,
        LAG(monthly_revenue) OVER (ORDER BY revenue_month)
                                   AS prev_month_revenue
    FROM monthly_revenue
)
SELECT
    revenue_month,
    monthly_revenue,
    prev_month_revenue,
    monthly_revenue - prev_month_revenue              AS mom_change,
    CASE
        WHEN prev_month_revenue IS NULL
          OR prev_month_revenue = 0 THEN NULL
        ELSE ROUND(
                 (monthly_revenue - prev_month_revenue)
                 / prev_month_revenue * 100, 2)
    END                                                AS mom_growth_pct
FROM with_previous
ORDER BY revenue_month;
```

### ✅ Business value

- One clean report for finance/management: month, revenue, change, growth %
- Trend breaks (negative MoM) are visible immediately
- The CTE structure makes the logic easy to extend (e.g. add YoY with `LAG(..., 12)`)

---

## 📌 Project Scenario 3: Production Data Deduplication & Cleanup

### Business objective

Remove duplicate records from a production table safely — keeping exactly one survivor per duplicate group, with a preview step before anything is deleted.

### Concepts used

- `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)` to rank rows within each duplicate group
- CTE/subquery pattern so duplicates can be **reviewed first**, then deleted by a stable key (`rowid`)
- Deterministic survivor rule (`ORDER BY` puts the preferred record first)

### Assumed schema

```sql
customer_contacts (
  contact_id     NUMBER PRIMARY KEY,
  customer_id    NUMBER,
  mobile         VARCHAR2(20),
  email          VARCHAR2(150),
  created_at     DATE,
  source         VARCHAR2(30)
);
```

### Step 1 — Preview duplicates (run this first, always)

```sql
WITH ranked AS (
    SELECT
        rowid        AS rid,
        contact_id,
        customer_id,
        mobile,
        email,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id, mobile, email
            ORDER BY created_at ASC, contact_id ASC
        ) AS rn
    FROM customer_contacts
)
SELECT *
FROM ranked
WHERE rn > 1
ORDER BY customer_id, mobile, created_at;
```

> Review the preview output and confirm the survivor rule before deleting:
> here the **earliest** record (`created_at ASC, contact_id ASC`) is kept.

### Step 2 — Delete duplicates (keep row number 1 in each group)

```sql
DELETE FROM customer_contacts
WHERE rowid IN (
    SELECT rid
    FROM (
        SELECT
            rowid AS rid,
            ROW_NUMBER() OVER (
                PARTITION BY customer_id, mobile, email
                ORDER BY created_at ASC, contact_id ASC
            ) AS rn
        FROM customer_contacts
    )
    WHERE rn > 1
);

COMMIT;
```

### Production safety checklist

- [ ] Run Step 1 preview and save its output for audit
- [ ] Confirm the survivor rule (`ORDER BY`) matches business expectations
- [ ] Take a backup / export of the target rows before deleting
- [ ] Execute inside a transaction; verify row count (`SQL%ROWCOUNT`), then `COMMIT`
- [ ] Re-run the preview query afterwards — it must return zero rows

### ✅ Business value

- Removes duplicate contacts that corrupt reporting and segmentation counts
- No surviving record is ever deleted unintentionally — ranking is deterministic
- Fully auditable: preview → backup → delete → verify

---

## 🛠️ Skills

| Area | Details |
|---|---|
| **Oracle Database** | Oracle 11g / 19c — administration basics, schema design, performance-aware querying |
| **PL/SQL** | Procedures, functions, packages, exception handling, bulk operations |
| **SQL** | Joins, aggregations, `GROUP BY` / `HAVING`, subqueries, CTEs, window functions (`ROW_NUMBER`, `LAG`, `SUM() OVER`), `CASE`, date functions |
| **Python Automation** | Data extraction & transformation scripts, automated reporting, file/Excel processing, scheduling repetitive database tasks |
| **Data Normalization** | Structuring raw transactional data into clean, deduplicated, analysis-ready tables (1NF–3NF principles) |

---

## ▶️ How to Use This Portfolio

1. Create the demo tables using the **Assumed schema** snippets in each scenario.
2. Insert sample rows, then run each query top-to-bottom.
3. For Scenario 3, always run the **preview** query before the `DELETE`.

All queries are plain Oracle SQL (11g/19c compatible) with no vendor-specific extensions, so they run unchanged on any standard Oracle instance.

---

## 📬 Contact

**Javad Shabani** — Oracle / SQL Data Analytics

*Portfolio queries are production-pattern examples written for clarity, safety, and reuse.*
