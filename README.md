🛍️ Myntra Sales & Product Analysis Dashboard
Power BI-Based Data Modelling, DAX KPI Analysis, Visualisation & Interactive Reporting Project

"Turn raw order data into clear insights and smarter decisions."

Author: Gosai Kishal
Project File: pr2.pbix

📋 Table of Contents
📌 Overview
🎯 Problem Statement
✨ Key Features
🏗️ Project Structure
🔄 Project Workflow
📥 Part A — Dataset & Preparation
📊 Part B — Analysis, Visualisation & Dashboard
🛠️ Tech Stack
📈 Results & Insights
🚀 How to Use
🏆 Advantages
👤 Author
🙏 Acknowledgements
🔗 Project Files
📸 Screenshots
📌 Overview

The Myntra Sales & Product Analysis Dashboard is an interactive Microsoft Power BI report built on a Myntra-style fashion e-commerce dataset (orders, product catalogue, size inventory and web ratings). It has two pages: Sales Overview and Product Analysis.

The report covers revenue, order volume, brand and category performance, city-tier demand, product distribution, size-wise inventory and order status in one place.

This project demonstrates how to:

Import and combine multiple CSV sources into one data model.
Clean data in Power Query (type conversion, error removal, text trimming, unpivoting).
Build relationships between order, catalogue, inventory and web-rating tables.
Write DAX measures for KPIs and month-over-month comparison.
Compare orders and revenue by brand, category and city tier.
Add slicers and page navigation buttons for interactive filtering.
Show a Top 10 products table filtered with a Top N filter.
🎯 Problem Statement

Objective: Analyse Myntra order and product data and communicate sales, product and inventory insights through an interactive two-page Power BI dashboard.

Task	Skills Tested	Project Implementation
1. Dataset Import	Multi-file CSV loading	7 CSV tables loaded (orders master, 3 seasonal order files, product catalogue, size inventory, web catalogue)
2. Data Preparation	Power Query cleaning	Promoted headers, set data types, removed date errors, trimmed Brand_Name, unpivoted size columns
3. Data Modelling	Relationships	SKU-based relationships to myntra_product_catalog
4. DAX Measures	KPI calculation	Total Orders, Total Revenue, Total Products, Revenue in Cr, month-over-month change measures
5. Data Visualisation	Comparing categories, brands, tiers	Column, bar, donut and line charts
6. Interactive Filtering	Slicers and navigation	Brand, Category and City Tier slicers; Page 1 ↔ Page 2 buttons
7. Product Analysis	Ranking and inventory	Top 10 products by revenue, size-wise inventory, order status split
8. Report Design	Layout and branding	Navy side bar and header, light background, green KPI accents, icons
✨ Key Features
Feature	Description
💰 Total Revenue KPI	Sum of Net_Revenue
🧾 Total Orders KPI	Distinct count of Order_ID
📈 Month-over-Month Cards	Revenue and Orders change for May 2025 vs April 2025
📉 Trend Line Charts	Revenue and Orders over Order_Date
📊 Orders by Category	Clustered column chart
🏷️ Orders by Brand	Bar chart across 10 brands
🏙️ Orders by City Tier	Donut chart (Tier 1 / 2 / 3)
🎚️ Slicers	Brand, Category and City Tier
🏆 Brand Performance	Revenue by brand bar chart (Page 2)
🗺️ City Tier Analysis	Revenue in Cr by city tier (Page 2)
🥇 Top 10 Products	Table filtered with a Top N filter on revenue
📏 Size-wise Inventory	Quantity by size (XS–XL)
🥧 Product Distribution	Donut of SKUs by category
🚦 Order Status Distribution	Donut of Delivered / Shipped / Returned / Cancelled
🔀 Page Navigation	Buttons to switch between the two pages
🎨 Consistent Styling	Fluent 2 base theme, #F7F3F3 background, #1F1664 side bar, #261C70 header
🏗️ Project Structure
📦 myntra-sales-dashboard/
│
├── 📄 pr2.pbix                     ← Main Power BI report
│   ├── Page 1 (Sales Overview)     ← KPI cards, trends, slicers, category/brand/city-tier charts
│   └── Page 2 (Product Analysis)   ← Product, inventory, brand, status and Top 10 table
│
├── 📁 Dataset/                     ← Source CSV files (not embedded in this repo)
│
└── 📄 README.md                    ← Project documentation
Report Pages
Page	Contents
Page 1 (Sales Overview)	Total Revenue, Total Orders and month-over-month cards; revenue and orders line charts; Orders by Category, Orders by Brand, Orders by City Tier; Brand, Category and City Tier slicers
Page 2 (Product Analysis)	Total Products card; Product distribution; Size-wise inventory; Brand performance; City Tier revenue; Order status distribution; Top 10 products by revenue table
🔄 Project Workflow
 7 CSV Source Files
        │
        ▼
 Power Query Cleaning
 (types, errors, trim, unpivot)
        │
        ▼
 Data Model (SKU relationships)
        │
        ▼
 DAX Measures
        │
        ├────────────────────┐
        ▼                    ▼
 Sales Overview        Product Analysis
 (KPIs, trends,        (inventory, brands,
  slicers, charts)      status, Top 10)
        │                    │
        └─────────┬──────────┘
                  ▼
     Interactive Two-Page Dashboard
