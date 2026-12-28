# Customer Demographics and Basket Activity

I used Python and pandas in Jupyter Notebook to clean two retail datasets, then built a two-page report in Power BI Desktop. The report lets users explore customer demographics and compare daily basket activity across a selected date range.

## Dashboard Preview

### 1. Customer Demographics Overview

![Customer Overview](Customer_Overview.png)

### 2. Basket Activity Analysis

![Basket Activity](Basket_Activity.png)

## Report pages

| Page | What it shows | Filters |
| --- | --- | --- |
| Customer Overview | Customer count, average tenure, gender distribution and age groups | Age group and gender |
| Basket Activity Analysis | Record count, unique customers, unique products, average basket count, daily activity, product rankings and the distribution of basket counts | Date range |

The product chart ranks products by the number of rows in which each product appears. It includes ties at the tenth position, so the chart can display more than ten products.

## Data preparation

- **Customer data** — Standardized gender labels, marked ages outside 18–100 as missing and used `pd.cut()` to assign age groups. The report displays missing ages as **Unknown**.
- **Basket data** — Converted `basket_date` to a datetime, checked for missing values and nonpositive IDs, and counted records by date, product and basket count.
- **Join check** — Used a left join on `customer_id` with `indicator=True` to check whether basket records matched customer profiles. Only 72 of 15,000 basket records matched. The two pages therefore summarize their respective tables separately.

## Measures and definitions

The customer table contains customer profiles. The basket table contains customer–product records dated 20 May to 19 June 2019. A basket record is one row. The available columns do not include an order ID, so the record count cannot establish the number of distinct orders.

| Measure | Calculation | Full dataset |
| --- | --- | ---: |
| Total Customers | Distinct customer IDs in the customer table | 20,000 |
| Average Tenure | Mean of the customer table's tenure values | 44.40 |
| Total Basket Records | Rows in the basket table | 15,000 |
| Unique Customers | Distinct customer IDs in the basket table | 13,871 |
| Unique Products | Distinct product IDs in the basket table | 13,161 |
| Average Basket Count | Mean of the recorded `basket_count` values | 2.15 |

### Example DAX measures

```dax
Total Basket Records = COUNTROWS(cleaned_basket_details)
```

```dax
Unique Products = DISTINCTCOUNT(cleaned_basket_details[product_id])
```

## How to check the report

1. Open **Customer Overview** and set both filters to **All**. The customer card should display 20,000.
2. Select **Female** with all age groups included. The customer card should display 4,669. The donut chart should keep the full gender distribution so viewers can compare the selected group with the total.
3. Open **Basket Activity Analysis** and select 25–28 May 2019, inclusive. Check for 5,570 records, 5,269 unique customers, 5,086 unique products and an average basket count of 2.16.
4. Reset the filters and compare both pages with the full-dataset values above.
