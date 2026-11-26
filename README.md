# Retail Sales Analysis in SQL: Parch & Posey

What do three years of paper sales show about products, customers, sales channels and regions, and how do sales trend over time?

## Key findings

- Orders ran from December 2013 to January 2017 and brought in $23,141,511.83 across 6,912 orders.
- Standard paper led on volume (52.7% of units) and revenue (41.8%). Poster paper earned the most per unit, $8.12 against $4.99 for standard. Profit cannot be ranked because the database has no cost data.
- The Northeast was the top region at $7,744,405.36. West and Midwest had above-average order values; Northeast and Southeast were below the company average of $3,348.02.
- Pacific Life had the highest average order value, $19,639.94 over 13 orders.
- Direct visits dominated both web traffic (58.4% of events) and last-touch order attribution. The write-up warns this shows the last visit before an order, not how a customer first arrived.

## What I did

- Answered 15 business questions using SQL, each with the query, the result table and a short written answer.
- Covered row counts and date ranges, aggregations, multi-table joins, CTEs, CASE logic, and window functions.
- Linked orders to web events with `DISTINCT ON` to avoid counting orders many times.
- Built a running monthly total and a seven-day moving average that includes zero-order days.

## Tools

SQL (PostgreSQL 16), CTEs and window functions, draw.io for the ERD.

## Files

| File | What it is |
|---|---|
| `Retail_Analysis_Answers_and_SQL.docx` | All 15 questions with answers, SQL and result tables |
| `ERD_Parch_and_Posey.png` | Entity relationship diagram of the database |
| `ERD_Parch_and_Posey.drawio` | Editable source of the diagram |
| `Data_Dictionary.xlsx` | Data dictionary and table relationships |

The database itself is NOT included in this public repo. It was provided by Udacity.

## About this project

Completed for the Udacity SQL for Data Analysis course, part of the Data Analyst Nanodegree (passed project review, November 2026). Starter materials and project specifications belong to Udacity. The analysis and write-up are my own. See NOTICE.md. If you are a current Udacity student, do not copy this work; submitting it is a violation of the Udacity Honor Code.
