# Online Retail Sales Analysis: Cleaning, Profiling and Customer Insights in MySQL

A UK online retailer's 541,910 transactions (Dec 2010 to Dec 2011), cleaned and checked in MySQL and then analysed to answer ten business questions on sales, returns, products, countries, customers and retention. The results are presented in a four-page Power BI dashboard.

**Status:** complete.

![Dashboard overview](dashboard/overview.png)

## Key findings

Figures are net of returns unless stated, and every query result was reconciled to a trusted total. Full write-ups for each question are in [`docs/findings.md`](docs/findings.md).

| Business question | What the data shows | Key figures |
|---|---|---|
| Sales and returns | Returns are a small part of sales | Gross sales: 10,001,566.12; returns: 230,247.96; net sales: 9,771,318.16; return rate: 2.30% |
| Seasonality | Sales climb from September to a November peak, consistent with pre-Christmas demand (cause not in the data) | Sep: 1,011,339.74; Oct: 1,061,701.22; Nov: 1,427,124.54; earlier months: 480K to 760K; Dec 2011 has 9 days only |
| Countries | One market dominates | United Kingdom: 8,281,390.36 (84.75%); next five countries: 10.86% together |
| Products | Revenue is spread widely; revenue and volume rankings differ | Top product: 164,459.49 (Regency cakestand); top 10 products: 8.18% of net sales; most units: 56,427 (popcorn holder) |
| Returns by product | Counting lines, not units, gives the reliable ranking | Overall line return rate: 1.66% (8,666 of 522,535); top products: 10.71% to 16.23%; one cancellation of 9,360 units would have shown 99.10% |
| Customers and orders | A few very large orders lift the average | 4,333 customers; 19,771 orders; average: 505.87; median: 302.20; largest order: 52,940.94; 6.9%(1,371) of orders have no customer ID |
| Concentration | A small core group brings in half of identified revenue | 234 customers (5.4%) bring in half; top 10% (437) bring in 60.36%; top customer: 3.37% |
| Busiest times | Midweek midday; no Saturday orders in the data | Thursday: 4,209 orders; Sunday: 2,203 orders; noon peak: 3,205 orders; 10:00 to 15:59 is about 78% of orders |
| RFM segments | Champions carry the revenue | Champions: 816 customers (18.8%) bring in 63.2% (5,366,220.79); Lost: 847 customers (19.5%) bring in 5.2%; At Risk: 20 customers |
| Retention | Few new customers return the next month, and retention then holds steady | 14.8% to 23.5% return next month (Jan to Oct 2011 cohorts); 21.7% to 26.8% still active after six months |

## What should change

| Recommendation | Who would act | Evidence | Limit |
|---|---|---|---|
| Investigate the most-returned products (mostly glass and ceramic items) and start recording return reasons | Merchandising and purchasing | Overall line return rate: 1.66%; ceramic cake stand: 16.23%, red retrospot teapot: 14.48%, small glass cloche: 12.16% | The data has no return reasons, so the cause is unknown |
| Plan order picking and customer support around Thursday and 10:00 to 15:59 | Operations | Thursday: 4,209 orders; about 78% of orders between 10:00 and 15:59; no Saturday orders | Times as recorded; time zone not stated |
| Protect Champions with a dedicated contact, and send a win-back offer to At Risk customers | Marketing and sales | Champions: 816 customers, 63.2% of identified revenue; At Risk: 20 frequent buyers, 36,911.22 revenue | Segment rules are my judgement; 13 months of data |
| Follow up with new customers within their first month | Marketing | Only 14.8% to 23.5% buy again the next month | The effect of a follow-up is untested |
| Set delivery thresholds and order targets near the median order, not the average | Sales and pricing | Median, 302.20 against average, 505.87 | Based on gross order value |

## Dashboard

A four-page Power BI dashboard built on summary tables exported from the verified SQL queries, so every number on it matches the findings above.

| Page | Shows |
|---|---|
| Overview | Net sales, return rate, orders and customers, with the monthly net sales trend |
| Products | Top 10 products by net revenue and by net units sold |
| Countries | Net sales by country (top 10) and the UK share |
| Customers | Customers, average and median order value, and share of customers against share of revenue by RFM segment |

- **PDF version:** [`dashboard/online_retail_dashboard.pdf`](dashboard/online_retail_dashboard.pdf), viewable without Power BI.
- **Power BI file:** `dashboard/online_retail_dashboard.pbix`. In Power BI Desktop, Ctrl+click the navigator buttons to switch pages. The file reads the summary tables in `dashboard/data/` from the author's local paths, so it can be viewed, but its data cannot be refreshed on another computer without repointing the sources.
- **Queries behind the dashboard:** [`sql/11_export_dashboard_tables.sql`](sql/11_export_dashboard_tables.sql).

## Business questions answered

| # | Question | Script |
|---|---|---|
| 1 | Gross sales, returns and net sales | `q01_gross_returns_net_sales.sql` |
| 2 | Monthly net sales trend | `q02_monthly_net_sales_trend.sql` |
| 3 | Net sales by country | `q03_net_sales_by_country.sql` |
| 4 | Top products by revenue and units | `q04_top_products.sql` |
| 5 | Product return rates | `q05_product_return_rates.sql` |
| 6 | Customers and order value | `q06_customers_and_order_value.sql` |
| 7 | Revenue concentration | `q07_revenue_concentration.sql` |
| 8 | Busiest days and hours | `q08_busiest_days_and_hours.sql` |
| 9 | RFM customer segmentation | `q09_rfm_segmentation.sql` |
| 10 | Cohort retention | `q10_cohort_retention.sql` |

