## Zakariya Shafi 596

## Project Overview
This project demonstrates an extract and transform pipeline for a realistically-sized dataset (≥ 8,000 rows). The aim is to extract raw data, profile it for quality issues, apply meaningful transformations and produce clean, analysis-ready CSV outputs.

## Data Source
- **Dataset name:** <Replace with dataset name>
- **Source / URL:** <link to dataset>
- **Rows / Columns:** <e.g., 9,124 rows, 12 columns>
- **Description:** Brief description of what the dataset contains (transactions / cases / weather).

## ET Phases

### Extract (`etl_extract.ipynb`)
- Load `data/raw_data.csv` and `data/incremental_data.csv` using Pandas.
- Profiled with `.head()`, `.info()`, `.describe()`.
- Documented data quality issues: (1) missing `customer_id` values, (2) duplicate rows, (3) inconsistent date formats.
- Appended incremental records to raw (validated schema & removed duplicates).
- Saved validated copies: `data/raw_data_validated.csv`, `data/incremental_data_validated.csv`, `data/raw_combined_validated.csv`.

### Transform (`etl_transform.ipynb`)
Applied ≥5 transformations across categories:
1. Cleaning: removed duplicates.
2. Standardization: normalized column names to snake_case; consistent date formatting.
3. Structural: converted `order_date` to datetime, added `order_year` & `order_month`.
4. Enrichment: added `total_cost = quantity * unit_price`.
5. Categorization: added `sales_bracket` (low/medium/high).
6. Filtering: dropped rows with missing `order_date`.
Saved outputs:
- `transformed/transformed_full.csv`
- `transformed/transformed_incremental.csv`

## Tools Used
- Python (3.8+)
- Pandas
- Jupyter Notebook

## Steps to Run
1. Clone the repository.
2. Place your chosen `raw_data.csv` and `incremental_data.csv` into `/data/`.
3. Open `etl_extract.ipynb` and run all cells — this will create validated CSVs in `/data/`.
4. Open `etl_transform.ipynb` and run all cells — this will create the files in `/transformed/`.
5. Inspect `transformed_full.csv` and `transformed_incremental.csv` for results.

## Sample Outputs / Screenshots
(Attach a couple of `head()` screenshots or copy sample rows here)

## Notes / Assumptions
- Where `order_date` could not be parsed, rows were dropped because date is required for time-based analysis.
- `customer_id` missing values were filled with `'UNKNOWN'`.
