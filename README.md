# E-Commerce Sales Data Analysis

An end-to-end descriptive data analytics and customer-segmentation project using **Python, Pandas, NumPy, Matplotlib, Seaborn, and SQLite (SQL)** to analyze historical e-commerce transactions, evaluate merchandise product performance, identify geographical and seasonal revenue patterns, and segment customers using RFM analysis.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/abhijit075/ecommerce-sales-analysis/blob/main/notebooks/ecommerce_analysis.ipynb)

---

## Project Overview

This project examines one year of transactional records (`2010-12-01` to `2011-12-09`) from a UK-based online retailer. All core metrics are calculated on a **Gross Sales Revenue** basis after removing duplicates, cancellation invoices (`C`-prefixed), non-positive quantities and unit prices, missing descriptions, and two immediately cancelled bulk orders (`541431` and `581483`).

---

## Objectives

- Clean and validate raw retail transactions while transparently reconciling raw net revenue against cleaned Gross Sales Revenue.
- Analyze monthly revenue trends, geographic concentration, and hourly revenue patterns.
- Measure true physical **merchandise** product performance by excluding non-merchandise codes (postage, fees, adjustments, gift vouchers) consistently in both Pandas and SQL.
- Quantify repeat-purchase behavior and segment identified customers using interpretable, rule-based **RFM (Recency, Frequency, Monetary)** scoring.
- Validate all Pandas aggregations against SQLite SQL queries and present key findings in an executive sales dashboard.

---

## Dataset Source

- **Dataset:** Online Retail
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Period:** 1 December 2010 – 9 December 2011 *(December 2011 is incomplete)*
- **Raw Dimensions:** 541,909 rows × 8 columns
- **Cleaned Dimensions:** 524,876 rows × 9 base columns (`data/cleaned_sales.csv`)
- **Citation:** Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33.

---

## Technologies Used

- **Python 3**
- **Pandas & NumPy** — data cleaning, aggregation, RFM scoring, numerical validation
- **Matplotlib & Seaborn** — exploratory visualizations and 4-panel executive dashboard
- **SQLite (`sqlite3`) & SQL** — relational queries and Pandas-vs-SQL reconciliation
- **Jupyter Notebook / Google Colab**

---

## Dataset Description

Each row represents a single invoice line item:

| Column | Description |
|---|---|
| `InvoiceNo` | 6-digit invoice number; `C`-prefixed invoices represent cancellations |
| `StockCode` | Item code; some non-numeric codes represent fees, postage, adjustments, or vouchers |
| `Description` | Product or service line description |
| `Quantity` | Units per line item (negative values indicate returns/cancellations) |
| `InvoiceDate` | Transaction timestamp |
| `UnitPrice` | Unit price in GBP (`£`) |
| `CustomerID` | 5-digit customer identifier (missing for 132,186 cleaned sales lines) |
| `Country` | Customer country |

---

## Data Cleaning Methodology

1. **Duplicate Removal:** Removed 5,268 exact duplicate rows (`541,909` -> `536,641`).
2. **Invalid & Cancellation Filtering:** Excluded `C`-prefixed cancellation lines, `Quantity <= 0`, `UnitPrice <= 0`, and missing `Description` values (`536,641` -> `524,878`).
3. **Exceptional Bulk Orders (`541431` & `581483`):** Excluded positive bulk invoices `541431` (`£77,183.60`) and `581483` (`£168,469.60`) because they were immediately offset by cancellation invoices `C541433` and `C581484` (`524,878` -> `524,876`).
4. **Revenue Column:** Created `Revenue = Quantity × UnitPrice`.
5. **CustomerID Handling:** Retained rows with missing `CustomerID` (`132,186` rows) in `df_clean` for total sales, country, and product analyses; excluded them only in customer-level and RFM analyses (`392,690` rows across `4,337` customers).
6. **Non-Merchandise Filtering (`df_products` only):** For product rankings only, excluded `POST`, `DOT`, `M`, `m`, `AMAZONFEE`, `BANK CHARGES`, `CRUK`, `B`, `C2`, `D`, `S`, and `gift_*` vouchers (`522,538` merchandise rows), while retaining `PADS` and `DCGS*` merchandise items.

