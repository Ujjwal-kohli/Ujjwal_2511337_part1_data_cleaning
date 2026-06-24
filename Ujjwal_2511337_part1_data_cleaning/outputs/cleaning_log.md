# Task 2 - Text Field Cleaning
Reviewed and standardized:
- customer_name
- segment
- region
- state
- city
- category
- sub_category
- ship_mode
- payment_status
- order_status

Actions performed:
- Removed leading/trailing spaces using TRIM().
- Standardized text formatting using PROPER().
- Corrected spacing inconsistencies in text fields.

# Task 3 - Date Cleaning and Validation
- Standardized order_date and ship_date into a consistent date format.
- Reviewed date fields for missing and invalid values.
- Identified 95 records where ship_date was earlier than order_date.
- Created shipping_delay_days column to calculate shipment delay.

# Task 4 - Duplicate Detection and Handling

- Identified 20 exact duplicate rows and removed them from the cleaned dataset.
- Identified duplicate order_id values containing conflicting information.
- Classified records as Unique, Exact Duplicate, or Conflicting Duplicate.
- Found 38 exact duplicate records.
- Found 25 conflicting duplicate records requiring review.
- Retained conflicting duplicate records and flagged them for manual review.
- Marked exact duplicate records for removal during data cleaning.
- Logic used - Exact duplicate rows were identified by comparing all fields across a record.Duplicate order IDs containing different values in one or more business fields were classified as conflicting duplicates and retained for manual review.
Unique records were retained without modification. Duplicate order IDs were identified using COUNTIF(). Row-level matching was performed using comparison across all dataset fields.
Records were categorized as:
Unique
Exact Duplicate
Conflicting Duplicate

# Task 5 - Apply business rules
- Filled 26 missing values in region with "Unknown" as per business rule.
- Filled 22 missing values in ship_mode with "Unknown" as per business rule.
- Replaced 18 missing discount values with 0 where related sales fields were available.
- Identified and flagged 16 records with negative discount values as invalid.
- Reviewed discount values for upper limit violations; no records exceeded the allowed discount range.
- Identified 145 cancelled orders and excluded them from completed sales summaries.
- Identified 69 records with failed payments and excluded them from completed sales summaries.
- Identified 71 refunded orders and marked them for separate refund analysis and reporting.
- Flagged 95 records where ship_date occurred before order_date as invalid shipping records.

# Task 6 - Calculated Columns Creation

- Created cleaned_discount column using standardized discount values.
- Created calculated_sales using quantity, unit price, and cleaned_discount.
- Created calculated_profit using calculated_sales and cost.
- Created profit_margin as calculated_profit divided by calculated_sales.
- Created shipping_delay_days as the difference between ship_date and order_date.
- Extracted order_month from order_date.
- Extracted order_year from order_date.
- Created data_quality_flag to classify records as Clean, Warning, or Invalid.

Data Quality Summary:

- Clean Records: 769
- Warning Records: 38
- Invalid Records: 105

# Task 7 - Data Quality Report Creation
- Created data_quality_report.xlsx to summarize overall data quality findings.
- Prepared a Missing Value Summary for key fields.
- Documented duplicate record findings and removal actions.
- Summarized invalid discount records identified during validation.
- Reported date-related issues, including ship_date occurring before order_date.
- Summarized order status and payment status exceptions.
- Compared original and calculated sales/profit values and reported mismatches.
- Prepared final clean, warning, and invalid record counts for reporting.

# Task 8 - Pivot Summary Report Creation
- Created pivot_summary.xlsx containing business-focused analytical summaries.
- Generated Sales and Profit by Region pivot report.
- Generated Sales and Profit by Category and Sub-Category pivot report.
- Generated Order Count by Ship Mode pivot report.
- Generated Profit Margin by Customer Segment pivot report.
- Generated Refunded, Cancelled, and Failed Orders by Region pivot report.
- Generated Monthly Sales Trend pivot report.
- Applied sorting to sales-based pivot reports for easier comparison.
- Applied filtering to exception order reports to highlight cancelled, refunded, and failed transactions.


# Assumptions Made

* Percentage discount values (e.g., 70%, 85%) were assumed to be in same format as those in decimal format.
* Missing Region and Ship Mode values were replaced with "Unknown" instead of removing records.
* Missing Discount values were treated as 0 when related sales information was available.
* Conflicting duplicate records were retained for review rather than removed.
* Original sales and profit values were preserved for validation against calculated values.

# Records Removed

* Exact duplicate records removed: 20

# Records Flagged

* Conflicting duplicate records: 25
* Invalid discount records: 16
* Invalid shipping records: 95
* Sales calculation mismatches: 93
* Profit calculation mismatches: 94

# Limitations

* Some sales and profit mismatches may be caused by rounding differences.
* Business process validation was limited to the fields available in the dataset.
* No external source was available to verify transaction accuracy.
* Conflicting duplicate records were flagged but not manually resolved.

# Logic Used

## Task 2 - Text Field Cleaning

Logic Used:

* TRIM() was used to remove leading and trailing spaces.
* PROPER() was used to standardize text capitalization.
* Text fields were reviewed for spacing and formatting inconsistencies.
* Missing values were preserved for business-rule processing in later tasks.

## Task 3 - Date Cleaning and Validation

Logic Used:

* Date fields were converted into a consistent date format.
* Ship Date and Order Date were compared using:
  ship_date < order_date
* Records meeting this condition were flagged as invalid shipping records.
* Shipping Delay Days was calculated as:
  ship_date - order_date


## Task 6 - Calculated Columns

Logic Used:

Cleaned Discount:

* Standardized discount values into a consistent format.

Calculated Sales:

* quantity × unit_price × (1 - cleaned_discount)

Calculated Profit:

* calculated_sales - cost

Profit Margin:

* calculated_profit ÷ calculated_sales

Shipping Delay Days:

* ship_date - order_date

Order Month:

* Extracted using MONTH/TEXT functions from Order Date.

Order Year:

* Extracted using YEAR() from Order Date.

Data Quality Flag:

* Invalid:

  * Negative discount
  * Ship date earlier than order date
  * Business-rule conflict records(Failed payment + Completed order)
* Warning:

  * Region = Unknown
  * Ship Mode = Unknown
* Clean:

  * Records not matching Invalid or Warning conditions

## Task 7 - Data Quality Report

Logic Used:

* Aggregated findings from all cleaning tasks.
* Summarized:

  * Missing values
  * Duplicate records
  * Invalid discounts
  * Date issues
  * Order/payment status issues
  * Sales/profit mismatches
  * Final record quality counts

## Task 8 - Pivot Summary Report

Logic Used:

* Pivot Tables were created from the cleaned dataset.
* Sales and Profit were aggregated using SUM().
* Order counts were calculated using COUNT().
* Profit Margin was summarized using AVERAGE().
* Sorting was applied to sales-based reports.
* Filtering was applied to exception-order reports.
* Monthly trends were generated using Order Year and Order Month.
