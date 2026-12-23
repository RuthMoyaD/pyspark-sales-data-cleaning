# PySpark Sales Data Cleaning

This project is a local ETL data cleaning pipeline built with PySpark. It takes a raw cafe sales dataset (`dirty_cafe_sales.csv`, 10,000 rows), inspects and cleans invalid values, standardizes text and date formats, casts columns to their proper data types, and exports the cleaned dataset to both Parquet and CSV.

## Environment

The workflow runs locally on WSL2 with Ubuntu, using `local[*]` to avoid cloud costs. The setup uses Python 3.12.16 inside a virtual environment (`venv_wsl`), OpenJDK 17, and PySpark 3.5.3, executed through Jupyter Notebooks in VS Code.

## Repository Structure

The notebook containing all the cleaning steps and outputs is located at `notebooks/data_cleaning.ipynb`. Local datasets (`data/raw/` and `data/output/`) and the virtual environment (`venv_wsl/`) are excluded from version control through `.gitignore`. Screenshots documenting each stage are stored in `docs/`.

## Raw Data Inspection

The raw CSV file is loaded without `inferSchema` so all columns are read as strings first. This prevents Spark from breaking or silently dropping values when invalid text such as `"ERROR"` or `"UNKNOWN"` appears in numeric or date columns.

* Initial rows: 10,000
* Columns: 8 (`Transaction ID`, `Item`, `Quantity`, `Price Per Unit`, `Total Spent`, `Payment Method`, `Location`, `Transaction Date`)
* Main issues found: invalid text markers (`ERROR`, `UNKNOWN`), missing values in required and secondary fields, inconsistent casing, and all fields stored as strings.

![Raw Data Schema](docs/01%20-%20import-raw-data.jpg)

![Raw Data Preview](docs/02%20-%20import-raw-data.jpg)

## Cleaning Pipeline

### 1. Remove Empty and Duplicate Rows

Empty rows (`dropna(how="all")`) and exact duplicate records (`dropDuplicates()`) were removed. No empty or duplicate rows were present in this dataset, leaving all 10,000 rows intact.

![Remove Duplicate Rows](docs/03%20-%20remove-duplicate-rows.jpg)

### 2. Standardize Text Columns

Leading and trailing spaces were trimmed and text casing was unified using `initcap(trim(...))` on `Item`, `Payment Method`, and `Location`.

### 3. Handle Invalid Values and Nulls

Placeholder strings (`"ERROR"`, `"UNKNOWN"`, `"Error"`, `"Unknown"`, `""`, and `"None"`) were replaced with real `null` values across all columns using `when()`. Rows missing required fields (`Transaction ID` or `Transaction Date`) were dropped, removing 460 rows. Missing values in secondary columns (`Payment Method` and `Location`) were filled with `"Unknown"`.

![Null Handling](docs/04%20-%20null_handling.jpg)

### 4. Cast Numeric Types and Standardize Dates

Numeric columns were cast to `int` (`Quantity`) and `double` (`Price Per Unit`, `Total Spent`). `Transaction Date` was standardized to `yyyy-MM-dd` using `coalesce` with `to_date`. After casting, a quick check showed 1,381 rows still contained null values in numeric or date fields due to missing values already present in the raw data.

![Data Types and Dates](docs/06%20-%20data_types_and_dates.jpg)

## Validation Summary

Before exporting, the cleaned DataFrame schema and a sample of 20 rows were inspected to confirm the final types (`string`, `integer`, `double`, and `date`) and row counts.

| Metric | Rows |
| :--- | :---: |
| Initial rows | 10,000 |
| Final rows | 9,540 |
| Rows removed | 460 |

![Clean Schema Validation](docs/07%20-%20validation_summary.jpg)

![Validation Summary](docs/08%20-%20validation_summary.jpg)

## Export

The cleaned dataset was written to `data/output/` in two formats before closing the Spark session with `spark.stop()`:

* **Parquet (`data/output/sales_clean_parquet`)**: Optimized format for analytical workloads.
* **CSV (`data/output/sales_clean_csv`)**: Exported as a single file (`coalesce(1)`) with headers for easy use in Excel or business tools.

![Export Data](docs/09%20-%20export-data.jpg)

## How to Run

To reproduce this pipeline locally, create a Python virtual environment, install the dependencies listed in `requirements.txt`, and make sure Java 17 is installed on the system. Place `dirty_cafe_sales.csv` inside `data/raw/`, open `notebooks/data_cleaning.ipynb` in VS Code or Jupyter using that virtual environment as the kernel, and run the cells in order.
```[cite: 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]
