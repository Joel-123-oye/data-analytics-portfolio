# Adult Census Income Data Analysis

## Project Overview

This project explores the UCI Adult Census Income dataset through data cleaning, exploratory data analysis (EDA), and an interactive Excel dashboard.

The goal was to prepare a reliable dataset, examine income patterns across demographic and employment variables, and present the findings in a dashboard that makes the results easier to understand.

## Problem Statement

Income patterns can vary across factors such as age, education, occupation, and working hours. This project examines these relationships using census data to identify patterns and communicate useful findings.

## Dataset Information

- **Source:** [UCI Adult Census Income Dataset](https://archive.ics.uci.edu/dataset/2/adult)
- **Original records:** 32,561
- **Cleaned records:** 32,537
- **Columns:** 15
- **Target variable:** Income

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Microsoft Excel

## Project Workflow

### 1. Data Cleaning and Preparation

The dataset was inspected and prepared before analysis.

Key activities:
- Examined the dataset structure and data types.
- Identified missing values in `workclass`, `occupation`, and `native_country`.
- Replaced missing categorical values with `Unknown`.
- Removed 24 duplicate records.
- Checked categorical values and numerical columns.
- Exported the cleaned dataset.

**Cleaning results:**
- Original records: 32,561
- Duplicate records removed: 24
- Final records: 32,537
- Final columns: 15
- Missing values remaining: 0
- Duplicate records remaining: 0

### 2. Exploratory Data Analysis (EDA)

The cleaned dataset was explored to understand income distribution and examine patterns across demographic and employment variables.

Areas analysed:
- Income distribution
- Age distribution
- Education level and income
- Working hours and income
- Occupation and income
- Capital gains and capital losses

### 3. Interactive Excel Dashboard

An interactive dashboard was developed in Microsoft Excel to present the analysis visually.

Dashboard features:
- KPI cards showing total records, income distribution, and average weekly working hours.
- PivotTables and PivotCharts.
- Income, age, education, occupation, and working-hours analysis.
- Slicers for income, education, occupation, and age to explore the data interactively.

## Key Findings

- **Income distribution:** 75.91% of individuals earn at or below $50K, while 24.09% earn above $50K.
- **Age distribution:** The 26–35 age group has the highest representation in the dataset.
- **Education and income:** Individuals with Doctorate degrees have a 74.09% share earning above $50K, followed by Professional School at 73.44%.
- **Working hours:** Individuals earning above $50K work an average of 45.47 hours per week, compared with 38.84 hours for those earning at or below $50K.
- **Occupation:** Executive-managerial occupations recorded the highest proportion of individuals earning above $50K.

These findings describe patterns in the dataset and do not establish cause and effect.

## Business Relevance

The findings provide a clearer view of how income is distributed across education, occupation, age, and working hours. Such insights can support workforce analysis, income reporting, and further investigation into factors associated with earnings.

## Project Files

| File | Description |
|---|---|
| `Task_1_Data_Cleaning_Project.ipynb` | Data cleaning and preparation notebook |
| `Adult_Census_Income_EDA.ipynb` | Exploratory data analysis notebook |
| `adult_cleaned.csv` | Cleaned dataset |
| `Adult_Census_Income_Dashboard.xlsx` | Interactive Excel dashboard |
| `README.md` | Project documentation |

## Conclusion

This project brought together data cleaning, exploratory analysis, and dashboard development into one complete analytical workflow. It demonstrates how raw data can be prepared, explored, and presented to communicate meaningful findings.

