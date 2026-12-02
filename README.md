# 📊 Product Sales Analysis Report

> A Power BI project focused on analyzing product sales, revenue trends, profitability, sales targets, order distribution, and geographic performance.

---

## 📌 Table of Contents

1. [📖 Project Overview](#-project-overview)
2. [🎯 Project Objectives](#-project-objectives)
3. [🧰 Tools and Technologies](#-tools-and-technologies)
4. [🗂️ Data Model Overview](#️-data-model-overview)
5. [📊 Power BI Report Pages](#-power-bi-report-pages)
   - [Page 1 – Product Sales Report 1](#page-1--product-sales-report-1)
   - [Page 2 – Product Sales Report 2](#page-2--product-sales-report-2)
6. [💡 Visual-by-Visual Business Insights](#-visual-by-visual-business-insights)
7. [🔎 Interactive Analysis and Filters](#-interactive-analysis-and-filters)
8. [📈 Key Business Questions](#-key-business-questions)
9. [⚠️ Interpretation Notes and Limitations](#️-interpretation-notes-and-limitations)
10. [🚀 Recommendations for Further Improvement](#-recommendations-for-further-improvement)
11. [🧠 Key Learnings](#-key-learnings)
12. [📁 Repository Structure](#-repository-structure)
13. [📷 Project Screenshots](#-project-screenshots)
14. [🏁 Conclusion](#-conclusion)
15. [👤 Author](#-author)
16.  [🙏 Acknowledgement](#-acknowledgement)
---

## 📖 Project Overview

The **Product Sales Data Modeling** project is an interactive Power BI report designed to explore product sales performance from multiple business perspectives. It brings together sales, product, order, calendar, and target-related information to support analysis of revenue, order volume, profitability, sales targets, and geographic performance.

The report is organized into two pages:

- **Product Sales Report 1:** Provides a high-level sales performance overview, including KPI cards, revenue trends, category comparisons, sub-category analysis, and order distribution by state.
- **Product Sales Report 2:** Provides deeper analysis through a city-level revenue map, quantity-versus-profit scatter plot, and monthly category/target comparison matrix.

The report includes slicers for category, month, state, city, sub-category, and order date, allowing users to explore the report using different filters.

> **Scope note:** This README is based on the report pages, visual definitions, field bindings, and table names identified in the supplied PBIX file. It describes what each visual is designed to analyze. Numeric findings and rankings are not stated unless they can be verified from the underlying data.

---

## 🎯 Project Objectives

- Monitor overall sales and order performance through KPI cards.
- Track revenue movement over time using a monthly trend visual.
- Compare actual revenue with sales targets across product categories.
- Analyze sales contribution and order/quantity patterns at sub-category level.
- Review profit margin and average profit measures.
- Explore order distribution across states.
- Visualize revenue distribution by city.
- Examine the relationship between quantity sold and total profit.
- Compare monthly category revenue, sales targets, and sales variance.
- Enable interactive analysis through report slicers.

---

## 🧰 Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Report development and interactive visualization |
| Power Query | Data preparation and transformation, where applied in the PBIX |
| DAX | Measures used by report visuals |
| Data Modeling | Organizing the report's tables and analytical fields |
| Microsoft Excel / source datasets | Potential source-data preparation; verify against the original source files |

---

## 🗂️ Data Model Overview

The PBIX model diagram identifies the following four model tables:

| Table | Role indicated by its fields / report usage |
|---|---|
| `Product_Order_Details` | Product-level fields such as Sub-Category, Revenue, Quantity, and Profit |
| `Orders_List_Dataset` | Order/geography fields such as Order Date, State, and City |
| `Sales_Target_Dataset` | Category and Target fields used for target comparisons |
| `Calender_Table` | Calendar attributes such as Month Name and Month-Year |

---

## 📊 Power BI Report Pages

### Page 1 – Product Sales Report 1

This page is the report's sales overview. It combines headline performance measures with time-based, category-based, sub-category, and state-level analysis.

#### Visual inventory and business insights

| # | Visual / KPI | Fields identified in PBIX | Business insight |
|---:|---|---|---|
| 1 | **Total Sales** | `Measure_Details[Total Revenue]` | Presents the overall revenue measure and gives users a starting point for evaluating business performance. Compare this KPI across date, category, and geographic filters to understand how the selected business segment contributes to revenue. |
| 2 | **Total Orders** | `Measure_Details[Total Orders]` | Indicates order volume. Reviewing it alongside revenue can help distinguish changes driven by order count from changes in average order value. |
| 3 | **Average Profit** | `Measure_Details[Average_Profit]` | Provides an average profitability indicator. Use it with revenue and total profit analysis to avoid judging performance from sales value alone. Confirm the measure's exact DAX definition before interpreting it as average profit per order, product, or transaction. |
| 4 | **Maximum Profit Margin** | `Measure_Details[Max Profit Margin]` | Highlights the maximum profit-margin measure. It can help identify the upper end of margin performance, but it should not be interpreted as the overall or average margin. |
| 5 | **Total Sales Target** | `Measure_Details[Total Sales Target]` | Shows the sales target benchmark. It provides context for assessing whether revenue is tracking against the intended goal. |
| 6 | **YTD Sales** | `Measure_Details[YTD Sales]` | Tracks year-to-date sales. It is useful for monitoring cumulative performance during the year and comparing progress across reporting periods. Confirm the date-table relationship and DAX definition for accurate time intelligence. |
| 7 | **Revenue Trend** | `Calender_Table[Month-Year]`, `Product_Order_Details[Revenue]` | Shows how revenue changes month by month. Look for upward or downward movement, recurring peaks, dips, and periods that may require further investigation. The visual shows trend behavior, not the cause of that behavior. |
| 8 | **Sales vs Target by Category** | `Sales_Target_Dataset[Category]`, `Sales_Target_Dataset[Target]`, `Product_Order_Details[Revenue]` | Compares category-level revenue with target values. It helps identify categories that are above or below their target. Validate that actual revenue and target are being aggregated at compatible category and time grains. |
| 9 | **Sales by Sub-Category (Treemap)** | `Product_Order_Details[Sub-Category]`, `Measure_Details[Total Revenue]`, `Measure_Details[Total Orders]`, `Measure_Details[Units_Sold]` | Provides a sub-category breakdown using the measures assigned to the visual. It can reveal which sub-categories occupy a larger share of the selected measure. Check the active treemap value/measure configuration before describing block size as revenue, orders, or quantity. |
| 10 | **Profit Margin by Sub-Category (Donut)** | `Product_Order_Details[Sub-Category]`, `Measure_Details[Max Profit Margin]` | Compares the maximum profit-margin measure across sub-categories. Use it to identify differences in margin potential, while remembering that a maximum value does not represent typical profitability. |
| 11 | **Orders by State (Funnel)** | `Orders_List_Dataset[State]`, `Measure_Details[Total Orders]` | Compares order volume across states. It can help identify geographic concentration and areas where order activity is comparatively lower. A funnel is not inherently a geographic ranking chart, so a sorted bar chart may be easier to compare state values. |


### Page 2 – Product Sales Report 2

This page extends the overview with geographic revenue, sub-category quantity/profit relationships, and a monthly category-level target comparison.

#### Visual inventory and business insights

| # | Visual / KPI | Fields identified in PBIX | Business insight |
|---:|---|---|---|
| 1 | **Geographic Sales Distribution** | `Orders_List_Dataset[City]`, `Measure_Details[Total Revenue]` | Plots revenue by city. It helps reveal where revenue is concentrated and which locations may warrant deeper sales or operational analysis. Verify city and country/state geographic categorization to reduce mapping ambiguity. |
| 2 | **Quantity vs Profit Analysis (Scatter Plot)** | `Product_Order_Details[Sub-Category]`, `Product_Order_Details[Quantity]` (Sum), `Product_Order_Details[Profit]` (Sum) | Compares total quantity with total profit by sub-category. Sub-categories with high quantity and high profit may represent strong contributors; high quantity with comparatively low or negative profit may warrant pricing, discount, or cost review. The chart shows association, not proof of causation. |
| 3 | **Monthly Category Sales and Target Matrix** | `Calender_Table[Month-Year]`, `Sales_Target_Dataset[Category]`, `Measure_Details[Total Revenue]`, `Sales_Target_Dataset[Target]`, `Measure_Details[Sales Variance]` | Compares monthly revenue, target, and variance across categories. It supports identification of periods and categories where performance differs from plan. Confirm the sign convention of Sales Variance before describing positive and negative values. |
| 4 | **Minimum Target by Category** | `Sales_Target_Dataset[Category]`, `Measure_Details[Minimum Target]` | Displays the minimum target measure by category. It provides a lower-bound target reference, not necessarily the current target or actual sales. Check the DAX definition and aggregation context before drawing conclusions. |

---

## 💡 Visual-by-Visual Business Insights

The following statements can be used as professional report commentary. They are deliberately written as **analytical interpretations**, not as claims about unverified winners, losers, or numerical outcomes.

### 1. Revenue and order performance

- **Total Sales:** Use the revenue KPI to assess the scale of sales generated in the current filter context. Compare it with the sales target to understand performance against plan.
- **Total Orders:** Use order volume to understand transaction activity. When revenue increases while orders remain stable, investigate whether average order value has changed.
- **Average Profit:** Review this measure together with total revenue and total profit to assess whether sales growth is accompanied by stronger profitability.
- **YTD Sales:** Use cumulative sales to monitor progress through the year. Compare equivalent periods across years where the report supports a like-for-like comparison.
- **Total Sales Target:** Treat the target as a benchmark. A target comparison is meaningful only when actual and target values use consistent date and category filters.

### 2. Product and category performance

- **Sales vs Target by Category:** Compare actual revenue with target for each category to identify potential overachievement and shortfalls.
- **Sales by Sub-Category:** Use the treemap to identify the sub-categories that account for larger portions of the selected measure. Review revenue, orders, and quantity together for a more balanced interpretation.
- **Profit Margin by Sub-Category:** Compare margin measures to identify where margin potential differs. Investigate whether high-margin areas also contribute meaningful revenue.
- **Minimum Target by Category:** Use minimum target values as a reference point for target planning, not as a substitute for actual performance.

### 3. Time-based performance

- **Revenue Trend:** Review monthly changes to identify growth patterns, seasonal movement, and unusual fluctuations. Validate unusual movements against order volume, product mix, and business events.
- **Monthly Category Matrix:** Compare category performance over time to identify changes in category contribution and target variance. Use consistent month-year sorting and date filtering.

### 4. Geographic performance

- **Orders by State:** Compare order distribution across states to understand where order activity is concentrated.
- **Geographic Sales Distribution:** Compare revenue across cities to identify major sales locations and potential areas for market development. Consider order volume and profitability before making expansion decisions.

### 5. Volume and profitability

- **Quantity vs Profit Scatter Plot:** Assess whether higher sales volume corresponds with higher profit across sub-categories. Investigate high-volume/low-profit points for possible discounting, product cost, or pricing issues. Also review low-volume/high-profit points for potential growth opportunities.

---

## 🔎 Interactive Analysis and Filters

The report definitions include slicers for:

| Slicer | Field | Analytical use |
|---|---|---|
| Category | `Sales_Target_Dataset[Category]` | Focus analysis on a selected product category |
| Month | `Calender_Table[Month Name]` | Review performance by month |
| State | `Orders_List_Dataset[State]` | Filter analysis by state |
| City | `Orders_List_Dataset[City]` | Focus on a particular city |
| Sub-Category | `Product_Order_Details[Sub-Category]` | Investigate a specific product sub-category |
| Order Date | `Orders_List_Dataset[Order Date]` | Apply a date or date-range filter |

Use slicers to move from an overall view to a focused segment. If the same slicer is intended to affect both report pages, configure it through **View → Sync slicers** and verify the Sync and Visible settings for each page.

---

## 📈 Key Business Questions

This report can help stakeholders investigate questions such as:

1. What is the total revenue generated in the selected reporting period?
2. How does order volume change when revenue changes?
3. How is revenue progressing against the sales target?
4. Which product categories require closer target-performance review?
5. How does revenue vary across months?
6. Which sub-categories contribute most to the selected sales, order, or quantity measure?
7. How do profit measures differ across sub-categories?
8. Which states and cities show stronger order or revenue activity?
9. Does higher quantity sold correspond with higher total profit?
10. How does category performance change from month to month?

---

## ⚠️ Interpretation Notes and Limitations

- The visual definitions identify the fields and measures used, but the report's rendered values were not available for independent verification during this file inspection. Therefore, this README does not state specific top-performing cities, categories, months, or numerical KPI results.
- The exact DAX expressions for measures such as `Average_Profit`, `Max Profit Margin`, `Minimum Target`, `Sales Variance`, and `YTD Sales` should be reviewed before assigning a precise business definition.
- The treemap contains multiple measure projections in its visual definition. Confirm which measure is currently used to size the rectangles and which fields appear in tooltips.
- The model layout identifies five tables, but relationship cardinality, active/inactive status, cross-filter direction, and join columns should be documented from the actual Model view or model metadata.
- Confirm that the calendar table is correctly related to the relevant order-date field and marked as a date table if time-intelligence calculations depend on it.
- For the map, validate geographic data categories and consider including State/Country context where city names may be ambiguous.
- A visual indicates patterns and relationships; additional investigation is needed before attributing causes to those patterns.

---

## 🚀 Recommendations for Further Improvement

1. **Add target achievement percentage:** Create a measure such as `Sales Achievement % = DIVIDE([Total Revenue], [Total Sales Target])` after confirming that the two measures use compatible filter context.
2. **Add variance percentage:** Show the percentage difference between actual revenue and target alongside the absolute variance.
3. **Improve sub-category comparison:** Consider a sorted bar chart for precise ranking, alongside the treemap for contribution/share.
4. **Review the state funnel:** Consider a sorted horizontal bar chart if the goal is to compare order counts across independent states.
5. **Add profit context to the map:** Include total profit and order count in tooltips so revenue concentration is not interpreted as profitability by itself.
6. **Improve scatter plot interpretation:** Add clear axis titles, data labels where readable, and reference lines if they support the analysis.
7. **Standardize time filters:** Use a shared calendar table and synchronize the relevant slicers across both pages.
8. **Add dynamic titles:** Reflect selected category, city, state, or period in visual titles where useful.
9. **Validate measure definitions:** Document the DAX formula and business definition for every KPI in a dedicated measure reference.
10. **Add data-quality checks:** Validate missing city/state values, duplicate keys, date coverage, and consistency between sales and target tables.

---

## 🧠 Key Learnings

- Designing multi-page Power BI reports for different levels of business analysis.
- Using KPI cards to summarize sales and profitability indicators.
- Applying time-based analysis through calendar attributes.
- Comparing actual revenue with sales targets.
- Analyzing product performance at category and sub-category levels.
- Exploring geographic sales patterns through map visuals.
- Using scatter plots to investigate volume and profitability relationships.
- Combining slicers and synchronized filters for interactive reporting.
- Communicating analytical findings in a business-oriented format.

---

## 📁 Repository Structure

```text
📦 PowerBI_Product_Sales_Analysis
 ┣ 📂 Analysis_Documentation
 ┃ ┗ 📄 PowerBI_Product_Sales_Analysis_Document.pdf
 ┣ 📂 PowerBI_Project
 ┃ ┗ 📄 PowerBI_Product_Sales_Analysis_Report.pbix
 ┣ 📂 PowerBI_Raw_Datasets
 ┃ ┣ 📄 List of Orders.csv
 ┃ ┣ 📄 Order Details.csv
 ┃ ┗ 📄 Sales Target.csv
 ┣ 📂 Sales_Report_Images
 ┃ ┣ 📄 Product_Sales_Analysis_Report_1.png
 ┃ ┣ 📄 Product_Sales_Analysis_Report_2.png
 ┃ ┗ 📄 Product_Sales_Data_Modeling.png
 ┗ 📄 README.md
```
---

## 📷 Project Screenshots

Add the screenshots exported from Power BI Desktop to a folder named `Screenshots` in the same repository as this README.

### Data Model View

![Data Model View – Power BI](Sales_Report_Images/Product_Sales_Data_Modeling.png)

### Report Page 1 – Product Sales Overview

![Product Sales Report 1](Sales_Report_Images/Product_Sales_Analysis_Report_1.png)

### Report Page 2 – Detailed Sales Analysis

![Product Sales Report 2](Sales_Report_Images/Product_Sales_Analysis_Report_2.png)

---

## 🏁 Conclusion

The Product Sales Data Modeling report brings together revenue, order, target, product, profitability, and geographic analysis across two interactive Power BI pages. The first page provides a high-level view of sales performance, while the second page supports deeper investigation of location-level revenue, sub-category profitability, and monthly category performance against targets.

Together, these views provide a structured foundation for monitoring business performance, identifying areas that need further investigation, and supporting data-informed sales decisions. The strongest conclusions should be finalized after validating the underlying data values, DAX measure definitions, and model relationships.

---

## 👤 Author

**Manikandan S**

Aspiring Data Analyst | Learning Advanced Excel | SQL | Power BI | Tableau | Python | Data Visualization & Business Insights

- 🔗 LinkedIn: https://www.linkedin.com/in/manikandan042/
- 💻 GitHub: https://github.com/ManikandanSuriyakumar
- 📧 Email: manisuriyakumar042@gmail.com

---

## 🙏 Acknowledgement

This project was developed as a hands-on learning exercise to demonstrate data preparation, transformation, aggregation, modeling workflows and Dashboard & Reports in Microsoft Power BI using Product Sales-related datasets and Data Models.

---

⭐ If you found this project helpful, consider giving the repository a star!
