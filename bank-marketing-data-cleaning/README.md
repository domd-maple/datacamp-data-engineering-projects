# Bank Marketing Data Cleaning

## Problem

A bank ran a marketing campaign for personal loans and wanted to store the results in a PostgreSQL database, so that data from future campaigns could be imported the same way. The raw export was a single flat CSV of 41,188 rows and 16 columns, with text flags ("yes"/"no"/"unknown"), dotted category labels and no usable date column.

## Approach

- **Extract:** loaded `bank_marketing.csv` with pandas.
- **Transform:** split the flat file into three tables that share the `client_id` key.
  - `client`: replaced `.` with `_` in job and education labels, mapped "unknown" education to null, and converted `credit_default` and `mortgage` to booleans.
  - `campaign`: converted `previous_outcome` and `campaign_outcome` to booleans, and built a `last_contact_date` datetime from the day and month columns.
  - `economics`: kept the consumer price index and the 3-month Euribor rate.
- **Load:** wrote `client.csv`, `campaign.csv` and `economics.csv`, ready to load into a relational database.

## Results

- One 16-column flat file became three normalized tables of 41,188 rows each, with 7, 7 and 3 columns.
- Every output column matches the data types the bank specified.
- 11.3% of clients took out a loan in this campaign (`campaign_outcome = True`).

## How to Run

```bash
pip install -r ../requirements.txt
jupyter notebook notebook.ipynb
```

## Tools

Python, pandas, NumPy, Jupyter

## Source

Completed as part of DataCamp's Data Engineer in Python track (Clean Bank Marketing Campaign Data).
