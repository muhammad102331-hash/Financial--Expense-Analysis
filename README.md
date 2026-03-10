# 📊 Financial Expense Analysis — 2023

> A complete end-to-end financial data analysis project covering expense tracking, profitability insights, department performance, and a Power BI dashboard model.

---

## 📁 Project Structure

```
Financial Expense Analysis/
├── README.md
├── data/
│   └── raw/
│       └── financialexpense.csv
├── notebooks/
│   └── fancial_expense.ipynb
├── powerbi/
│   └── fanexpense.pbix
└── reports/
    ├── figures/
    │   ├── business_insights_report.png
    │   ├── ytd_trend_chart.png
    │   └── scorecard_table.png
    └── screenshots/
        └── Screenshot .png
```

---

## � Dashboard Screenshots

### Power BI Dashboard
![Power BI Dashboard](reports/screenshots/Screenshot%20.png)

### Business Insights Report
![Business Insights Report](reports/figures/business_insights_report.png)

### YTD Performance Chart
![YTD Trend Chart](reports/figures/ytd_trend_chart.png)

### Department Scorecard
![Scorecard Table](reports/figures/scorecard_table.png)

---

## �📂 Dataset Overview

| Field | Description |
|-------|-------------|
| `Date` | Transaction date (2023) |
| `Department` | One of 6 departments |
| `Category` | One of 18 spend categories |
| `ExpenseAmount` | Amount spent ($) |
| `Revenue` | Revenue generated ($) |

- **Rows:** 3,000 transactions
- **Missing values:** None
- **Duplicate rows:** None
- **Period:** Full year 2023

---

## 💰 Key Financial KPIs

| Metric | Value |
|--------|-------|
| Total Revenue | **$11.90 Million** |
| Total Expense | **$3.66 Million** |
| Total Profit | **$8.23 Million** |
| Profit Margin | **69.2%** |
| Expense Ratio | **30.8%** (31 cents spent per $1 earned) |

> The company retains **69 cents of profit for every $1 earned** — a very healthy financial position.

---

## 🏢 Department Performance

| Department | Total Profit | Expense Rate | Status |
|-----------|-------------|--------------|--------|
| Operations | $3.10M | 23¢ per $1 | 🟢 Excellent |
| Sales | $2.30M | 21¢ per $1 | 🟢 Excellent |
| Marketing | $1.30M | ~30¢ per $1 | 🟢 Good |
| IT | $1.10M | ~35¢ per $1 | 🟡 Moderate |
| Finance | $0.40M | 58¢ per $1 | 🟠 Watch |
| HR | $0.07M | 86¢ per $1 | 🔴 Critical |

### Key Observations
- **Operations & Sales** are the top performers — lowest expense rates, highest profits
- **HR** is a critical concern — spending 86 cents for every $1 earned with only $65K net profit
- **Finance** has a high expense rate (58%) that needs monitoring

---

## 📦 Top Expense Categories

| Rank | Category | Total Expense | Total Profit | Verdict |
|------|----------|--------------|-------------|---------|
| 1 | Logistics | $312,000 | $1.10M | ✅ High cost, high return |
| 2 | Maintenance | $292,000 | $1.05M | ✅ Justified spend |
| 3 | Supplies | $273,000 | $0.95M | ✅ Good returns |
| — | Training | $112,000 | $23K | ⚠️ Low ROI — monitor |
| — | Recruitment | $121,000 | $24K | ⚠️ Low ROI — monitor |
| — | Employee Welfare | $99,000 | $18K | ⚠️ Low ROI — monitor |

---

## 📅 Monthly & Quarterly Trends

- **January & February** — highest activity months (budget deployment, year-start projects)
- **March–October** — stable monthly rhythm with consistent profitability
- **November & December** — slight uptick, likely end-of-year sales push
- **All 12 months were profitable** — no loss-making months recorded

### YTD Cumulative Growth (End of Year)
| Metric | Final YTD Value |
|--------|----------------|
| Revenue YTD | $11.90M |
| Expense YTD | $3.66M |
| Profit YTD | $8.23M |

---

## 🔍 Data Quality & Outliers

| Check | Result |
|-------|--------|
| Missing values | ✅ None |
| Duplicate rows | ✅ None |
| Expense outliers (IQR) | ⚠️ 14 flagged — recommend audit |
| Revenue outliers (IQR) | ⚠️ 40 flagged — verify for data entry errors |

---

## 💡 Top 5 Business Recommendations

1. **🚨 Investigate HR spending urgently**
   HR's 86% expense ratio is unsustainable. Review recruitment agency fees, welfare programs, and training vendor contracts.

