# Business Insights – E-Commerce Sales Data Analysis

## 1. Introduction

This report summarizes the verified findings from the UCI Online Retail transactional dataset (`2010-12-01` to `2011-12-09`), analyzed using Python, Pandas, NumPy, Matplotlib, Seaborn, and SQLite (SQL). All sales figures below are reported on a **Gross Sales Revenue** basis after removing duplicates, `C`-prefixed cancellations, non-positive quantities/unit prices, missing descriptions, and the two cancelled bulk orders (`541431` and `581483`).

---

## 2. Overall Sales Performance

The cleaned dataset contains **524,876** valid positive transaction lines across **9** base columns:

- **Gross Sales Revenue:** £10,396,457.60
- **Total Orders:** 19,958
- **Total Units Across Valid Sales Lines:** 5,417,210
- **Unique Identified Customers:** 4,337
- **Average Order Value (AOV):** £520.92

**Business Insight:**  
The business generated **£10.40 million** in Gross Sales Revenue across **19,958** orders (`£520.92` AOV). Because remaining customer returns/credit lines outside cancelled bulk orders `541431` and `581483` are excluded as rows rather than netted off, Gross Sales Revenue (`£10,396,457.60`) differs from raw net revenue (`£9,747,747.93`).

---

## 3. Monthly Revenue & Hourly Patterns

- **Highest Revenue Month:** November 2011 (**£1,503,866.78**)
- **Partial Final Month:** December 2011 (**£469,320.73**, covering 1–9 December 2011 only)
- **Highest Revenue Hour:** 12:00 PM (**£1,439,324.66**)

**Business Insight:**  
Monthly revenue accelerates sharply from September (`£1,056,435.19`) and October (`£1,151,263.73`) into a **November 2011** peak (`£1,503,866.78`). Intraday revenue peaks at **12:00 PM** (measured by gross sales revenue rather than transaction volume). Because December 2011 ends on 9 December, its partial total should not be compared directly with complete months.

---

## 4. Merchandise Product Performance

After excluding non-merchandise `StockCode`s (`POST`, `DOT`, `M`, `m`, `AMAZONFEE`, `BANK CHARGES`, `CRUK`, `B`, `C2`, `D`, `S`, and `gift_*` vouchers) and grouping by both `StockCode` and `Description` consistently across Pandas and SQL, the top merchandise products by revenue are:

1. `22423` – **REGENCY CAKESTAND 3 TIER**: £174,156.54
2. `85123A` – **WHITE HANGING HEART T-LIGHT HOLDER**: £104,284.24
3. `47566` – **PARTY BUNTING**: £99,445.23
4. `85099B` – **JUMBO BAG RED RETROSPOT**: £94,159.81
5. `23084` – **RABBIT NIGHT LIGHT**: £66,870.03

**Business Insight:**  
Separating non-merchandise entries from `df_clean` prevents postage and manual fee lines from obscuring real merchandise leaders. `REGENCY CAKESTAND 3 TIER` (`22423`) is the top merchandise product by revenue, though revenue rankings reflect monetary value rather than unit popularity.

---

## 5. Geographical Sales Distribution

- **Highest-Revenue Country:** United Kingdom (**£8,756,090.89**, **84.22%** of Gross Sales Revenue)
- **Top International Markets:** Netherlands (`£285,446.34`), EIRE (`£283,140.52`), Germany (`£228,678.40`), France (`£209,625.37`), and Australia (`£138,453.81`).

**Business Insight:**  
Revenue is heavily concentrated in the United Kingdom (`84.22%`), while European export markets (`Netherlands`, `EIRE`, `Germany`, `France`) represent the strongest international growth base.

---

## 6. Customer Analytics & Repeat Purchase Behaviour

Excluding `132,186` transactions with missing `CustomerID` leaves **392,690** rows across **4,337** identified customers (**£8,641,555.69**, or `83.12%` of Gross Sales Revenue):

- **Repeat Customers (>1 distinct invoice):** 2,844
- **One-Time Customers (1 distinct invoice):** 1,493
- **Repeat Purchase Rate:** **65.58%**

**Business Insight:**  
Nearly two-thirds (`65.58%`) of identified customers placed more than one order, demonstrating strong repeat engagement among tracked accounts.

---

## 7. RFM Customer Segmentation

Using quintile-based scoring for Recency and Monetary and fixed invoice-count thresholds (`1`, `2`, `3`, `4–5`, `6+`) for Frequency:

| Segment | Customers | Customer Share | Revenue | Revenue Share |
|---|---:|---:|---:|---:|
| **Champions** | 906 | 20.89% | £5,662,448.74 | 65.53% |
| **Loyal Customers** | 385 | 8.88% | £833,949.17 | 9.65% |
| **Potential Loyalists** | 479 | 11.04% | £410,744.43 | 4.75% |
| **At Risk** | 396 | 9.13% | £663,701.70 | 7.68% |
| **Others** | 2,171 | 50.06% | £1,070,711.65 | 12.39% |
| **Total** | **4,337** | **100.00%** | **£8,641,555.69** | **100.00%** |

**Business Insight:**  
- **Champions** (`20.89%` of identified customers) generate **`65.53%` (`£5,662,448.74`)** of identified-customer revenue.
- **At Risk** (`396` customers, `£663,701.70`) previously ordered 3+ times (`F >= 3`) but have lapsed recently (`R <= 2`).
- **Others** (`2,171` customers, `50.06%`) is the largest customer group as a residual default category (primarily lower-frequency/one-time buyers) rather than a single behavioral segment.

---

## 8. Recommendations

1. **Retain Champions & Loyal Customers:** Prioritize retention perks, account management, and early-access seasonal campaigns for the `1,291` Champions and Loyal Customers driving `75.18%` of identified-customer revenue.
2. **Win Back At Risk Buyers:** Launch targeted re-engagement outreach to the `396` At Risk accounts (`£663,701.70` historical spend).
3. **Nurture Potential Loyalists:** Use follow-up offers and cross-sell recommendations to move the `479` Potential Loyalists into Loyal/Champion tiers.
4. **Plan Inventory Around Q4 Peaks:** Align stock and fulfillment capacity for high-revenue merchandise items ahead of September–November demand peaks.
5. **Expand European Wholesale Markets:** Build on existing traction in the Netherlands, EIRE, Germany, and France to diversify beyond the UK's `84.22%` revenue share.
