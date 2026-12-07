# Data Jobs Analysis Dashboard (Power BI)

## 📌 Project Overview
An interactive **Power BI** dashboard built on the `job_postings_flat` dataset to analyze global demand for data roles, compare top job titles, and explore average yearly and hourly compensation.

## 📊 Key Metrics & Insights
- **Total Jobs Analyzed:** ~478.90K job postings (`478.895K`).
- **Average Yearly Salary:** **$120.59K** across posted roles.
- **Average Hourly Salary:** **$49 / hr**.
- **Top Data Roles (`WHAT ARE TOP DATA JABS?`):** Ranked breakdown by job count, led by **Data Engineer**, **Data Analyst**, and **Data Scientist**, followed by Senior Data Engineer, Business Analyst, and Software Engineer.
- **Geographic Distribution (`WHERE ARE DATA JABS?`):** Interactive bubble map displaying job concentrations across countries (`job_country`) weighted by job counts.

## 🛠️ Tools & Techniques Used
- **Power BI Desktop:** Data modeling, KPI card configuration, clustered bar chart, and geospatial bubble map visualization.
- **Power Query:** Data ingestion, UTF-8 encoding verification, and data type formatting (`salary_year_avg`, `salary_hour_avg`, `job_country`, `job_title_short`).
- **DAX:** Custom measure (`JABS COUNTS`) for dynamic job count aggregation across visuals.

## 🖼️ Dashboard Preview
![Data Jobs Dashboard](dashboard.png)

## 📁 Files Included
- `job_postings_dashboard.pbix` — Full interactive Power BI Desktop report file.
- `dashboard.png` — High-resolution screenshot of the dashboard.
