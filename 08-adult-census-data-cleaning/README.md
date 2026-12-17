# Adult Census Income Data Analysis

## Project Overview

This project explores the UCI Adult Census Income dataset through data cleaning and preparation, exploratory data analysis (EDA), and an interactive Excel dashboard.

The objective is to prepare a reliable dataset, investigate income distribution, identify patterns across demographic and employment variables, and communicate findings clearly.

## Dataset

- **Source:** [UCI Adult Census Income Dataset](https://archive.ics.uci.edu/dataset/2/adult)
- **Original records:** 32,561
- **Final cleaned records:** 32,537
- **Columns:** 15
- **Target variable:** Income

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Microsoft Excel

## Work Completed

### 1. Data Cleaning and Preparation

- Inspected the dataset structure and data types.
- Identified and handled missing values in categorical columns.
- Removed 24 duplicate records.
- Checked categorical values for consistency.
- Validated numerical columns and data types.
- Exported the cleaned dataset.

**Cleaning results:** 32,537 rows and 15 columns remained; no missing values or duplicate records remained in the cleaned dataset.

### 2. Exploratory Data Analysis

The analysis covered:

- Income distribution
- Age distribution
- Education level and income
- Working hours and income
- Occupation and income
- Capital gains and capital losses
- Extreme capital gain and loss values

### 3. Interactive Excel Dashboard

- Created KPI cards.
- Built PivotTables and PivotCharts.
- Visualised income, age, education, occupation, and working hours.
- Added slicers for income, education, occupation, and age.

## Selected Findings

- Approximately 75.91% of individuals earn at or below $50K, while 24.09% earn above $50K.
- The 26–35 age group has the highest representation.
- Individuals earning above $50K work an average of 45.47 hours per week, compared with 38.84 hours for those earning at or below $50K.
- Executive-managerial occupations recorded the highest proportion earning above $50K.

These are descriptive patterns in the dataset and do not establish cause and effect.

## Project Files

After copying the files from the original `adult-census-data-cleaning` repository into this folder, the folder should contain:

| File | Description |
|---|---|
| `Task_1_Data_Cleaning_Project.ipynb` | Data cleaning and preparation notebook |
| `Adult_Census_Income_EDA.ipynb` | Exploratory data analysis notebook |
| `adult_cleaned.csv` | Cleaned dataset |
| `Adult_Census_Income_Dashboard.xlsx` | Interactive Excel dashboard |
| `README.md` | Project documentation |

## Conclusion

This project demonstrates a complete analytical workflow, from data preparation and validation to exploratory analysis and dashboard reporting.
