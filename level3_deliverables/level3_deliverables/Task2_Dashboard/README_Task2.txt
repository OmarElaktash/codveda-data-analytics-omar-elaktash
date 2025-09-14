
Dashboard build kit
Source file used: /mnt/data/codveda_outputs/2) Stock Prices Data Set__CLEAN.csv

Tables:
- dim_calendar.csv — date dimension with Year, Month, Quarter, Year-Month.
- fact_prices_daily.csv — daily grain with OHLC, volume, daily_return_pct, and calendar keys.
- fact_prices_monthly.csv — monthly aggregates by ticker.

Power BI steps:
1) Get Data > CSV: import all three files. Set 'date' type to Date. Relate fact tables to dim_calendar on 'date'.
2) Create measures from powerbi_measures_dax.txt.
3) Build visuals:
   - Line: Average Close by dim_calendar[date], slicers for ticker and year.
   - Column: Total Volume by year_month and ticker.
   - Card: YTD Volume, Average Close.
   - Scatter: Close vs Volume, play axis year_month (optional with custom visual).
4) Add slicers for ticker and year. Apply theme from powerbi_theme.json.
5) Publish to workspace when ready.

Tableau steps:
1) Connect to Text/CSV and add the three files. Use date relationships on 'date' and 'year_month' where relevant.
2) Create calculated fields from tableau_calculations.txt.
3) Build a dashboard with a line view of Average Close by Month, a bar of Volume by Month, and a scatter Close vs Volume. Add filters for ticker and year.
