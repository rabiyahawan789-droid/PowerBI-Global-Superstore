# 📊 Global Superstore Sales Analytics (End-to-End Power BI Project)

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black) ![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge) ![Skills](https://img.shields.io/badge/Skills-DAX%20|%20Data%20Modeling%20|%20Storytelling-blue?style=for-the-badge)

## 🚀 Executive Summary
Designed an advanced Business Intelligence dashboard to analyze sales trends from **2014 to 2017**.
Moving beyond simple reporting, this project focuses on **Strategic Decision Making**—identifying high-value customer segments, regional hotspots, and profitability drivers.

**The Goal:** To transform raw transaction data into an interactive executive report that answers: *"Where is the money coming from, and how are we growing?"*

---

## 📸 Dashboard Preview
![Dashboard Preview](dashboard_preview.PNG)
*(Note: View the full interactive report by downloading the .pbix file)*

---

## 📈 Key Business Results (The Impact)
My analysis of **10,000+ orders** revealed the following critical insights for stakeholders:

### 1. Financial Health 💰
* **Total Sales:** Generated **$230M** in revenue over the 4-year period.
* **Profitability:** Achieved a total profit of **$286.40K** with a sustainable **Profit Margin of 12.47%**.
* **Volume:** Successfully processed over **10K Orders** globally.

### 2. Market Strategy 🌍
* **Top Region:** **North America** dominates total sales, highlighting it as the primary revenue-driving market.
* **Best Customer Group:** The **Consumer Segment** contributes the highest profit, identifying it as the most valuable target audience for future campaigns.

### 3. Growth Trends 📅
* **Seasonality:** Sales show a consistent **upward trend toward year-end**, indicating strong seasonal demand in Q4 (Holiday Season).
* **Sustainability:** Consistent Year-over-Year (YoY) growth suggests effective sales and operational strategies are in place.

---

## 🛠️ Technical Implementation
I handled the entire BI lifecycle from ETL to Visualization:

### 1. Data Modeling (Star Schema)
* **Transformation:** Used Power Query to decompose a flat CSV file into a normalized **Star Schema** with **1 Fact Table** (`Orders`) and **2 Dimension Tables** (`Customers`, `Location`).
* **Optimization:** Removed redundancy by creating unique keys (`LocationID`, `CustomerID`) to establish efficient One-to-Many relationships.

### 2. Advanced DAX (Time Intelligence)
* **Dynamic Date Table:** Created a dedicated Date table using DAX to drive time-based calculations.
* **Key Measures:**
    * **Performance KPIs:** `Total Sales`, `Total Profit`, `Profit Margin %`.
    * **Time Intelligence:** Used `CALCULATE` and `SAMEPERIODLASTYEAR` to derive `Sales Last Year` and `YoY Growth %`.

### 3. Visualization Strategy
* **KPI Cards:** Immediate visibility of high-level metrics (Sales, Profit, Margin).
* **Area Charts:** Visualizing the growth trend over the 4-year period.
* **Geospatial Analysis:** Interactive map to pinpoint high-value regions.

---

## 🛠️ Tools & Technologies Used
* **Power BI:** For creating interactive dashboards and data visualization.
* **Power Query:** For ETL (Extract, Transform, Load) processes and data cleaning.
* **DAX (Data Analysis Expressions):** For creating complex measures and time intelligence calculations.
* **Excel:** For initial data exploration and validation.

---
### 📬 Connect with me

* **LinkedIn:** [www.linkedin.com/in/rabiya-usman-081bb6263]
