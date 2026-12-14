# E-Commerce Sales Data Analysis

## Project Overview

An end-to-end data analytics project that explores e-commerce transactions to identify sales trends, product performance, customer purchasing behaviour, and geographical revenue patterns.

Developed using Python, Pandas, SQL and SQLite.

## Dashboard Preview

![E-Commerce Sales Dashboard](visualizations/ecommerce_dashboard.png)

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Revenue | £10,642,110.80 |
| Total Orders | 19,960 |
| Products Sold | 5,572,420 |
| Identified Customers | 4,338 |
| Average Order Value | £533.17 |
| Repeat Purchase Rate | 65.58% |

## Key Business Insights

- The United Kingdom contributed approximately 84.59% of total revenue.
- November 2011 recorded the highest monthly revenue.
- Repeat customers represented approximately 65.58% of identified customers.
- RFM analysis identified Champions, Loyal Customers, Potential Loyalists, At Risk and Others segments.
- Product-level analysis identified the highest revenue-generating products.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQL
- SQLite
- Google Colab

## Project Structure

```text
ecommerce-sales-analysis/
├── data/
│   └── cleaned_sales.csv
├── notebooks/
│   └── ecommerce_analysis.ipynb
├── database/
│   └── ecommerce.db
├── visualizations/
│   └── ecommerce_dashboard.png
├── reports/
│   └── business_insights.md
├── README.md
└── requirements.txt
```

## Project Workflow

1. Dataset collection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Sales performance analysis
5. Customer analytics using RFM
6. SQL-based business analysis
7. Dashboard development
8. Business insights and recommendations

## Dataset

Source: UCI Machine Learning Repository

Dataset: Online Retail

https://archive.ics.uci.edu/dataset/352/online+retail

## Business Insights Report

See [Business Insights Report](reports/business_insights.md).

## Installation

Clone the repository:

```bash
git clone https://github.com/abhijit075/ecommerce-sales-analysis.git
cd ecommerce-sales-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the Jupyter notebook:

```bash
jupyter notebook notebooks/ecommerce_analysis.ipynb
```

## Author

Abhijit Rajendra Thombare

B.Tech Computer Science Engineering

GitHub: https://github.com/abhijit075
