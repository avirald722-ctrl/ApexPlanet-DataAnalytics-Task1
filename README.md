# ApexPlanet-DataAnalytics-Task1
ApexPlanet 60-Day Data Analytics Internship - Task 1: Data Immersion & Wrangling

## Project Overview
This repository contains the data profiling, cleaning, and feature engineering work completed for Task 1 of the ApexPlanet 60-Day Data Analytics Internship using `ApexPlanet_DataAnalytics_Dataset.xlsx` (`Sales_Dataset` sheet).

## Data Quality Issues Identified
* **Dataset Size (Raw):** 1,000 rows × 12 columns
* **Missing Values:** 20 missing values in `Age` and 13 missing values in `City`
* **Duplicates:** 0 exact duplicate rows, 8 duplicate `Order_ID` values
* **Data Types:** `Order_Date` stored as a string (`object`/`str`) instead of `datetime`; `Age` stored as `float64`
* **Outliers:** 19 statistical outliers in `Total_Sales` (above the IQR upper bound of ₹438,707.26), representing valid high-value bulk orders

## Cleaning & Feature Engineering Steps
* Converted `Order_Date` to standard `datetime` format
* Imputed missing `Age` values with the median (41) and converted to `int`
* Filled missing `City` values with `'Unknown'`
* Removed 8 duplicate `Order_ID` records (final dataset: **992 rows × 19 columns**, 0 missing values)
* Added 7 new analytical columns: `Is_Sales_Outlier`, `Order_Year`, `Order_Month`, `Order_Month_Name`, `Order_Quarter`, `Age_Group`, and `Order_Value_Tier`
* Exported the cleaned dataset to `ApexPlanet_Cleaned_Sales_Dataset.csv`

## Repository Contents
* `Task1_Data_Immersion_and_Wrangling.ipynb` — Python/Pandas notebook for profiling, cleaning, and feature engineering
* `ApexPlanet_Cleaned_Sales_Dataset.csv` — Final analysis-ready dataset (992 × 19)
