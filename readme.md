# Saudi Vision 2030 Megaprojects Tracker

A data analysis project exploring Saudi Arabia's Vision 2030 giga-projects — budgets, timelines, sectors, and status — using a full pipeline from raw data to database to visual insights.

## Project Overview

This project tracks 14 major Vision 2030 megaprojects (NEOM, The Red Sea Project, Qiddiya, ROSHN, Diriyah Gate, and others), analyzing their budgets, planned durations, and current status to surface real insights about how the Kingdom's diversification strategy is unfolding.

## Tools Used

* **Python** — core language for the entire pipeline
* **SQLite** — relational database to store and query project data
* **Pandas / NumPy** — data loading, cleaning, and feature engineering
* **Seaborn / Matplotlib** — data visualization

## Project Structure

```
vision2030-tracker/
├── data/
│   └── raw_megaprojects.csv      # raw source data
├── notebooks/
│   └── 01_explore.ipynb          # full analysis notebook
├── vision2030.db                 # SQLite database
└── README.md
```

## Pipeline Steps

1. **Data Collection** — compiled project data (sector, region, budget, timeline, status) from public sources
2. **Database Design** — created a SQLite schema (`vision2030` table) to store the data
3. **Data Loading** — loaded the CSV with Pandas, inserted into SQLite, and queried it back
4. **Data Cleaning** — checked for missing values, data types, and duplicates
5. **Feature Engineering** — created new columns:
   * `project_duration_years` — planned project length
   * `is_delayed` — flags projects with a delayed/rescoped status
   * `budget_per_year` — budget intensity over the project's duration
6. **Exploratory Data Analysis** — visualized budget by sector and duration by project using Seaborn

## Key Insights

* **NEOM dominates the budget landscape** — at an estimated $500B, it accounts for the vast majority of total Vision 2030 spending, skewing the entire "Urban Development" sector's totals.
* **AlUla has the longest timeline** at 18 years (2017–2035), reflecting a phased heritage/tourism development approach compared to most other projects targeting 2030.
* **Most projects (57%) are still "Ongoing"** , with only NEOM officially flagged as "Delayed/Rescoped" in this dataset — suggesting steady overall progress despite one high-profile setback.
* **Budget data has real-world gaps** — Oxagon's budget isn't separately reported (it's bundled into NEOM's), and was deliberately left as a missing value rather than estimated, reflecting a realistic constraint in public project data.

## How to Run

1. Clone this repository
2. Install dependencies: `pip install pandas numpy seaborn matplotlib`
3. Open `notebooks/01_explore.ipynb` in Jupyter
4. Run all cells in order — the notebook will create/connect to `vision2030.db` automatically

## Data Sources

Project details compiled from public reporting on Saudi Arabia's Vision 2030 program (NEOM, Red Sea Global, Qiddiya, ROSHN, Diriyah Gate, and related official/news sources). Budget figures are approximate and subject to revision as projects are rescoped.

## Author

Aaqib Ibrahim
[LinkedIn](https://linkedin.com/in/aaqib-ibrahim) · [GitHub](https://github.com/Wazir0101)
