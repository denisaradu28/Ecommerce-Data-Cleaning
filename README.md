# E-commerce Data Cleaning

## Project Overview

This project focuses on cleaning a messy e-commerce order dataset
as part of the Nexlevr Data Analyst Internship – Quest 3.

## Objectives

- Remove duplicate records.
- Standardize inconsistent date formats.
- Correct spelling and formatting errors.
- Improve data consistency.
- Document every cleaning operation.

## Technologies Used

- Python
- Pandas
- Jupyter Notebook
- OpenPyXL

## Cleaning Results

| Metric | Result |
|---|---:|
| Original records | 103 |
| Cleaned records | 100 |
| Duplicates removed | 3 |
| Remaining duplicates | 0 |
| Column names corrected | 2 |
| Valid dates standardized | 101 |
| Invalid dates identified | 1 |
| Product names corrected | 1 |
| Category values corrected | 10 |
| Quantity typos corrected | 1 |
| Price typos corrected | 2 |
| Invalid prices identified | 2 |

## Deliverables

- `cleaned_orders.csv` – Cleaned dataset.
- `cleaning_log.csv` – Detailed log of cleaning operations.
- `cleaned_orders.xlsx` – Excel workbook containing the cleaned
  dataset and cleaning log.
- Jupyter Notebook containing the complete cleaning process.

## Assumptions and Limitations

- Dates were interpreted using the month/day/year convention.
- Conflicting duplicate orders were resolved using Quantity × Price,
  assuming no undocumented discounts.
- The quantity value "4a" was interpreted as 4.
- Missing and unrecoverable values were not artificially filled.
- Negative values were retained because their business meaning
  could not be verified.

## Conclusion

The project improves dataset consistency and removes duplicate
orders while maintaining transparency through a documented and
reproducible data cleaning process.

## Internship Acknowledgement

This project was completed as part of the **Data Analyst Internship
at Nexlevr**, specifically for **Quest 3 — Clean a Messy Dataset**.

The organisation is explicitly acknowledged for internship
verification purposes.

The project fulfils the Quest 3 objective of cleaning a messy
e-commerce order dataset by removing duplicates, standardizing
date formats, correcting typographical errors, and documenting
every cleaning operation.

The final deliverables include a cleaned dataset and a detailed
cleaning log, with remaining data quality limitations explicitly
documented.