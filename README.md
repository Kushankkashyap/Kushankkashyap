<!-- Profile README for https://github.com/Kushankkashyap -->

<div align="center">

# Hi, I'm Kushank Kashyap 👋

### Data Analyst · Business Analyst · BI Analyst

**Turning business and operational data into reliable KPIs, clear dashboards, and actionable insights.**

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit%20Website-132234?style=for-the-badge&logo=googlechrome&logoColor=white)](https://kushankkashyap.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kushankkashyap/)
[![GitHub](https://img.shields.io/badge/GitHub-Projects-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kushankkashyap)

</div>

---

## About

I'm an analytics and business-facing professional with **4+ years of overall professional experience**, including **2.5+ years working in US Healthcare RCM, BI and reporting**.

I enjoy connecting business processes with data: understanding the question, checking data quality, defining meaningful metrics, analyzing patterns, and communicating findings through dashboards and concise explanations.

- **Business domain:** US Healthcare Revenue Cycle Management (RCM), claims, denials, payments, collections and accounts receivable.
- **Analytics workflow:** data profiling, SQL analysis, validation, reconciliation, KPI development, data modeling and dashboard reporting.
- **Technical focus:** SQL Server / T-SQL, Power BI / DAX, Python / Pandas, Excel and Snowflake.
- **Education & learning:** B.Com (Finance), University of Delhi · McKinsey Forward Program (Dec 2026) · Microsoft Business Analyst Certificate (Dec 2024).

## Core Skills

| Area | Skills and tools |
|---|---|
| SQL & querying | SQL Server, T-SQL, MySQL, joins, CTEs, subqueries, aggregations and window functions |
| Business intelligence | Power BI, DAX, Power Query, data modeling, KPI dashboards and Excel |
| Python analytics | Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook and exploratory data analysis |
| Data platforms | Microsoft SQL Server, SSMS and Snowflake |
| Data engineering foundations | ETL / ELT concepts, staging, analytical views, data validation and reconciliation |
| Data modeling | ERD, relational modeling, star schema, fact and dimension tables, primary keys, foreign keys and grain |
| Business analysis | Requirement understanding, stakeholder communication, process analysis, KPI definition and root-cause analysis |
| Domain knowledge | US Healthcare RCM, claims lifecycle, payer adjudication, denials, remittances, appeals, collections and AR aging |

---

## Featured Projects

### 1. [US Healthcare RCM Analytics](https://github.com/Kushankkashyap/US-Healthcare-RCM-Analytics) — Flagship Project

**Python · Pandas · SQL Server · T-SQL · Snowflake · Power BI · DAX**

An end-to-end synthetic healthcare analytics project following the revenue cycle from patient encounters and claim creation through payer adjudication, denials, remittances, appeals, collections and accounts receivable.

**Project highlights**
- Structured **33 business tables** across dimensions, facts and a bridge table, representing **4.25M+ synthetic records**.
- Built Python notebooks for dataset exploration, cleaning, validation, EDA and KPI analysis.
- Runtime-verified SQL Server 2022 pipeline (33 tables, 80 FKs, 4.25M rows loaded, Q19–Q21 zero mismatches; 21/67 nonclustered indexes built).
- Created **6 Snowflake SQL scripts** (`RAW`, `STAGING`, `ANALYTICS`) including `STG_CLAIMS` write-off columns (`COPY GRANTS`), `LAG()` monthly denial trend, and payer share window queries.
- Documented the ERD, data dictionary, KPI definitions, methodology, and validation evidence.
- Designed a four-page Power BI report (**18 measures**, incl. `$7.11M` Total Write-offs & `76.0%` `% AR 120+`) covering executive performance, denials, collections, and AR aging.

**Validation & key insight:** saved reports document 372/372 data-quality checks, 53/53 financial reconciliation checks, and 18/18 headline KPI matches. Of `$38.37M` collectible charges, `75.14%` was collected, `18.52%` (`$7.11M`) written off, and `6.34%` (`$2.43M`) remained open in AR; isolated a synthetic run-out distortion in Days in AR (`52.60` active vs `328.54` run-out days). All data and results are synthetic and are not industry benchmarks.

<p align="center">
  <a href="https://github.com/Kushankkashyap/US-Healthcare-RCM-Analytics">
    <img src="https://raw.githubusercontent.com/Kushankkashyap/US-Healthcare-RCM-Analytics/main/powerbi/screenshots/final_2026-12-30/01_executive_overview.jpg" alt="US Healthcare RCM Analytics — Executive Overview" width="88%">
  </a>
</p>
<p align="center"><sub>US Healthcare RCM · Executive Overview · Open the repository for all four dashboard previews and implementation details.</sub></p>

### 2. [ProfitTrace — E-Commerce Profitability & Returns Intelligence](https://github.com/Kushankkashyap/ProfitTrace)

**SQL Server · Power BI · DAX · Data Quality · Data Modeling**

A commercial analytics case study focused on where revenue converts into profit—and where discounts, returns and operational issues create leakage.

**Project highlights**
- SQL workflow for data validation, cleaning, financial calculations and analytical views.
- Star-schema semantic model and documented business metric definitions.
- Four-page Power BI report covering executive profitability, margin, returns and customer / commercial intelligence.
- Analysis of revenue, gross profit, profit margin, return rate and return leakage using a synthetic dataset.

<p align="center">
  <a href="https://github.com/Kushankkashyap/ProfitTrace">
    <img src="https://raw.githubusercontent.com/Kushankkashyap/ProfitTrace/main/screenshots/executive_profit_command_center.png" alt="ProfitTrace — Executive Profitability Dashboard" width="88%">
  </a>
</p>
<p align="center"><sub>ProfitTrace · Executive Profit Command Center · Open the repository for the full case study.</sub></p>

### 3. [HR Workforce & People Analytics](https://github.com/Kushankkashyap/HR-People-Analytics-Dashboard)

**SQL Server · T-SQL · Power BI · DAX · Workforce Analytics**

An end-to-end workforce analytics case study for a synthetic healthcare organization (**VeritasCare**, 2,000 employees) covering attrition risk, performance, compensation, diversity and engagement.

**Project highlights**
- Six SQL Server scripts covering table setup, validation, cleaning, analysis, reporting views and stored procedures.
- Analytical banding for age group, tenure band and salary band before Power BI ingestion.
- Five-page Power BI report analyzing workforce distribution, attrition drivers, performance, compensation and engagement.
- Observed ~17.2% overall attrition rate, ~`$83K` average salary, and higher attrition risk in lower-satisfaction segments (synthetic data).

<p align="center">
  <a href="https://github.com/Kushankkashyap/HR-People-Analytics-Dashboard">
    <img src="https://raw.githubusercontent.com/Kushankkashyap/HR-People-Analytics-Dashboard/main/Screenshots/02_Attrition_Analysis.png" alt="HR People Analytics — Attrition Analysis Dashboard" width="88%">
  </a>
</p>
<p align="center"><sub>HR People Analytics · Attrition Analysis · Open the repository for all five dashboard pages and SQL scripts.</sub></p>

---

## More Projects

| Project | Focus | Tools |
|---|---|---|
| [SaaS Revenue & Funnel Analytics](https://github.com/Kushankkashyap/saas-analytics-project) | MRR, ARR, ARPC, logo & revenue churn, signup-to-paid funnel | SQL · MySQL · Python · Power BI |
| [Insurance Claims & Policy Analytics](https://github.com/Kushankkashyap/Prism-Insurance-PowerBI-Analysis) | Premium, coverage, claims and customer feedback | Power BI · DAX · Excel |
| [Amazon Sales Performance](https://github.com/Kushankkashyap/Amazon-sales-powerbi) | Sales trends, product mix and regional performance | Power BI · DAX |
| [Blinkit Store Sales Analysis](https://github.com/Kushankkashyap/Blinkit-Excel-project-) | Retail sales patterns and outlet performance | Excel |

---

## How I Approach an Analytics Problem

**Business question → Understand the process → Inspect and validate data → Analyze with SQL / Python → Define metrics → Model the data → Build dashboards → Communicate business implications**

I aim to make analysis traceable and useful through clear metric definitions, documented assumptions, reproducible steps and insights that can be checked against the underlying data.

## Let's Connect

I'm interested in **Data Analyst, Business Analyst and BI Analyst** opportunities where SQL, Power BI, Python, operational understanding and stakeholder communication come together.

- **Portfolio:** [kushankkashyap.github.io](https://kushankkashyap.github.io/)
- **LinkedIn:** [linkedin.com/in/kushankkashyap](https://www.linkedin.com/in/kushankkashyap/)

<div align="center">

**Build with data. Explain with clarity. Improve with insight.**

</div>