📥 Part A — Dataset & Preparation
📝 1. Dataset

The model contains the following tables:

Table	Rows	Purpose
myntra_orders_master	178,433	Main order-level fact table used by most visuals
myntra_festive_orders	44,588	Festive-season orders
myntra_summer_orders	44,572	Summer-season orders
myntra_winter_orders	44,569	Winter-season orders
myntra_product_catalog	2,500	Product master: SKU, brand, category, base price, season, size stock
Size_Inventory	12,500	Unpivoted stock quantity per SKU and size
myntra_web_catalog	2,500	Web rating and review count per SKU

Order table fields: Order_ID, SKU, Brand_Name, Product_Name, Category, Gender, Order_Date, Delivered_Date, City, City_Tier, Order_Status, Return_Flag, Quantity, Selling_Price, Gross_Merchandise_Value, Discount, Net_Revenue, Payment_Mode.

🧹 2. Data Preparation (Power Query)
Promoted the first row to headers on every CSV.
Set data types (text, date, whole number, decimal) for all columns.
On myntra_orders_master, Order_Date was first read as text, then converted to date.
Removed rows with errors in Order_Date.
Trimmed whitespace in Brand_Name (orders master).
On Size_Inventory, unpivoted the XS, S, M, L, XL columns into Size and Quantity.
🔗 3. Data Model Relationships
From	To	Type
myntra_orders_master[SKU]	myntra_product_catalog[SKU]	Many-to-one
myntra_festive_orders[SKU]	myntra_product_catalog[SKU]	Many-to-one
myntra_summer_orders[SKU]	myntra_product_catalog[SKU]	Many-to-one
myntra_winter_orders[SKU]	myntra_product_catalog[SKU]	Many-to-one
Size_Inventory[SKU]	myntra_product_catalog[SKU]	Many-to-one
myntra_product_catalog[SKU]	myntra_web_catalog[SKU]	One-to-one (both directions)
📊 Part B — Analysis, Visualisation & Dashboard
💳 4. DAX Measures
Measure	Logic	Purpose
Total Orders	DISTINCTCOUNT(Order_ID)	Count of unique orders
Total Revenue	SUM(Net_Revenue)	Total net revenue
Total Products	DISTINCTCOUNT(SKU) on product catalogue	Number of products
Revenue in Cr	DIVIDE([Total Revenue], 100000000)	Revenue for the city-tier chart
Revenue Change vs April 2025	(May 2025 revenue − April 2025 revenue) ÷ April 2025 revenue	Month-over-month revenue change, shown as a signed %
vs April 2025	Same logic applied to Total Orders	Month-over-month orders change
📉 5. Charts & Visuals
Page	Visual	Type	Shows
1	Revenue trend	Line chart	Total Revenue over Order_Date
1	Orders trend	Line chart	Total Orders over Order_Date
1	Orders by Category	Clustered column	Orders per product category
1	Orders by Brand	Bar chart	Orders per brand
1	Orders by City Tier	Donut	Order share by Tier 1/2/3
2	Product distribution	Donut	SKU count by category
2	Size-wise Inventory	Clustered column	Stock units by size
2	Brand Performance	Bar chart	Revenue by brand
2	City Tier Analysis	Column chart	Revenue (Cr) by city tier
2	Order status distribution	Donut	Delivered / Shipped / Returned / Cancelled
2	Top 10 products by revenue	Table	Brand, Category, Product, Orders, Revenue
🎚️ 6. Filters & Interactivity
Brand slicer — filter by brand.
Category slicer — filter by product category.
City Tier slicer — filter by Tier 1 / 2 / 3.
Top N filter — limits the Product table to the top 10 products by revenue.
Navigation buttons — move between Sales Overview and Product Analysis.
Page header shows a "Date as of" text box (26-Nov-2026).
🛠️ Tech Stack
Tool / Feature	Purpose
📊 Microsoft Power BI Desktop	Building the report and dashboard
🧹 Power Query	Cleaning, typing, unpivoting and trimming data
🧮 DAX	KPI and month-over-month measures
🔗 Data Modelling	SKU-based relationships across 7 tables
💳 Card Visuals	Revenue, Orders, Products and change KPIs
📉 Line / Column / Bar / Donut Charts	Trend and distribution analysis
🎚️ Slicers & Buttons	Interactive filtering and navigation
🎨 Fluent 2 Theme + custom formatting	Consistent visual appearance
📈 Results & Insights

