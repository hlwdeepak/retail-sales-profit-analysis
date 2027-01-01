# Retail Sales & Profit Analysis Dashboard

Furniture ranked second in sales but last in profit. For every 100 in sales, Furniture earned **2.61** in profit, compared with **17.22** for Office Supplies and **17.45** for Technology.

I used Python, Pandas and SQL to explore where sales and profit rankings diverged across categories and regions. The interactive Plotly dashboard brings those comparisons together with monthly trends, product rankings and discount levels.

## Explore the project

- [Interactive dashboard](./Retail_Sales_Dashboard.html) — Download the HTML file and open it in a browser. Hover over a bar or point to see its value.
- [Analysis notebook](./retail_sales_analysis.ipynb) — Review the data checks, calculations, SQLite queries and chart code.

## Dataset and scope

I used the Orders sheet from [Tableau’s Sample Superstore dataset](https://public.tableau.com/app/learn/sample-data). The version analyzed covers **3 January 2023 through 30 December 2026** and contains 10,194 order lines across 21 original columns.

An order can contain several products. Counting rows would overstate the number of orders, so I counted distinct order IDs when calculating average order value.

## Key metrics

| Metric | Result | Calculation |
|---|---:|---|
| Sales | 2,326,534.35 | Sum of sales across order lines |
| Profit | 292,296.81 | Sum of profit across order lines |
| Profit margin | 12.56% | Total profit divided by total sales, multiplied by 100 |
| Orders | 5,111 | Distinct order IDs |
| Customers | 804 | Distinct customer IDs |
| Average order value | 455.20 | Total sales divided by distinct orders |

## Findings

### Which categories turned sales into profit?

| Category | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| Technology | 839,893.28 | 146,543.38 | 17.45% |
| Furniture | 754,747.76 | 19,730.00 | 2.61% |
| Office Supplies | 731,893.31 | 126,023.44 | 17.22% |

Office Supplies earned over six times as much profit as Furniture despite lower sales. To investigate the gap, I would compare profit margins across furniture subcategories, then examine discount levels within each subcategory.

### Which regions performed best?

| Region | Sales | Profit |
|---|---:|---:|
| West | 739,813.61 | 110,798.82 |
| East | 691,828.17 | 94,883.26 |
| Central | 503,170.67 | 39,865.31 |
| South | 391,721.91 | 46,749.43 |

West led in both sales and profit. Central generated more sales than South but earned **6,884.12 less profit**. Comparing the same product categories in both regions would help show whether their product mix explains the difference.

## Analysis workflow

1. **Inspect the data in Pandas.** Check column types, missing values and fully duplicated rows. Pandas detected no null values or identical rows. Rows with different Row IDs can still represent similar transactions.
2. **Calculate performance metrics.** Aggregate sales and profit by category, subcategory, region and month. Keep the year with the month to separate January 2023 from January 2024.
3. **Query the data in SQLite.** Use grouped totals to rank products by revenue and identify products with negative total profit.
4. **Visualize the results.** Use Matplotlib for initial charts and Plotly for the interactive HTML dashboard.

### Example SQL query

Which products lost money overall, including all their profitable and unprofitable orders?

```sql
SELECT
    "Product Name",
    ROUND(SUM(Profit), 2) AS total_profit
FROM retail_sales
GROUP BY "Product Name"
HAVING SUM(Profit) < 0
ORDER BY SUM(Profit) ASC;
```

The `HAVING` clause checks each product’s total profit after grouping. Filtering out profitable rows first would exaggerate losses.

## Run the notebook in Google Colab

1. Download the notebook and the Superstore workbook linked above.
2. Open [Google Colab](https://colab.research.google.com/) and choose **File → Upload notebook**. Select `retail_sales_analysis.ipynb`.
3. In Colab’s Files panel, upload the workbook. Match the filename and extension in the data-loading cell to your copy. For an Excel workbook, select the `Orders` sheet.
4. Run the cells in order. If SQLite reports an unsupported `Period` type, convert the monthly column to text in a copy before exporting the table.

   ```python
   sql_df = df.copy()
   sql_df["Year_Month"] = sql_df["Year_Month"].astype(str)
   sql_df.to_sql("retail_sales", conn, if_exists="replace", index=False)
   ```

5. Compare the notebook totals with the metrics above. With the same dataset version, expect 10,194 rows and 5,111 distinct orders.
6. Run the Plotly export cell and open `Retail_Sales_Dashboard.html` in a browser.

## Interpretation limits

Superstore is a sample dataset. Different releases can cover different dates and produce different totals. The discount chart shows how margins vary across discount levels. Product mix and regional differences may also affect margins, so the chart alone cannot establish that discounts caused a loss.

## Author

Deepak Chauhan
