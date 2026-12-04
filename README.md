# California Housing Market Analysis

## Project Overview
An Exploratory Data Analysis (EDA) project focused on understanding housing market patterns in California using Python.

The project explores housing characteristics, income levels, geographical patterns, and their relationships with median house values.

## Dataset
- **Dataset:** California Housing
- **Total Records:** 20,640
- **Original Features:** 10
- **Target Variable:** `median_house_value`

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow
1. Data Loading and Initial Inspection
2. Data Quality Assessment
3. Missing Value Analysis and Imputation
4. Outlier Detection using the IQR Method
5. Feature Engineering
6. Correlation Analysis
7. Exploratory Data Analysis (EDA)
8. Geographical Data Visualization
9. Income Segmentation
10. Final Insights and Data Export

## Data Cleaning
- Identified 207 missing values in `total_bedrooms`.
- Imputed missing values using the median.
- Detected potential outliers using the IQR method.
- Retained outliers instead of automatically removing them.

## Feature Engineering
Created the following features:
- `rooms_per_household`
- `bedrooms_per_room`
- `population_per_household`
- `income_group`

## Key Findings
- `median_income` showed the strongest positive correlation with `median_house_value` (approximately 0.69).
- Inland areas had the lowest median house values among the ocean proximity categories.
- Higher income groups showed progressively higher median house
