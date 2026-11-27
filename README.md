# Company Employee Data Analysis & Cleaning (Pandas)

A comprehensive data cleaning, transformation, and business reporting pipeline built using **Python** and **Pandas** on a 500-employee corporate dataset.

## Project Workflow & Key Tasks
1. **Data Inspection:** Loaded `company_data.csv` (500 records, 7 features) and audited data types and missing values.
2. **Missing Value Imputation:** Imputed missing `Salary` records using the company-wide **median ($72,500)** to prevent outlier skew, and filled missing `Bonus` entries with **0**.
3. **String Manipulation:** Split `Employee_Name` into `First_Name` and `Last_Name` columns and removed the original column.
4. **Multi-Condition Filtering:** Extracted the `Senior_IT` cohort (IT department employees with > 8 years of experience — **77 employees**).
5. **Feature Engineering (Performance Mapping):** Categorized `Evaluation_Score` into `High` (> 80), `Medium` (50–80), and `Low` (< 50).
6. **Departmental Aggregation:** Computed total salary expenses and average evaluation scores per department using `groupby()`.
7. **Top Earners & Conditional Updates:** Identified the top 5 highest-paid employees and applied a **10% salary raise** exclusively to the `Sales` department using `.loc`.
8. **Data Export:** Exported the final cleaned dataset to `final_employee_report.csv`.

## Technologies Used
- Python, Pandas
