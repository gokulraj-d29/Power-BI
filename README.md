# Power-BI
Projects
Sales Data Analysis using Excel & Power BI
Project Overview
This project focuses on analyzing sales data using Excel and Power BI. The project demonstrates data transformation, data modeling, DAX calculations, and interactive dashboard creation to generate meaningful business insights.
The project was completed as part of:


Power BI Assignment 1 – Data Transformation & Data Modeling


Power BI Assignment 2 – DAX & Data Visualization



Objectives


Clean and transform raw sales data


Build a proper data model in Power BI


Create DAX measures for business calculations


Design interactive dashboards and reports


Identify sales trends, profit insights, and business performance



Tools Used


Microsoft Excel


Power BI Desktop



Dataset Used
The dataset contains sales-related information such as:


Order Date


Product Category


Sub-Category


Customer Details


Region


Sales


Profit


Quantity


Discounts



Assignment 1 – Data Transformation & Data Modeling
Data Cleaning and Transformation Tasks
Performed using Power Query and Excel:


Removed duplicate records


Handled missing/null values


Corrected data types


Renamed columns for better readability


Split and merged columns where required


Created calculated columns


Formatted date columns


Removed unnecessary fields



Data Modeling
Created relationships between tables using:


Primary Keys


Foreign Keys


One-to-Many Relationships


Model Features


Fact Table for Sales Transactions


Dimension Tables for:


Products


Customers


Regions


Dates





Assignment 2 – DAX & Data Visualization
DAX Measures Created
Some important DAX measures used in the project:
Total Sales = SUM(Sales[Sales])Total Profit = SUM(Sales[Profit])Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)Total Quantity = SUM(Sales[Quantity])Average Sales = AVERAGE(Sales[Sales])Sales Target Difference = [Total Sales] - [Sales Target]

Dashboard Visualizations
Created interactive visuals such as:


Sales Trend Analysis (Line Chart)


Sales by Category (Bar Chart)


Profit Analysis (Donut Chart)


Regional Sales Performance (Map/Bar Chart)


Monthly Sales Trend


KPI Cards for:


Total Sales


Total Profit


Quantity Sold


Profit Margin





Key Insights


Certain product categories generated higher revenue.


Some regions performed better in terms of profit.


Monthly sales trends showed seasonal fluctuations.


Discounts impacted overall profit margins.


High sales did not always result in high profits.



Skills Demonstrated


Data Cleaning


Data Transformation


Data Modeling


Power Query


DAX Functions


Dashboard Design


Business Intelligence Reporting


Data Visualization



Project Outcome
Successfully transformed raw sales data into an interactive Power BI dashboard that helps analyze business performance and supports data-driven decision-making.

Files Included


Sales Dataset (.xlsx / .csv)


Power BI Dashboard (.pbix)


Project Documentation


Dashboard Screenshots



GitHub Repository Structure
📁 Sales-Data-Analysis-PowerBI│── 📄 README.md│── 📄 Sales_Data.xlsx│── 📄 Sales_Dashboard.pbix│── 📁 Screenshots│── 📄 Documentation.docx

Conclusion
This project improved practical knowledge in:


Excel data preprocessing


Power BI data modeling


DAX calculations


Interactive dashboard development


The project demonstrates how business data can be converted into actionable insights using Power BI.
