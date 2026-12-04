# EGX Insight — Financial Analytics & BI Platform for EGX-Listed Companies

An end-to-end data platform that turns the public financial statements of companies listed on the Egyptian Exchange (EGX) into standardized, analysis-ready data and interactive Power BI dashboards — built for investors, analysts and students of the Egyptian capital market.

**Digilians (Digital Pioneers Initiative, MCIT) — Capstone Project, Professional Data Analysis Track. 2026.**

## The Problem

Financial statements of EGX-listed companies are public, but they are not analysis-ready:

- **Format fragmentation** — statements arrive as PDFs, HTML tables and image scans, with no single retrievable endpoint.
- **Wide layouts** — periods are presented as columns, so every new quarter changes the shape of the data.
- **Scale and label drift** — thousands vs. millions, mixed presentation currencies, and inconsistent account names across companies.

The result: analysts rebuild the same spreadsheets from the same disclosures quarter after quarter. The team estimates that preparing a six-year, multi-statement analysis of one company by hand takes **8 to 12 hours**. This pipeline is designed to cut that to a few minutes.

## What It Does

- Automatically retrieves the Income Statement, Balance Sheet and Cash Flow Statement (yearly, quarterly and trailing-twelve-months) for any EGX ticker, sourced from stockanalysis.com.
- Reshapes the wide statement tables into one canonical long format — one row per company, account and period — with an account dimension (chart of accounts) used for reporting.
- Delivers the standardized data in two tiers. **Tier 1 (Delivery, Basic)**: a standardized multi-worksheet Excel workbook, delivered on a schedule, with no warehouse dependency. **Tier 2 (Loading, Premium)**: SSIS orchestration into SQL Server, organised as Bronze, Silver and Golden layers.
- Exposes the Golden layer to Power BI as a star-schema model: one fact view plus account, company, statement and calendar dimensions, with five analytical pages built on a DAX measure layer.
- Also offers a self-service extraction app that downloads a CSV per company.

## Architecture

Six stages, each isolating a different kind of change:

```
01 Data Extraction → 02 Data Transformation → 03 Tier 1 Delivery (Basic) → 04 Tier 2 Loading (Premium) → 05 Data Warehousing (Bronze → Silver → Golden) → 06 BI & Analytics (Power BI, 5 pages)
```

![End-to-end data pipeline](architecture-pipeline.png)

1. **Data Extraction:** Python extraction of the Income Statement, Balance Sheet and Cash Flow (yearly, quarterly, TTM) from stockanalysis.com, using requests and pandas in the warehouse loader and Playwright in the self-service app.
2. **Data Transformation:** wide-to-long reshaping in pandas, table merge and cleaning, a canonical schema and account mapping to canonical codes.
3. **Tier 1 Delivery (Basic):** standardized data output as a multi-worksheet Excel workbook, delivered on a schedule, with no warehouse dependency.
4. **Tier 2 Loading (Premium):** SSIS Foreach Loop orchestration loading into SQL Server; a Check File Loaded step and a Mark File As Loaded step keep loads incremental.
5. **Data Warehousing:** Bronze (landing tables loaded by SSIS), Silver (the incremental Bronze to Silver step, an Execute SQL Task) and Golden (the star-schema reporting layer: Fact_Financials, DimAccount, DimCompany, DimStatement, DimCalendar).
6. **BI & Analytics:** a Power BI semantic model on the Golden layer, a DAX measure layer, financial KPIs and ratios, and five analytical pages.

![SSIS package: Foreach Loop over source files, then the incremental Bronze to Silver step](ssis-package-control-flow.png)

The layered Bronze, Silver and Golden design is also shown in the earlier diagram:

![Medallion architecture](architecture-medallion.png)

## Dashboards — Five Analytical Pages, One Question Each

1. **Financial Performance Overview** — How is the company performing financially? Revenue, EBITDA, net income and margin evolution over six years, plus whether reported profit converts into operating and free cash flow.
2. **P&L and Cost Structure Analysis** — Is the company growing profitably? Line-by-line P&L, a waterfall from revenue to net income, and the full cost structure as a share of revenue.
3. **Financial Position & Capital Structure** — How is the company funded and capitalised? Asset, liability and equity composition with the mix shifting over time.
4. **Liquidity, Solvency & Financial Leverage** — Can the company meet its obligations? Short-term liquidity trends against the capital structure, and whether EBITDA services the interest bill.
5. **Working Capital & Asset Utilization** — How efficiently is the company using its operating assets? The working capital bridge and the cash conversion cycle broken into its three drivers (DSO, DIO, DPO).

