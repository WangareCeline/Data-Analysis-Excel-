# Data-Analysis-Excel-
## 1. Data Issues Found
 
Exact Duplicate Rows: 1 row was identified as an exact duplicate across all columns and removed to ensure data integrity and accurate aggregation.

Suspicious UnitPrice: 3 transactions contained a UnitPrice value that was less than or equal to zero, indicating likely data entry errors or returns.

Excessive Discount: 7 transactions had a DiscountPct greater than the mandated cap of 30%.

Invalid RequiredDate: 51 rows were found where the RequiredDate was chronologically earlier than the OrderDate.

## 2. Cleaning Rules Applied

Data Type Conversion: All date fields (OrderDate, RequiredDate) were converted to the Short Date format. All monetary and quantity fields were converted to Currency and Number formats respectively.

Missing Values (Imputation): Missing values in the City, Salesperson, and Channel fields were imputed with the label "Unknown" to allow for analysis without excluding the transactions.

UnitPrice Correction: Suspicious UnitPrice values (≤0) were imputed by replacing the negative/zero value with the value *-1.

Discount Cap: DiscountPct values exceeding 30% were capped at the maximum allowable discount of 30% (0.3).

RequiredDate Correction: The RequiredDate was equated to the OrderDate where the original date was invalid.

## 3. Key Assumptions Made
   
Duplicate Definition: Duplicates were defined strictly as exact matches across all columns in the raw data table.

Minimum Lead Time: 7 days was used as the standard, non-negotiable minimum lead time for all corrected RequiredDate entries.

Price Imputation: It was assumed that imputing negative/zero prices with the value*-1 provides a more representative value than simply removing the record, thus preserving the quantity and cost data.

Discount Cap Policy: The business policy for excessive discounts was interpreted as a hard cap; discounts above 30% were reduced to 30% rather than flagged and removed.
