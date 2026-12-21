# Healthcare Data Analytics & Patient Monitoring System

## Project Overview
The **Healthcare Data Analytics & Patient Monitoring System** is an interactive business intelligence project built in **Microsoft Power BI** to analyze hospital patient demographics, admission types, length of stay, and readmission risks. Designed across two cohesive dashboard pages, this solution enables healthcare teams and administrators to monitor clinical operations, identify high-risk patient cohorts, and improve resource planning.

---

## Key Features & Dashboard Pages

### 1. Patient Demographics & Overview (`project_dashboards.pbix`)
* **Length of Stay KPI:** Displays average hospital stay duration (`time_in_hospital`) dynamically filtered by patient age group.
* **Demographic Breakdown:** Compares patient encounter volumes across **Gender**, **Race**, and **Age Brackets** (`[0-10)` to `[90-100)`).
* **Hospital Stay & Readmission Distribution:** Tracks encounter counts by length of stay and categorizes readmission outcomes (`NO`, `>30` days, `<30` days).
* **Interactive Slicing:** Features a tile slicer for quick filtering by age cohort.

### 2. Hospital Analytics & Admission Trends (`Hospital_Analytics.pbix`)
* **Executive KPI Summary:** Highlights total patient encounters, unique patients, and admission metrics at a glance.
* **Admission & Discharge Insights:** Analyzes **Admission Type** distribution, **Emergency Admission** volumes, and **Patient Discharge** patterns.
* **Stay Duration & Readmission Analysis:** Monitors overall **Hospital Stay Duration** trends alongside **Readmission Status** proportions (`NO`, `>30`, `<30`).
* **Multi-Dimension Filtering:** Includes interactive slicers for **Gender**, **Age**, **Race**, and **Readmission Status**.

---

## Tools & Technologies
* **Microsoft Power BI Desktop:** Interactive visualizations, custom themes, and dashboard layout design.
* **Power Query:** Data cleaning, transformation, and standardization of clinical encounter records.
* **DAX (Data Analysis Expressions):** Aggregations and calculated KPI metrics.

---

## Dashboard Previews

### Dashboard 1: Patient Demographics & Overview
![Dashboard 1](dashboard1.png)

### Dashboard 2: Hospital Analytics & Admission Trends
![Dashboard 2](dashboard2.png)

---

## How to Use
1. Download the `.pbix` files (`project_dashboards.pbix` and `Hospital_Analytics.pbix`) from this repository.
2. Open them in **Microsoft Power BI Desktop**.
3. Use the interactive slicers and chart visuals to filter metrics by age group, gender, race, or readmission status.
