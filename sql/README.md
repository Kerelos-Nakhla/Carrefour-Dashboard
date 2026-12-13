# SQL practice: Carrefour-Dashboard

Status: **not written yet.** This folder holds the SQL side of the project: one query per question below, run against the same schema the Power BI report uses.

## Checklist

- [ ] **Q1.** For each country, rank customers by revenue and return the top 3 per country (`ROW_NUMBER` over `fact_sales`, `dim_customer` and `dim_country`).
- [ ] **Q2.** Monthly revenue for 2024 with the change against the previous month (`LAG`) and a running year-to-date total (`SUM ... OVER`) using `dim_date`.
- [ ] **Q3.** Build recency, frequency and monetary value per customer in a CTE (`MAX(date)`, `COUNT(DISTINCT order_key)`, `SUM(total_amount)`), then bucket customers into tiers and count each tier.
- [ ] **Q4.** Data-quality check: `fact_sales` rows whose `product_key` or `customer_key` has no match in the dimensions, and duplicate `order_key` plus `product_key` lines.
- [ ] **Q5.** Basket economics by loyalty tier: average order value, units per order, and each tier's share of total revenue.

## Where the schema lives

The tables are the workbooks in [`../Data/`](../Data), one table per file. Load them as-is into any SQL engine (DuckDB, SQLite, SQL Server, PostgreSQL) so the questions can be answered without reshaping anything.

| Table | Columns |
| :--- | :--- |
| `dim_category` | `category`, `category_url_pic`, `category_key` |
| `dim_country` | `country`, `flag_url_pic`, `country_key` |
| `dim_customer` | `customer_key`, `customer_name`, `total_visits`, `country_key`, `loyalty_tier`, `loyalty_tier_sort` |
| `dim_date` | `Date`, `year`, `month_num`, `month_name`, `day_num`, `day_name`, `quarter`, `hour`, `minute`, `second`, `am/pm`, `month_short` |
| `dim_product` | `product_key`, `product_name`, `price`, `seen_count`, `category_key` |
| `fact_sales` | `sales_key`, `order_key`, `product_key`, `customer_key`, `date`, `quantity`, `total_amount`, `seen_count` |

## Conventions for the queries

- One query per question, numbered to match this checklist.
- Each query starts with a comment naming the question and what the result should show.
- Join the fact tables to the dimensions on their `*_key` columns; do not hard-code dimension values.
- Include at least one query that checks data quality (a fact row with no matching dimension row), not only reporting queries.
