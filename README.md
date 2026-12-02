# SCT_DA_1: Excel Sales Dashboard

**Data Analytics Internship | SkillCraft Technology | Task 01**

## Objective
Clean and analyze the Superstore sales dataset and build an Excel dashboard
using PivotTables and Charts to visualize Total Sales, Profit by Category and
Sales Trends over time, with Conditional Formatting to highlight high/low performers.

## Dashboard Preview
![Dashboard](screenshots/1_full_dashboard.png)
![Profit by Sub-Category](screenshots/pivot_subcategory.png)

## Dataset
- Sample Superstore data: 9,994 orders, Jan 2014 – Dec 2017
- 21 columns including Order Date, Category, Sub-Category, Region, Segment, Sales, Profit

## Data Cleaning
- Converted text dates (M/D/YYYY) to real Excel dates
- Added Year, Month and Profit Margin columns
- Checked for nulls and duplicates (none found)

## What I Built
- **PivotTables & PivotCharts:** Sales & Profit by Category, Monthly Sales Trend, Profit by Sub-Category
- **Conditional Formatting:** Color scales to highlight top and loss-making sub-categories
- **Slicers:** Region and Segment for interactive filtering

## Key Insights
- Total Sales **$2.30M** | Total Profit **$286K** | Margin **12.5%**
- Technology is the most profitable category; Furniture has the thinnest margin
- Top sub-categories by profit: Copiers, Phones, Accessories
- Loss-making sub-categories: Tables, Bookcases, Supplies
- Sales peak every November–December

## Tools Used
Microsoft Excel (PivotTables, PivotCharts, Slicers, Conditional Formatting)

## Files
- `Task01_Excel_Sales_Dashboard.xlsx`: final dashboard
- `data/`: original dataset
- `screenshots/`: dashboard previews
