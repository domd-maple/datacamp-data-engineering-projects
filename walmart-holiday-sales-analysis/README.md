# Walmart Retail ETL Pipeline

## Problem

Walmart wanted to understand how public holidays affect e-commerce demand. Weekly store sales were stored in a PostgreSQL table (`grocery_sales`), while supporting data (holiday flags, CPI, unemployment, fuel price, markdowns and store details) was in a separate Parquet file. The two sources had to be joined, cleaned and aggregated before any analysis was possible.

## Approach

The pipeline is built as separate, reusable functions:

- **`extract()`:** reads `grocery_sales` from PostgreSQL with SQL, reads `extra_data.parquet` (231,522 rows), and merges the two on `index`.
- **`transform()`:**
  - Fills missing CPI, weekly sales and unemployment values with the column mean.
  - Parses dates and derives a `Month` column.
  - Keeps weeks with sales above $10,000.
  - Drops the columns that aren't needed.
- **`avg_weekly_sales_per_month()`:** aggregates average weekly sales by month.
- **`load()`:** writes `clean_data.csv` and `agg_data.csv`.
- **`validation()`:** confirms both output files exist and raises an error if they don't.

## Results

- `clean_data.csv`: 106,231 rows and 7 columns (Store_ID, Dept, Weekly_Sales, IsHoliday, CPI, Unemployment, Month).
- `agg_data.csv`: average weekly sales for each of the 12 months.
- December had the highest average weekly sales ($39,239), about 20% above October, the lowest month ($32,737). November was second ($36,594), which is consistent with Thanksgiving and holiday shopping.

## How to Run

```bash
pip install -r ../requirements.txt
jupyter notebook notebook.ipynb
```

> **Note:** the `grocery_sales` table was provided in a DataCamp-hosted PostgreSQL database, so the SQL extract step only runs inside the DataCamp workspace. The pipeline outputs are saved in this folder, so the results can be reviewed without it.

## Tools

Python, pandas, SQL (PostgreSQL), Parquet (PyArrow), Jupyter

## Source

Completed as part of DataCamp's Data Engineer in Python track (Building a Retail Data Pipeline).
