# Sales Data Cleaning & Analysis Pipeline

## Overview

A Python-based ETL and sales analytics project demonstrating data cleaning, validation, transformation, MySQL integration and business reporting using a sample sales dataset.

## Tech Stack

Python · Pandas · NumPy · MySQL · SQLAlchemy · Matplotlib · Jupyter Notebook

## Project Workflow

```mermaid
flowchart LR
    A[Raw CSV] --> B[Cleaning and validation]
    B --> C[Transformation]
    C --> D[MySQL integration]
    C --> E[Sales analysis]
    E --> F[Visualizations]
```

## Data Quality

| Metric | Records |
|---|---:|
| Raw dataset | 1,025 |
| Duplicate records removed | 25 |
| Invalid records separated | 30 |
| Valid records | 970 |

## Key Features

- CSV extraction and data profiling using Pandas.
- Duplicate removal, missing-value validation and text standardization.
- Statistical analysis using NumPy, including mean, median and 90th percentile.
- Revenue aggregation by product category and month.
- Pandas-to-MySQL loading and SQL-to-Pandas retrieval using SQLAlchemy.
- Star schema design with customer, product, date and payment dimensions and a central sales fact table.

## Visualizations

### Category-wise Revenue

![Category-wise revenue](visualizations/category_revenue.png)

### Monthly Revenue Trend

![Monthly revenue trend](visualizations/monthly_revenue.png)

## Recommended Repository Structure

```text
Sales-Data-Analysis-Pipeline/
├── data/
│   ├── sales_data_raw.csv
│   ├── sales_data_cleaned.csv
│   └── rejected_records.csv
├── notebooks/
│   └── sales_analysis.ipynb
├── sql/
│   └── schema.sql
├── visualizations/
│   ├── category_revenue.png
│   └── monthly_revenue.png
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting Started

1. Clone this repository and open the project directory.
2. Install dependencies:

   ```bash
   pip install pandas numpy matplotlib sqlalchemy mysql-connector-python notebook
   ```

3. Create the MySQL database and tables using the schema in `sql/schema.sql`, if included.
4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the analysis notebook, check the CSV paths and run the cells in order. Enter your own MySQL credentials when prompted. Avoid rerunning append-only insertion cells against populated tables.

## Project Status

Data cleaning, customer and product dimension preparation, MySQL connectivity and customer dimension loading have been implemented. Revenue visualizations are generated from the cleaned Pandas DataFrame. Full dimension and fact table loading remains a future enhancement.

## Future Enhancements

- Complete the star schema loading process.
- Implement incremental and repeatable ETL loads.
- Generate SQL-based sales reports using fact and dimension joins.
- Automate data quality checks and pipeline execution.
