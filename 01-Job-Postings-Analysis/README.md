# Data Jobs Analysis Dashboard (Power BI)

## 📌 Project Overview
An interactive **Power BI** dashboard built on the `job_postings_flat` dataset to analyze global demand for data roles, compare top job titles, and explore average yearly and hourly compensation[cite: 7].

## 📊 Key Metrics & Insights
- **Total Jobs Analyzed:** ~478.90K job postings (`478.895K`)[cite: 7].
- **Average Yearly Salary:** **$120.59K** across posted roles[cite: 7].
- **Average Hourly Salary:** **$49 / hr**[cite: 7].
- **Top Data Roles (`WHAT ARE TOP DATA JABS?`):** Ranked breakdown by job count, led by **Data Engineer**, **Data Analyst**, and **Data Scientist**, followed by Senior Data Engineer, Business Analyst, and Software Engineer[cite: 7].
- **Geographic Distribution (`WHERE ARE DATA JABS?`):** Interactive bubble map displaying job concentrations across countries (`job_country`) weighted by job counts (`JABS COUNTS`)[cite: 7].

## 🛠️ Tools & Techniques Used
- **Power BI Desktop:** Data modeling, KPI card configuration, clustered bar chart, and geospatial bubble map visualization[cite: 7].
- **Power Query:** Data ingestion, UTF-8 encoding verification, and data type formatting (`salary_year_avg`, `salary_hour_avg`, `job_country`, `job_title_short`)[cite: 7].
- **DAX:** Custom measure (`JABS COUNTS`) for dynamic job count aggregation across visuals[cite: 7].

## 🖼️ Dashboard Preview
![Data Jobs Dashboard](./dashboard.png)

## 📁 Files Included
- `Jabs-Dashboard.pbix` — Full interactive Power BI Desktop report file.
- `dashboard.png` — Screenshot preview of the dashboard.
