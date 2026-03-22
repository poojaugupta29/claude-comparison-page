# Retail Analytics Dashboard — Design Spec
**Date:** 2026-03-22
**Status:** Approved

---

## Overview

A single-page HTML dashboard that visualises retail customer and transaction data from two CSV files (`customers.csv`, `transactions.csv`). The dashboard is deployed as a static site on Vercel and committed to GitHub.

**Data sources:**
- `customers.csv` — 1,000 customers: Customer_ID, Customer_Name, Customer_Email, Customer_Number, Age, Gender, Location (10 Indian cities)
- `transactions.csv` — ~12,000+ transactions: Transaction_ID, Date_of_Purchase, Customer_ID, Product_Category, Product_Name, Units, Price, Discounts, Returned, Mode_of_Payment, Purchase_Channel

---

## Design Decisions

- **Theme:** Rainbow Light — white cards with colorful top borders and glows, white/light-grey background
- **Layout:** Single-page scrollable (Option A) — one `index.html`, no routing
- **Charts:** Chart.js (CDN) — interactive, canvas-based, no build step required
- **Data:** Pre-processed and embedded as inline JS constants in the HTML (parsed from CSVs at build time, not at runtime) — keeps the page fully static and fast on Vercel
- **No backend, no framework, no build tooling** — pure HTML + CSS + JS

---

## Architecture

```
index.html
  ├── <head>   — Google Fonts (Inter), Chart.js CDN, inline <style>
  ├── <body>
  │   ├── #header       — gradient banner, title, date range subtitle
  │   ├── #kpi-section  — 5 metric cards
  │   ├── #sales        — monthly revenue chart + top products table
  │   ├── #customers    — city bar chart, gender donut, age histogram
  │   ├── #products     — category revenue bar + units vs discounts grouped bar
  │   ├── #operations   — payment donut, online vs in-store bar, returns by category
  │   └── #footer       — data source attribution
  └── <script>  — inline JS: data constants + Chart.js initialisation
```

---

## Sections & Components

### Header
- Gradient banner (indigo → purple)
- Title: "📊 Retail Analytics Dashboard"
- Subtitle: date range + customer count + city count

### Section 1 — Key Metrics (5 KPI Cards)
Each card: white bg, colored top border, large number, label, trend note.

| Metric | Color | Value computed from |
|---|---|---|
| Total Revenue | Purple `#8b5cf6` | `SUM(Price × Units - Discounts)` |
| Total Transactions | Cyan `#06b6d4` | `COUNT(Transaction_ID)` |
| Avg Order Value | Amber `#f59e0b` | Revenue / Transactions |
| Return Rate | Red `#ef4444` | `COUNT(Returned=TRUE) / COUNT(*)` |
| Total Customers | Green `#10b981` | `COUNT(Customer_ID)` in customers.csv |

### Section 2 — Sales Trends
- **Monthly Revenue Bar Chart** — group transactions by month, sum revenue per month (Chart.js Bar, purple gradient palette)
- **Top 5 Products by Revenue** — ranked list with colored badges

### Section 3 — Customer Insights (3-column grid)
- **Customers by City** — horizontal bar chart, one bar per city (10 cities), multi-color
- **Gender Breakdown** — donut chart (Female / Male / Other)
- **Age Distribution** — histogram (buckets: 18-24, 25-34, 35-44, 45-54, 55-64, 65+), blue gradient bars

### Section 4 — Product Categories (2-column grid)
- **Revenue by Category** — horizontal progress bars (Electronics, Fashion, Automotive, Home, Toys, Books), each a different color
- **Units Sold vs Total Discounts by Category** — grouped bar chart, dark + light shade pairs per category

### Section 5 — Operations & Payments (3-column grid)
- **Payment Methods** — donut chart (UPI, Credit Card, Debit Card, Cash, Net Banking)
- **Online vs In-Store** — horizontal stacked bar, two gradient fills
- **Return Rate by Category** — ranked list with color-coded percentages (red/amber/green threshold)

### Footer
- Attribution line: data sources, Chart.js, Vercel

---

## Color Palette

| Role | Color |
|---|---|
| Revenue / primary | `#8b5cf6` purple |
| Transactions / info | `#06b6d4` cyan |
| Avg order | `#f59e0b` amber |
| Returns / alert | `#ef4444` red |
| Customers / success | `#10b981` green |
| Page background | `#f1f5f9` |
| Card background | `#ffffff` |
| Section header accent | matches section color |

---

## Data Processing

All data processing happens in a single inline `<script>` block:

1. Parse both CSV strings (embedded as JS template literals)
2. Build lookup maps: `customerMap` (id → row), join on `Customer_ID`
3. Compute aggregates: monthly revenue, per-category totals, city counts, gender counts, age buckets, payment method counts, return flags
4. Pass computed arrays directly into `new Chart(ctx, config)` calls

No external fetch, no server, no build step.

---

## Deployment

1. `index.html` is the only output file (replaces the existing Claude comparison page)
2. Commit to `main` branch on GitHub (existing remote)
3. Vercel project (`prj_HDSzdN3tjWFnt3Mxk28eFU510jNO`) is already linked — push to GitHub auto-triggers Vercel deploy
4. Add `.superpowers/` to `.gitignore` before committing

---

## Out of Scope

- Filters / date range picker (not requested)
- CSV file upload at runtime (static only)
- Mobile responsive breakpoints (desktop-first, basic responsiveness only)
- Individual customer drill-down pages
