# E-commerce Sales Dashboard (Python · pandas · Plotly)

Exploratory analysis and visual dashboard of 1,000 e-commerce sales records: profitability by product category,
region and sales channel, the effect of discounts on profit, and how customer satisfaction relates to profit.

![Revenue vs profit by region](images/05_total_revenue_and_profit_comparison_across_regions.png)

## Key numbers (computed from `data/large_sales_data.csv`)

| Metric | Value |
|---|---|
| Orders | 1,000 |
| Total revenue | $107,315,608 |
| Total profit | $23,973,118 |
| Average profit ratio (profit / revenue per order) | 36.58% |
| Average customer satisfaction (1–5) | 2.963 (target 4.0) |

- **Most profitable category:** Furniture ($4.95M), closely followed by Clothing ($4.84M) and Automobile ($4.80M).
  The spread between categories is small (about 7% from top to bottom).
- **Revenue by region:** North ($29.4M) and West ($28.6M) lead; South is lowest ($23.9M).
- Customer satisfaction averages well below the 4.0 target.

## Questions explored

1. Which product categories generate the most profit?
2. Do bigger discounts reduce profit?
3. Is profit related to customer satisfaction?
4. How do revenue and profit split across regions and sales channels?
5. How does the average profit ratio change across discount ranges?

## Project structure

```
ECommerce_Sales_Dashboard/
├── data/
│   ├── large_sales_data.csv              raw sales data (1,000 rows, 11 columns)
│   └── final_ecommerce_dashboard_data.csv  cleaned data + engineered columns (profit ratio, satisfaction level, discount bin)
├── notebooks/
│   └── DataVisualizationProject.ipynb    analysis and all Plotly charts
├── images/                               PNG exports of the 12 charts
├── dashboard_gallery.html                one-page gallery of all charts (open in a browser)
├── requirements.txt
└── README.md
```

## Charts

| | |
|---|---|
| ![](images/01_total_profit_by_product_category.png) | ![](images/02_discount_effectiveness_profit_vs_discount_percenta.png) |
| ![](images/03_profit_distribution_by_customer_satisfaction_level.png) | ![](images/06_total_profit_contribution_by_region_and_sales_chan.png) |
| ![](images/07_average_profit_ratio_trend_across_discount_bins.png) | ![](images/11_revenue_hierarchy_profitability_by_region_and_cate.png) |

All 12 charts are in [`images/`](images) and on one page in [`dashboard_gallery.html`](dashboard_gallery.html).

## How to run

```powershell
git clone https://github.com/sandeshkawan/ECommerce_Sales_Dashboard.git
cd ECommerce_Sales_Dashboard
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\jupyter.exe notebook notebooks/DataVisualizationProject.ipynb
```

(macOS/Linux: use `.venv/bin/...`.) Run the cells top to bottom; the notebook reads `../data/large_sales_data.csv`.

## Data

The dataset has the columns `Region, Salesperson, Revenue, Profit, Units_Sold, Customer_Satisfaction,
Marketing_Spend, Discount_Percentage, Product_Category, Sales_Channel, Order_Processing_Time`. Salesperson names are
generic placeholders (Alice, Bob, Charlie, David, Eve) and some orders have profit greater than revenue, so treat it
as a practice/sample dataset rather than real business data.

## Tools

Python, pandas, NumPy, Plotly Express / Graph Objects, Jupyter.
