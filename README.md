Project Title: Adventure Works Power BI Dashboard

Overview:
The Adventure Works Power BI Dashboard was developed to analyze the company’s business performance using the Adventure Works dataset — a sample database representing a manufacturing and sales company. The project aimed to provide a comprehensive view of sales, regional, and product performance through three interactive dashboards, helping decision-makers identify trends, optimize strategy, and monitor key KPIs.

Project Objectives:

To visualize and analyze company-wide sales trends, regional performance, and product profitability.

To design three interactive dashboards offering clear insights into different business areas.

To apply data cleaning, transformation, and DAX measures for accurate, dynamic reporting.

To enhance business understanding through visual storytelling and intuitive design.

Data Preparation & Modeling:

Imported the Adventure Works dataset (CSV/SQL format) into Power BI.

Performed data cleaning and transformation using Power Query — removed null values, standardized date formats, and merged tables for consistency.

Established relationships between fact and dimension tables (Sales, Product, Customer, Geography, and Date).

Created calculated columns and DAX measures for KPIs like:

Total Sales = SUM(Sales[SalesAmount])

Profit Margin = (Total Profit / Total Sales) × 100

Year-over-Year Growth = ([Current Year Sales] – [Previous Year Sales]) / [Previous Year Sales]

Dashboard Design:
1. Sales Dashboard 📊

Showed overall revenue trends, sales by date, and top-selling categories.

Used line charts, bar charts, and KPI cards to display metrics like Total Sales, Total Orders, and Profit.

Added slicers for time, region, and category-based filtering.

2. Regional Dashboard 🗺️

Displayed sales distribution across countries and regions using map visuals.

Highlighted top-performing regions and sales contribution by geography.

Used heat maps and column charts for regional comparisons.

3. Product Dashboard 📦

Focused on product performance, profitability, and sales volume.

Included matrix tables and donut charts for top 10 products and product category contribution.

Helped identify products driving the most revenue and those with improvement potential.

Insights & Outcomes:

Identified top 5 revenue-generating regions and products contributing the most to total profit.

Revealed seasonal sales patterns, helping forecast future trends.

Showed declining product categories, enabling strategy adjustments.

Improved understanding of geographical performance and customer purchasing behavior.

Tools & Technologies Used:

Power BI – Dashboard creation and visualization

Power Query – Data cleaning and transformation

DAX (Data Analysis Expressions) – KPI calculation and modeling

Excel / SQL – Dataset preparation and import

Project Outcome:

The dashboard provided a single source of truth for analyzing business performance. By integrating sales, product, and regional insights into one interactive platform, it enabled faster decision-making and highlighted growth opportunities for the business.