---

## Dashboard Preview

![Sales Dashboard](visualizations/ecommerce_dashboard.png)

---

## KPI Results

| KPI | Value | Definition |
|---|---:|---|
| **Gross Sales Revenue** | **£10,396,457.60** | Sum of `Revenue` across `524,876` valid positive sales lines |
| **Total Orders** | **19,958** | Distinct non-cancelled invoices |
| **Total Units Across Valid Sales Lines** | **5,417,210** | Sum of `Quantity` across `df_clean` |
| **Unique Customers** | **4,337** | Distinct non-null `CustomerID`s |
| **Average Order Value (AOV)** | **£520.92** | `Gross Sales Revenue / Total Orders` |
| **UK Revenue Share** | **84.22%** | `£8,756,090.89 / £10,396,457.60 × 100` |

---

## Exploratory Data Analysis

- **Monthly Revenue Trend:** Revenue grows steadily from Q3 into Q4 2011 and peaks in **November 2011 (`£1,503,866.78`)**. December 2011 (`£469,320.73`) reflects only 1–9 December 2011.
- **Country Distribution:** The **United Kingdom** generates **`£8,756,090.89` (`84.22%`)** of Gross Sales Revenue, followed by the Netherlands (`£285,446.34`), EIRE (`£283,140.52`), Germany (`£228,678.40`), and France (`£209,625.37`).
- **Hourly Revenue Pattern:** The **Highest Revenue Hour** is **`12:00` (`£1,439,324.66`)** (measured by gross sales revenue, not transaction volume).

---

## Product Performance Analysis

Grouping by both `StockCode` and `Description` on merchandise-only transactions (`df_products`):

| Rank | StockCode | Description | Gross Sales Revenue |
|---:|---|---|---:|
| 1 | `22423` | `REGENCY CAKESTAND 3 TIER` | £174,156.54 |
| 2 | `85123A` | `WHITE HANGING HEART T-LIGHT HOLDER` | £104,284.24 |
| 3 | `47566` | `PARTY BUNTING` | £99,445.23 |
| 4 | `85099B` | `JUMBO BAG RED RETROSPOT` | £94,159.81 |
| 5 | `23084` | `RABBIT NIGHT LIGHT` | £66,870.03 |

*(See the notebook for the full Top 10 merchandise ranking.)*

---

## Customer Analytics

Across **4,337** identified customers (`392,690` transaction lines, **`£8,641,555.69`** total revenue):

| Metric | Value |
|---|---:|
| **Repeat Customers (>1 distinct invoice)** | **2,844** |
| **One-Time Customers (1 distinct invoice)** | **1,493** |
| **Total Identified Customers** | **4,337** |
| **Repeat Purchase Rate** | **65.58%** |

---

## RFM Scoring Methodology

- **Snapshot Reference Date:** `2011-12-10 12:50:00` (`max(InvoiceDate) + 1 day`)
- **Recency (`R_Score`, 1–5):** Days since last purchase, scored via quintiles (`5` = most recent).
- **Frequency (`F_Score`, 1–5):** Distinct invoice count using fixed thresholds: `1` -> 1, `2` -> 2, `3` -> 3, `4–5` -> 4, `6+` -> 5.
- **Monetary (`M_Score`, 1–5):** Total gross spend, scored via quintiles (`5` = highest spend).
- **RFM Score:** Concatenated 3-digit score (`R_Score + F_Score + M_Score`).

### Segment Results (First-Match Priority Order)

| Segment | Rule | Customers | Customer % | Revenue | Revenue % |
|---|---|---:|---:|---:|---:|
| **Champions** | `R >= 4, F >= 4, M >= 4` | 906 | 20.89% | £5,662,448.74 | 65.53% |
| **Loyal Customers** | `R >= 3, F >= 4` | 385 | 8.88% | £833,949.17 | 9.65% |
| **Potential Loyalists** | `R >= 4, F >= 2` | 479 | 11.04% | £410,744.43 | 4.75% |
| **At Risk** | `R <= 2, F >= 3` | 396 | 9.13% | £663,701.70 | 7.68% |
| **Others** | Remaining customers | 2,171 | 50.06% | £1,070,711.65 | 12.39% |
| **Total** | | **4,337** | **100.00%** | **£8,641,555.69** | **100.00%** |

