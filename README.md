# DataCamp Data Engineering Projects

A collection of hands-on data engineering projects completed through DataCamp.
These projects demonstrate practical work with Python, SQL, data cleaning,
data transformation, data validation, and foundational ETL/ELT concepts.

## Skills Demonstrated

- Python
- SQL
- pandas
- Data cleaning and transformation
- ETL / ELT concepts
- Relational databases
- Data validation
- Data analysis
- Git and GitHub
- Data-ingestion and pipeline-monitoring concepts

## Projects

| Project | Focus | Skills / Tools |
|---|---|---|
| [Audible Audiobook Data Cleaning](./audible-audiobook-data-cleaning) | Parsed, typed and de-duplicated 87K audiobook records into an analysis-ready dataset. | Python, pandas, regex |
| [Bank Marketing Data Cleaning](./bank-marketing-data-cleaning) | Split a flat 41K-row campaign export into three typed tables ready for a PostgreSQL database. | Python, pandas |
| [Python Code Review](./python-code-review) | Refactored a data workflow for PEP 8 and DRY, fixed error handling, and repaired a failing unit test. | Python, pytest, seaborn |
| [Walmart Retail ETL Pipeline](./walmart-holiday-sales-analysis) | Built a modular extract, transform, load and validate pipeline that joins PostgreSQL and Parquet sources and aggregates holiday-season sales. | Python, SQL, pandas, Parquet |

## Getting Started

```bash
git clone https://github.com/domd-maple/datacamp-data-engineering-projects.git
cd datacamp-data-engineering-projects
pip install -r requirements.txt
jupyter notebook
```

Each project folder has its own README covering the problem, approach, results and how to run it.

## Repository Structure

```text
datacamp-data-engineering-projects/
├── audible-audiobook-data-cleaning/   # notebook.ipynb, data/, README.md
├── bank-marketing-data-cleaning/      # notebook.ipynb, input + output CSVs
├── python-code-review/                # notebook.ipynb, data/, pytest tests
├── walmart-holiday-sales-analysis/    # ETL notebook, Parquet input, outputs
├── requirements.txt
└── README.md
```

## Notes

These projects were completed as part of DataCamp coursework and are shared
as learning portfolio work. Each project folder contains the associated
notebooks, data, and project-specific documentation where applicable.

## Contact

GitHub: [@domd-maple](https://github.com/domd-maple)