## How it is built

The data is never modified in place. Each layer is built from the one before it, and every row removed carries a reason, so 541,910 rows in, 10,709 excluded and 531,201 kept can be traced. The evidence behind each decision is in [`docs/decision-log.md`](docs/decision-log.md).

| Layer | Table | Rows | Purpose |
|---|---|---|---|
| Raw | `online_retail_raw` | 541,910 | The file exactly as loaded, all text. Never changed |
| Staging | `online_retail_stg` | 541,910 | Same rows with proper data types |
| Flagged | `online_retail_flagged` | 541,910 | Staging plus an `exclusion_reason` for each excluded row |
| Clean | `online_retail_clean` | 531,201 | The table used for analysis |
| Lookup | `product_lookup` | 3,811 | One product name per StockCode |

| # | Finding | Rows | Decision |
|---|---|---|---|
| 1 | Non-product codes (postage, manual entries, fees, discounts, samples, vouchers) | 2,951 | Excluded, filtered by StockCode |
| 2 | Matched same-day reversal pairs (about 2.4% of gross product sales if left in) | 4 | Excluded |
| 3 | Zero price (internal stock adjustments and unpriced lines) | 2,497 | Excluded |
| 4 | Exact duplicates (all 8 columns identical) | 5,257 | Extra copies excluded; worst-case sales impact about 0.21% |
| 5 | Cancellations (invoices starting with C) | 8,666 | Kept and flagged so returns net correctly |
| 6 | Blank Customer ID (24.9% of raw rows) | 135,080 | Kept; limits customer-level analysis only |
| 7 | Several descriptions per StockCode | 212 codes | StockCode is the product key; names come from `product_lookup` |
| 8 | Country labels | 3 renamed | EIRE, RSA and USA standardized |
| 9 | Prices with 3 decimals | 4 | Staging uses DECIMAL(10,3) so nothing is rounded |

## Dataset

- **Source:** Online Retail II, UCI Machine Learning Repository
- **Size:** 541,910 transaction lines, 2010-12-01 to 2011-12-09
- **Columns:** Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country
- The CSV is not included in this repository. See `data/README.md` for how to download it.
- Currency isn't stated in the data. The retailer is UK-based, so values are probably pounds sterling, which is an assumption.

## Tools

- MySQL 8.0 (CTEs, window functions, conditional aggregation, joins)
- Power BI (four-page dashboard)
- Git and GitHub

## Repository structure

```
online-retail-sales-analysis/
│
├── dashboard/
│   ├── data/
│   │   ├── country_sales.csv
│   │   ├── kpi_summary.csv
│   │   ├── monthly_sales.csv
│   │   ├── product_sales.csv
│   │   └── rfm_segments.csv
│   │
│   ├── online_retail_dashboard.pbix
│   ├── online_retail_dashboard.pdf
│   ├── overview.png
│   └── README.md
│
├── data/
│   └── README.md
│
├── docs/
│   ├── decision-log.md
│   └── findings.md
│
├── sql/
│   ├── analysis/
│   │   ├── q01_gross_returns_net_sales.sql
│   │   ├── q02_monthly_net_sales_trend.sql
│   │   ├── q03_net_sales_by_country.sql
│   │   ├── q04_top_products.sql
│   │   ├── q05_product_return_rate.sql
│   │   ├── q06_customers_and_order_value.sql
│   │   ├── q07_revenue_concentration.sql
│   │   ├── q08_busiest_days_and_hours.sql
│   │   ├── q09_rfm_segmentation.sql
│   │   └── q10_cohort_retention.sql
│   │
│   ├── 01_load_raw.sql
│   ├── 02_profile_raw.sql
│   ├── 03_build_staging.sql
│   ├── 04_profile_staging.sql
│   ├── 05_build_flagged.sql
│   ├── 06_validate_flagged.sql
│   ├── 07_build_clean.sql
│   ├── 08_validate_clean.sql
│   ├── 09_build_product_lookup.sql
│   ├── 10_validate_product_lookup.sql
│   └── 11_export_dashboard_tables.sql
│
├── .gitignore
└── README.md
```

## How to reproduce

1. Download the dataset and place it as described in `data/README.md`.
2. Follow the setup notes at the top of `sql/01_load_raw.sql` (the file path must match your MySQL upload folder).
3. Run the scripts in `sql/` in numbered order. Each `validate` script lists the result it should produce.
4. Run the scripts in `sql/analysis/` to reproduce the findings.

## Limitations

- The data covers 13 months, so annual patterns cannot be separated from one-off behaviour.
- December 2011 has only nine days of data.
- About a quarter of raw rows have no customer ID, so customer-level results cover identified customers only (84.6% of net revenue).
- Segment rules and retention definitions are analytical choices, documented in each script.

## Author

Friday Onojah. GitHub: [HonourJAH](https://github.com/HonourJAH). LinkedIn: [linkedin.com/in/friday-onojah-9a5698219](https://www.linkedin.com/in/friday-onojah-9a5698219).
