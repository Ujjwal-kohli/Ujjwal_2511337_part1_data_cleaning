# Sales Data Cleaning and Analysis Project

## Problem Summary

The objective of this project was to clean, validate, and analyze a transactional sales dataset. The dataset contained missing values, duplicate records, inconsistent discount formats, date issues, and business rule exceptions that required cleaning before analysis.

## Dataset Description

The dataset contains sales transactions with information related to:

* Orders
* Customers
* Regions
* Products
* Sales
* Costs
* Profits
* Shipping details
* Payment status
* Order status

## Tools Used

* Microsoft Excel
* Pivot Tables
* Excel Formulas
* Data Validation Techniques

## Cleaning Steps Performed

* Standardized date fields.
* Validated order and ship dates.
* Calculated shipping delay days.
* Identified and removed exact duplicate records.
* Identified duplicate Order IDs with conflicting information.
* Standardized discount values.
* Filled missing Region values with "Unknown".
* Filled missing Ship Mode values with "Unknown".
* Created calculated sales and profit metrics.
* Created profit margin calculations.
* Generated data quality flags.
* Validated sales and profit calculations.

## Business Rules Applied

* Missing Region → Unknown
* Missing Ship Mode → Unknown
* Missing Discount → Treated as 0 where applicable
* Negative Discount → Invalid
* Ship Date before Order Date → Invalid
* Cancelled Orders → Excluded from completed sales summaries
* Failed Payments → Excluded from completed sales summaries
* Refunded Payments → Summarized separately

## Data Quality Issues Found

* Exact duplicate records: 20
* Conflicting duplicate Order IDs: 25
* Invalid discount records: 15
* Invalid shipping date records: 95
* Sales mismatches: 93
* Profit mismatches: 94
* Warning records: 38
* Invalid records: 105

## Final Dataset Summary

* Original records: 932
* Records removed: 20
* Final records: 912
* Clean records: 769
* Warning records: 38
* Invalid records: 105

## Pivot Reports Created

1. Sales and Profit by Region
2. Sales and Profit by Category and Sub-Category
3. Order Count by Ship Mode
4. Profit Margin by Customer Segment
5. Refunded, Cancelled, and Failed Orders by Region
6. Monthly Sales Trend

## Key Business Insights

* Regional sales performance varies significantly across regions.
* Technology and Office Supplies contribute a large share of sales.
* Certain customer segments generate higher profit margins.
* A meaningful number of transactions involve returns, cancellations, or payment issues.
* Shipping delays and discount inconsistencies were major data quality concerns.

## Assumptions and Limitations

### Assumptions

* Unknown values were retained rather than removing records.
* Conflicting duplicates were retained for review.

### Limitations

* Some calculation mismatches may be caused by rounding differences.
* External validation of transactional records was not available.
* Analysis is limited to information provided within the dataset.

## Screenshots Included

* raw_data_preview.png
* cleaned_data_preview.png
* pivot_summary_1.png
* pivot_summary_2.png
