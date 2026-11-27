# Unilever Sales Data Analysis | Excel Dashboard

## Project Overview

This project focuses on analyzing Unilever sales data from 2022 to 2024 using Microsoft Excel. The objective is to evaluate sales performance, identify trends, understand product and regional contributions, and generate meaningful business insights.

An interactive Excel dashboard was developed to present key performance indicators (KPIs) and allow users to explore sales data through interactive slicers.

## Objectives

- Analyze overall revenue and units sold.
- Identify monthly and yearly sales trends.
- Evaluate category-wise and brand-wise performance.
- Compare sales performance across different regions and channels.
- Understand sales patterns based on promotion flags.
- Identify top-performing products and SKUs.
- Present findings through an interactive dashboard.

## Tools Used

- Microsoft Excel
- PivotTables
- PivotCharts
- Excel Formulas
- Data Cleaning
- Data Visualization
- Interactive Slicers

## Dataset Overview

The dataset contains sales transaction information covering 2022–2024.

Key columns include:

- Date
- SKU
- Brand
- Segment
- Category
- Pack Type
- Channel
- Region
- Unit Price
- Units Sold
- Delivered Quantity
- Available Stock
- Delivery Days
- Promotion Flag

## Project Workflow

### 1. Data Cleaning
- Checked for missing values.
- Identified and reviewed duplicate records.
- Checked inconsistent text entries and formatting.
- Examined numerical columns for unusual values.
- Verified date formats and data consistency.

### 2. Feature Engineering

Created additional columns to support analysis:

- Year – Extracted from the transaction date.
- Month – Extracted as a numerical month.
- MonthName – Converted numerical months into readable names.
- Revenue – Calculated using Units Sold × Unit Price.

### 3. Exploratory Data Analysis

Created PivotTables to investigate:

- Monthly and yearly sales performance.
- Category-wise revenue and units sold.
- Brand-wise sales performance.
- Regional sales distribution.
- Sales contribution by channel.
- Promotion flag comparisons.
- Top-performing SKUs.

### 4. Dashboard Development

Developed an interactive Excel dashboard featuring:

- Total Revenue
- Total Units Sold
- Sales Growth Percentage
- Monthly Sales Trends
- Category and Brand Performance
- Regional Sales Distribution
- Channel Contribution
- Promotion Analysis
- Top-performing SKUs

Interactive slicers were added for Year, Category, Brand, Region, Channel, and Promotion Flag.

## Dashboard Preview

![Unilever Sales Dashboard](Dashboard_Screenshot.png)

## Key Insights

1. **Revenue Growth:** Revenue increased by approximately 164% between 2022 and 2024. The corresponding growth in units sold indicates demand-led business expansion.

2. **Category Performance:** Yogurt emerged as the leading category and a major revenue contributor. Maintaining its premium product mix while protecting market share against substitutes is important.

3. **Regional Performance:** PL-South recorded the highest regional sales, although the difference between regions was relatively small. Localized promotional strategies could help strengthen regional performance.

4. **Channel Performance:** Sales were distributed relatively evenly across Retail, E-commerce, and Discount channels, highlighting the importance of a balanced channel strategy.

5. **Promotion Analysis:** Promotion-flagged records did not demonstrate a clear sales uplift. Promotional strategies should be redesigned and evaluated using like-for-like weekly comparisons.

6. **Operational Performance:** Average delivery time was approximately three days. Maintaining delivery efficiency during peak periods and protecting high-performing SKUs through safety stock and timely replenishment can support consistent sales.

## Business Recommendations

- **Strengthen Leading Categories:** Maintain the strong performance of Yogurt through appropriate pricing, product positioning, and premium offerings.

- **Optimize Channel Strategies:** Promote premium packs through E-commerce, value bundles through Discount channels, and core multipacks through Retail.

- **Improve Promotional Effectiveness:** Redesign promotional campaigns and measure their impact through comparable weekly sales periods.

- **Improve Regional Performance:** Use localized marketing campaigns to strengthen sales in regions with growth potential.

- **Strengthen Inventory Management:** Establish safety stock thresholds for top-performing SKUs and prioritize replenishment to prevent stockouts.

- **Maintain Delivery Efficiency:** Sustain the approximately three-day delivery performance, particularly during periods of high demand.

## Project Files

| File | Description |
|---|---|
| Sales_Analysis.xlsx | Complete Excel analysis and interactive dashboard |
| Dashboard_Screenshot.png | Preview of the final dashboard |

## Conclusion

This project demonstrates the use of Microsoft Excel for data cleaning, exploratory data analysis, KPI development, data visualization, and business reporting.

The interactive dashboard provides a structured overview of sales performance and helps identify patterns that can support data-driven business decisions.

---

**Project Category:** Data Analytics  
**Tool:** Microsoft Excel  
**Period Analyzed:** 2022–2024
