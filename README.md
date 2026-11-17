# Bellabeat / Fitbit Fitness Data Analytics

A data analytics case study using the Fitabase Fitbit tracker export covering **12 April 2016 to 12 May 2016** and data from **30 users**. The repository focuses on reproducible data cleaning and provides a notebook starting point for exploratory analysis.

## Project objectives

- Prepare the raw tracker exports for analysis.
- Standardise date and time fields.
- Identify duplicate records and high-missingness columns.
- Create cleaned files for downstream exploration.
- Use the prepared data to investigate activity, sleep and fitness-tracking patterns.

## Repository structure

```text
data/
├── raw/          Original CSV exports
└── cleaned/      Cleaned CSV files
scripts/
└── clean_data.py
notebooks/
└── analysis.ipynb
outputs/          Space for charts and exported results
requirements.txt
```

## Data cleaning

The cleaning script, `scripts/clean_data.py`, performs the documented preparation steps:

| Area | Treatment |
|---|---|
| Duplicate records | Removes exact duplicates found in the minute-sleep and sleep-day exports |
| Missing values | Drops the `Fat` column from `weightLogInfo_merged.csv` because 65 of 67 values are missing |
| Date and time fields | Parses date/time columns into datetime values and drops rows with invalid dates |

The raw exports are kept separately from the cleaned outputs.

## Run locally

### 1. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Generate cleaned data

```bash
python scripts/clean_data.py
```

You can also pass specific CSV filenames to clean selected files.

### 4. Explore the data

Open `notebooks/analysis.ipynb` in Jupyter or VS Code and select the project environment as the notebook kernel.

## Technology

- Python
- pandas
- Jupyter Notebook

## Data considerations

The dataset represents a small sample of tracker users over a limited observation period. Findings are descriptive and should not be generalised to all consumers or used to infer causation.

## Author

**Arpita Sharma**
