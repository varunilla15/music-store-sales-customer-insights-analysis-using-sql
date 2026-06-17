# Music Store Sales & Customer Insights Analysis Using SQL

SQL-based analysis of a relational music store database, uncovering customer purchasing behaviour, sales trends, and revenue drivers to support customer retention and revenue optimization strategies.

## Project Overview

This project models and queries a relational database for a digital music retail business, using SQL to answer real business questions — who the most valuable customers are, which genres and artists drive the most revenue, and how purchasing patterns vary by market. The goal is to turn raw transactional data into insights that could directly inform marketing, retention, and sales strategy.

## Tools & Technologies

MySQL, SQL (Joins, Subqueries, CTEs, Aggregate Functions, Window Functions)

## Database Structure

A normalized relational schema with 10+ interconnected tables, including:

- `Customer`, `Employee` — customer and support staff records
- `Invoice`, `InvoiceLine` — transaction-level sales data
- `Track`, `Album`, `Artist`, `Genre`, `MediaType` — catalog data
- `Playlist`, `PlaylistTrack` — playlist associations

## Analysis Performed

- **Customer purchasing behaviour:** Identified top-spending customers overall and by country, and analyzed how much each customer spends per artist
- **Sales trends:** Determined which countries and cities generate the highest invoice totals, and identified the highest-value individual invoices
- **Top-performing artists & genres:** Ranked artists by track count within genres and identified the most popular genre per country (handling ties using window functions)
- **Revenue distribution:** Analyzed revenue concentration across customers, regions, and genres to surface where the business earns most of its income
- **Customer segmentation by listening preference:** Queried customers by genre preference (e.g., Rock listeners) to support targeted marketing
- **Catalog insights:** Compared track lengths against the dataset average to understand content characteristics

## Key SQL Techniques Used

- Multi-table **joins** across the full schema to connect customers, invoices, and catalog data
- **Aggregate functions** (`SUM`, `COUNT`, `AVG`) for revenue and volume analysis
- **Subqueries** for comparative analysis (e.g., tracks longer than the average track length)
- **Window functions** (`RANK() OVER (PARTITION BY ...)`) to find top performers per group while correctly handling ties
- **GROUP BY** and **ORDER BY** for ranked, segmented business reporting

## Repository Contents

```
├── Music_Store_Data_Analysis.sql    # Database schema + analysis queries
└── README.md
```

## How to Run

1. Install MySQL (or use any MySQL-compatible environment)
2. Run the schema creation statements in `Music_Store_Data_Analysis.sql` to set up the database
3. Load the music store dataset (tables: Customer, Invoice, Track, Album, Artist, Genre, etc.) — see script comments for `LOAD DATA INFILE` usage
4. Run the analytical queries to reproduce the insights

## Author

**Illa Sai Varun**
[LinkedIn](https://linkedin.com/in/varunilla) · [GitHub](https://github.com/varunilla15)
