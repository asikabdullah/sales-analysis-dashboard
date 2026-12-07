# Sales Analysis & Interactive Dashboard (Superstore)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/asikabdullah/sales-analysis-dashboard/blob/main/sales_analysis.ipynb)

## Question
**How is the business performing, which products and regions make or lose money, and why?**

## Dashboard
![Power BI dashboard](dashboard.png)

Built in Power BI Desktop: KPI cards (Sales, Profit, Profit Margin), monthly sales trend, profit by sub-category and by region, and a Category slicer that filters every visual.

## Data
Superstore sales data: orders from a fictional US online store, 2015–2018, with Sales, Profit, Discount, Category, Sub-Category and Region. Source: [leonism/sample-superstore](https://github.com/leonism/sample-superstore).

## Method
1. **Cleaning (Python):** the raw file has 10,800 rows. Removed 504 duplicate rows and 806 blank rows → **9,994 clean rows**
2. **Analysis (Python):** KPIs, monthly trend, yearly growth, category/region/sub-category profit, and profit by discount level
3. **Dashboard (Power BI):** loaded the cleaned CSV, created a `Profit Margin` DAX measure, and built an interactive one-page report

```DAX
Profit Margin = DIVIDE(SUM(superstore_clean[Profit]), SUM(superstore_clean[Sales]))
```

## Key findings
- **Total sales $2.30M, total profit $286K, profit margin 12.5%.**
- **Discounts above 20% destroy profit.** Every discount level of 30% or more has a negative average profit. These orders are only ~14% of all orders but lost about **$135K**, close to half of the total profit earned.
- **Furniture sells well but barely makes money** ($742K sales, $18K profit, 2.5% margin). **Tables (−$17.7K)** and **Bookcases (−$3.5K)** are loss-making.
- **Technology is the most profitable category** ($145K profit), and **West is the strongest region** ($108K profit).
- **Strong seasonality:** sales peak in September, November and December and drop sharply in January–February.
- **Sales grew 29.5% in 2017 and 20.4% in 2018**, after a small dip (−2.8%) in 2016.

![Average profit by discount level](discount_vs_profit.png)

## Recommendation
Cap discounts at 20%, and review pricing and discounts on Tables and Bookcases first.

## Files
| File | What it is |
|---|---|
| `sales_analysis.ipynb` | Cleaning and analysis in Python |
| `superstore_dashboard.pbix` | Power BI dashboard (open with free Power BI Desktop) |
| `superstore_clean.csv` | Cleaned data used by the dashboard |
| `dashboard.png`, `monthly_sales.png`, `discount_vs_profit.png` | Charts |

To open the dashboard on another computer: open the `.pbix`, then **Transform data → Data source settings → Change Source** and point it to `superstore_clean.csv`.

## Tools
Python · pandas · matplotlib · Google Colab · Power BI Desktop · DAX

## Limitations
The data is a fictional sample dataset, and the analysis shows associations, not proven causes: high-discount orders may also differ in other ways (product mix, region).

## License
Code: MIT.

## Author
Abdullah Al Jubair
