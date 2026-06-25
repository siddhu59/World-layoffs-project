# 🌍 SQL Data Cleaning Project – Global Layoffs Dataset

## 📖 Project Overview

This project demonstrates a complete SQL data cleaning workflow using a real-world layoffs dataset in MySQL. The focus was on improving data quality by identifying duplicate records, handling missing values, standardizing inconsistent data, and preparing the dataset for further analysis.

---

##  Objectives

- Preserve raw data using a staging table.
- Remove duplicate records.
- Standardize inconsistent values.
- Handle missing data.
- Convert data into appropriate data types.
- Remove unnecessary records.
- Prepare a clean dataset for analysis.

---

##  SQL Concepts Used

- CREATE TABLE
- INSERT INTO
- ALTER TABLE
- UPDATE
- DELETE
- Window Functions (`ROW_NUMBER()`)
- Common Table Expressions (CTEs)
- Self JOIN
- NULL Handling
- String Functions (`TRIM()`)
- Date Functions (`STR_TO_DATE()`)

---

## 📋 Data Cleaning Steps

### ✅ Created a Staging Table
- Preserved the original dataset before cleaning.

### ✅ Removed Duplicate Records
- Used the `ROW_NUMBER()` window function to identify duplicate rows.
- Deleted duplicate records while keeping the first occurrence.

### ✅ Standardized Data
- Converted blank values to NULL.
- Filled missing industry values using a self join.
- Standardized inconsistent industry names.
- Removed trailing periods from country names.
- Converted text dates into SQL DATE format.

### ✅ Cleaned the Dataset
- Removed rows where both `total_laid_off` and `percentage_laid_off` were NULL.
- Dropped temporary helper columns after cleaning.

---

## Outcome

Successfully transformed the raw layoffs dataset into a clean and consistent dataset ready for exploratory data analysis.

---

##  Tools Used

- MySQL
- MySQL Workbench
- SQL

---

## 👨‍💻 Author

**Siddhu Kathi**
