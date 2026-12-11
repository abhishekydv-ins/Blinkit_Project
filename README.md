# Blinkit_Project
Recommended Structure and Order

1. Project Title / Headline

🛒 Blinkit Analytics: Grocery Sales Performance Dashboard

An interactive Power BI dashboard built to explore Blinkit grocery sales across outlets, locations and product categories, focusing on sales drivers, outlet performance, product mix and customer ratings.

2. Short Description / Purpose

The Blinkit Analytics Dashboard is a clean and interactive Power BI report designed to help users analyse 7,978 item records across 10 outlets and 1,559 unique items. It highlights key metrics like total sales, average sales, number of items and average rating, broken down by item type, fat content, outlet size, location tier, outlet type and establishment year. This tool is intended for retail analysts, category managers, operations teams and business strategists who want to understand what drives sales across Blinkit outlets.

3. Tech Stack

The dashboard was built using the following tools and technologies:

📊 Power BI Desktop – Main data visualization platform used for report creation.
📁 Power Query – Data transformation and cleaning layer for loading, typing and filtering the data.
🧠 DAX (Data Analysis Expressions) – Used for calculated measures: Total Sales, Avg Sales, No of Items, Avg Rating.
🔀 Field Parameter (Metrics table) – Lets users switch the metric shown in charts dynamically.
📗 Microsoft Excel – Source file (Blinkit Grocery Data.xlsx).
📁 File Format – .pbix for development.
4. Data Source

Source: Blinkit Grocery Data (Excel workbook, sheet: Blinkit Grocery Data).

Data on 8,523 raw item records, of which 7,978 are used after cleaning (filtered to Low Fat and Regular fat content). The table has 12 columns:

Group	Columns
Item	Item Identifier, Item Type, Item Fat Content, Item Weight, Item Visibility
Outlet	Outlet Identifier, Outlet Establishment Year, Outlet Size, Outlet Location Type, Outlet Type
Performance	Sales, Rating
5. Features / Highlights
🎯 KPI card showing Total Sales, Avg Sales, No of Items and Avg Rating together
🎚️ Dropdown slicers for Outlet Location Type, Outlet Size and Item Type that filter the whole page
🔄 Metric switcher (field parameter) to change what the charts display
📈 7 visual types: cards, donut, bar, clustered bar, line, funnel and matrix
🎨 Custom Blinkit-themed design in yellow and green with a side navigation panel
The best dashboard explanation format
🔹 Business Problem

Blinkit sells thousands of grocery items through outlets that differ in size, type and location, yet decision-makers lack a single view of what is working and what is not.

Key questions such as:

Which item categories generate the most revenue?
Do Low Fat or Regular products sell better?
Which outlet types, sizes and location tiers perform best?
Are customer ratings consistent across outlets?
Is higher item visibility translating into more sales?
🔹 Goal of the Dashboard

To give business users a single, filterable view of sales performance so they can quickly spot top and weak segments and make better decisions on stocking, outlet expansion and product focus.

🔹 Walk-through of Key Visuals (briefly!)
Visual	What it shows
KPI Card	Total Sales 1.13M, Avg Sales 141.24, 7,978 items, Avg Rating 3.93
Fat Content (Donut + Clustered Bar)	Low Fat vs Regular sales, split by Tier 1, 2 and 3
Item Type (Bar)	Sales ranked across 16 categories
Establishment Year (Line)	Sales trend by the year the outlet was established
Outlet Size (Donut)	Sales share of High, Medium and Small outlets
Outlet Location (Funnel)	Sales ranked by Tier 3, Tier 2 and Tier 1
Outlet Type (Matrix)	Total Sales, Items, Avg Sales, Avg Rating and Item Visibility by outlet type
Slicers	Filter the full dashboard by location, size or item type
🔹 Business Impact & Insights
🥦 Two categories drive about 30% of sales: Fruits & Vegetables (167K) and Snack Foods (166K). Seafood (8.6K) and Breakfast (15K) are lowest.
🥛 Low Fat leads with about 64% of sales (717K vs 409K for Regular), and it leads in every city tier.
🏙️ Tier 3 cities are the top performers with 441K (39%), ahead of Tier 2 (371K) and Tier 1 (315K), which suggests room for expansion in smaller cities.
🏬 Supermarket Type 1 dominates with 741K (about 66%) of total sales.
📏 Medium outlets lead with 466K, followed by Small (420K) and High (241K), so bigger is not automatically better.
💰 Avg sales per item is flat at about 141 across all outlet types, sizes, tiers and years, so revenue differences come from volume, not higher-priced items.
⭐ Ratings are stable at about 3.9 across outlet types, showing consistent customer satisfaction with room to improve.
👁️ Grocery Stores have the highest item visibility (about 10.5% vs about 6%) but the lowest sales, so merchandising there needs review.
📅 Outlets established in 2018 stand out at about 192K, driven by more item records (1,368), not higher sales per item.

6. Screenshots / Demos
 
Show what the dashboard looks like.-(https://github.com/abhishekydv-ins/Blinkit_Project/blob/main/Blinkit_Dashboard.png)
