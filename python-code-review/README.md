# Python Code Review

## Problem

A junior colleague's smartphone-data workflow (ingest, clean, visualize) needed a review before going to production. The code repeated logic, and a debug `print` had been left in. Its error handling didn't work, because the exception message was never attached. Its unit test also didn't match the cleaning logic.

## Approach

- Reviewed `prepare_smartphone_data()` against PEP 8 and DRY principles.
- Refactored the duplicated label-formatting code in the plotting function into a reusable `column_to_label()` helper.
- Fixed the error handling so a missing file raises a `FileNotFoundError` with a clear message.
- Removed the leftover debug output.
- Corrected docstrings and comments so they describe what the code actually does.
- Rewrote the `pytest` unit test so it checks the real transformation: no nulls in `battery_capacity` or `os`.

## Results

- Cleaned 980 raw smartphone records down to 955 usable rows with 7 columns.
- The unit test passes (`ExitCode.OK`) using `pytest` with `ipytest` inside the notebook.
- Produced a reusable plotting function for comparing any feature against price.

## How to Run

```bash
pip install -r ../requirements.txt
jupyter notebook notebook.ipynb
```

## Tools

Python, pandas, seaborn, Matplotlib, pytest, ipytest

## Source

Completed as part of DataCamp's Data Engineer in Python track (Code Review).
