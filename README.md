# Restaurant Sales Data Cleaning (Power Query / Power BI)

A structured data cleaning and preprocessing project built entirely in **Power Query Editor within Microsoft Power BI**, transforming raw restaurant sales records into a clean, analysis-ready dataset for reporting and business intelligence.

## Project Objectives
- Profile raw restaurant transaction records using Power Query Column Quality, Column Distribution, and Column Profile tools to spot missing, error, and inconsistent values.
- Remove duplicate orders and standardize text formatting (category names, menu item labels, and payment/order modes).
- Enforce accurate column data types for dates, quantities, unit prices, and total sales amounts.
- Validate calculated totals and filter out invalid or anomalous records before loading the table into the Power BI data model.

## Power Query Data Cleaning Workflow
1. **Data Ingestion & Profiling:** Imported the raw restaurant sales source into **Power Query Editor** and enabled **Column Quality** and **Column Profile** to inspect null percentages, distinct counts, and data anomalies.
2. **Handling Nulls & Errors:** Filtered out blank rows, replaced missing or invalid placeholder values using **Replace Values**, and resolved type conversion errors.
3. **Deduplication:** Applied **Remove Duplicates** on transaction identifiers/records to prevent double-counted orders and inflated revenue figures.
4. **Text & Date Standardization:** Used **Trim**, **Clean**, and **Capitalize Each Word** (or **Uppercase**/**Lowercase**) transformations to normalize categorical text fields, and standardized date/time formats.
5. **Data Type Enforcement & Validation:** Explicitly assigned final column data types (Date, Whole Number, Decimal Number/Currency, Text) and verified the **Applied Steps** pipeline before selecting **Close & Apply**.

## Repository Structure
- **Raw Dataset:** Original uncleaned restaurant sales source file
- **Power BI File (`.pbix`):** Contains the complete Power Query (`M`) transformation pipeline under **Applied Steps** and the cleaned output table
- **README.md:** Project documentation and data preparation workflow

## Tools Used
- **Data Cleaning & ETL:** Power Query Editor (Microsoft Power BI Desktop)
- **Version Control:** Git & GitHub
