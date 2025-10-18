# SQL Inventory Optimization & Performance Analysis

## Overview
This project focuses on analyzing and optimizing inventory performance using SQL. The dataset represents inventory operations including product categories, stock levels, demand rates, fulfillment rates, lead times, and cost metrics.

The goal of this project was to build a data-driven SQL solution that identifies **stock risks**, **profitability insights**, and **reorder efficiency patterns** to support smarter decision-making in inventory management.

---

## files in Repository

- `inventory_dataset.csv` — Raw dataset (CSV format)
- `inventory_project.db` — SQL script containing all queries and logic
- `README.md` — Project documentation (this file)

---

## Project Steps
### 1. Database Setup and Data Import
- Created a new database `inventory_db` and defined a normalized table structure with relevant business columns (e.g., stock level, demand, lead time, fulfillment rate, cost parameters).  
- Loaded the raw CSV dataset into MySQL using the `LOAD DATA INFILE` command.

### 2. Data Cleaning
- Checked and removed duplicate records using `GROUP BY` and `HAVING` conditions.  
- Standardized column data types (e.g., `VARCHAR`, `DECIMAL`) to ensure data consistency.  

### 3. KPI Calculations using CTEs
- Built a **Common Table Expression (CTE)** to calculate key performance indicators:
    - **Stock Coverage Days** - number of days the current stock can meet average daily demand.  
  - **Profit per Unit** and **Total Daily Profit** - derived from pricing and cost structure.  
  - **Safety Stock** - computed using demand variability and lead time.  
- Created **category-level summaries** (average, minimum, maximum fulfillment rate) for comparison across product categories.

### 4. Advanced SQL features
- Used **Window Functions** such as `RANK()` to rank items by total daily profit within each category.  
- Applied **CASE statements** to classify inventory:
  - **Risk Flags** — e.g., `Low Stock Risk`, `Low Fulfillment Risk`, `Healthy Stock`.  
  - **Reorder Health** — compared reorder frequency with stock coverage and lead time.  
- Integrated item-level metrics with category summaries through **CTEs and JOINs** for comprehensive reporting.

---

## 📊 Insights & Results
- Identified **top-performing and underperforming items** within each category.  
- Detected **stock shortages** and **inefficient reorder patterns** using lead time vs stock coverage analysis.  
- Created a **SQL-driven framework** for continuous monitoring of:
  - Profitability  
  - Fulfillment performance  
  - Stock health and reorder efficiency 

  --- 

## Conclusion
This project demonstrates advanced SQL analytical techniques applied to supply chain and inventory data.  
By combining **CTEs**, **window functions**, and **conditional logic**, it transforms raw operational data into actionable insights, helping optimize stock levels, improve service rates, and boost overall profitability.