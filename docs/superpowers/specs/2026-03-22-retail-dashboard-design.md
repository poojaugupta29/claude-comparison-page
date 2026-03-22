# Retail Analytics Dashboard — Design Spec
**Date:** 2026-03-22
**Status:** Approved

---

## Overview

A single-page HTML dashboard that visualises retail customer and transaction data from two CSV files (`customers.csv`, `transactions.csv`). The dashboard is deployed as a static site on Vercel and committed to GitHub.

**Data sources:**
- `customers.csv` — 1,000 customers: Customer_ID, Customer_Name, Customer_Email, Customer_Number, Age, Gender, Location (10 Indian cities: Mumbai, Delhi, Bangalore, Chennai, Pune, Jaipur, Kolkata, Hyderabad, Surat, Ahmedabad)
- `transactions.csv` — ~3,000 transactions: Transaction_ID, Date_of_Purchase, Customer_ID, Product_Category, Product_Name, Units, Price, Discounts, Returned, Mode_of_Payment, Purchase_Channel
- **Date range:** March 2021 – March 2023 (25 months)

---

## Design Decisions

- **Theme:** Rainbow Light — white cards with colorful top borders and glows, `#f1f5f9` page background
- **Layout:** Single-page scrollable — one `index.html`, no routing
- **Charts:** Chart.js (CDN) — interactive, canvas-based, no build step required
- **Data:** Both CSVs embedded as JS template literals inside `index.html`. All aggregations computed in a single inline `<script>` block at page load. No fetch, no server, no build step.
- **Deployment:** Static file on Vercel, auto-deployed via GitHub push

---

## Architecture

```
index.html
  ├── <head>   — Google Fonts (Inter), Chart.js CDN, inline <style>
  ├── <body>
  │   ├── #header       — gradient banner, title, date range subtitle
  │   ├── #kpi-section  — 5 metric cards
  │   ├── #sales        — monthly revenue bar chart + top-5 products HTML list
  │   ├── #customers    — city horizontal bar chart, gender donut, age histogram
  │   ├── #products     — category revenue horizontal bars + units vs discounts grouped bar chart
  │   ├── #operations   — payment methods donut, online vs in-store horizontal bar, return rate HTML list
  │   └── #footer       — data source attribution
  └── <script>
        ├── RAW_CUSTOMERS  (template literal — full customers.csv content)
        ├── RAW_TRANSACTIONS (template literal — full transactions.csv content)
        ├── parseCSV()     — splits by newline + comma, trims whitespace from all values
        ├── computeAggregates() — builds all data structures
        └── initCharts()   — creates all Chart.js instances
```

---

## Data Processing

### CSV Parsing
- Dates are stored as `DD-MM-YYYY` (e.g. `25-03-2021`). Convert to a sortable form by splitting on `-` and reversing: `parts[2]+'-'+parts[1]+'-'+parts[0]` → `YYYY-MM-DD`.
- All string values must be `.trim()`-ed before use. `customers.csv` has a whitespace variant of "Jaipur" in some rows — trimming normalises this to exactly 10 cities.
- The CSVs do not contain quoted fields with embedded commas; a plain `split(',')` is safe. Backtick characters do not appear in the data; template-literal embedding requires no escaping.
- Combined embedded size is approximately 400–600 KB — within Vercel's static file limits.

### Revenue Formula
Each transaction row: `revenue = (Price × Units) - Discounts`
- `Price` is the per-unit price; `Units` is the quantity; `Discounts` is a **total discount for the transaction** (not per-unit).
- This formula is used consistently everywhere: KPI total, monthly aggregation, category totals, product totals.

### Aggregates to compute
| Variable | How |
|---|---|
| `totalRevenue` | Sum of `revenue` across all rows |
| `totalTransactions` | Row count of transactions.csv |
| `avgOrderValue` | `totalRevenue / totalTransactions` |
| `returnRate` | `rows where Returned==="TRUE"` / total rows |
| `totalCustomers` | Row count of customers.csv |
| `monthlyRevenue` | Group by `YYYY-MM`, sum revenue, sort ascending |
| `revenueByCategory` | Group by `Product_Category`, sum revenue |
| `unitsByCategory` | Group by `Product_Category`, sum Units |
| `discountsByCategory` | Group by `Product_Category`, sum Discounts |
| `topProducts` | Group by `Product_Name`, sum revenue, sort desc, take top 5 |
| `customersByCity` | Group customers by `Location` (trimmed), count per city |
| `genderCounts` | Group customers by `Gender`, count |
| `ageBuckets` | Group customers by age into: 18-24, 25-34, 35-44, 45-54, 55-64, 65+ |
| `paymentCounts` | Group transactions by `Mode_of_Payment`, count |
| `channelCounts` | Group transactions by `Purchase_Channel`, count (Online / In-store) |
| `returnsByCategory` | Group by `Product_Category`, compute return rate per category |

