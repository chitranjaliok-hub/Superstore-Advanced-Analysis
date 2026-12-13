# Superstore Sales & Profitability Analysis — Tableau

An interactive Tableau business intelligence project analyzing sales, profitability, discount impact, regional performance, customer segmentation, and pricing scenarios using the Sample Superstore dataset.

🔗 **[View Interactive Story on Tableau Public](https://public.tableau.com/views/SuperstoreAdvanced_17971871999590/SuperstoreSalesProfitabilityAnalysis?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

---

## Project Overview

This project transforms the Superstore dataset (**\$2.30M in sales**, **\$286.4K in profit**, **12.5% profit margin** across **793 customers**) into an interactive business intelligence solution designed to help understand:

- Overall sales and profitability
- Product and sub-category performance
- The relationship between discounts and profit
- Sales growth and regional performance
- Customer value and behavior
- Potential profitability under different discount scenarios

The analysis is presented through five interactive Tableau dashboards organized into a **Tableau Story**.

---

## Business Objectives

The project aims to answer key business questions:

- How are sales and profit performing overall?
- Which categories and sub-categories contribute most to profitability?
- How does discounting affect profit?
- How does performance vary across regions and states?
- Which customers represent the highest-value segments?
- How are sales changing over time?
- What could happen to profitability under different discount scenarios?
- What actions should management prioritize?

---

## Dashboards

### 1. Sales & Profit Executive Dashboard

Provides an executive-level overview of business performance through:

- Total Sales KPI (**\$2.30M**)
- Total Profit KPI (**\$286.40K**)
- Profit Margin KPI (**12.5%**)
- Dynamic parameter-driven scatter plot (`Profit vs Sales`, `Sales vs Discount`, `Quantity vs Discount`, `Discount vs Profit`)

![Sales & Profit Executive Dashboard](Executive_Overview.png)

---

### 2. Profitability & Discount Analysis

Analyzes profitability at product and customer levels using:

- Sub-category profit performance
- Discount vs. profit sensitivity analysis
- Customer profitability bullet benchmarks (FIXED LOD)
- Sub-category 80/20 Pareto revenue curve

![Profitability & Discount Analysis](Profitability_Discount.png)

---

### 3. Sales Growth & Regional Analysis

Examines sales trends and geographical performance through:

- Quarterly sales growth (bars + QoQ growth % line)
- Regional sales and profit performance comparison
- Interactive US state-level sales and profit map

![Sales Growth & Regional Analysis](<Sales Growth Analysis.png>)

---

### 4. Discount Scenario Simulator

An interactive what-if analysis that allows users to change the discount scenario and evaluate its potential effect on profitability.

- Around a **20% flat discount**, scenario profit (**\$280K**) stays close to actual profit (**\$286K**, `-2.1%`), whereas a **30% flat discount** pushes the business into a net loss (**-\$6K**, `-102.1%`).

*Note: The scenario simulator is an assumption-based model intended to explore potential profitability outcomes under alternative discount levels.*

![Discount Scenario Simulator](Discount_Scenario.png)

---

### 5. Customer RFM Analysis

Uses Recency, Frequency, and Monetary Value (RFM) quintile scoring to segment customers based on purchasing behavior:

- **Champions** (`16.0%` of customers) and **Loyal Customers** (`35.1%`) together represent **51.1% of the customer base** and generate **76.6% of total company profit**.
- **Potential Loyalists** (`27.9%`), **At Risk** (`12.9%`), and **Lost Customers** (`8.2%`) highlight targeted upsell and win-back opportunities.

![Customer RFM Analysis](Customer_RFM.png)

---

## Key Business Insights

### 1. Protect profitability from excessive discounting

Discounting should be used selectively (capping blanket markdowns below ~20%) and monitored for margin erosion—especially in `Tables` and `Bookcases`.

### 2. Prioritize high-value customers

Champions and Loyal Customers generate over three-quarters of total profit and should receive strong retention and VIP engagement strategies.

### 3. Develop Potential Loyalists

Customers showing promising purchasing behavior (`27.9%` of the base) can be targeted with personalized bundles and offers to increase order frequency.

### 4. Address At Risk and Lost Customers selectively

Win-back campaigns should focus on high-potential At Risk buyers while avoiding steep margin-eroding discounts on unprofitable segments.

### 5. Investigate regional and sub-category differences

Central region lags behind South in total profit (`$39.7K` vs. `$46.7K`) despite higher sales (`$501.2K` vs. `$391.7K`), driven by heavy discounting in states like Texas and Illinois.

### 6. Use scenario analysis for pricing decisions

The discount simulator supports management decisions by quantifying exact monthly and overall profit impacts before rolling out new discount policies.

---

## Advanced Tableau Techniques

This project demonstrates:

- Interactive dashboards & Tableau Story
- Calculated fields & Row-level what-if modeling
- Level of Detail (FIXED LOD) expressions
- Table calculations (Running Total, Percent of Total, QoQ Difference)
- Percentile-based RFM quintile scoring
- Customer segmentation
- Dynamic metric-selector parameters
- Interactive dashboard filter actions
- Dual-axis bullet & combo charts
- Trend lines & 80/20 Pareto analysis
- Geospatial visualization & KPI cards

---

## Tools & Technologies

- Tableau Desktop / Tableau Public
- Tableau Calculated Fields & Parameters
- LOD Expressions & Table Calculations
- Tableau Dashboard Filter Actions
- Sample Superstore Dataset

---

## 📁 Project Structure

```text
Superstore-Advanced-Analysis/
│
├── README.md
├── Executive_Overview.png
├── Profitability_Discount.png
├── Sales Growth Analysis.png
├── Discount_Scenario.png
├── Customer_RFM.png
│
└── Tableau/
    └── Superstore-Advanced-Analysis.twbx
```