![Dashboard 1 — Financial Performance Overview](dashboard-1-financial-performance.png)
![Dashboard 2 — P&L and Cost Structure](dashboard-2-pnl-cost-structure.png)
![Dashboard 3 — Financial Position & Capital Structure](dashboard-3-position-capital-structure.png)
![Dashboard 4 — Liquidity, Solvency & Leverage](dashboard-4-liquidity-leverage.png)
![Dashboard 5 — Working Capital & Asset Utilization](dashboard-5-working-capital.png)

## Self-Service Extraction App

A Streamlit app that gives any user direct access to the standardized pipeline: enter one EGX ticker or several, pick the reporting period (yearly, quarterly or trailing-twelve-months), and the app extracts the Income Statement, Balance Sheet and Cash Flow Statement and downloads them as a CSV file per company, ready for analysis.

![Self-service extraction app](app-streamlit.png)

## KPI Definitions

The Power BI report tracks the following KPIs (values shown for pilot company JUFO, FY2026 year to date, as on the dashboards):

- **EBITDA Margin**: 14.97%
- **ROE**: 31.01%
- **Free Cash Flow**: shown on the Financial Performance Overview and Financial Position pages
- **Interest Coverage**: 3.15
- **Net Debt** = Total Debt − Cash & Equivalents
- **Debt-to-Equity** = Total Debt / Total Equity: 1.09
- **Net Debt-to-EBITDA** = Net Debt / EBITDA: 3.20
- **Cash Conversion Cycle** = DSO + DIO − DPO: 170.61 days

## What the Data Surfaces — Pilot Company JUFO, FY2021 to FY2026 year to date

- **ROE of 31.0%**, latest period (FY2026 year to date).
- **Cash conversion cycle of ~171 days**: DIO of 225 days dominates (DSO 42, DPO 96) — inventory, not receivables, is where working capital is committed. Inventory alone (EGP 8.25bn) is roughly **37% of total assets**.
- **Leverage check**: Debt-to-Equity 1.09, Net Debt-to-EBITDA 3.20, current ratio 1.14 against a quick ratio of 0.32 — short-term debt (EGP 6.02bn) is the largest single liability.

## Tools

Python (pandas, requests, Streamlit, Playwright) · Excel · SSIS · T-SQL · SQL Server · Power Query · Power BI · DAX · Git

## My Role — Esraa Ragab Ashour, Team Lead (ETL & Data Engineering)

- Web scraping and the extraction engine
- Application development: the self-service extractor app
- ETL orchestration in SSIS, the data extraction layer and the Bronze landing zone
- Dashboard development
- Presented the first three dashboards in the final defense

## Team

Team:

- Esraa Ragab Ashour
- Rana Saied Khozimy
- Sarah Magdy Tawfik
- Fatma Khalid Bahget
- Alaa Elsayed Elsharkawy

## Coverage

The extraction pipeline processes companies listed on the Egyptian Exchange across a six-year window (FY2021-2026), with yearly, quarterly and trailing-twelve-month periods. Banking-sector tickers are out of scope.

## How to Run

1. Clone the repository and install the dependencies: `pip install -r requirements.txt`, then `playwright install chromium`.
2. **Self-service extraction app (no database needed):** `streamlit run app_egx_csv.py`. Enter one or more EGX tickers, pick the period and download a CSV per company.
3. **Warehouse loader:** install SQL Server and the Microsoft ODBC Driver 17 for SQL Server, create an empty database named `EGX_Data`, and set your own server name in `stock_analysis_scraper.py` (replace `YOUR_SERVER_NAME`; it connects with Windows authentication).
4. Run `python stock_analysis_scraper.py` and enter the period (`yearly`, `quarterly` or `trailing`). It downloads the three statements for each company in its list and appends the long-format rows to the `Staging_Financials` table. Rows are appended, so run each period once.
5. Open `SQL Query.sql` in SQL Server Management Studio and run it to create the reporting views: `Fact_Financials`, `DimAccount`, `DimCompany`, `DimStatement` and `DimCalendar`.

**Not included in this repository:** the Power BI report (.pbix) and the SSIS project; available on request.

## Recognition

Selected among the top Digilians teams to present the project to senior Egyptian Armed Forces leadership.

## License

© 2026 Esraa Ragab Ashour and the project team. Released under the MIT License.
