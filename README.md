# Sales Data Analysis

Exploratory analysis of transaction-level sales data to understand which products and countries drive revenue, and what a typical order is worth.

## Questions Answered

- What is the total sales revenue per product?
- Which are the **top 5 best-selling products** by sales volume?
- How does sales performance differ **by country**, including average order value per country?
- What is the overall **average order value (AOV)**?

## Highlights

- Revenue computed per product (quantity × price) to rank products by contribution
- Country-level segmentation for regional performance and product preferences
- Bar charts for sales by product and country; pie charts for category and regional market share

## Tech Stack

- **Python** — Pandas, NumPy
- **Visualization** — Matplotlib, Seaborn
- **Jupyter Notebook** — reproducible, cell-by-cell analysis

## Dataset

`sales_data_sample.csv` — transaction records with order details (date, product, quantity), customer information, price/sales data, and geographic information.

## How to Run

```bash
pip install pandas matplotlib seaborn numpy
jupyter notebook sales_data_alaysis.ipynb
```

Run all cells to reproduce the full analysis, including the rankings, country breakdown, AOV, and charts.

## Workflow

Data loading & cleaning → exploratory analysis → statistical summaries → visualization → business insights for inventory, marketing, and regional focus.
