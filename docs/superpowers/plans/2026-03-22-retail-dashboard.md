# Retail Analytics Dashboard Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-page HTML retail analytics dashboard that embeds and visualises data from `customers.csv` and `transactions.csv`, then deploy it to GitHub + Vercel.

**Architecture:** One `index.html` file replaces the existing page. Both CSV files are embedded as JS template literals inside a `<script>` block. Five JS functions (`parseCSV`, `computeAggregates`, `initSalesCharts`, `initCustomerCharts`, `initProductCharts`, `initOperationsSection`) process the data and render 6 Chart.js charts plus several plain-HTML visualisations. No build step, no server, no dependencies beyond Chart.js CDN.

**Tech Stack:** HTML5, CSS3 (inline), vanilla JS (ES6), Chart.js 4.x (CDN), Google Fonts (Inter)

**Spec:** `docs/superpowers/specs/2026-03-22-retail-dashboard-design.md`

---

## Chunk 1: Project Setup, Data Embedding, HTML Skeleton, Data Processing, KPI Cards

### Task 1: Update .gitignore

**Files:**
- Modify: `.gitignore`

- [ ] **Step 1: Read current .gitignore**

Run: `cat .gitignore` (or Read tool). Note current contents.

- [ ] **Step 2: Add .superpowers/ entry**

