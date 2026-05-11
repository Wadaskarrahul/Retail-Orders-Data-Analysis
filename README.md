# 📊 Retail Orders Data Analysis

## 📝 Project Overview
This project analyzes a retail dataset to uncover insights related to sales, profit, discounts, and regional performance. The dataset was cleaned, transformed, and stored in SQL Server for efficient querying and analysis.

---

## 🚀 Technologies Used
- Python (Pandas, NumPy)
- SQL (SQL Server)
- SQLAlchemy / pyodbc
- Jupyter Notebook

---

## 🎯 Objective
- Clean and preprocess raw data
- Store structured data in SQL Server
- Perform analysis using SQL queries
- Generate business insights

---

## 🔧 Data Cleaning Steps
- Handled missing values (`NaN`, "unknown", "Not Available")
- Converted data types (dates, numeric fields)
- Removed duplicates
- Standardized categorical values

---

## 🔄 Data Transformation
- Created calculated columns:
  - `discount = list_price * discount_percent * 0.01`
- Fixed floating-point precision issues using rounding

---

## 🗄️ Database Integration
- Connected Python to SQL Server using SQLAlchemy
- Created table using DDL
- Inserted cleaned dataset into SQL Server

---

## 📊 Analysis Performed
- Sales by Region
- Profit by Category
- Discount vs Profit relationship
- Top-selling products

---

## 📈 Key Insights
- High discounts reduce profit margins
- Certain regions generate higher sales consistently
- Few categories contribute majority of revenue
- Data quality directly impacts insights

---

## 💡 Conclusion
This project demonstrates end-to-end data analysis including data cleaning, transformation, database integration, and insight generation.

---
