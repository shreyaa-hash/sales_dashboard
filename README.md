# Sales Data Analytics Pipeline & Dashboard

<p align="center"><strong>🧪 Local Project — no public demo currently configured</strong> &nbsp;•&nbsp; <a href="https://github.com/shreyaa-hash/sales_dashboard"><strong>💻 Source Code</strong></a></p>

An end-to-end sales analytics project that takes raw order data through cleaning, database storage, SQL analysis, and interactive dashboard reporting. It explores sales, profit, product, customer, and regional performance.

![Sales Dashboard](Sales_dashboard.png)

## Business Questions
- How do sales and profit change over time?
- Which regions and products contribute the most?
- Which customers generate the highest profit?
- How do product and regional margins compare?

## Workflow
1. **Clean data:** use Python and Pandas to prepare order data, handle duplicates and invalid dates, and derive profit and calendar fields.
2. **Store data:** load the processed records into MySQL.
3. **Analyse:** use SQL queries for KPIs, regional and product performance, customer rankings, and month-over-month analysis.
4. **Visualise:** explore the results in the browser dashboard and Power BI report.

## Tech Stack
- Python and Pandas
- MySQL
- SQL
- HTML, CSS, JavaScript
- Power BI

## Run the Browser Dashboard
From the repository root:
```bash
python -m http.server 8000
```
Then open [http://localhost:8000/dashboard/](http://localhost:8000/dashboard/).

## Repository Guide
- `dashboard/` — browser dashboard.
- `data/` — source and processed datasets.
- `notebooks/` — analysis notebooks.
- `scripts/` — data preparation scripts.
- `sql/` — SQL analysis queries.
- `Sales_dashboard.png` — dashboard preview.

## Live Demo
No public hosted dashboard URL is configured; the browser dashboard can be run locally.

---
Developed by **Shreya Gupta** · [GitHub](https://github.com/shreyaa-hash)
