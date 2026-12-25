# Data Cleaning: Dirty Cafe Sales

**Oasis Infobyte Internship (SIP) | Track: Data Analytics | Level 1, Task 3: Cleaning Data**

## Overview
This project takes a deliberately messy cafe sales dataset (10,000 transactions) and turns it into a clean, analysis-ready dataset. Every cleaning decision is documented in the notebook with a written justification.

## Dataset
**Cafe Sales - Dirty Data for Cleaning Training** (Kaggle). Download `dirty_cafe_sales.csv` and place it in this folder.

| Column | Description |
|---|---|
| Transaction ID | Unique ID of each sale |
| Item | Menu item sold |
| Quantity | Units sold |
| Price Per Unit | Price of one unit |
| Total Spent | Quantity x Price Per Unit |
| Payment Method | Cash / Credit Card / Digital Wallet |
| Location | In-store / Takeaway |
| Transaction Date | Date of sale |

## Problems found
- Missing values stored as real nulls **and** as placeholder text (`ERROR`, `UNKNOWN`)
- All columns loaded as text (numeric and date columns had the wrong type)
- Large gaps in `Payment Method` and `Location`
- Inconsistent text formatting and possible duplicate transactions

## Cleaning steps
1. **Data quality report:** nulls, placeholders, duplicates, dtypes and unique values per column
2. **Standardisation:** trimmed whitespace, converted placeholders to `NaN`, consistent label casing
3. **Type correction:** numeric columns to numbers, dates to datetime, text to categories
4. **Duplicates:** removed on `Transaction ID`
5. **Missing data (justified per column):**
   - Price filled from the item's usual menu price
   - Total / Quantity / Price recovered using `Total = Quantity x Price`
   - Item recovered from price only when the price identifies a single item
   - `Payment Method` and `Location` labelled `Unknown` rather than filled with the mode
   - Rows with no recoverable date or numeric data dropped
6. **Outliers:** IQR and Z-score; flagged values were valid business cases and retained
7. **Before vs. after summary table**
8. **Saved** `cleaned_cafe_sales.csv`

## Tech stack
Python, pandas, numpy, matplotlib, seaborn, Jupyter Notebook

## How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook cleaning_data.ipynb
```
Place `dirty_cafe_sales.csv` in the same folder, then run all cells. The cleaned file is written to `cleaned_cafe_sales.csv`.

## Files
- `cleaning_data.ipynb`: full cleaning notebook
- `cleaned_cafe_sales.csv`: cleaned output (created after you run the notebook)
- `screenshots/`: screenshots of key outputs (add yours)
- `README.md`: this file

## Author
Lakha Dino | BS IT, University of Sindh Jamshoro | Data Analytics Intern, Oasis Infobyte
