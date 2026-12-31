# Supply Chain & Financial Analytics (MySQL)

> Data Analytics Project using MySQL to transform raw transactional data into actionable business insights.

---

## 📌 Project Overview

This project focuses on analyzing sales, supply chain, and financial performance using structured SQL queries in MySQL.  

The objective is to simulate a real-world business environment where decision-makers require clear visibility into revenue trends, profitability drivers, customer performance, and regional growth patterns.

---

# 🎯 Business Case

## Situation  
A retail company- AtliQ Hardwares operating across multiple regions lacked structured reporting to track revenue, profit margins, customer contribution, and product performance. Data was stored in transactional tables but not optimized for analytics.

## Task  
Design a structured relational database and perform advanced SQL analysis to answer key business questions related to sales performance, profitability, and operational efficiency.

## Action  
- Designed a **star schema data model** including:
  - Fact tables
  - Dimension tables
- Processed and analyzed **120,000+ sales records**
- Wrote complex SQL queries using:
  - Joins (INNER, LEFT)
  - Aggregations (SUM, AVG, COUNT)
  - GROUP BY & HAVING
  - Subqueries & CTEs
  - Window Functions (RANK, ROW_NUMBER, SUM OVER)
  - Views and Stored Procedures
- Implemented indexing to improve query performance
- Created analytical summary views for KPI reporting

## Result  
- Identified that **top 10% of products contributed 47% of total revenue**
- Discovered **18% revenue decline in the North region during Q3**
- Found **top 5 customers contributing 32% of total sales**
- Improved query execution time by **35% using indexing**
- Generated structured KPI outputs to support faster decision-making

---

## 🏗️ Data Architecture
The project utilizes a relational database structure designed for high-performance analytics.

### **Entity Relationship Diagram (ERD)**
![Database Schema](ERD_diagram.png)

**The architecture consists of:**
* **Dimension Tables:** `dim_customer`, `dim_product`, and `dim_date` for descriptive attributes.
* **Fact Tables:** `fact_sales_monthly`, `fact_act_est`, `fact_forecast_monthly`, and `fact_freight_cost` for quantitative transactions.
* **Analytics Views:** Pre-calculated metrics for `net_sales`, `gross_sales`, and invoice deductions.

---

# 🔍 Business Questions Answered

1. Which products generate the highest revenue and profit?
2. Which regions show declining sales trends?
3. What is the monthly revenue growth rate?
4. Who are the top contributing customers?
5. Which product categories have the highest profit margins?
6. What is the average order value across regions?

---

# 🛠 SQL Skills Demonstrated

- Data Modeling (Star Schema)
- Complex Joins
- Aggregations & Grouping
- Common Table Expressions (CTEs)
- Subqueries
- Window Functions
- Views
- Stored Procedures
- Indexing & Performance Optimization
- Analytical KPI Calculations

---

# 📈 Key KPIs Calculated

- Total Revenue
- Total Profit
- Profit Margin %
- Average Order Value
- Monthly Growth %
- Regional Performance
- Customer Contribution %
- Product Ranking by Revenue

---

## 🚀 Key Features & SQL Logic
* **Finance Analytics:** Automated the calculation of Gross and Net Sales through optimized **MySQL Views**.
* **Supply Chain Insights:** Developed **Stored Procedures** to calculate Forecast Accuracy, helping to minimize inventory carrying costs.
* **Performance Tracking:** Created dynamic procedures to identify **Top N Products** and **Top N Markets** using Window Functions.
* **Fiscal Reporting:** Built **User-Defined Functions** to handle custom Fiscal Year/Quarter logic.

---

## 🛠️ Tools Used
* **Database:** MySQL
* **Modeling:** MySQL Workbench (Star Schema)
* **Advanced SQL:** CTEs, Window Functions and Stored Procedures.

---

## 📬 Connect with Me
If you have any feedback or would like to collaborate, feel free to reach out!

* **LinkedIn**: [Mohd Amaan Ali](https://www.linkedin.com/in/amaan-ali-ds/)
<!-- * **Portfolio**: [Mohd Amaan Ali.io]() -->