---

## Sections & Components

### Header
- Gradient banner (indigo `#4f46e5` → purple `#7c3aed`)
- Title: "📊 Retail Analytics Dashboard"
- Subtitle: "Mar 2021 – Mar 2023 · 1,000 Customers · 10 Indian Cities"

### Section 1 — Key Metrics (5 KPI Cards)
Each card: white bg, colored top border (3px), large number, label, trend note.

| Metric | Border Color | Computed from |
|---|---|---|
| Total Revenue | Purple `#8b5cf6` | `SUM((Price × Units) - Discounts)`, formatted as ₹X.XM |
| Total Transactions | Cyan `#06b6d4` | `COUNT(Transaction_ID)` |
| Avg Order Value | Amber `#f59e0b` | `totalRevenue / totalTransactions`, formatted as ₹XXX |
| Return Rate | Red `#ef4444` | `COUNT(Returned=TRUE) / totalTransactions`, as % |
| Total Customers | Green `#10b981` | `COUNT` rows in customers.csv |

### Section 2 — Sales Trends
- **Monthly Revenue Bar Chart** (Chart.js Bar): x-axis = 25 months (Mar 2021–Mar 2023), y-axis = revenue in ₹. Bar color: purple gradient (light to dark left-to-right). Show all 25 months with x-axis tick rotation for readability.
- **Top 5 Products by Revenue** — plain HTML ranked list (not a Chart.js canvas). Each item: rank number, product name, revenue amount with a colored dot badge (using category color).

### Section 3 — Customer Insights (3-column grid)
- **Customers by City** (Chart.js horizontal Bar): 10 cities, each bar a different color from the palette.
- **Gender Breakdown** (Chart.js Doughnut): Female / Male / Other, colors: purple / cyan / green.
- **Age Distribution** (Chart.js Bar): 6 age buckets, blue gradient from light (#bfdbfe) to dark (#1d4ed8).

### Section 4 — Product Categories (2-column grid)
- **Revenue by Category** — plain HTML horizontal progress bars (not Chart.js). Each category: label, colored fill bar (proportional to max category revenue), revenue amount. Colors: Electronics=purple, Fashion=cyan, Automotive=amber, Home=green, Toys=red, Books=indigo.
- **Units Sold vs Total Discounts by Category** (Chart.js grouped Bar): each category has two bars — Units (solid color) and Discounts (lighter shade of same color).

### Section 5 — Operations & Payments (3-column grid)
- **Payment Methods** (Chart.js Doughnut): UPI / Credit Card / Debit Card / Cash / Net Banking — 5 colors from palette.
- **Online vs In-Store** — plain HTML, two stacked horizontal bars showing overall split (single row, two segments: Online=cyan gradient, In-store=green gradient). Shows percentage labels inside each segment.
- **Return Rate by Category** — plain HTML ranked list. Each row: category name + return rate %. Color coding: green if rate < 20%, amber if 20–35%, red if > 35%.

### Footer
- "Data: customers.csv + transactions.csv · Charts: Chart.js · Deployed on Vercel"

---

## Color Palette

| Role | Color |
|---|---|
| Revenue / primary | `#8b5cf6` purple |
| Transactions / info | `#06b6d4` cyan |
| Avg order | `#f59e0b` amber |
| Returns / alert | `#ef4444` red |
| Customers / success | `#10b981` green |
| Indigo accent | `#4f46e5` |
| Page background | `#f1f5f9` |
| Card background | `#ffffff` |
| Card shadow | `0 1px 4px rgba(0,0,0,0.07)` |

---

## Deployment

1. Add `.superpowers/` to `.gitignore` (create `.gitignore` if it doesn't exist; `customers.csv` and `transactions.csv` should also be listed in `.gitignore` since their data will be embedded inline — or commit them if preferred for reference)
2. Replace `index.html` with the new dashboard file
3. Commit all changes to `main` branch
4. Push to GitHub remote — Vercel project `prj_HDSzdN3tjWFnt3Mxk28eFU510jNO` is already linked and will auto-deploy on push

---

## Out of Scope

- Filters / date range picker
- CSV file upload at runtime
- Mobile responsive breakpoints (desktop-first, basic responsiveness only)
- Individual customer drill-down pages