2. **🌟 Invest more in Operations & Sales**
   Both departments deliver the best returns (21–23¢ per $1 earned). Increased budget here will grow profits fastest.

3. **🔎 Audit the 14 high-expense outliers**
   A handful of transactions sit well above the normal range. A quick review could uncover wasteful or erroneous spending.

4. **📦 Keep investing in Logistics & Maintenance**
   Despite being the two most expensive categories, they generate the most profit. These are the company's revenue engines.

5. **📚 Measure Training ROI**
   $112K in training spend returned only $23K in associated profit. Introduce training effectiveness metrics to justify or restructure this investment.

---

## 🛠️ Power BI Model — MESURES Table

A calculated table named **`MESURES`** was built with **22 DAX measures** organized into 4 folders:

### 📊 Core KPIs
| Measure | Description |
|---------|-------------|
| Total Revenue | Sum of all revenue |
| Total Expense | Sum of all expenses |
| Total Profit | Revenue minus Expense |
| Transaction Count | Count of all rows |

### 📈 Profitability
| Measure | Description |
|---------|-------------|
| Profit Margin % | Net profit as % of revenue |
| Expense Ratio % | Expense as % of revenue |
| Avg Profit per Transaction | Total Profit ÷ Transaction Count |
| Avg Revenue per Transaction | Total Revenue ÷ Transaction Count |
| Avg Expense per Transaction | Total Expense ÷ Transaction Count |

### 📅 Time Intelligence
| Measure | Description |
|---------|-------------|
| Revenue MTD | Month-to-date revenue |
| Revenue QTD | Quarter-to-date revenue |
| Revenue YTD | Year-to-date revenue |
| Expense YTD | Year-to-date expense |
| Profit YTD | Year-to-date profit |
| Revenue MoM Change | Month-over-month revenue change ($) |
| Revenue MoM Change % | Month-over-month revenue change (%) |

### 🚨 Risk & Efficiency
| Measure | Description |
|---------|-------------|
| High Expense Transactions | Count where ExpenseRatio > threshold |
| Cost Efficiency Score | Efficiency rating (0–100) |
| Expense Ratio Status | Text label: Healthy / Watch / Critical |
| Expense to Revenue Ratio | Decimal ratio (0–1) for gauges |
| Avg Row-Level Expense Ratio % | Row-level average expense ratio |
| Row BG Color | Hex color for conditional table formatting |

### Row Color Logic (`[Row BG Color]`)
| Condition | Color | Status |
|-----------|-------|--------|
| ExpenseRatio > 70% | `#FFD5D5` (red tint) | 🔴 Critical |
| ExpenseRatio > 40% | `#FFF3CD` (yellow tint) | 🟡 Watch |
| ExpenseRatio ≤ 40% | `#D5F5E3` (green tint) | 🟢 Healthy |

---

## 📊 Power BI Dashboard Visuals

### 1. YTD Trend Line Chart
- **Visual:** Line Chart
- **X-axis:** `Date` (Month level)
- **Values:** `[Revenue YTD]`, `[Expense YTD]`, `[Profit YTD]`
- **Colors:** Green / Red / Blue
- Add a **Date Slicer** to make it interactive

### 2. Department Donut Charts
- Three donut charts: Expense by Dept / Revenue by Dept / Profit by Dept
- Use `[Total Expense]`, `[Total Revenue]`, `[Profit Margin %]` as values
- Legend = `Department`

### 3. Row-Shaded Scorecard Table
- **Visual:** Table (not Matrix)
- Columns: Department, Total Revenue, Total Expense, Total Profit, Profit Margin %, Expense Ratio Status
- Background color = `[Row BG Color]` applied via **Field Value** conditional formatting on each column

### 4. KPI Cards (4 tiles)
- Total Revenue | Total Expense | Total Profit | Profit Margin %

---

## 🧰 Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Data processing & visualization |
| pandas | Data manipulation |
| matplotlib / seaborn | Charts and plots |
| Jupyter Notebook | Interactive analysis environment |
| Power BI Desktop | Business intelligence dashboard |
| DAX | Calculated measures and KPIs |

---

## 🚀 How to Run

```bash
# 1. Clone or open the project folder
cd "e:\Project\Financial  Expense Analysis"

# 2. Open the analysis notebook
jupyter notebook notebooks/fancial_expense.ipynb

# 3. Run all cells  (Kernel → Restart & Run All)
#    Output charts will be saved to reports/figures/

# 4. Open the Power BI dashboard
#    powerbi/fanexpense.pbix  →  All 22 DAX measures ready in MESURES table
```

---

*Analysis Period: 2023 | Transactions: 3,000 | Departments: 6 | Categories: 18*
