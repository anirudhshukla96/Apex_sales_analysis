# Apex Sales Data Analysis

## Overview

This beginner-friendly project explores sales data using Python in Jupyter Notebook. It examines revenue, profit, products, regions, sales channels, order outcomes, customer satisfaction, and delivery time.

The raw dataset contains 505 rows and 27 columns, covering orders from January 2025 through October 2026. After checking and removing 5 exact duplicate rows, the analysis uses 500 rows.

## Business Questions

- How does completed revenue change over time?
- Which products and regions contribute the most revenue and gross profit?
- How do acquisition channels compare by revenue and profit margin?
- How many orders are returned or cancelled?
- What do the available customer satisfaction and delivery data show?

## Tools Used

- Python
- Jupyter Notebook
- pandas
- matplotlib

## Project Steps

1. Loaded the CSV into a pandas DataFrame.
2. Inspected the columns, values, and summary statistics.
3. Checked for missing values, duplicate rows, and inconsistent region capitalization.
4. Converted order, shipping, and delivery dates to date values.
5. Removed exact duplicate rows and standardized region names.
6. Compared revenue and profit by month, product, region, and acquisition channel.
7. Reviewed returns, cancellations, CSAT scores, and delivery times.
8. Created charts and summarized the results.

## Findings

- The month with the highest completed revenue was **October 2025**, with **158,825.75 currency units**.
- The product with the highest gross profit was **Apex CRM Enterprise (Annual)**.
- The region with the highest completed revenue was **Europe**.
- **Paid Ads** had the highest completed revenue, while **Organic Search** had the highest profit margin.
- The cleaned data includes **28 returned orders** and **24 cancelled orders**.

## How This Analysis Can Support Business Growth

- **Product planning:** Comparing revenue and gross profit can help identify products that sell well and products that contribute more profit.
- **Marketing decisions:** Comparing channels can show where revenue and profit margin are strongest. Adding campaign cost data would help assess marketing return on investment.
- **Regional planning:** Regional results can help guide inventory, service, and sales planning.
- **Customer experience:** Reviewing CSAT and delivery times can help identify areas to investigate to improve customer satisfaction and retention.
- **Order quality:** Studying returned and cancelled orders may help the business investigate issues with products, delivery, or the ordering process.

## Recommendation

Review campaign cost data before changing marketing budgets. Paid Ads led in revenue, while Organic Search led in profit margin. Compare each channel’s costs and profits, then run a measured test to see whether growing Organic Search brings in more profit. Also investigate the returned and cancelled orders for patterns that could point to ways to improve the customer experience.

## Limitations

- I removed 5 exact duplicate rows after checking them.
- Some fields are missing; averages use only rows with available values.
- The data has no currency label, so amounts are reported as currency units.
- The 2026 data ends in October, so it does not represent a full year.
- The dataset does not include marketing spend, so this analysis cannot calculate channel ROI.
- These results show patterns in the data; they do not prove what caused them.

## Run the Notebook

1. Open `Apex_Sales_Analysis.ipynb` in Jupyter Notebook or JupyterLab.
2. Install the required packages in a notebook cell if needed:

   ```python
   %pip install pandas matplotlib
   ```

3. Keep an authorized copy of the CSV on your computer. The dataset is excluded from this GitHub project by `.gitignore`.
4. Update the notebook’s `file_path` variable to the location of your CSV.
5. Run the notebook cells from top to bottom.

## Project Files

- `Apex_Sales_Analysis.ipynb` — analysis, charts, and conclusions
- `.gitignore` — excludes local data files and temporary files
- `README.md` — project overview and instructions
