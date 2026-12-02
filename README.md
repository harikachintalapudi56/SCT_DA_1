# SCT_DA_1: Excel Sales Dashboard (Superstore)

**Data Analytics Internship | SkillCraft Technology | Task 01**

An interactive Excel dashboard built with **PivotTables, PivotCharts, Slicers and Conditional Formatting** to analyze four years of Superstore retail sales: total sales, profit by category, and sales trends over time, with high and low performers highlighted.

---

## Table of Contents
1. [Overview](#1-overview)
2. [Dataset](#2-dataset)
3. [Data Cleaning](#3-data-cleaning)
4. [Dashboard Preview](#4-dashboard-preview)
5. [Key Performance Indicators](#5-key-performance-indicators)
6. [Analysis](#6-analysis)
7. [Recommendations](#7-recommendations)
8. [How the Dashboard Was Built](#8-how-the-dashboard-was-built)
9. [Repository Structure](#9-repository-structure)
10. [Tools Used](#10-tools-used)
11. [Limitations & Next Steps](#11-limitations--next-steps)

---

## 1. Overview

**Objective:** Clean and analyze a provided sales dataset in Excel and create a dashboard using PivotTables and Charts that visualizes **Total Sales, Profit by Category and Sales Trends over time**, using **Conditional Formatting** to highlight high and low performers.

**Business questions answered**
- How much did the business sell and earn, and at what margin?
- Which categories, sub-categories, regions and segments make or lose money?
- How do sales change over time, and when are the peaks?
- Where is profit being lost, and why?

**Headline result:** The business made **$2.30M in sales and $286K profit (12.5% margin)**, but **heavy discounting is the main source of losses**: orders discounted 30% or more lost about **$135K** in total.

---

## 2. Dataset

| Item | Detail |
|---|---|
| Source | Sample Superstore Sales Data (`Sample - Superstore.csv`) |
| Period | January 2014 – December 2017 |
| Rows | 9,994 order lines |
| Orders / Customers / Products | 5,009 orders · 793 customers · 1,862 products |
| Columns | 21 (Order Date, Ship Mode, Segment, Region, State, Category, Sub-Category, Sales, Quantity, Discount, Profit, etc.) |
| Geography | United States (4 regions, 49 states) |

---

## 3. Data Cleaning

- Converted **Order Date / Ship Date** from text (`M/D/YYYY`) to real Excel dates.
- Added helper columns: **Year**, **Month** and **Profit Margin** (`Profit / Sales`).
- Checked for **missing values** (none), **duplicate rows** (none) and **unique Row ID** (all unique).
- Verified numeric columns (Sales, Quantity, Discount, Profit) are stored as numbers.
- Stored the data as an **Excel Table** so every PivotTable can be refreshed from one source.

---

## 4. Dashboard Preview

![Full Dashboard](screenshots/1_full_dashboard.png)

**Sales trend (Nov–Dec peaks every year)**

![Sales Trend](screenshots/2_sales_trend.png)

**Profit by Sub-Category: PivotTable with Conditional Formatting (green = top performers, red = loss-making)**

![Profit by Sub-Category](screenshots/pivot_subcategory.png)

**Interactive filtering with Slicers (example: Region = West)**

![Slicer View](screenshots/4_slicer_view.png)

**Key insights summary**

![Key Insights](screenshots/5_key_insights.png)

---

## 5. Key Performance Indicators

| KPI | Value |
|---|---|
| **Total Sales** | **$2,297,201** |
| **Total Profit** | **$286,397** |
| **Profit Margin** | **12.5%** |
| Units Sold | 37,873 |
| Total Orders | 5,009 |
| Unique Customers | 793 |
| Average Order Value | $458.61 |
| Average Discount | 15.6% |

---

## 6. Analysis

### 6.1 Sales trend over time

| Year | Sales | Profit | Margin | Sales growth |
|---|---|---|---|---|
| 2014 | $484,247 | $49,544 | 10.2% | – |
| 2015 | $470,533 | $61,619 | 13.1% | -2.8% |
| 2016 | $609,206 | $81,795 | 13.4% | +29.5% |
| 2017 | $733,215 | $93,439 | 12.7% | +20.4% |

- Sales **grew 51% from 2014 to 2017** ($484K to $733K) after a small dip in 2015.
- **Seasonality is strong:** November and December together bring **29.5% of annual sales** (Nov 15.3%, Dec 14.2%), and September is a secondary peak (13.4%). January and February are the weakest months (4.1% and 2.6%).
- 2017 margin slipped slightly (13.4% to 12.7%) even though sales grew, which suggests growth is being partly bought with discounts.

### 6.2 Profit by category

| Category | Sales | Profit | Margin |
|---|---|---|---|
| Technology | $836,154 | $145,455 | 17.4% |
| Office Supplies | $719,047 | $122,491 | 17.0% |
| Furniture | $741,999 | $18,451 | **2.5%** |

- **Technology** earns the most profit; **Office Supplies** is almost as profitable on lower sales.
- **Furniture** produces about the same sales as Office Supplies but only **15% of its profit**.

### 6.3 Profit by sub-category (sorted by profit)

| Sub-Category | Sales | Profit | Margin |
|---|---|---|---|
| Copiers | $149,528 | $55,618 | 37.2% |
| Phones | $330,007 | $44,516 | 13.5% |
| Accessories | $167,380 | $41,937 | 25.1% |
| Paper | $78,479 | $34,054 | 43.4% |
| Binders | $203,413 | $30,222 | 14.9% |
| Chairs | $328,449 | $26,590 | 8.1% |
| Storage | $223,844 | $21,279 | 9.5% |
| Appliances | $107,532 | $18,138 | 16.9% |
| Furnishings | $91,705 | $13,059 | 14.2% |
| Envelopes | $16,476 | $6,964 | 42.3% |
| Art | $27,119 | $6,528 | 24.1% |
| Labels | $12,486 | $5,546 | 44.4% |
| Machines | $189,239 | $3,385 | 1.8% |
| Fasteners | $3,024 | $950 | 31.4% |
| **Supplies** | $46,674 | **-$1,189** | -2.5% |
| **Bookcases** | $114,880 | **-$3,473** | -3.0% |
| **Tables** | $206,966 | **-$17,725** | **-8.6%** |

- **Top 3 by profit:** Copiers, Phones, Accessories.
- **Loss-making:** Tables, Bookcases, Supplies. **Tables alone lose $17.7K** and cost more than the other two combined.
- **High sales, thin profit:** Machines ($189K sales, 1.8% margin) and Chairs ($328K sales, 8.1% margin) sell a lot but keep little.

### 6.4 Region and segment

| Region | Sales | Profit | Margin |
|---|---|---|---|
| West | $725,458 | $108,418 | 14.9% |
| East | $678,781 | $91,523 | 13.5% |
| South | $391,722 | $46,749 | 11.9% |
| Central | $501,240 | $39,706 | **7.9%** |

| Segment | Sales | Profit | Margin |
|---|---|---|---|
| Consumer | $1,161,401 | $134,119 | 11.5% |
| Corporate | $706,146 | $91,979 | 13.0% |
| Home Office | $429,653 | $60,299 | 14.0% |

- **West** earns the most profit; **Central** has the weakest margin (7.9%). Central Furniture is loss-making (-$2.9K).
- **Consumer** is the largest segment (50% of sales) but has the lowest margin; **Home Office** has the best margin.

### 6.5 Geography

- **Most profitable states:** California ($76K), New York ($74K), Washington ($33K), Michigan ($24K), Virginia ($19K).
- **Loss-making states:** Texas (-$25.7K), Ohio (-$17.0K), Pennsylvania (-$15.6K), Illinois (-$12.6K), North Carolina (-$7.5K), Colorado (-$6.5K). The first four lose a combined **~$70.9K**.

### 6.6 Discount impact (the main driver of losses)

| Discount band | Order lines | Sales | Profit | Margin |
|---|---|---|---|---|
| No discount | 4,798 | $1,087,908 | $320,988 | 29.5% |
| 1–10% | 94 | $54,369 | $9,029 | 16.6% |
| 11–20% | 3,709 | $792,153 | $91,756 | 11.6% |
| 21–30% | 227 | $103,227 | -$10,369 | -10.0% |
| 31–40% | 233 | $130,911 | -$25,448 | -19.4% |
| 41–50% | 77 | $64,404 | -$22,999 | -35.7% |
| Above 50% | 856 | $64,229 | -$76,559 | **-119.2%** |

- Profit turns **negative above ~20% discount**.
- **1,871 order lines (18.7%) lose money**, totalling about **-$156K**, with an average discount of **48%** on those lines.
- Discounts of 30% or more (1,393 lines) lose **~$135K**, which is nearly half of total profit.
- Tables are discounted on **77% of their order lines** (average 26%), which explains why they are loss-making despite $207K in sales.

---

## 7. Recommendations

1. **Cap discounts at 20%.** Add an approval step for anything above 20% and block discounts above 40%. Lines discounted 30%+ lost about $135K, while the same sales at 0-20% discount are profitable.
2. **Fix Tables and Bookcases.** Reprice, cut discount depth, or renegotiate supplier cost. Tables lose $17.7K despite $207K in sales; Bookcases lose $3.5K.
3. **Review Furniture as a category.** A 2.5% margin on $742K of sales means the category barely pays for itself. Start with Central, where Furniture loses money.
4. **Investigate loss-making states.** Texas, Ohio, Pennsylvania and Illinois lose about $70.9K together. Check whether local discounting, shipping cost or product mix is responsible.
5. **Protect and grow high-margin products.** Copiers (37%), Paper (43%), Accessories (25%), Labels (44%) and Envelopes (42%) earn the best margins; give them shelf space and promotion before low-margin lines.
6. **Review Machines and Chairs.** Combined sales of $518K but only $30K profit (margins of 1.8% and 8.1%).
7. **Plan around seasonality.** Build stock, staffing and marketing for **September and November–December** (about 43% of yearly sales combined), and run promotions in the weak January–February period instead of discounting during the peak.
8. **Lift Central region margin (7.9%)** toward the West/East level (13.5–14.9%) by applying the same discount and product-mix rules.

---

## 8. How the Dashboard Was Built

1. **Data cleaning** in Excel (dates, helper columns, validation checks).
2. **PivotTable 1:** Category (Rows) vs Sales and Profit (Values), with a clustered column PivotChart.
3. **PivotTable 2:** Order Date grouped by Years and Months (Rows) vs Sales (Values), with a line PivotChart for the monthly trend.
4. **PivotTable 3:** Sub-Category (Rows) vs Profit (Values), sorted largest to smallest, with a bar PivotChart.
5. **Conditional Formatting:** a green-white-red color scale on Profit to highlight high and low performers.
6. **Slicers:** Region and Segment, connected to all PivotTables for interactive filtering.
7. **Dashboard sheet:** KPI cards (Total Sales, Total Profit, Profit Margin, Units, Discount) and charts assembled on one page.

---

## 9. Repository Structure

```
SCT_DA_1/
├── README.md
├── Task01_Excel_Sales_Dashboard.xlsx    # final dashboard (PivotTables, charts, slicers)
├── Sample - Superstore.csv              # original dataset
└── screenshots/
    ├── 1_full_dashboard.png
    ├── 2_sales_trend.png
    ├── pivot_subcategory.png
    ├── 4_slicer_view.png
    └── 5_key_insights.png
```

**To explore:** download `Task01_Excel_Sales_Dashboard.xlsx`, open it in Microsoft Excel and use the **Region** and **Segment** slicers to filter the PivotTables and charts.

---

## 10. Tools Used

- Microsoft Excel (PivotTables, PivotCharts, Slicers, Conditional Formatting, formulas)
- GitHub (version control and documentation)

---

## 11. Limitations & Next Steps

- The dataset is a **sample/synthetic retail dataset** (2014–2017), so findings illustrate the method rather than describe a real business today.
- Profit is analysed per order line; **costs such as shipping, returns and overheads are not included**.
- Correlation is not causation: high discounts and losses occur together, but a controlled test would be needed to prove cause.
- **Next steps:** add a customer-level (RFM) view, forecast the 2018 seasonal peak, and rebuild the dashboard in Power BI or Tableau.

---

**Author:** *Ch.Harika* · [LinkedIn](https://www.linkedin.com/in/harika-chintalapudi-085535397/) · *SkillCraft Technology, Data Analytics Intern*
