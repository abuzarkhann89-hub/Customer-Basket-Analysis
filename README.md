# Customer Demographics and Basket Activity

**Python · pandas · Matplotlib · Jupyter Notebook · Power BI · DAX**

I analyzed 20,000 customer profiles and 15,000 basket records from a sample retail dataset on Kaggle. I used Python to check the data and built a two-page Power BI report to explore customer demographics and daily basket activity.

[View the Python notebook](Customer_Basket_Analysis_GitHub.ipynb) · [Open the Power BI file on GitHub](Customer_Basket_Analysis.pbix) · [See the dashboard previews](#dashboard-previews)

## Questions I explored

- How do customer counts and average tenure vary by age group and gender?
- Which dates account for the most basket activity?
- Which products appear most often, and how does the ranking change with the date range?
- Can the customer profiles explain the basket activity?

## What the data showed

**Four days accounted for 37.1% of the records.** From 25 to 28 May 2019, the basket table recorded 5,570 of its 15,000 rows. Activity peaked on 27 May with 1,617 records.

**The two tables had very little overlap.** A left join on `customer_id` matched only 72 of 15,000 basket records (0.48%) to a profile. I kept the pages separate because the matched records provide too little evidence to describe purchasing patterns by age or gender.

## Dashboard previews

### 1. Customer Overview

Use **Age Group** and **Gender** to explore 20,000 profiles. Average tenure across all profiles is **44.40** in the source's original units. The age chart keeps all 7,451 profiles with missing or out-of-range ages visible under **Unknown**.

![Customer Overview with profile count, average tenure, gender distribution and age groups](Customer_Overview.png)

### 2. Basket Activity Analysis

The date slicer covers **20 May to 19 June 2019**. It updates the daily trend, product ranking and distribution of recorded basket counts.

| Basket records | Unique customers | Unique products | Average basket count |
| ---: | ---: | ---: | ---: |
| 15,000 | 13,871 | 13,161 | 2.15 |

![Basket Activity Analysis with a daily trend, ranked product IDs and basket count distribution](Basket_Activity.png)

The Top 10 chart shows 11 products over the full period. Three products each appear in ten rows and share the cutoff.

## How I built the report

| Stage | What I did |
| --- | --- |
| Clean the data | Standardized gender labels, treated ages outside 18–100 as missing, grouped ages with `pd.cut()` and parsed basket dates. |
| Check repeated records | Found 24 repeat customer–product pairs. Each repeat occurred on a different date, so I kept those rows. |
| Validate the join | Used a pandas left join with `validate="many_to_one"` and `indicator=True` to measure coverage and check for extra rows. |
| Explore and visualize | Used pandas and Matplotlib to compare daily totals, product frequencies and customer groups. |
| Build the dashboard | Created six DAX measures and added filters for age group, gender and date range in Power BI. |

### How the metrics work

Each basket row records a customer, product, date and count. Without an order ID, the number of distinct orders is unknown. I used these measures to distinguish row count from the average value of the recorded count field.

```dax
Total Basket Records = COUNTROWS(cleaned_basket_details)
```

```dax
Average Basket Count = AVERAGE(cleaned_basket_details[basket_count])
```

## Explore the project

- **View the analysis** — Open the [Jupyter notebook](Customer_Basket_Analysis_GitHub.ipynb) to see the Python code, checks and charts. Its default mode uses saved summaries, so you can run it without the original CSV files.
- **Try the report** — Download the [Power BI report](Customer_Basket_Analysis.pbix) and open it in Power BI Desktop. Select **25–28 May 2019** to check the four-day total. The cards should show **5,570 records**, **5,269 customers**, **5,086 products** and an **average basket count of 2.16**.
- **Rebuild from the original data** — Place `customer_details.csv` and `basket_details.csv` beside the notebook. Set `USE_LOCAL_CSV` and `EXPORT_CSV` to `True` and run all cells. Point the two Power BI queries to the cleaned files in `powerbi_exports` before refreshing.