> **Note:** RFM revenue (`£8,641,555.69`, `83.12%` of Gross Sales Revenue) excludes `132,186` unidentified transactions (`£1,754,901.91`). `Others` is a residual catch-all category rather than a single behavioral segment.

---

## SQL Analysis

All `524,876` rows of `df_clean` are stored in `database/ecommerce.db` (table `sales`). SQLite queries reproduce:
- Total Gross Sales Revenue (`£10,396,457.60`), Total Orders (`19,958`), and Average Order Value (`£520.92`)
- Monthly revenue trend and Top 10 countries
- Top 10 merchandise products using identical `StockCode` exclusions and `(StockCode, Description)` grouping (`np.isclose` match with Pandas = `True`)
- High-frequency repeat customers (`> 5` orders) and Top 10 customers overall

---

## Key Business Insights

1. **Concentrated High-Value Base:** **Champions** (`20.89%` of identified customers) drive **`65.53%` (`£5,662,448.74`)** of identified-customer revenue.
2. **Strong Retention Among Identified Accounts:** **`65.58%`** of identified customers are repeat buyers (`2,844` vs. `1,493` one-time buyers).
3. **Heavy UK Concentration:** The UK accounts for **`84.22%`** of Gross Sales Revenue (`£8,756,090.89`), with Netherlands (`£285,446.34`) and EIRE (`£283,140.52`) leading non-UK markets.
4. **Q4 Revenue Surge:** November 2011 (`£1,503,866.78`) is the highest-revenue month, and **`12:00`** (`£1,439,324.66`) is the highest-revenue hour.
5. **Re-Engagement Opportunity:** **`396` At Risk** customers (`£663,701.70` historical spend) have ordered 3+ times previously (`F >= 3`) but have not purchased recently (`R <= 2`).

For the full narrative report, see [reports/business_insights.md](reports/business_insights.md).

---

## How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/abhijit075/ecommerce-sales-analysis.git
   cd ecommerce-sales-analysis
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch and run the notebook (if `Online Retail.xlsx` is not placed in the project root or `data/`, the notebook downloads it automatically from UCI):
   ```bash
   jupyter notebook notebooks/ecommerce_analysis.ipynb
   ```

---

## Project Folder Structure

```text
ecommerce-sales-analysis/
├── data/
│   └── cleaned_sales.csv
├── database/
│   └── ecommerce.db
├── notebooks/
│   └── ecommerce_analysis.ipynb
├── reports/
│   └── business_insights.md
├── visualizations/
│   └── ecommerce_dashboard.png
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Limitations

- **Historical Period:** Contains 2010–2011 transactions from a single UK-based online retailer and may not reflect current e-commerce conditions.
- **Incomplete December 2011:** Dataset ends on 9 December 2011, so December 2011 totals cannot be compared directly to full calendar months.
- **Missing Customer IDs:** `132,186` cleaned sales lines lack a `CustomerID` and are excluded from customer-level and RFM calculations.
- **Descriptive Segmentation Only:** RFM uses rule-based descriptive scoring, not a predictive machine-learning model.
- **Merchandise-Only Product Rankings:** Product rankings exclude non-merchandise codes (`POST`, `DOT`, `M`, `m`, `AMAZONFEE`, `BANK CHARGES`, `CRUK`, `B`, `C2`, `D`, `S`, and `gift_*`).
- **Gross vs. Net Revenue Basis:** Reported revenue sums valid positive sales lines (`£10,396,457.60`) rather than netting off all returns/cancellations (`£9,747,747.93` raw net revenue).

---

## Author

**Abhijit Rajendra Thombare**  
B.Tech Computer Science Engineering  
GitHub: https://github.com/abhijit075
