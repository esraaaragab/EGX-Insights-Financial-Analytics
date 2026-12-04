# EGX Insight — Financial Analytics & BI Platform for EGX-Listed Companies

An end-to-end data platform that turns the public financial disclosures of companies listed on the Egyptian Exchange (EGX) into standardized, analysis-ready data and interactive Power BI dashboards — built for investors, analysts and students of the Egyptian capital market.

**Digilians (Digital Pioneers Initiative, MCIT) — Capstone Project, Professional Data Analysis Track. Built by Team FinScope. Defended September 2026.**

## The Problem

Financial statements of EGX-listed companies are public, but they are not analysis-ready:

- **Format fragmentation** — statements arrive as PDFs, HTML tables and image scans, with no single retrievable endpoint.
- **Wide layouts** — periods are presented as columns, so every new quarter changes the shape of the data.
- **Scale and label drift** — thousands vs. millions, mixed presentation currencies, and inconsistent account names across companies.

The result: analysts rebuild the same spreadsheets from the same disclosures quarter after quarter. Preparing a six-year, multi-statement analysis of one company takes an estimated **8 to 12 manual hours**. This platform does it in **under 3 minutes**.

## What It Does

- Automatically retrieves the Income Statement, Balance Sheet and Cash Flow Statement (yearly, quarterly and trailing-twelve-months) for any covered EGX ticker.
- Reshapes the wide statement tables into one canonical long format — one row per company, account and period — with a maintained dictionary that maps every source label to a canonical account code.
- Loads the data into a SQL Server warehouse built on a three-layer medallion architecture (Bronze → Silver → Golden) ending in a Kimball-style star schema.
- Delivers the standardized data two ways: a self-service extraction app that produces a CSV per company (Tier 1), and a five-page Power BI analytical application driven by a governed DAX semantic model (Tier 2).

## Architecture

```
Raw disclosures → Python extraction (Playwright + pandas) → SSIS load → SQL Server (Bronze → Silver → Golden, star schema) → Power BI (5 pages)
                                                                         ↘ Self-service extraction app (Streamlit, CSV output)
```

![End-to-end data pipeline](architecture-pipeline.png)
![Medallion architecture](architecture-medallion.png)

- **Bronze:** raw, immutable landing — append-only, batch ID on every row
- **Silver:** cleaning, validation, deduplication, type coercion, scale normalization, canonical account mapping
- **Golden:** reporting model — Kimball star schema, conformed dimensions, consumed directly by Power BI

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

All ratios are computed in the DAX measure layer from the golden layer. Flows (income statement, cash flow) and stocks (balance sheet) are handled separately so quarterly balances are never summed by mistake.

- **EBITDA Margin** = EBITDA / Revenue
- **ROE** = Net Income / Average Shareholders' Equity, with a **DuPont decomposition** (Net Profit Margin × Asset Turnover × Equity Multiplier) reconciled against the direct ROE
- **Free Cash Flow** = Operating Cash Flow − Capital Expenditure
- **Net Debt** = Total Debt − Cash & Equivalents
- **Debt-to-Equity** = Total Debt / Total Equity
- **Net Debt-to-EBITDA** = Net Debt / EBITDA
- **Interest Coverage** = EBIT / Interest Expense
- **Cash Conversion Cycle** = DSO + DIO − DPO
- **Altman Z-Score** — five-ratio solvency composite; > 2.99 safe, 1.81–2.99 grey, < 1.81 distress

## What the Data Surfaces — Pilot Company JUFO, FY2021–2026

- **ROE of 31.0%**, decomposed through the DuPont model to show whether returns come from margin, asset efficiency or leverage.
- **Cash conversion cycle of ~171 days**: DIO of 225 days dominates (DSO 42, DPO 96) — inventory, not receivables, is where working capital is committed. Inventory alone (EGP 8.25bn) is roughly **37% of total assets**.
- **Leverage check**: Debt-to-Equity 1.09, Net Debt-to-EBITDA 3.20, current ratio 1.14 against a quick ratio of 0.32 — short-term debt (EGP 6.02bn) is the largest single liability.

## Tools

Python (Playwright, pandas, Streamlit) · SSIS · T-SQL · SQL Server · Power Query · Power BI · DAX · Git

## Coverage

The extraction pipeline processes companies listed on the Egyptian Exchange across a six-year window (FY2021-2026), with yearly, quarterly and trailing-twelve-month periods. Banking-sector tickers are out of scope.

## How to Run

The extraction app, SQL scripts, SSIS packages and the Power BI report are being added to this repository. Once uploaded: install the Python requirements and launch the Streamlit extractor app to pull statements as CSV; restore the SQL Server database and run the SSIS packages to load the warehouse; then open the .pbix file in Power BI Desktop to explore the five dashboards.

## Team

Team FinScope:

- **Esraa Ragab Ashour** — Team Lead, ETL & Data Engineering
- **Rana Saied Khozimy** — Data Analysis & BI Development
- **Fatma Khalid Bahget** — Data Architecture & Visual Identity
- **Sarah Magdy Tawfik** — Data Engineering & Dimensional Modelling
- **Alaa Elsayed Elsharkawy** — Data Preparation & Analytics Development

## Recognition

Selected among the top Digilians teams to present the project to senior Egyptian Armed Forces leadership.