Ensure `.gitignore` contains at minimum:
```
.vercel
.superpowers/
```
Keep any existing entries. `customers.csv` and `transactions.csv` stay committed (they're source data referenced in the spec).

- [ ] **Step 3: Commit**
```bash
git add .gitignore
git commit -m "chore: add .superpowers/ to .gitignore"
```

---

### Task 2: Read and Verify CSV Data

**Files:** (read-only — no modifications)
- Read: `customers.csv` (first 5 rows + header to confirm columns)
- Read: `transactions.csv` (first 5 rows + header to confirm columns)

- [ ] **Step 1: Confirm customers.csv columns**

Read first 2 lines. Expected header:
```
Customer_ID,Customer_Name,Customer_Email,Customer_Number,Age,Gender,Location
```
Note: Location values must be trimmed (whitespace variant of "Jaipur" exists).

- [ ] **Step 2: Confirm transactions.csv columns**

Read first 2 lines. Expected header:
```
Transaction_ID,Date_of_Purchase,Customer_ID,Product_Category,Product_Name,Units,Price,Discounts,Returned,Mode_of_Payment,Purchase_Channel
```
Note: Dates are `DD-MM-YYYY`. `Returned` values are `TRUE` or `FALSE` strings.

- [ ] **Step 3: Spot-check revenue formula**

Pick row 1 of transactions.csv: `Motor Oil, Units=4, Price=270.65, Discounts=111.42`
Expected revenue: `(270.65 × 4) - 111.42 = 971.18`
Confirm this is what the formula `(Price * Units) - Discounts` yields.

---

### Task 3: Build index.html — Skeleton and Embedded Data

**Files:**
- Modify: `index.html` (full rewrite)

This task replaces the existing Claude comparison page with the dashboard shell. The CSV data is read from files and embedded inline. Write the file in stages within this task.

- [ ] **Step 1: Write the HTML shell (no data yet)**

Write `index.html` with this structure — leave the data script block empty for now:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Retail Analytics Dashboard</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: 'Inter', sans-serif; background: #f1f5f9; color: #1e293b; }
    /* ── Header ── */
    #header { background: linear-gradient(135deg, #4f46e5, #7c3aed); padding: 24px 32px; color: white; }
    #header h1 { font-size: 22px; font-weight: 800; margin-bottom: 4px; }
    #header p  { font-size: 13px; opacity: 0.85; }
    /* ── Layout ── */
    .section { background: white; margin: 12px 16px; border-radius: 10px; padding: 20px; }
    .section-title { font-size: 11px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase;
                     border-left: 3px solid currentColor; padding-left: 8px; margin-bottom: 16px; }
    /* ── KPI Cards ── */
    #kpi-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 12px; padding: 16px; }
    .kpi-card { background: white; border-radius: 8px; padding: 16px;
                box-shadow: 0 1px 4px rgba(0,0,0,0.07); border-top: 3px solid; }
    .kpi-value { font-size: 22px; font-weight: 800; margin-bottom: 4px; }
    .kpi-label { font-size: 11px; color: #94a3b8; margin-bottom: 4px; }
    .kpi-trend { font-size: 11px; }
    /* ── Charts grid ── */
    .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
    .grid-2 { display: grid; grid-template-columns: 2fr 1fr; gap: 16px; }
    .grid-2-equal { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
    .chart-box { background: #f8fafc; border-radius: 8px; padding: 14px; }
    .chart-box h4 { font-size: 10px; font-weight: 600; color: #64748b; letter-spacing: 0.5px;
                    text-transform: uppercase; margin-bottom: 10px; }
    /* ── Progress bars ── */
    .prog-row { margin-bottom: 10px; }
    .prog-label { display: flex; justify-content: space-between; font-size: 12px;
                  color: #334155; margin-bottom: 3px; }
    .prog-track { background: #e2e8f0; border-radius: 3px; height: 8px; }
    .prog-fill  { height: 100%; border-radius: 3px; }
    /* ── Ranked list ── */
    .rank-list { list-style: none; }
    .rank-list li { display: flex; justify-content: space-between; align-items: center;
                    padding: 6px 0; border-bottom: 1px solid #f1f5f9; font-size: 12px; color: #334155; }
    .rank-list li:last-child { border-bottom: none; }
    .rank-badge { display: inline-block; width: 10px; height: 10px; border-radius: 50%; margin-right: 6px; }
    /* ── Channel bar ── */
    .channel-bar { display: flex; border-radius: 6px; overflow: hidden; height: 32px; margin-top: 8px; }
    .channel-seg { display: flex; align-items: center; justify-content: center;
                   font-size: 12px; font-weight: 600; color: white; }
    /* ── Footer ── */
    #footer { text-align: center; padding: 16px; font-size: 11px; color: #94a3b8; }
  </style>
</head>
<body>

  <!-- HEADER -->
  <div id="header">
    <h1>📊 Retail Analytics Dashboard</h1>
    <p>Mar 2021 – Mar 2023 &nbsp;·&nbsp; 1,000 Customers &nbsp;·&nbsp; 10 Indian Cities</p>
  </div>

  <!-- KPI CARDS -->
  <div id="kpi-grid">
    <div class="kpi-card" style="border-color:#8b5cf6">
      <div class="kpi-value" style="color:#6d28d9" id="kpi-revenue">—</div>
      <div class="kpi-label">Total Revenue</div>
      <div class="kpi-trend" style="color:#94a3b8" id="kpi-revenue-sub"></div>
    </div>
    <div class="kpi-card" style="border-color:#06b6d4">
      <div class="kpi-value" style="color:#0e7490" id="kpi-txns">—</div>
      <div class="kpi-label">Total Transactions</div>
      <div class="kpi-trend" style="color:#94a3b8">across all categories</div>
    </div>
    <div class="kpi-card" style="border-color:#f59e0b">
      <div class="kpi-value" style="color:#b45309" id="kpi-aov">—</div>
      <div class="kpi-label">Avg Order Value</div>
      <div class="kpi-trend" style="color:#94a3b8">per transaction</div>
    </div>
    <div class="kpi-card" style="border-color:#ef4444">
      <div class="kpi-value" style="color:#dc2626" id="kpi-returns">—</div>
      <div class="kpi-label">Return Rate</div>
      <div class="kpi-trend" style="color:#ef4444" id="kpi-returns-sub"></div>
    </div>
    <div class="kpi-card" style="border-color:#10b981">
      <div class="kpi-value" style="color:#065f46" id="kpi-customers">—</div>
      <div class="kpi-label">Total Customers</div>
      <div class="kpi-trend" style="color:#94a3b8">across 10 cities</div>
    </div>
  </div>

  <!-- SECTION 1: SALES TRENDS -->
  <div class="section">
    <div class="section-title" style="color:#7c3aed">📈 Sales Trends</div>
    <div class="grid-2">
      <div class="chart-box">
        <h4>Monthly Revenue</h4>
        <canvas id="chart-monthly" height="180"></canvas>
      </div>
      <div class="chart-box">
        <h4>Top 5 Products by Revenue</h4>
        <ul class="rank-list" id="top-products"></ul>
      </div>
    </div>
  </div>

  <!-- SECTION 2: CUSTOMER INSIGHTS -->
  <div class="section">
    <div class="section-title" style="color:#0e7490">👥 Customer Insights</div>
    <div class="grid-3">
      <div class="chart-box">
        <h4>Customers by City</h4>
        <canvas id="chart-city" height="200"></canvas>
      </div>
      <div class="chart-box">
        <h4>Gender Breakdown</h4>
        <canvas id="chart-gender" height="200"></canvas>
      </div>
      <div class="chart-box">
        <h4>Age Distribution</h4>
        <canvas id="chart-age" height="200"></canvas>
      </div>
    </div>
  </div>

  <!-- SECTION 3: PRODUCT CATEGORIES -->
  <div class="section">
    <div class="section-title" style="color:#b45309">🛍️ Product Categories</div>
    <div class="grid-2-equal">
      <div class="chart-box">
        <h4>Revenue by Category</h4>
        <div id="cat-bars"></div>
      </div>
      <div class="chart-box">
        <h4>Units Sold vs Total Discounts by Category</h4>
        <canvas id="chart-units-discounts" height="200"></canvas>
      </div>
    </div>
  </div>

  <!-- SECTION 4: OPERATIONS -->
  <div class="section">
    <div class="section-title" style="color:#065f46">💳 Operations &amp; Payments</div>
    <div class="grid-3">
      <div class="chart-box">
        <h4>Payment Methods</h4>
        <canvas id="chart-payments" height="200"></canvas>
      </div>
      <div class="chart-box">
        <h4>Purchase Channel</h4>
        <div id="channel-display"></div>
      </div>
      <div class="chart-box">
        <h4>Return Rate by Category</h4>
        <ul class="rank-list" id="returns-list"></ul>
      </div>
    </div>
  </div>

  <!-- FOOTER -->
  <div id="footer">Data: customers.csv + transactions.csv &nbsp;·&nbsp; Charts: Chart.js 4 &nbsp;·&nbsp; Deployed on Vercel</div>

  <script>
  // ── DATA (populated in Task 4) ──
  const RAW_CUSTOMERS = `PLACEHOLDER_CUSTOMERS`;
  const RAW_TRANSACTIONS = `PLACEHOLDER_TRANSACTIONS`;

  // ── FUNCTIONS (populated in Task 5) ──
  </script>
</body>
</html>
```

- [ ] **Step 2: Open index.html in browser — verify skeleton renders**

Open `index.html` directly in a browser (file:// URL). Check:
- Header gradient banner visible
- 5 KPI card slots visible (showing "—")
- 4 section containers visible with correct titles
- No JS console errors (Chart.js loaded from CDN — requires internet)

---

### Task 4: Embed CSV Data

**Files:**
- Modify: `index.html` (replace PLACEHOLDER strings with real CSV data)

The CSV files are read from disk and their content is inserted into the template literals. Because the files are large (~100 KB combined), this step is done programmatically using file read tools.

- [ ] **Step 1: Read full customers.csv content**

Read `customers.csv` in full. Note exact content — all rows, no truncation.

- [ ] **Step 2: Read full transactions.csv content**

Read `transactions.csv` in full. Note exact content — all rows, no truncation.

- [ ] **Step 3: Replace PLACEHOLDER_CUSTOMERS with full CSV text**

In `index.html`, replace `PLACEHOLDER_CUSTOMERS` inside the template literal with the full text of `customers.csv`. The result should look like:
```js
const RAW_CUSTOMERS = `Customer_ID,Customer_Name,...
1,Jeremy Horne MD,...
2,Sharon Coffey,...
...all 1000 rows...`;
```

- [ ] **Step 4: Replace PLACEHOLDER_TRANSACTIONS with full CSV text**

Same as above for `transactions.csv`. Result:
```js
const RAW_TRANSACTIONS = `Transaction_ID,Date_of_Purchase,...
1000,25-03-2021,...
...all ~3000 rows...`;
```

- [ ] **Step 5: Verify no backtick characters in the embedded data**

Search for any backtick (`` ` ``) characters in the CSV data. If found, escape them as `` \` `` in the template literal. (None are expected based on the data profile in the spec.)

- [ ] **Step 6: Quick browser check**

Open `index.html`. Open browser console. Run:
```js
console.log(RAW_CUSTOMERS.split('\n').length);   // expect ~1001
console.log(RAW_TRANSACTIONS.split('\n').length); // expect ~3001
```
Expected: both numbers match row count + 1 (for header).

---

### Task 5: Data Processing — parseCSV + computeAggregates

**Files:**
- Modify: `index.html` (add JS functions in the `<script>` block)

Replace the `// ── FUNCTIONS (populated in Task 5) ──` comment with the full data processing code.

- [ ] **Step 1: Write parseCSV function**

```js
function parseCSV(raw) {
  const lines = raw.trim().split('\n');
  const headers = lines[0].split(',').map(h => h.trim());
  return lines.slice(1).map(line => {
    const vals = line.split(',').map(v => v.trim());
    const obj = {};
    headers.forEach((h, i) => obj[h] = vals[i] ?? '');
    return obj;
  });
}
```

- [ ] **Step 2: Write computeAggregates function**

```js
function computeAggregates() {
  const customers = parseCSV(RAW_CUSTOMERS);
  const txns      = parseCSV(RAW_TRANSACTIONS);

  // ── Revenue helper ──
  function txnRevenue(t) {
    return (parseFloat(t.Price) * parseInt(t.Units)) - parseFloat(t.Discounts);
  }

  // ── KPIs ──
  const totalRevenue      = txns.reduce((s, t) => s + txnRevenue(t), 0);
  const totalTransactions = txns.length;
  const avgOrderValue     = totalRevenue / totalTransactions;
  const returnCount       = txns.filter(t => t.Returned === 'TRUE').length;
  const returnRate        = returnCount / totalTransactions;
  const totalCustomers    = customers.length;

  // ── Monthly revenue: group by YYYY-MM ──
  const monthMap = {};
  txns.forEach(t => {
    const parts = t.Date_of_Purchase.split('-'); // DD-MM-YYYY
    const ym = parts[2] + '-' + parts[1];        // YYYY-MM
    monthMap[ym] = (monthMap[ym] || 0) + txnRevenue(t);
  });
  const sortedMonths = Object.keys(monthMap).sort();
  const monthlyLabels  = sortedMonths.map(ym => {
    const [y, m] = ym.split('-');
    return new Date(y, m - 1).toLocaleString('en-IN', { month: 'short', year: '2-digit' });
  });
  const monthlyValues = sortedMonths.map(ym => monthMap[ym]);

  // ── Top 5 products by revenue ──
  const productMap = {};
  const productCatMap = {};
  txns.forEach(t => {
    productMap[t.Product_Name]    = (productMap[t.Product_Name] || 0) + txnRevenue(t);
    productCatMap[t.Product_Name] = t.Product_Category;
  });
  const topProducts = Object.entries(productMap)
    .sort((a, b) => b[1] - a[1])
    .slice(0, 5)
    .map(([name, rev]) => ({ name, rev, category: productCatMap[name] }));

  // ── Category aggregates ──
  const catRevMap = {}, catUnitsMap = {}, catDiscMap = {}, catRetMap = {}, catTotalMap = {};
  txns.forEach(t => {
    const c = t.Product_Category;
    catRevMap[c]   = (catRevMap[c]   || 0) + txnRevenue(t);
    catUnitsMap[c] = (catUnitsMap[c] || 0) + parseInt(t.Units);
    catDiscMap[c]  = (catDiscMap[c]  || 0) + parseFloat(t.Discounts);
    catTotalMap[c] = (catTotalMap[c] || 0) + 1;
    if (t.Returned === 'TRUE') catRetMap[c] = (catRetMap[c] || 0) + 1;
  });
  const categories = Object.keys(catRevMap).sort((a, b) => catRevMap[b] - catRevMap[a]);
  const returnsByCategory = categories.map(c => ({
    name: c, rate: (catRetMap[c] || 0) / catTotalMap[c]
  })).sort((a, b) => b.rate - a.rate);

  // ── Customer demographics ──
  const cityMap = {}, genderMap = {}, ageBuckets = {
    '18–24': 0, '25–34': 0, '35–44': 0, '45–54': 0, '55–64': 0, '65+': 0
  };
  customers.forEach(c => {
    const city = (c.Location || '').trim();
    cityMap[city]   = (cityMap[city]   || 0) + 1;
    genderMap[c.Gender] = (genderMap[c.Gender] || 0) + 1;
    const age = parseInt(c.Age);
    if      (age <= 24) ageBuckets['18–24']++;
    else if (age <= 34) ageBuckets['25–34']++;
    else if (age <= 44) ageBuckets['35–44']++;
    else if (age <= 54) ageBuckets['45–54']++;
    else if (age <= 64) ageBuckets['55–64']++;
    else                ageBuckets['65+']++;
  });
  const sortedCities = Object.entries(cityMap).sort((a, b) => b[1] - a[1]);

  // ── Payment methods ──
  const payMap = {};
  txns.forEach(t => { payMap[t.Mode_of_Payment] = (payMap[t.Mode_of_Payment] || 0) + 1; });

  // ── Purchase channel (normalize key to handle case/whitespace variants) ──
  const chanMap = {};
  txns.forEach(t => {
    const ch = (t.Purchase_Channel || '').trim();
    chanMap[ch] = (chanMap[ch] || 0) + 1;
  });

  return {
    totalRevenue, totalTransactions, avgOrderValue, returnRate, totalCustomers,
    monthlyLabels, monthlyValues, topProducts,
    categories, catRevMap, catUnitsMap, catDiscMap,
    returnsByCategory, sortedCities, genderMap, ageBuckets, payMap, chanMap
  };
}
```

- [ ] **Step 3: Verify aggregates in browser console**

Open `index.html`. In browser console run:
```js
const d = computeAggregates();
console.log('Revenue:', d.totalRevenue.toFixed(2));       // expect a large positive number
console.log('Txns:', d.totalTransactions);                // expect ~3000
console.log('Return rate:', (d.returnRate * 100).toFixed(1) + '%'); // expect ~40-60%
console.log('Customers:', d.totalCustomers);              // expect 1000
console.log('Months:', d.monthlyLabels.length);           // expect 25
console.log('Top product:', d.topProducts[0].name);       // expect a product name
console.log('Cities:', d.sortedCities.length);            // expect 10
```

All values must be non-zero and reasonable. If `totalRevenue` is NaN, check the revenue formula — `Price`, `Units`, `Discounts` columns must parse correctly.

- [ ] **Step 4: Commit working data layer**
```bash
git add index.html
git commit -m "feat: embed CSV data and implement data processing functions"
```

---

### Task 6: Populate KPI Cards

**Files:**
- Modify: `index.html` (add `populateKPIs` function + call it)

- [ ] **Step 1: Add populateKPIs function and wire it up**

Add this function inside the `<script>` block, after `computeAggregates`:

```js
function fmt(n) {
  if (n >= 1_000_000) return '₹' + (n / 1_000_000).toFixed(1) + 'M';
  if (n >= 1_000)     return '₹' + (n / 1_000).toFixed(1) + 'K';
  return '₹' + n.toFixed(0);
}

function populateKPIs(d) {
  document.getElementById('kpi-revenue').textContent    = fmt(d.totalRevenue);
  document.getElementById('kpi-revenue-sub').textContent = `avg ${fmt(d.avgOrderValue)} / order`;
  document.getElementById('kpi-txns').textContent       = d.totalTransactions.toLocaleString();
  document.getElementById('kpi-aov').textContent        = fmt(d.avgOrderValue);
  document.getElementById('kpi-returns').textContent    = (d.returnRate * 100).toFixed(1) + '%';
  document.getElementById('kpi-returns-sub').textContent = `${Math.round(d.returnRate * d.totalTransactions)} returned`;
  document.getElementById('kpi-customers').textContent  = d.totalCustomers.toLocaleString();
}
```

Then add the boot call at the bottom of the script block:
```js
window.addEventListener('DOMContentLoaded', () => {
  const d = computeAggregates();
  populateKPIs(d);
});
```

- [ ] **Step 2: Open browser — verify KPI cards**

Open `index.html`. All 5 KPI cards must show real values (no "—"). Check:
- Total Revenue shows ₹X.XM or ₹X.XK format
- Total Transactions shows a 4-digit number
- Return Rate shows a percentage
- No console errors

- [ ] **Step 3: Commit**
```bash
git add index.html
git commit -m "feat: populate KPI metric cards"
```

---

## Chunk 2: Charts, Remaining Sections, Styling, Deployment

### Task 7: Sales Trends Section — Monthly Chart + Top Products

**Files:**
- Modify: `index.html` (add chart init + list render)

- [ ] **Step 1: Add monthly revenue bar chart**

Add `initSalesCharts(d)` function:
```js
function initSalesCharts(d) {
  // Monthly revenue bar chart
  new Chart(document.getElementById('chart-monthly'), {
    type: 'bar',
    data: {
      labels: d.monthlyLabels,
      datasets: [{
        label: 'Revenue (₹)',
        data: d.monthlyValues,
        backgroundColor: d.monthlyValues.map((_, i) => {
          const t = i / (d.monthlyValues.length - 1);
          const r = Math.round(199 - t * 55);  // 199→144 (purple range)
          const g = Math.round(91  - t * 30);
          const b = Math.round(246 - t * 50);
          return `rgb(${r},${g},${b})`;
        }),
        borderRadius: 4,
        borderSkipped: false,
      }]
    },
    options: {
      responsive: true,
      plugins: { legend: { display: false } },
      scales: {
        x: { ticks: { maxRotation: 45, font: { size: 10 } }, grid: { display: false } },
        y: { ticks: { callback: v => '₹' + (v/1000).toFixed(0) + 'K', font: { size: 10 } } }
      }
    }
  });

  // Top 5 products HTML list
  const CAT_COLORS = {
    Electronics: '#8b5cf6', Fashion: '#06b6d4', Automotive: '#f59e0b',
    Home: '#10b981', Toys: '#ef4444', Books: '#4f46e5'
  };
  const ul = document.getElementById('top-products');
  d.topProducts.forEach((p, i) => {
    const li = document.createElement('li');
    li.innerHTML = `
      <span>
        <span class="rank-badge" style="background:${CAT_COLORS[p.category] || '#94a3b8'}"></span>
        ${i + 1}. ${p.name}
      </span>
      <strong style="color:#334155">${fmt(p.rev)}</strong>`;
    ul.appendChild(li);
  });
}
```

- [ ] **Step 2: Call initSalesCharts in DOMContentLoaded**

Update the boot block:
```js
window.addEventListener('DOMContentLoaded', () => {
  const d = computeAggregates();
  populateKPIs(d);
  initSalesCharts(d);
});
```

- [ ] **Step 3: Verify in browser**

Check: monthly bar chart renders with 25 bars, x-axis rotated labels legible, top-5 list shows 5 products with colored dots and ₹ amounts. No console errors.

- [ ] **Step 4: Commit**
```bash
git add index.html
git commit -m "feat: add sales trends section — monthly chart and top products"
```

---

### Task 8: Customer Insights Section

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add initCustomerCharts(d)**

```js
function initCustomerCharts(d) {
  const PALETTE = ['#8b5cf6','#06b6d4','#f59e0b','#10b981','#ef4444',
                   '#4f46e5','#ec4899','#14b8a6','#f97316','#6366f1'];

  // City horizontal bar chart
  new Chart(document.getElementById('chart-city'), {
    type: 'bar',
    data: {
      labels: d.sortedCities.map(([city]) => city),
      datasets: [{
        label: 'Customers',
        data: d.sortedCities.map(([, count]) => count),
        backgroundColor: PALETTE,
        borderRadius: 4,
      }]
    },
    options: {
      indexAxis: 'y',
      responsive: true,
      plugins: { legend: { display: false } },
      scales: {
        x: { ticks: { font: { size: 10 } } },
        y: { ticks: { font: { size: 10 } } }
      }
    }
  });

  // Gender donut
  new Chart(document.getElementById('chart-gender'), {
    type: 'doughnut',
    data: {
      labels: Object.keys(d.genderMap),
      datasets: [{
        data: Object.values(d.genderMap),
        backgroundColor: ['#8b5cf6', '#06b6d4', '#10b981'],
        borderWidth: 2, borderColor: '#fff'
      }]
    },
    options: {
      responsive: true,
      plugins: {
        legend: { position: 'bottom', labels: { font: { size: 11 } } }
      }
    }
  });

  // Age histogram
  new Chart(document.getElementById('chart-age'), {
    type: 'bar',
    data: {
      labels: Object.keys(d.ageBuckets),
      datasets: [{
        label: 'Customers',
        data: Object.values(d.ageBuckets),
        backgroundColor: ['#bfdbfe','#93c5fd','#60a5fa','#3b82f6','#2563eb','#1d4ed8'],
        borderRadius: 4,
      }]
    },
    options: {
      responsive: true,
      plugins: { legend: { display: false } },
      scales: {
        x: { ticks: { font: { size: 10 } }, grid: { display: false } },
        y: { ticks: { font: { size: 10 } } }
      }
    }
  });
}
```

- [ ] **Step 2: Add to DOMContentLoaded**
```js
initCustomerCharts(d);
```

- [ ] **Step 3: Verify in browser**

Check: 10-bar city chart (horizontal), gender donut with 3 segments + legend, age histogram with 6 bars in blue gradient. All data-driven, no hardcoded values.

- [ ] **Step 4: Commit**
```bash
git add index.html
git commit -m "feat: add customer insights section — city, gender, age charts"
```

---

### Task 9: Product Categories Section

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add initProductCharts(d)**

```js
function initProductCharts(d) {
  const CAT_COLORS = {
    Electronics: '#8b5cf6', Fashion: '#06b6d4', Automotive: '#f59e0b',
    Home: '#10b981', Toys: '#ef4444', Books: '#4f46e5'
  };
  const CAT_LIGHT = {
    Electronics: '#c4b5fd', Fashion: '#a5f3fc', Automotive: '#fde68a',
    Home: '#a7f3d0', Toys: '#fca5a5', Books: '#c7d2fe'
  };

  // Revenue progress bars (HTML)
  const maxRev = Math.max(...d.categories.map(c => d.catRevMap[c]));
  const container = document.getElementById('cat-bars');
  d.categories.forEach(cat => {
    const pct = (d.catRevMap[cat] / maxRev * 100).toFixed(1);
    const div = document.createElement('div');
    div.className = 'prog-row';
    div.innerHTML = `
      <div class="prog-label">
        <span>${cat}</span>
        <span style="color:${CAT_COLORS[cat] || '#94a3b8'};font-weight:600">${fmt(d.catRevMap[cat])}</span>
      </div>
      <div class="prog-track">
        <div class="prog-fill" style="width:${pct}%;background:${CAT_COLORS[cat] || '#94a3b8'}"></div>
      </div>`;
    container.appendChild(div);
  });

  // Units vs Discounts grouped bar chart
  new Chart(document.getElementById('chart-units-discounts'), {
    type: 'bar',
    data: {
      labels: d.categories,
      datasets: [
        {
          label: 'Units Sold',
          data: d.categories.map(c => d.catUnitsMap[c]),
          backgroundColor: d.categories.map(c => CAT_COLORS[c] || '#94a3b8'),
          borderRadius: 3,
        },
        {
          label: 'Total Discounts (₹)',
          data: d.categories.map(c => d.catDiscMap[c]),
          backgroundColor: d.categories.map(c => CAT_LIGHT[c] || '#e2e8f0'),
          borderRadius: 3,
        }
      ]
    },
    options: {
      responsive: true,
      plugins: { legend: { position: 'bottom', labels: { font: { size: 10 } } } },
      scales: {
        x: { ticks: { font: { size: 9 } }, grid: { display: false } },
        y: { ticks: { font: { size: 10 } } }
      }
    }
  });
}
```

- [ ] **Step 2: Add to DOMContentLoaded**
```js
initProductCharts(d);
```

- [ ] **Step 3: Verify in browser**

Check: 6 horizontal progress bars with correct widths, largest category = 100% width. Grouped bar chart shows solid vs light color pairs per category.

- [ ] **Step 4: Commit**
```bash
git add index.html
git commit -m "feat: add product categories section"
```

---

### Task 10: Operations & Payments Section

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add initOperationsSection(d)**

```js
function initOperationsSection(d) {
  // Payment methods donut
  const PAY_COLORS = ['#8b5cf6','#06b6d4','#f59e0b','#10b981','#ef4444'];
  new Chart(document.getElementById('chart-payments'), {
    type: 'doughnut',
    data: {
      labels: Object.keys(d.payMap),
      datasets: [{
        data: Object.values(d.payMap),
        backgroundColor: PAY_COLORS,
        borderWidth: 2, borderColor: '#fff'
      }]
    },
    options: {
      responsive: true,
      plugins: { legend: { position: 'bottom', labels: { font: { size: 10 } } } }
    }
  });

  // Online vs In-store stacked bar
  const total = Object.values(d.chanMap).reduce((s, v) => s + v, 0);
  const online   = d.chanMap['Online']   || 0;
  const instore  = d.chanMap['In-store'] || 0;
  const onlinePct  = (online  / total * 100).toFixed(1);
  const instorePct = (instore / total * 100).toFixed(1);
  document.getElementById('channel-display').innerHTML = `
    <p style="font-size:11px;color:#64748b;margin-bottom:8px;">Online vs In-store split across all transactions</p>
    <div class="channel-bar">
      <div class="channel-seg" style="width:${onlinePct}%;background:linear-gradient(90deg,#06b6d4,#8b5cf6)">
        🌐 ${onlinePct}%
      </div>
      <div class="channel-seg" style="width:${instorePct}%;background:linear-gradient(90deg,#10b981,#06b6d4)">
        🏪 ${instorePct}%
      </div>
    </div>
    <div style="display:flex;gap:16px;margin-top:8px;font-size:11px;color:#64748b;">
      <span>Online: ${online.toLocaleString()} orders</span>
      <span>In-store: ${instore.toLocaleString()} orders</span>
    </div>`;

  // Return rate by category list
  const ul = document.getElementById('returns-list');
  d.returnsByCategory.forEach(({ name, rate }) => {
    const pct = (rate * 100).toFixed(1);
    const color = rate < 0.20 ? '#10b981' : rate <= 0.35 ? '#f59e0b' : '#ef4444';
    const li = document.createElement('li');
    li.innerHTML = `<span>${name}</span><strong style="color:${color}">${pct}%</strong>`;
    ul.appendChild(li);
  });
}
```

- [ ] **Step 2: Add to DOMContentLoaded**
```js
initOperationsSection(d);
```

Final boot block should look like:
```js
window.addEventListener('DOMContentLoaded', () => {
  const d = computeAggregates();
  populateKPIs(d);
  initSalesCharts(d);
  initCustomerCharts(d);
  initProductCharts(d);
  initOperationsSection(d);
});
```

- [ ] **Step 3: Verify in browser — full dashboard check**

Open `index.html`. Verify:
- All 6 Chart.js canvases render (monthly bar, city bar, gender donut, age bar, units/discounts grouped bar, payments donut)
- Online vs In-store shows two colored segments adding to 100%
- Return rate list shows 6 categories color-coded (green/amber/red)
- No console errors
- Scroll through all 4 sections — nothing overlaps or overflows

- [ ] **Step 4: Commit**
```bash
git add index.html
git commit -m "feat: add operations and payments section — complete dashboard"
```

---

### Task 11: Final Polish and Deployment

**Files:**
- Modify: `index.html` (minor responsive fixes)
- Modify: `.gitignore`

- [ ] **Step 1: Add basic responsive CSS**

In the `<style>` block, add:
```css
@media (max-width: 900px) {
  #kpi-grid        { grid-template-columns: repeat(3, 1fr); }
  .grid-3          { grid-template-columns: 1fr; }
  .grid-2          { grid-template-columns: 1fr; }
  .grid-2-equal    { grid-template-columns: 1fr; }
}
@media (max-width: 600px) {
  #kpi-grid        { grid-template-columns: repeat(2, 1fr); }
}
```

- [ ] **Step 2: Final browser check at 900px width**

Open browser DevTools, set viewport to 900px wide. Verify:
- No horizontal scroll
- Cards reflow to single column
- Charts resize without overflow

- [ ] **Step 3: Confirm .gitignore is correct**

`.gitignore` must include:
```
.vercel
.superpowers/
```

- [ ] **Step 4: Commit everything**
```bash
git add index.html .gitignore
git commit -m "feat: add responsive breakpoints — dashboard complete"
```

- [ ] **Step 5: Push to GitHub**
```bash
git push origin main
```
Expected: push succeeds, no errors.

- [ ] **Step 6: Verify Vercel auto-deploy triggers**

After push, run:
```bash
# Using Vercel MCP or CLI:
# Check deployment status for project prj_HDSzdN3tjWFnt3Mxk28eFU510jNO
```
Or check the Vercel dashboard. Deployment should start within ~30 seconds of push.

- [ ] **Step 7: Open live Vercel URL and verify**

Once deployment completes, open the Vercel URL. Verify:
- Dashboard loads with real data (not placeholder "—" values)
- All 6 charts render
- No CORS or CSP errors (Chart.js CDN loads correctly on HTTPS)
- KPI cards show correct ₹ values

- [ ] **Step 8: Final commit with deploy note (if any last fixes)**
```bash
git add index.html .gitignore
git commit -m "chore: post-deploy verification complete"
git push origin main
```

---

## Summary

| Task | Deliverable |
|---|---|
| 1 | .gitignore updated |
| 2 | CSVs verified |
| 3 | HTML skeleton + CSS |
| 4 | CSV data embedded as JS template literals |
| 5 | parseCSV + computeAggregates functions |
| 6 | 5 KPI cards populated |
| 7 | Monthly revenue chart + top products list |
| 8 | City, gender, age charts |
| 9 | Category revenue bars + units/discounts chart |
| 10 | Payment donut, channel bar, return rate list |
| 11 | Responsive CSS + GitHub push + Vercel deploy |
