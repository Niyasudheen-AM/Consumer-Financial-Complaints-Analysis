# Consumer Financial Complaints Analytical Pipeline

##  Project Overview
This project involves a comprehensive end to end data analysis of over **63,000 consumer financial complaints**. The goal was to transform unstructured regulatory data into actionable business intelligence using a full stack data approach. By building a complete pipeline from raw data ingestion in Python to advanced logic in SQL and executive visualization in Power BI I identified critical operational bottlenecks and seasonal trends affecting consumer satisfaction.

##  Tech Stack & Tools
* **Data Engineering:** Python (Pandas, NumPy) 
* **Database Management:** MySQL (Advanced Joins, Window Functions) 
* **Data Visualization:** Matplotlib, Seaborn, Power BI (DAX, Data Modeling) 
* **Process:** ETL, Exploratory Data Analysis (EDA), Feature Engineering 

##  The Pipeline Architecture

### 1. Ingestion & Preprocessing (Python)
* **Data Cleaning:** Handled structural inconsistencies, normalized date formats, and managed high null categorical fields across 63K+ records.
* **Feature Engineering:** Architected a custom mapping script to aggregate 50+ states into **Census Regions**, enabling high level geographic trend analysis.

### 2. Deep-Dive Analytical Processing (SQL)
* **Database Design:** Migrated the cleaned dataset into MySQL for structured querying.
* **Advanced Logic:** Utilized **Window Functions (`DENSE_RANK`)** to isolate and rank the top 3 friction points for every financial product category.
* **Efficiency:** Integrated multi table joins and aggregations to structure data for seamless BI integration.

### 3. Insights & Reporting (Power BI)
* **Executive Dashboards:** Designed a 3 page interactive suite focused on operational health and KPI tracking.
* **Data Modeling:** Implemented custom **DAX measures** to automate the calculation of Timely Response Rates and Resolution Latency.

##  Key Findings & Business Impact
* **Seasonal Surge:** Identified a recurring **15% volume surge in July**, providing a data backed roadmap for seasonal staffing optimization.
* **Friction Analysis:** Pinpointed **Checking/Savings** and **Credit Reporting** as the primary drivers of dissatisfaction.
* **Operational Gaps:** Isolated specific "Company Tiers" struggling with response latency, highlighting potential regulatory risks.

 Connect with Me

LinkedIn: linkedin.com/in/niyasudheenam/ 

GitHub: github.com/Niyasudheen-AM
