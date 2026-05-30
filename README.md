# Personal Sleep Analysis
### Five Years of Nightly Data, SQL Pipelines, and International Comparisons

---

## Overview

This project analyzes five years (2019–2024) of personally tracked nightly sleep data and benchmarks it against international averages across 15 countries. Three data sources are integrated into a SQLite database: a hand-maintained personal sleep log, international sleep statistics fetched from a public REST API, and US federal holiday dates used to distinguish "work nights" from "nights off."

The analysis tracks how sleep quantity and bedtime have shifted over time, identifies how lifestyle events appear in the data, and places personal averages in the context of a global comparison.

---

## Pipeline

| # | Notebook | What It Does | Key Output |
|---|---|---|---|
| 01 | `01_data_collection.ipynb` | Fetch international sleep data from the SleepCycle REST API; decode JSON response; filter to top 15 countries by sample size; engineer average sleep hours and decimal bedtime fields | `world_df_top.csv` |
| 02 | `02_analysis_visualization.ipynb` | Load all three datasets; prep columns for SQL; build SQLite database; create cohort labels via SQL joins/unions; produce 5 visualizations | `sleep.db`, `full_agg.csv` |

---

## Key Findings

- **Personal average: 6.75 hours per night, bedtime ~12:12 AM** — below the average of every country in the international dataset except Japan and South Korea
- **Nights off yield ~0.5–0.7 more hours of sleep** and later bedtimes compared to work nights, consistent across every year in the dataset
- **A health program in early 2022** produced a visibly earlier bedtime trend in the rolling-average time series — the clearest behavioral signal in the five-year record
- **Late-night homework** following a return to graduate school corresponds to a regression in sleep patterns in 2023–2024
- **A newborn in late 2020** is visible as a cluster of late bedtimes in the time series, followed by a sharp correction as the work schedule resumed

---

## Project Structure

```
personal-sleep-analysis/
│
├── 01_data_collection.ipynb       # Fetch and transform SleepCycle API data (Milestone 3)
├── 02_analysis_visualization.ipynb  # SQLite pipeline + 5 visualizations (Milestone 5)
│
├── mrh_sleep_ts.csv               # Personal nightly sleep records, April 2019 – 2024
├── world_df_top.csv               # International averages — top 15 countries by sample size
├── holiday_final.csv              # US federal holiday dates and eves, 2019–2024
├── full_agg.csv                   # Final aggregation: personal yearly averages + international data
├── sleep.db                       # SQLite database with all cleaned tables and derived cohorts
│
├── requirements.txt
└── README.md
```

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
requests
```

Install with:
```bash
pip install pandas numpy matplotlib seaborn requests
```

---

## Technologies

| Tool | Use |
|---|---|
| Python / Jupyter | Analysis environment |
| `pandas` / `numpy` | Data wrangling, column engineering, rolling statistics |
| `sqlite3` | In-process SQL database for joins, unions, and cohort aggregations |
| `matplotlib` / `seaborn` | Time series plots, box plots, scatter plots |
| `requests` | HTTP fetch from SleepCycle REST API |

---

## Academic Context

This project was developed for **DSC 540** (Data Wrangling, master's level) as a term project spanning five milestones. It demonstrates multi-source data integration, pandas transformations, Python-embedded SQL, and time series visualization applied to personal health data.

---

*Personal sleep data collected nightly by the author since April 2019. International data sourced from the SleepCycle public API; used here for educational purposes. Holiday data derived from US federal holiday schedules, 2019–2024.*
