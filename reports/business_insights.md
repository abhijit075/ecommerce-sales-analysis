# Business Insights – E-Commerce Sales Data Analysis

## 1. Introduction

This report presents the findings from an analysis of the Online Retail transactional dataset. The objective is to understand sales performance, product revenue, customer purchasing behaviour and geographical sales distribution.

The analysis was performed using Python, Pandas, Matplotlib, Seaborn, SQLite and SQL.

## 2. Overall Sales Performance

The cleaned dataset contains 524,878 transactions.

Key performance indicators:

- Total Revenue: £10,642,110.80
- Total Orders: 19,960
- Products Sold: 5,572,420
- Unique Identified Customers: 4,338
- Average Order Value: £533.17

**Business Insight:**

The business generated more than £10.64 million in revenue across 19,960 orders. The average order value was £533.17, indicating the average revenue generated per invoice.

## 3. Monthly Revenue Analysis

November 2011 recorded the highest monthly revenue.

- Highest Revenue Month: November 2011
- Revenue: £1,503,866.78

**Business Insight:**

Revenue increased significantly during September, October and November 2011. November was the strongest month in the available dataset.

The business could investigate seasonal demand and promotional activities to understand the reasons behind this increase.

## 4. Product Performance Analysis

Top revenue-generating products included:

1. DOTCOM POSTAGE – £206,248.77
2. REGENCY CAKESTAND 3 TIER – £174,156.54
3. PAPER CRAFT, LITTLE BIRDIE – £168,469.60
4. WHITE HANGING HEART T-LIGHT HOLDER – £106,236.72
5. PARTY BUNTING – £99,445.23

**Business Insight:**

DOTCOM POSTAGE generated the highest recorded revenue. Since this is a postage-related item, merchandise performance should also be evaluated separately.

REGENCY CAKESTAND 3 TIER and PAPER CRAFT, LITTLE BIRDIE were among the leading merchandise products by revenue.

The business can use product-level revenue analysis to support inventory and product promotion decisions.

## 5. Geographical Sales Analysis

The United Kingdom was the highest revenue-generating country.

- United Kingdom Revenue: £9,001,744.09
- Percentage of Total Revenue: Approximately 84.59%

Other important markets included:

- Netherlands
- EIRE
- Germany
- France
- Australia

**Business Insight:**

The business depends heavily on the United Kingdom market.

The company could explore opportunities to expand its customer base in other countries, particularly markets already generating significant revenue.

## 6. Customer Behaviour Analysis

The customer analysis identified:

- Total Identified Customers: 4,338
- Repeat Customers: 2,845
- One-Time Customers: 1,493
- Repeat Purchase Rate: 65.58%

**Business Insight:**

Approximately 65.58% of identified customers placed more than one order.

This indicates that repeat purchasing is an important part of the business.

The company could introduce loyalty programs, personalized promotions and targeted campaigns to encourage additional purchases from one-time customers.

## 7. RFM Customer Segmentation

RFM analysis was performed using:

- Recency: How recently a customer purchased.
- Frequency: How often a customer purchased.
- Monetary: How much revenue a customer generated.

Customers were divided into five segments:

- Champions
- Loyal Customers
- Potential Loyalists
- At Risk
- Others

The largest segment was Others, containing 1,750 customers.

**Business Insight:**

The Champions and Loyal Customers segments represent valuable customers who can be targeted with loyalty rewards and personalized offers.

Customers in the At Risk segment could receive re-engagement campaigns.

The Others segment can be investigated further to identify opportunities for customer retention and conversion.

## 8. Business Recommendations

Based on the analysis, the following recommendations are proposed:

1. **Customer Retention:** Introduce loyalty programs to encourage repeat purchases.
2. **Customer Re-engagement:** Target one-time and inactive customers through personalized offers.
3. **Product Management:** Monitor high-revenue merchandise products and maintain appropriate inventory.
4. **Market Expansion:** Explore opportunities in countries outside the United Kingdom.
5. **Seasonal Planning:** Investigate the November revenue increase and plan future seasonal campaigns.
6. **Customer Segmentation:** Use RFM segments to develop targeted marketing strategies.

## 9. Conclusion

The analysis demonstrates how Python and SQL can be used to examine e-commerce transactions and identify meaningful business patterns.

The project covers sales performance, monthly revenue trends, product analysis, geographical performance, customer purchasing behaviour and RFM segmentation.

These findings can help businesses make more informed decisions regarding customer retention, product management and market expansion.

## 10. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite
- SQL
- Google Colab
