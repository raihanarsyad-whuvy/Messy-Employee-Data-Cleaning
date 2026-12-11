
from pathlib import Path
from datetime import date

project_dir = Path.cwd().parent
readme_path = project_dir / "README.md"

readme_content = """
# Messy Employee Dataset Cleaning

## 1. Project Overview

This project focuses on cleaning and improving the quality of a
messy employee dataset using Python and Pandas.

The objective is to identify data quality issues, standardize
inconsistent values, handle missing data, validate records,
and produce a reliable cleaned dataset.

## 2. Business Understanding

Employee data is an important asset for HR analytics and
organizational decision-making.

Inaccurate, incomplete, or inconsistent employee records can
reduce the reliability of HR reports and business insights.

This project addresses those challenges through a structured
data cleaning workflow.

## 3. Dataset Overview

- Dataset: Messy Employee Dataset
- Source: https://www.kaggle.com/datasets/desolution01/messy-employee-dataset
- Original Records: 1,020
- Original Columns: 12
- Tool: Python, Pandas, NumPy, Jupyter Notebook

## 4. Data Quality Assessment

Initial inspection identified the following issues:

- Missing values in Age and Salary.
- Join_Date stored as text.
- Phone values stored as numeric data in the original dataset.
- Negative phone values requiring source verification.
- Potential whitespace and capitalization inconsistencies.
- Email format requiring validation.

## 5. Data Cleaning Process

### 5.1 Data Loading
- Inspected file encoding.
- Detected CSV delimiter.
- Reloaded the dataset with explicit dtype definitions.

### 5.2 Text Standardization
- Removed leading and trailing whitespace.
- Standardized category capitalization.
- Standardized email addresses to lowercase.

### 5.3 Date Conversion
- Converted Join_Date into datetime format.
- Used errors='coerce' to identify invalid dates.

### 5.4 Missing Value Treatment
- Filled missing Age values using the median.
- Filled missing Salary values using the median.
- Created indicators to identify imputed records.

### 5.5 Phone Number Investigation
- Converted phone values into text.
- Preserved original phone values.
- Flagged suspicious negative values.
- Avoided inventing or assuming corrected phone numbers.

### 5.6 Data Validation
- Checked duplicate records.
- Checked Employee_ID uniqueness.
- Validated email formatting.
- Reviewed remaining missing values.

## 6. Data Quality Audit

The final audit includes:

- Dataset dimensions.
- Missing value summary.
- Duplicate record checks.
- Date validation.
- Email validation.
- Suspicious phone number tracking.
- Missing value imputation tracking.

Refer to:
- data/cleaned/employee_data_audit_report.csv
- data/cleaned/employee_cleaning_summary.csv

## 7. Key Findings

The original dataset contains 1,020 employee records and 12 columns.

The initial inspection identified:
- 211 missing Age values.
- 24 missing Salary values.
- 235 missing cells in total.
- No duplicate full rows.
- Negative values across the Phone column.

All missing Age and Salary values were imputed using their respective medians.

Phone values were retained and flagged for further investigation
because their original values could not be reliably reconstructed.

## 8. Limitations

- Phone number accuracy cannot be confirmed without the original source.
- Email validation checks syntax, not whether an address is active.
- Median imputation may reduce natural variation in the data.
- Department and region labels require business confirmation.

## 9. Conclusion

The project demonstrates a structured data cleaning workflow
using Python and Pandas.

The resulting dataset is more consistent and suitable for
further exploratory analysis, subject to the documented
limitations and outstanding phone number verification.

## 10. Tools and Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook
- CSV

## 11. Project Structure

```text
Messy-Employee-Data-Cleaning/
├── data/
│   ├── raw/
│   └── cleaned/
├── notebooks/
│   └── employee_data_cleaning.ipynb
├── reports/
├── README.md
└── requirements.txt
```

## 12. Dataset Source

Kaggle:
https://www.kaggle.com/datasets/desolution01/messy-employee-dataset
"""

readme_path.write_text(readme_content.strip(), encoding="utf-8")

print("README created successfully!")
print("Location:", readme_path.resolve())
print("File exists:", readme_path.exists())
https://roadmap.sh/projects/clean-csv