# Healthcare Patient Analytics — SQL Project

Built with SQL Server 2025 | SQL | Relational Data | Data Source: Synthetically Generated

## About the Project

This project engineers a production-style analytical SQL solution built entirely in SQL Server, designed to model, query, and analyze healthcare patient data across visits, diagnoses, doctors, and billing into a clean, analytics-ready relational schema. The dataset was synthetically generated to reflect realistic hospital operations including patient demographics, visit records, clinical diagnoses, and billing data across multiple departments and specializations.

The solution was architected across five relational tables, each serving a specific role in the data model — from patient demographics to clinical outcomes. Every query was engineered using SQL Server native capabilities including multi-table joins, CTEs, window functions, self joins, date functions, and CASE WHEN segmentation — demonstrating a real-world healthcare analytics workflow from schema design to business insight generation.

---

## Tools and Technologies Used

| Tool | Purpose |
|---|---|
| SQL Server 2025 | Database platform and query execution |
| SQL | All schema design, data loading, and analytical query logic |
| VS Code with mssql extension | Query development and execution environment |

---

## Dataset

| Table | Description | Records |
|---|---|---|
| patients | Demographics, insurance type, city, enrollment date | 500 |
| doctors | Specialization, department, years of experience | 15 |
| departments | Department name and hospital location | 10 |
| visits | Visit date, type, billing amount, satisfaction score | 1,690 |
| diagnoses | ICD code, condition name, severity per visit | 1,690 |

---

## Problem Statement

Raw healthcare data stored across disconnected tables cannot be directly queried to answer operational, clinical, and financial business questions without a structured analytical layer. Without a relational schema and a library of purpose-built analytical queries, hospital leadership lacks visibility into department performance, doctor productivity, patient risk, cost patterns, and revenue trends.

The solution was built to answer the following business questions:

- Which departments and doctors generate the most revenue and carry the highest patient load?
- What conditions are most prevalent and how do treatment costs vary by diagnosis and severity?
- How does patient spend accumulate over time and which age segments drive the highest cost?
- Which patients are at risk of readmission within 30 days and what conditions are driving returns?
- Is monthly revenue growing or declining and what are the month over month trends?
- How do billing patterns and satisfaction scores differ across insurance types?

---

## What Was Built

**Schema and Data Model**

A normalized 5-table relational schema was designed from scratch in SQL Server with primary key, foreign key, and data type constraints enforced across all tables. The schema was deliberately structured to require multi-table joins for answering business questions — mirroring how real hospital databases are architected. 1,690 synthetic visit and diagnosis records were generated across 500 patients, 15 doctors, and 10 departments to produce a realistic and query-ready dataset.

**Analytical Query Library**

12 business-driven SQL queries were developed covering four analytical areas — operational performance, clinical quality, financial health, and patient risk. Queries range from basic aggregations and multi-table joins to advanced window functions and self joins. Each query is mapped to a specific business problem and produces results that directly support hospital leadership decisions.

---

## Key Insights

- General Medicine generates the highest revenue across all departments while Dermatology records the lowest, highlighting significant revenue concentration in primary care services.
- Monthly visit volumes range from a low of 105 to a high of 177 visits, indicating notable seasonal variation in patient demand across the year.
- Acute Upper Respiratory Infection is the most frequently diagnosed condition across the patient population, while Multiple Sclerosis classified as severe carries the highest average treatment cost at 1,334.73 per visit.
- Uninsured patients generate the highest average billing amounts while both Uninsured and Medicare patients report lower satisfaction scores compared to privately insured patients, suggesting a link between insurance type and patient experience.
- Among elderly patients with severe diagnoses, males outnumber females in count and several patients present with multiple severe conditions simultaneously, indicating a high risk segment requiring priority care coordination.
- Patients aged 60 and above account for the highest total and average spend across all age groups, reinforcing the need for targeted resource allocation toward senior patient care.

---

## Connect with Me

Sai Deepak Poondla
Data Analyst | SQL | Power BI | Python | Tableau

[Portfolio](https://saideepakp.github.io) | [LinkedIn](https://www.linkedin.com/in/sai-deepak-poondla-7143ba21a) | [GitHub](https://github.com/saideepakp)
