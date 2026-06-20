# Mini-Project
# 🛒 Retail Store Sales Analysis Using Excel and Power BI

## 📌 Project Overview
This project focuses on cleaning, transforming, and analyzing retail store transaction data using Microsoft Excel and creating an interactive Power BI dashboard to derive meaningful business insights.

The project demonstrates the complete data analytics workflow, from raw data preprocessing to dashboard creation and business recommendations.

---

## 🎯 Project Objectives
- Clean and preprocess raw retail transaction data.
- Analyze sales performance across product categories.
- Study customer purchasing behavior and payment preferences.
- Create interactive dashboards using Power BI.
- Generate business insights and recommendations for decision-making.

---

## 📂 Dataset Information
**Domain:** Retail Sales Analytics

**Timeline:** 2022 – 2025

**Dataset Includes:**
- Transaction ID
- Customer ID
- Product Category
- Product Name
- Price Per Unit
- Quantity
- Total Sales
- Payment Method
- Purchase Location
- Transaction Date
- Discount Applied

---

## 🛠 Tools & Technologies Used

### Microsoft Excel
- Data Cleaning
- Data Transformation
- Pivot Tables
- Data Validation
- Conditional Formatting

### Power BI
- Power Query
- Data Modeling
- DAX Measures
- Dashboard Development
- Interactive Reports

---

## 🧹 Data Preprocessing

### Tasks Performed
✔ Removed duplicate records

✔ Handled missing values

✔ Corrected inconsistent category names

✔ Standardized date formats

✔ Created calculated columns

✔ Filtered invalid records

✔ Generated Pivot Tables for preliminary analysis

---

## ⭐ Fact and Dimension Tables

### Fact Table
- Fact_Sales

### Dimension Tables
- Dim_Customer
- Dim_Product
- Dim_Payment
- Dim_Location
- Dim_Date

---

## 📊 Power BI Dashboard Features

### KPI Cards
- Total Sales
- Total Transactions
- Total Quantity Sold
- Average Sales

### Visualizations
- Sales by Category (Bar Chart)
- Monthly Sales Trend (Line Chart)
- Payment Method Distribution (Pie Chart)
- Online vs In-Store Sales (Donut Chart)
- Discount Analysis (Stacked Bar Chart)
- Detailed Transaction Table

### Interactive Features
- Slicers
- Drill-Down
- Cross Filtering
- Bookmarks
- Reset Filters Button

---

## 📈 DAX Measures

```DAX
Total Sales = SUM('Retail'[Total Spent])

Total Transactions = COUNT('Retail'[Transaction ID])

Total Quantity = SUM('Retail'[Quantity])

Average Sales = AVERAGE('Retail'[Total Spent])

Online Sales =
CALCULATE([Total Sales],
'Retail'[Location]="Online")

InStore Sales =
CALCULATE([Total Sales],
'Retail'[Location]="In-store")
