# Audible Audiobook Data Cleaning

## Problem

A dataset of 87,489 audiobooks collected from audible.in mixed several values into single text fields. Ratings and rating counts shared one column, durations were free text ("2 hrs and 20 mins"), prices were stored as strings in Indian rupees, and language names had inconsistent capitalization. In this form the data couldn't be analyzed or loaded into a typed table.

## Approach

- **Extract:** loaded the raw CSV (`data/audible_raw.csv`, 8 columns) with pandas and profiled it with `.info()`, `.sample()` and `.describe()`.
- **Transform:**
  - Removed the `Writtenby:` and `Narratedby:` prefixes from the author and narrator columns.
  - Split `stars` into numeric `rating_stars` and `n_ratings` columns using regex extraction.
  - Normalized the duration text and converted it into a single `time_mins` integer column.
  - Converted `price` to a float (handling commas and "Free"), then from INR to USD.
  - Cast `rating_stars` to `category` and `releasedate` to `datetime`.
  - Standardized the capitalization of 36 language values.
  - Found 70 duplicates on a business key (name, author, narrator, duration, price) and kept the latest release.
- **Load:** wrote the cleaned dataset to `data/audible_clean.csv`.

## Results

- 87,489 raw rows became 87,419 clean rows (70 duplicates removed).
- 8 messy columns became 9 typed, analysis-ready columns.
- About 83% of titles have no ratings. These were kept as nulls rather than dropped, because removing them would bias any price analysis toward popular titles.

## How to Run

```bash
pip install -r ../requirements.txt
jupyter notebook notebook.ipynb
```

## Tools

Python, pandas, NumPy, Matplotlib, Jupyter

## Source

Completed as part of DataCamp's Data Engineer in Python track (Cleaning Data in Python). Dataset: [Audible dataset on Kaggle](https://www.kaggle.com/datasets/snehangsude/audible-dataset).
