# Stock Market Performance Tracker

An ETL pipeline for five years of prices across five financial stocks (JPM, GS, BAC, V, MA): 6,275 daily records.

yfinance → pandas (wide to long) → SQLite → SQL window functions → charts

## Example: 30-day rolling average

```sql
SELECT
    ph.date,
    ph.close,
    ROUND(AVG(ph.close) OVER (
        ORDER BY ph.date
        ROWS BETWEEN 29 PRECEDING AND CURRENT ROW
    ), 2) AS rolling_30day_avg
FROM price_history ph
JOIN stocks s ON ph.stock_id = s.stock_id
WHERE s.ticker = 'JPM'
```

## Run it

```bash
git clone https://github.com/hxxisq/stock_market_performance_tracker.git
cd stock_market_performance_tracker
pip install -r Requirements.txt jupyter
jupyter notebook "Stock Market Performance Tracker.ipynb"
```