Figures below are calculated from myntra_orders_master (all statuses included, no slicer applied).

Metric	Value
Total orders	178,433
Total net revenue	₹1,178,787,469 (about ₹117.9 Cr)
Units sold	445,916
Date range	01 Jan 2023 – 04 Dec 2025
Products (SKUs)	2,500 across 10 brands, 13 categories
Cities	8 (Ahmedabad, Bengaluru, Delhi, Indore, Lucknow, Mumbai, Rajkot, Surat)

Key findings

🏷️ Top brands by orders: Nike (19,424), HRX (18,707) and H&M (18,617).
💰 Top brands by revenue: Nike (₹13.20 Cr), Puma (₹12.45 Cr) and HRX (₹12.40 Cr).
📦 Top categories by orders: Kids Wear (23,744), School Shoes (21,577) and Face Wash (15,735).
🏙️ City tiers: Tier 2 leads with 89,181 orders (₹58.8 Cr), then Tier 1 with 66,826 (₹44.2 Cr) and Tier 3 with 22,426 (₹14.8 Cr).
🚦 Order status: split almost evenly: Cancelled 44,703, Shipped 44,623, Returned 44,556, Delivered 44,551.
📅 Orders by year: 2023 – 76,299; 2024 – 76,824; 2025 – 25,310.

Things to check before submitting

Revenue in Cr formula. The measure divides by 100,000,000, but 1 crore is 10,000,000. Change it to DIVIDE([Total Revenue], 10000000), otherwise the City Tier chart shows values 10× too small (e.g. Tier 2 shows about 5.9 instead of 58.8).
Month-over-month cards. Orders drop from 6,228 (Apr 2025) to 229 (May 2025), about −96%, and revenue from ₹4.14 Cr to ₹0.14 Cr, about −96.5%. This is because the dataset has almost no orders after April 2025, so the cards show a large decline that reflects data coverage rather than real performance. Mention this in your explanation.
Cancelled and Returned orders are included in Total Revenue. If you want realised revenue, add a status filter or a separate measure.
Source paths are local (C:\Users\gosai\...). Update them if the CSVs move.
🚀 How to Use
Open pr2.pbix in Microsoft Power BI Desktop.
If prompted, point Power Query to the folder containing the 7 CSV files (Transform data → Data source settings).
Click Refresh and wait for the model to load.
Open Page 1 (Sales Overview) to view KPIs, trends and charts.
Use the Brand, Category and City Tier slicers to explore the data.
Click the navigation button to open Page 2 (Product Analysis).
Review the Top 10 products table, size-wise inventory and order status split.
Save the PBIX after any changes.
🏆 Advantages
Advantage	Detail
🎯 At-a-Glance KPIs	Revenue, orders and change indicators at the top of the page
🔗 Proper Data Model	Seven tables linked through SKU
🧮 DAX-Driven	Custom measures instead of only default aggregations
🎚️ Interactive	Slicers and navigation buttons
📦 Inventory View	Size-wise stock alongside sales data
🏆 Ranking	Top 10 products by revenue
🎨 Consistent Design	Branded header, side bar and icons
👤 Author

Gosai Kishal 🎓 Role: Student | Power BI & Data Analysis Enthusiast

🛠️ Skills Demonstrated:

Data Cleaning (Power Query)
Data Modelling
DAX Measures
Data Visualisation
Interactive Dashboards

"Good dashboards don't just show data — they make the next question easier to ask."

🙏 Acknowledgements
Dataset: Myntra-style fashion e-commerce dataset (orders, catalogue, inventory, web ratings). Add the exact source / creator here if downloaded from Kaggle or provided by your institute.
Tool: Microsoft Power BI Desktop.
🔗 Project Files

Access the project explanation video:

📂 Open Myntra Project Explanation on Google Drive ← replace with your link

📸 Screenshots

Screenshot 1 — Sales Overview !
<img width="717" height="407" alt="page 1" src="https://github.com/user-attachments/assets/f5a1c32d-c07c-4453-b623-b7f95a03d552" />


Screenshot 2 — Product Analysis ![Product Analysis](screenshots/pr2_page2.png)
<img width="736" height="420" alt="page 2" src="https://github.com/user-attachments/assets/07f3a452-f0c6-4a01-9b24-836eb1808863" />


Made with ❤️ and ☕

Last updated: 30 November, 2026
