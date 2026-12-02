# 📊 Superstore Sales Performance Dashboard

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![PivotTables](https://img.shields.io/badge/Analysis-PivotTables-1F2A44)
![Status](https://img.shields.io/badge/Status-Completed-2E933C)

**Data Analytics Internship | SkillCraft Technology | Task 01**

An interactive Excel dashboard that cleans and analyzes four years of Superstore retail sales (2014–2017) to show where the business makes and loses money.

## 🖼️ Dashboard Preview

[![Dashboard Preview](screenshots/Dashboard.png)](screenshots/Dashboard.png)

## 🎯 Objective

Use Microsoft Excel to clean and analyze the Superstore dataset and build a dashboard with **PivotTables and Charts** that visualizes:

- Total Sales
- Profit by Category
- Sales Trends over time
- High and low performers using **Conditional Formatting**

## ❓ Business Questions

1. How much revenue and profit does the business generate?
2. Which categories and sub-categories are most and least profitable?
3. How do regions and customer segments compare?
4. How do sales change over time, and is there seasonality?
5. Where is the business losing money?

## 📁 Dataset

| Item | Detail |
|---|---|
| Source | Sample – Superstore (public sample dataset) |
| Period | January 2014 – December 2017 |
| Records | 9,994 order lines |
| Orders / Customers | 5,009 orders / 793 customers |
| Columns | 21 (Order Date, Ship Mode, Segment, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit, etc.) |

## 🧹 Data Cleaning

- Converted text dates (M/D/YYYY) into real Excel dates
- Added helper columns: **Year, Month, Profit Margin**
- Checked for blank cells and duplicate rows (none found)
- Verified numeric columns (Sales, Profit, Quantity, Discount) are correctly typed
- Stored the data as an Excel Table so every PivotTable can be refreshed

## 📈 Headline KPIs

| Metric | Value |
|---|---|
| Total Sales | **$2,297,201** |
| Total Profit | **$286,397** |
| Profit Margin | **12.5%** |
| Orders | 5,009 |
| Units Sold | 37,873 |
| Average Discount | 15.6% |

## 🔍 Key Findings

### Category
| Category | Sales | Profit | Margin |
|---|---|---|---|
| Technology | $836K | $145K | 17.4% |
| Office Supplies | $719K | $122K | 17.0% |
| Furniture | $742K | $18K | 2.5% |

Furniture brings in almost as much revenue as Technology, but earns only about one-eighth of the profit.

### Sub-Category
- **Most profitable:** Copiers ($55.6K), Phones ($44.5K), Accessories ($41.9K)
- **Loss-making:** Tables (−$17.7K), Bookcases (−$3.5K), Supplies (−$1.2K)
- Tables alone wipe out more profit than any other sub-category earns outside the top 7.

### Region
| Region | Sales | Profit | Margin |
|---|---|---|---|
| West | $725K | $108K | 14.9% |
| East | $679K | $92K | 13.5% |
| South | $392K | $47K | 11.9% |
| Central | $501K | $40K | 7.9% |

Central is the weakest region: its margin is almost half of the West's.

### Segment
Consumer is the largest segment ($1.16M sales), while Home Office has the highest margin (14.0%).

### Sales Trend and Seasonality
- Yearly sales: 2014 **$484K** → 2015 **$471K** → 2016 **$609K** → 2017 **$733K**
- September, November and December together generate about **43%** of annual sales.
- Profit stays steady through the year, so peak months raise revenue more than margin.

### Discounting
- Orders with **no discount** earned **$321K** profit.
- Orders discounted **more than 20%** lost about **$135K** combined.
- Tables are discounted 26% on average, which explains most of their loss.

## 💡 Recommendations

1. **Review discounting policy:** cap discounts above 20%, especially on Tables, Bookcases and Supplies.
2. **Fix Furniture pricing and costs:** the 2.5% margin is the biggest drag on overall profit.
3. **Invest in high-margin lines:** Copiers, Accessories, Paper and Labels deliver the strongest margins.
4. **Investigate the Central region:** a 7.9% margin points to pricing, mix or discount issues.
5. **Plan inventory and marketing around Sep–Dec:** this is where the biggest sales spikes happen.

## ✨ Dashboard Features

- **PivotTables and PivotCharts:** Sales and Profit by Category, Monthly Sales Trend, Profit by Sub-Category
- **Conditional Formatting:** green/red colour scales to highlight top performers and loss-making sub-categories
- **Slicers:** Region and Segment filters for interactive analysis
- **KPI cards:** Total Sales, Total Profit, Profit Margin at a glance

## 🛠️ Methodology

1. Loaded the CSV into Excel and converted it to a Table
2. Cleaned and validated the data, then added helper columns
3. Built PivotTables for each business question
4. Created PivotCharts and arranged them into a dashboard
5. Applied Conditional Formatting and added Slicers
6. Verified totals against the raw data

## 📂 Repository Structure

```
SCT_DA_01/
├── README.md                # Project documentation
├── SCT_DA_01.xlsx           # Final Excel dashboard
└── dashboard-preview.png    # Dashboard screenshot
```

## 🚀 How to Use

1. Download `SCT_DA_01.xlsx` and open it in Microsoft Excel
2. Go to the **Dashboard** sheet for the overview
3. Use the **Region** and **Segment** slicers to filter the pivots
4. Open the pivot sheets to see the detailed tables and charts

## 🧰 Tools Used

Microsoft Excel: PivotTables, PivotCharts, Slicers, Conditional Formatting

## 👤 Author

**[Your Name]**
Data Analytics Intern at SkillCraft Technology

[![GitHub](https://img.shields.io/badge/GitHub-devibhimanathi-181717?logo=github)](https://github.com/devibhimanathi)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](PASTE_YOUR_LINKEDIN_URL)

---
*Dataset: Sample – Superstore (public sample data used for learning purposes).*
