# Part 1 – Data Cleaning and Validation

## Business Problem Summary

The retail company exported order-level sales data from multiple internal systems. The raw dataset contained several data quality issues, including inconsistent text formatting, missing values, duplicate records, date inconsistencies, invalid discounts, and business rule violations.

The objective of this project was to clean, validate, and transform the raw dataset into an analysis-ready dataset that can be used for business reporting and decision-making. Data quality checks were performed, business rules were applied, calculated fields were created, and summary reports were generated using Microsoft Excel.

---

# Dataset Description

The dataset contains **934 order records** with information related to retail sales transactions.

The dataset includes the following business fields:

- Order ID
- Order Date
- Ship Date
- Customer Name
- Segment
- Region
- State
- City
- Category
- Sub Category
- Product Name
- Ship Mode
- Quantity
- Unit Price
- Discount
- Sales
- Cost
- Profit
- Payment Status
- Order Status

The original dataset was preserved as:

```
data/raw_orders.xlsx
```

The cleaned dataset was created separately as:

```
data/cleaned_orders.xlsx
```

---

# Tools Used

The project was completed using:

- Microsoft Excel
- Excel Functions (TRIM, PROPER, IF, YEAR, TEXT, etc.)
- Conditional Formatting
- Sorting & Filtering
- Pivot Tables

---

# Cleaning Steps Performed

The following data cleaning activities were completed:

- Removed leading, trailing, and extra spaces from text fields.
- Standardized capitalization using Proper Case.
- Standardized categorical values across all text columns.
- Replaced missing Region values with **Unknown**.
- Replaced missing Ship Mode values with **Unknown**.
- Replaced missing Discount values with **0**.
- Standardized Order Date and Ship Date formats.
- Calculated Shipping Delay Days.
- Identified and removed exact duplicate records.
- Identified duplicate Order IDs with conflicting information and flagged them for review.
- Applied business validation rules.
- Created calculated columns:
  - Cleaned Discount
  - Calculated Sales
  - Calculated Profit
  - Profit Margin
  - Shipping Delay Days
  - Order Month
  - Order Year
  - Data Quality Flag

---

# Business Rules Applied

The following business rules were implemented during data preparation:

- Missing Region values were replaced with **Unknown**.
- Missing Ship Mode values were replaced with **Unknown**.
- Missing Discount values were replaced with **0**.
- Negative discount values were flagged as invalid.
- Discounts exceeding the acceptable range were flagged for review.
- Ship Date earlier than Order Date was flagged as an invalid shipping record.
- Cancelled Orders were excluded from completed sales summaries.
- Failed Payments were excluded from completed sales summaries.
- Refunded Orders were retained and summarized separately.

---

# Summary of Data Quality Issues Found

The following issues were identified and addressed:

| Issue | Action Taken |
|--------|--------------|
| Missing Region values | Replaced with Unknown |
| Missing Ship Mode values | Replaced with Unknown |
| Missing Discount values | Replaced with 0 |
| Text formatting inconsistencies | Standardized |
| Duplicate records | Removed exact duplicates |
| Duplicate Order IDs | Flagged for review |
| Invalid shipping dates | Flagged |
| Discount validation issues | Checked and flagged where applicable |

---

# Summary of Pivot Reports

The following Pivot Tables were created for business reporting:

1. Sales and Profit by Region
2. Sales and Profit by Category and Sub Category
3. Order Count by Ship Mode
4. Profit Margin by Customer Segment
5. Refunded, Cancelled and Failed Orders by Region
6. Monthly Sales Trend

These reports provide a clear summary of operational performance and sales trends.

---

# Key Business Insights

- Sales performance differs across business regions.
- Technology and Furniture contribute a significant share of revenue.
- Standard Class is the most commonly used shipping method.
- Profitability varies across customer segments.
- Cancelled and Failed Payment orders should be excluded from completed sales reporting.
- Monthly sales trends provide useful insights into seasonal demand.
- Duplicate Order IDs should be investigated before final business reporting.

---

# Assumptions and Limitations

## Assumptions

- Missing Discount values indicate no discount and were replaced with 0.
- Missing Region and Ship Mode values were categorized as Unknown.
- Duplicate Order IDs with conflicting information were retained for manual review rather than deleted.

## Limitations

- Data cleaning was performed only using the information available in the dataset.
- Conflicting duplicate records could not be resolved without additional business context.
- Business assumptions may affect a small number of records.
- External systems were not available to verify disputed records.

---

# Screenshots Included

The repository contains supporting screenshots demonstrating the completed work, including:

- Data Cleaning Process
- Duplicate Detection
- Data Quality Report
- Pivot Table Outputs
- Monthly Sales Trend
- Sales by Region Summary

---

# Conclusion

The raw retail order dataset was successfully cleaned, validated, and transformed into an analysis-ready dataset. Business rules were consistently applied, duplicate records were handled appropriately, calculated metrics were created, and summary reports were prepared. The final dataset is suitable for business reporting and further analytical tasks while maintaining transparency through documented cleaning decisions and quality checks.
