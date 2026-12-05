# Amazon E-commerce Sales Analysis | Power BI Dashboard

Final Project - Data Analysis Diploma | Smart Investment Solution (SIS)
Instructor: Eng. Ahmed Elsabaawy

## 📊 Project Overview
Interactive Power BI dashboard to analyze Amazon e-commerce sales in India, covering revenue, profit, customer behavior, payment methods, and geographic performance.

## 📁 Dataset
- Source: Kaggle - Amazon E-commerce Dataset
- Rows: 100,000+
- Link: [Download Dataset from Google Drive]https://drive.google.com/file/d/17AZd65q2qoe5tWsZc4HINv90ZIlzG3Jf/view?usp=drive_link

## 🛠️ Tools Used
- Power BI - Dashboard & DAX
- Power Query - Data Cleaning
- Excel - Data Preparation
- GitHub - Version Control

## 🧮 DAX Measures Created
- Total Revenue = SUM(Sales[revenue])
- Total Orders = COUNTROWS(Sales)
- Avg Order Value = DIVIDE([Total Revenue], [Total Orders])
- Avg Rating = AVERAGE(Sales[rating])
- Return Rate = DIVIDE(COUNTROWS(FILTER(Sales, Sales[status]="Returned")), [Total Orders])

## 📑 Dashboard Pages
### 1. Overview
KPIs, Total Revenue by Category, Revenue Trend by Month, Top Products.

### 2. Location & Brand Analysis
Sales by City (Map), Top Brands, Rating by Category, Customer Distribution.

## 💡 Key Insights
- Electronics is the highest revenue category.
- Credit Card / UPI are the most used payment methods.
- Maharashtra & Delhi are the top states in sales.
- Discounts have a positive impact on sales volume.

## 🚀 How to Use
1. Download the .pbix file from this repository.
2. Open it with Power BI Desktop.

## 👤 Author
Mahmoud Mohamed
