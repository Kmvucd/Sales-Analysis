# Sales Analysis Dashboard

📊 Sales Analysis Dashboard – Power BI
📖 Overview

This project is an interactive Sales Analysis Dashboard built with Power BI. It enables users to explore sales performance across regions, categories, time periods, and customer segments.

The dashboard provides:

End-to-end data pipeline (cleaning, preprocessing, transformation).

Multiple KPIs and metrics to track business performance.

Interactive drill-downs and slicers for deeper insights.

🗂️ Dataset

Source: Superstore Sales dataset (sample retail sales data).

Size: ~10,000 rows covering orders from 2014–2017.

Fields: Order ID, Order Date, Region, Segment, Category, Sub-Category, Sales, Profit, Quantity, Discount, Ship Mode, Customer, Product.

🔧 Data Preprocessing & Transformation

Data Cleaning

Removed duplicate Order IDs.

Checked for missing values (handled nulls in Discount and Profit).

Standardized data types (dates, numbers, text).

Transformations in Power Query

Created Date hierarchy (Year → Quarter → Month).

Extracted Year & Month columns for time analysis.

Added calculated fields:

Profit Margin = Profit / Sales

Sales After Discount = Sales - (Sales * Discount)

Data Modeling

Single Fact table (Orders) + supporting Date hierarchy.

Relationships defined for drill-downs (e.g., Region → Segment → Category).

Preview:

Attached in Overview.pdf file

📌 Key KPIs

Total Sales → SUM(Sales) = 30.6K

Total Profit → SUM(Profit) = 6.1K

Total Quantity Sold → SUM(Quantity) = 371

Average Discount % → AVERAGE(Discount) = 12.6%

Count of Orders → Distinct Order ID count

Top 10 Products by Sales

🔍 Dashboard Features

✅ Filters & Slicers

Region (Central, East, South, West)

Year (2014–2017)

✅ Visualizations

Sales by Category (Bar Chart)

Sales by Month & Quantity Trend (Line + Bar combo)

Sales vs Profit Scatter Plot (detect unprofitable products)

Profit Distribution by Category (Pie Chart)

Treemap: Category Sales Contribution

Top 10 Products by Sales (Table)

Sales by Ship Mode (Pie Chart)

Sales by Segment (Donut Chart)

Sales by Quarter (Stacked Column Chart)

✅ Drill-Downs

From Year → Quarter → Month in time analysis.

From Category → Sub-Category → Product in product analysis.

From Region → Segment → Customer in customer analysis.

📂 Project Structure
Sales-Analysis-Dashboard/
│── data/                     # Dataset (Superstore or equivalent)
│── Sales_Analysis.pbix        # Power BI Dashboard file
│── images/                    # Dashboard screenshots
│── README.md                  # Project documentation

📸 Dashboard Preview

📈 Insights from the Dashboard

Technology category contributed the highest sales.

South region performed strongest in overall revenue.

Some products showed high sales but negative profit, indicating discount inefficiencies.

Corporate segment generated the largest share of orders.

Seasonal spikes visible in Q4 (Nov–Dec), showing holiday demand patterns.

🚀 Tools & Technologies

Power BI Desktop – Dashboard design & DAX measures.

Power Query – Data cleaning & transformations.

DAX (Data Analysis Expressions) – KPI calculations.

✅ Next Steps

Automate refresh with Power BI Service & scheduled refresh.

Add forecasting visual for sales trends.

Integrate with SQL Server / cloud data warehouse for scalability.
