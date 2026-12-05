# Amazon Sales Analytics Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-276FBF)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-146EB4)
![Analysis Period](https://img.shields.io/badge/Period-2020--2024-FF9900)

<p align="center">
  <img src="assets/Cover.png" alt="Cover" width="100%" />
</p>

## Project Overview

The **Amazon Sales Analytics Dashboard** is an interactive Power BI report designed to explore sales performance across the 2020–2024 period.

The report brings together high-level business monitoring, detailed sales analysis, and a dedicated view of the United States market. It examines how sales are distributed across countries and product categories, how performance changes over time, how payment methods relate to sales and order volumes, and how sales are distributed across US states.

The objective is to turn transactional sales data into an organized analytical experience that supports business performance monitoring and further investigation through interactive filtering and drill-down capabilities.

## Dashboard Structure

The report contains four pages: a cover page and three analytical sections.

### 1. General Insights

This page provides a global overview of sales performance and distribution.

**Visuals and analysis include:**

- **Global sales map:** Displays sales performance by country using the report's KPI Value measure.
- **Category-to-country Sankey diagram:** Shows the relationship between product categories and countries, with total sales amount used as the flow measure.
- **Annual sales trend:** A stacked area chart showing TotalAmount by year across the analysis period.
- **KPI cards:** HTML-based KPI cards that summarize selected business measures.
- **Interactive slicers:** Year, country, and category filters allow users to focus the report on a selected period, market, or product group.

**Questions this page helps investigate:**

- How is sales performance distributed geographically?
- Which product categories contribute to sales across different countries?
- How does total sales amount change from year to year?
- How do the results change when a specific year, country, or category is selected?

  <p align="center">
  <img src="assets/Screenshot_25.png" alt="Screenshot_25" width="100%" />
</p>

### 2. Total Sales Analysis

This page provides a more detailed view of sales performance, product mix, purchasing behavior, and discounts.

**Visuals and analysis include:**

- **Country and category sales table:** Presents TotalAmount broken down by country and product category.
- **Category contribution donut chart:** Compares the sales contribution of each product category.
- **Revenue KPI card:** Displays the revenue measure in a custom HTML-based card.
- **Monthly sales growth KPI:** Highlights the monthly growth measure.
- **Average Purchase Value KPI:** Tracks average purchase value.
- **Payment method analysis:** A scatter chart comparing total sales and total orders by payment method.
- **Sales and discount comparison:** A combo chart comparing TotalAmount and Discount by year.
- **Interactive slicers:** Category, country, and year filters support focused analysis.

**Questions this page helps investigate:**

- How is revenue distributed across product categories and countries?
- Which categories account for a larger or smaller share of sales?
- How does monthly sales growth change over time and across selections?
- What is the average purchase value within the selected context?
- How do sales and order volumes vary by payment method?
- How do discounts compare with total sales across the years?

  <p align="center">
  <img src="assets/Screenshot_26.png" alt="Screenshot_26" width="100%" />
</p>

### 3. USA Sales Analysis

This page focuses specifically on the United States and examines the geographical distribution and annual development of sales.

**Visuals and analysis include:**

- **State-level treemap:** Compares sales amount across US states.
- **US sales map:** Displays the geographical distribution of the KPI Value measure by state.
- **Annual sales trend:** A line chart showing the KPI Value measure by year, filtered to the United States.
- **Sales decomposition tree:** Breaks down total sales amount by year and product category, helping users explore the factors behind the overall result.

**Questions this page helps investigate:**

- Which US states contribute more or less to sales?
- How does sales performance vary geographically across the United States?
- How has US sales performance evolved over the analysis period?
- How do year and product category contribute to the total sales amount?
  <p align="center">
  <img src="assets/Screenshot_27.png" alt="Screenshot_27" width="100%" />
</p>

## Key Analytical Areas

| Analytical Area | What the Dashboard Examines |
|---|---|
| Sales performance | Revenue and total sales amount across the selected period |
| Geographic performance | Country-level distribution and US state-level performance |
| Product categories | Category contribution and category-to-country sales relationships |
| Time trends | Annual sales development and monthly sales growth KPI |
| Purchase behavior | Average Purchase Value and orders by payment method |
| Discounts | Annual comparison of discounts and total sales |
| Interactive exploration | Year, country, and category filtering, plus sales decomposition |

## Power BI Features & Implementation

- **DAX measures** for KPI calculations and business metrics.
- **Custom HTML KPI cards** for revenue, monthly growth, average purchase value, and other report indicators.
- **Interactive slicers and cross-filtering** to explore the data under different selections.
- **Custom map visualizations** for country-level and US state-level analysis.
- **Sankey diagram** to explore the relationship between product categories and countries.
- **Decomposition tree** to investigate total sales by year and category.
- **Combo chart and scatter chart** to compare sales, discounts, orders, and payment methods.
- **Data modeling** to organize the sales data and support consistent calculations across report pages.

## Tools & Technologies

- Microsoft Power BI Desktop
- DAX
- Power Query
- HTML-based KPI visual
- Custom Power BI visuals, including Sankey and map visuals

## How to Explore the Dashboard

1. Open the `.pbix` file in Power BI Desktop.
2. Start from the cover page and navigate to the analytical pages.
3. Use the slicers on the General Insights and Total Sales Analysis pages to filter by year, country, or category.
4. Select elements within the charts to explore related values across the report.
5. Use the USA Sales Analysis page to investigate state-level distribution and the year/category decomposition of sales.

## Project Objective

The purpose of this dashboard is not only to present sales figures, but also to make it easier to explore the dimensions behind business performance. By combining geographic, product, temporal, and purchasing analyses in one report, users can move from an overall performance view to more focused questions about where sales are generated and how they change.

## Author

**Amr Rabie**  
Junior Data Analyst | Football Data Analyst  
[LinkedIn Profile](https://www.linkedin.com/in/amrrabie445/)

---

*This repository documents the report structure and analytical capabilities. Numerical conclusions such as the top-performing country, leading category, highest-sales state, or strongest payment method should be added only after verifying the corresponding values in the live dashboard.*
