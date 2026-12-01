Comprehensive Healthcare Data Analysis

End-to-end healthcare data analysis using SQL Server, Excel, Python, and Power BI. The project joins relational data, reviews data quality, explores patient and service patterns, and presents results in an interactive dashboard.

> This README reflects the supplied presentation. It does not claim measured business impact.

## Objectives

- Combine relevant fields from nine relational tables for analysis.
- Prepare and explore the extracted dataset in Excel and Python.
- Present summary metrics and interactive breakdowns in Power BI.

## Tools and workflow

1. **SQL Server / SSMS:** Import individual CSV files as tables in the project database (called Final Project in the presentation). Extract relevant fields using INNER JOIN and LEFT JOIN queries. The visits table is the central hub and connects to other entities through foreign keys.
2. **Excel:** Review values, check duplicates, apply conditional formatting, calculate averages, and separate Emergency, Inpatient, and Outpatient records for focused analysis.
3. **Python:** Inspect and clean the dataset with Pandas; convert the visit date to datetime, check missing values and duplicates, prepare categorical fields, and assess numeric outliers with the IQR method. The presentation includes Matplotlib charts for age, correlations, payment status, service type, treatment costs, and patient counts by state and city.
4. **Power BI:** Display KPI cards and slicers, with views of patients, diagnoses, departments, cities, and treatment and medication costs.

## Database structure

The presentation specifies **nine interconnected tables**, with **visits** as the central hub. Explicitly identifiable names/entities include **visits**, **patients**, **providers**, and diagnosis- and procedure-related tables. The complete nine table names, columns, primary keys, and foreign keys are not legible in the supplied presentation. Add the verified schema or ERD before publishing.

## Dataset preparation

The Python section describes a 24-column dataset: 1 datetime, 1 floating-point, 8 integer, and 14 categorical/string columns. It reports no duplicate rows and no significant numeric outliers, so no outlier capping or trimming was needed.


## Business questions

- How are patients distributed by service type, city, state, gender, and diagnosis?
- What is the average patient age by city, and which age groups occur within each diagnosis?
- How do treatment and medication costs vary by diagnosis, procedure, department, and city?
- What is total insurance coverage by city?
- How are payment status and satisfaction distributed across the available categories?

## Findings shown in the presentation

| Measure | Reported result |
| --- | --- |
| Total patients | 5,000 |
| Medication cost | 546K; currency/unit not specified |
| Average patient age | 49 years |
| Average satisfaction rate | 3.84; scale not specified |
| Edinburgh patients | About 1.4K: 0.7K female and 0.7K male |
| Birmingham patients | About 1.2K: 0.6K of each gender |
| Sheffield patients | About 0.3K of each gender |
| Other cities | Glasgow and Leeds are reported as lowest among the cities shown |
| Gender by city | Broadly balanced male/female distribution in the chart |

These are descriptive results. Confirm units, measure definitions, satisfaction scale, and rounding against the source data or Power BI model before reuse.



