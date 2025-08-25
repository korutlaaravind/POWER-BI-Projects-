This repository showcases my ability to build end-to-end BI solutions using Microsoft Fabric, Power BI Desktop, and Power BI Service. The dashboards included here highlight my skills in advanced Power BI development, DAX, SQL, Power Query, and dimensional modeling — applied across multiple business domains (e-commerce, healthcare, automotive, energy, entertainment).

🔑 Top Skills Demonstrated
⚡ Advanced Power BI Development

Designed 5+ interactive dashboards with drillthrough, hierarchies, and KPI cards.

Published reports to Power BI Service with role-based access and refresh schedules.

Applied conditional formatting, bookmarks, and custom tooltips for storytelling.

📊 Dashboard, Report, & Data Model Creation

Built dashboards such as E-Commerce Analytics, Diabetes Risk, EV Analysis, Car Sales, Movie Ratings.

Created semantic models with calculated measures, hierarchies, and relationships.

Example: E-Commerce dashboard used gold tables (Orders, Reviews, Social Media, Web Logs) integrated into a star schema for unified analysis.

🧮 Data Modeling & DAX

Strong understanding of star/snowflake schemas with fact/dimension tables.

Used complex DAX measures to calculate YoY growth, ranks, and percentages.

YTDSales = TOTALYTD(SUM(Sales[Amount]), Date[Date])
RankProducts = RANKX(ALL(Products), [TotalSales], , DESC)
Diabetes% = DIVIDE(COUNTROWS(FILTER(Patients, Patients[Diabetes]="Yes")), COUNTROWS(Patients))


Leveraged time intelligence functions (DATEADD, PREVIOUSMONTH, TOTALYTD) to track sales trends.

🗄️ SQL Proficiency

Queried relational datasets (Sales, Orders, Customers, Vehicles, Patients).

Wrote optimized SQL joins and stored procedures to pre-aggregate data before loading into Power BI.

Applied indexing and filtering for performance optimization on large datasets.

🔄 Power Query (M Language)

Used Power Query for ETL (Extract, Transform, Load):

Cleaned nulls, pivoted/unpivoted data, merged queries.

Created custom columns in M for data enrichment.

Example: Standardized Gender, BMI Groups, and Smoking History in healthcare dataset before modeling.

🏗️ Data Warehousing Concepts

Modeled data using fact/dimension schema to support scalability.

Familiar with snowflake schema design (normalized dimensions linked to central fact tables).

Example: Car Sales Dashboard → FactSales connected to dimensions like DimDealer, DimCar, DimDate.

📂 Dashboards in this Repository

🎬 Warner Bros Movie Lens Descriptive – Genre, ratings, and demographics insights.

🛒 E-Commerce Analytics Dashboard – Sales, orders, sentiment, customer ranking.

⚡ Electric Vehicle Analysis – EV adoption by state, model, manufacturer.

🩺 Diabetes Risk & Demographic Insights – Health data trends by age, race, BMI.

🚗 Car Sales Dashboard – Regional & body style sales, YTD trends, dealer performance.

✅ By combining Power BI, SQL, Power Query, DAX, and dimensional modeling, I demonstrate the full analytics lifecycle: raw data → gold tables → star schema → DAX measures → interactive dashboards → business insights.
