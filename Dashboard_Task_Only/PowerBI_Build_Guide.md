# Power BI Build Guide — Bluestock Mutual Fund Analytics

This guide reproduces the dashboard natively in Power BI Desktop using the 10 official CSV tables in `project/data/` and/or the pre-built SQLite database at `project/database/bluestock_mf.db`. It matches the official Bluestock Fintech capstone project specification exactly, including real AMFI India anchor values (SBI MF AUM ₹12.50L Cr, ICICI Pru ₹10.74L Cr, HDFC ₹9.30L Cr, Dec-2025 SIP inflow ₹31,002 Cr, 26.12 Cr folios, 1,908 schemes industry-wide).

## 1. Connect & Load Data
1. Power BI Desktop → **Get Data → SQLite** → connect to `project/database/bluestock_mf.db` (recommended), or **Get Data → Text/CSV** to import the 10 raw CSVs from `project/data/` individually.
2. Star-schema tables: `dim_fund`, `dim_date`, `fact_nav`, `fact_transactions`, `fact_performance`, `fact_portfolio`, `fact_aum`, `fact_sip_industry`.
3. In Power Query, verify data types: `date` columns → Date, `amfi_code` → Whole Number, all `*_crore` / `*_pct` / `amount` columns → Decimal Number.

## 2. Relationships (Model view)
If using the pre-built `bluestock_mf.db`, relationships are already implied by shared keys — set these up in Power BI's Model view:

| From | To | On |
|---|---|---|
| `fact_nav.amfi_code` | `dim_fund.amfi_code` | amfi_code |
| `fact_transactions.amfi_code` | `dim_fund.amfi_code` | amfi_code |
| `fact_performance.amfi_code` | `dim_fund.amfi_code` | amfi_code |
| `fact_portfolio.amfi_code` | `dim_fund.amfi_code` | amfi_code |
| `fact_nav.date_id` | `dim_date.date_id` | date_id |
| `fact_transactions.date_id` | `dim_date.date_id` | date_id |

## 3. Key DAX Measures
```DAX
Total AUM (Cr) = SUM(fact_aum[aum_crore])
SIP Inflow (Cr) = SUM(fact_sip_industry[sip_inflow_crore])
Active SIP Accounts (Cr) = AVERAGE(fact_sip_industry[active_sip_accounts_crore])
Scheme Count = DISTINCTCOUNT(dim_fund[amfi_code])

Avg 1Y Return % = AVERAGE(fact_performance[return_1yr_pct])
Avg Sharpe Ratio = AVERAGE(fact_performance[sharpe_ratio])
Avg Risk (StdDev) % = AVERAGE(fact_performance[std_dev_pct])

YoY SIP Growth % =
VAR CurrSIP = [SIP Inflow (Cr)]
VAR PrevSIP = CALCULATE([SIP Inflow (Cr)], DATEADD(dim_date[date], -12, MONTH))
RETURN DIVIDE(CurrSIP - PrevSIP, PrevSIP)
```

## 4. Page-by-Page Build

### Page 1 — Industry Overview
- 4 **Card** visuals: Total AUM (Cr), SIP Inflow (Cr), Active SIP Accounts, Scheme Count.
- **Line chart**: `fact_aum[date]` (axis) vs sum of `fact_aum[aum_crore]` (value).
- **Bar chart**: `fact_aum[fund_house]` (axis) vs sum of `fact_aum[aum_crore]` (value), latest date filter, sorted descending.

### Page 2 — Fund Performance
- **Scatter chart**: X = `fact_performance[std_dev_pct]`, Y = `fact_performance[return_1yr_pct]`, Legend = `dim_fund[category]`.
- **Line chart**: NAV from `fact_nav` (filtered to selected fund via drill-through) vs a benchmark index from `10_benchmark_indices.csv`, both indexed to 100 via a measure: `Indexed = DIVIDE([NAV], CALCULATE([NAV], FIRSTDATE(dim_date[date]))) * 100`.
- **Table** (sortable): scheme_name (from `01_fund_master.csv`), category, plan, return_1yr_pct, return_3yr_pct, std_dev_pct, sharpe_ratio from `fact_performance` joined to `dim_fund`.
- **Slicers**: fund_house, category, plan.
- **Drill-through**: create a new page "NAV Detail", add a drill-through filter on `amfi_code`, right-click any fund row on Page 2 table → Drill through.

### Page 3 — Investor Analytics
- **Bar chart**: `fact_transactions[state]` vs sum of `amount`, top 10.
- **Donut chart**: `fact_transactions[transaction_type]` vs sum of `amount`.
- **Bar chart**: `fact_transactions[age_group]` (filtered to SIP type) vs average `amount`.
- **Line chart**: `fact_transactions[date]` vs sum of `amount`.
- **Slicers**: state, age_group, kyc_status.

### Page 4 — SIP & Market Trends
- **Combo chart (dual axis)**: bar = `fact_sip_industry[sip_inflow_crore]` by month; line = Nifty 50 from `10_benchmark_indices.csv`.
- **Matrix as heatmap**: rows = category (from `05_category_inflows.csv`), columns = YEAR(month), values = sum of `net_inflow_crore`; apply conditional formatting (color scale, blue).
- **Bar chart**: top 5 categories by sum of `net_inflow_crore` filtered to the latest year.

## 5. Interactivity
- Apply **tooltips** on all charts (Format → Tooltip → on; add 2–3 extra fields per visual for richer hover detail).
- Enable **drill-through** from the Page 2 fund table to a "NAV Detail" page as described above.
- Add slicers as listed per page; sync slicers across pages via **View → Sync Slicers** where it makes sense (e.g. category, plan_type).

## 6. Theme & Branding
Apply a custom theme JSON with the Bluestock palette used throughout this build:
- Navy `#0B2545` (headers/text)
- Blue `#1565D8` (primary)
- Teal `#13B8A6` (secondary)
- Gold `#F2A93B` (accent)
- Background `#F4F7FB`

Go to **View → Themes → Browse for themes** and import a theme JSON with these colors, or set them manually per visual under Format → Colors. Add the Bluestock logo via **Insert → Image** on each page header.

## 7. Export
- **File → Export → Power BI Template / .pbix** → save as `bluestock_mf_dashboard.pbix`.
- **File → Export to PDF** → save as `Dashboard.pdf`.
- For each page: **File → Export → Export this page as image (PNG)** → save 4 files.

---
*This guide, the 10 CSV tables, the 4 PNG page exports, the assembled `Dashboard.pdf`, and an interactive HTML preview (`bluestock_mf_dashboard.html`) are all included as deliverables alongside this file.*
