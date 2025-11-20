
# HR Analytics Dashboard – End-to-End Data Analytics Project

## Overview

This project is a complete HR Analytics case study developed using **Excel, SQL, Power BI, and Tableau**. The goal is to analyze workforce data, identify attrition trends, evaluate employee demographics, and produce dashboards that help HR teams make better decisions. The project includes end-to-end data cleaning, transformation, EDA, dashboard development, and documentation.

##  Project Structure

```
HR-Analytics-Project/
│
├── README.md
│
├── data/
│   ├── raw/
│
├── sql/
│   ├── queries.sql
│   ├── SQL_Test_Document_Power_BI.sql
│   ├── SQL_Test_Document_Tableau.sql
│
├── excel/
│   ├── HR_Analytics_Dashboard.xlsx
│   ├── dashboard_screenshot.png
│
├── powerbi/
│   ├── HR_Analytics.pbix
│   └── screenshots/
│
├── tableau/
│   ├── HR_Analytics.twbx
│   └── screenshots/
├── Report/
```

## Tools & Technologies

| Tool                  | Usage                                   |
| --------------------- | --------------------------------------- |
| **Excel**             | KPI cards, charts, dashboard design     |
| **SQL**               | Data cleaning, EDA, transformations     |
| **Power BI**          | Interactive analytics and reporting     |
| **Tableau**           | Storytelling dashboard & deep analytics |
| **Python (optional)** | Additional preprocessing                |
| **GitHub**            | Version control and project hosting     |

## Project Objectives

* Identify major factors contributing to employee attrition
* Analyze workforce demographics
* Segment employees based on education, job role, age, and department
* Build interactive dashboards in Excel, Power BI, and Tableau
* Provide actionable insights for HR strategy

## Key Insights

* **Total Employees:** 1470
* **Active Employees:** 1233
* **Attrition Count:** 237
* **Attrition Rate:** 16.12%
* **Average Age:** 37

### Highest Attrition Segments

* **Age 25–34** (largest attrition group)
* **Bachelor’s degree holders**
* **Job Roles with highest attrition:**

  * Laboratory Technician
  * Sales Executive
  * Research Scientist

### Department-wise Trends

* Sales and R&D experience significantly higher attrition.

### Job Satisfaction

* Overall job satisfaction score: **2.7 / 5** (indicates low morale).

### Marital Status

* Single employees show higher attrition.

## Data Cleaning & Transformation

Performed using SQL and Excel:

* Removed duplicates
* Handled missing values
* Standardized education, role, department fields
* Created new groupings:

  * Age groups
  * Tenure buckets
  * Education levels
  * Attrition flag

Cleaned data was exported for dashboard creation.

## SQL Work Included

The **sql/** folder contains:

* **data_cleaning.sql:**
  Removes duplicates, standardizes formatting, handles missing values.

* **attrition_analysis.sql:**
  Attrition by department, age, gender, job role, education.

* **employee_segmentation.sql:**
  Creates age buckets, salary bands, department segmentation.

## Dashboards

### Excel Dashboard

Includes KPI cards, bar charts, treemap, slicers, gender comparison, and department/age breakdown.

### Power BI Dashboard

Interactive visuals with filtering, drill-down, and attrition analysis pages.

### Tableau Dashboard

Story-style visualization with deep-dive analytics.

## 🧭 How to Use This Project

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/HR-Analytics-Project.git
```

### 2. Run SQL queries

Load raw data → clean → export cleaned version.

### 3. Open dashboards

* Excel: `excel/HR_Analytics_Dashboard.xlsx`
* Power BI: `powerbi/HR_Analytics.pbix`
* Tableau: `tableau/HR_Analytics.twbx`

### 4. Explore insights

Use the documentation to understand the workflow and data logic.

## 📌 Business Recommendations

* Improve job satisfaction among key job roles.
* Focus retention efforts on employees aged **25–34**.
* Provide career growth programs for Bachelor’s-level employees.
* Address workload issues in Sales and R&D departments.
* Review compensation and work-life balance for high-attrition roles.

## Author

**Adnan Rana**
Data Analyst | Excel | SQL | Power BI | Tableau