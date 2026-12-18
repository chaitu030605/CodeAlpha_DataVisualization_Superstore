# CodeAlpha_DataVisualization_Superstore

**CodeAlpha Data Analytics Internship, Task 3: Data Visualization**

A visual story built from the Sample Superstore retail dataset (9,993 order lines after cleaning, 2015-2018): where the business makes money, and where it loses it.

![Dashboard](images/00_dashboard.png)

## Charts in the notebook
1. Yearly sales and profit
2. Monthly sales trend with seasonal peaks
3. Profit by sub-category (loss-makers highlighted)
4. Discount band vs profit margin
5. Discount vs profit scatter
6. Region x category margin heatmap
7. Best and worst states
8. Segment comparison
9. One-page dashboard

All charts are saved as PNG files in `images/`.

## Headline findings
- $2.30M sales, $286k profit, 12.5% margin
- Discounts above 20% turn sales into losses (margin: 29.5% with no discount, -15.3% at 21-40%, -77.4% above 40%)
- Tables, Bookcases and Supplies lose money; Furniture earns only a 2% margin
- Sales peak every autumn

## Data cleaning
The raw CSV contains 806 empty rows and 1 duplicated order line. Both are removed and dates are parsed.

## Run it
```bash
pip install -r requirements.txt
jupyter notebook CodeAlpha_DataVisualization_Superstore.ipynb
```
