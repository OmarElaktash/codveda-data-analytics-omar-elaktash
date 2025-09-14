# Codveda Data Analytics — Internship Tasks

Author: Omar Elaktash  
Date: 2025-09-14

This repository contains my three completed task levels for the Codveda internship. Each level is self-contained with code outputs, plots, and short READMEs.

## Contents
- `level1_deliverables/` — cleaning, EDA, and basic visualisation on the stock data.
- `level2_deliverables/` — regression, time series, and clustering.
- `level3_deliverables/` — classification, dashboard kit for Power BI/Tableau, and sentiment analysis.
- `dashboards/powerbi_tableau_kit/` — calendar, daily and monthly fact tables, a theme, and measure files.
- `reports/` — executive summary.
- `notebooks/` — optional notebooks (to be added if required).
- `src/` — placeholder for scripts if you want to rerun pipelines.

## How to run locally
1. Create a Python 3.10+ environment and install:
   ```bash
   pip install pandas numpy matplotlib scikit-learn statsmodels textblob
   python -m textblob.download_corpora
   ```
2. Use the CSVs in each level to reproduce figures.

## Video
See `reports/video_script.md` for a concise script to record a 3–4 minute walkthrough.

## Notes
- All analysis is original and reproducible using the included files.
- No sensitive data is included; datasets are the sample files provided in the internship pack.
