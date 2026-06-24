# Sales-and-profitability-analysis-of-Auto-Components-India-using-Power-BI
Developed an interactive power BI dashboard to analyse sales and profitability Auto Components India . this project includes sales trends , product performance , regional analysis , customer contribution , and profitability insights to support data-driven decision making 
# Sales Profitability Analysis of Auto Components India using Power BI

## Project Overview
This project analyzes sales, profitability, customer performance, product performance, and regional business trends of an Indian auto components company using Power BI.

The dashboard helps management identify profitable products, high-value customers, regional performance, and business opportunities for FY 2026.

---

## Objectives

- Analyze overall sales and profitability performance.
- Identify high-revenue and high-margin products.
- Evaluate customer and customer category performance.
- Compare regional sales and profitability.
- Assess the impact of transport costs on profit margins.
- Provide business recommendations for FY 2026.

---

## Dataset Information

The dataset contains the following fields:

- Sale Date
- Month of Sale
- Product Group
- Product Name
- Product Category
- Industry Segment
- Customer
- Region
- Customer Category
- Product Actual Price
- Selling Price
- Quantity Sold
- Sub Total
- Transport Expense
- Total Selling Value
- Actual Total Value
- Profit/Loss Value
- Profit/Loss Percentage

---

## Dashboard Structure

### Sheet 1 – Overview Dashboard

KPIs:
- Total Sales Value
- Total Profit
- Total Quantity Sold
- Net Profit Margin %
- Transport Cost

Visualizations:
- Sales Trend Over Time
- Sales Contribution by Product
- Product Performance Summary

---

### Sheet 2 – Product Performance Analysis

Visualizations:
- Sales Contribution by Product (Treemap)
- Product-wise Sales Distribution
- Product Performance: Quantity vs Profit Margin
- Product Performance Summary with Profitability Insights

Analysis:
- Best-selling products
- Most profitable products
- High-volume low-margin products

---

### Sheet 3 – Customer & Region Analysis

Visualizations:
- Sales Contribution by Customer
- Regional Profitability Analysis
- Sales Distribution by Customer Category
- Customer Performance: Sales vs Profitability

Analysis:
- Top-performing customers
- Customer category contribution
- High-performing and underperforming regions

---

### Sheet 4 – Profit & Cost Analysis

Visualizations:
- Product Performance: Quantity vs Profit Margin
- Transport Cost Contribution by Product
- Actual Price vs Selling Price Analysis
- Profitability and Cost Summary

Analysis:
- Impact of transport expenses
- Pricing strategy effectiveness
- Profitability drivers

---

### Sheet 5 – Key Insights & Conclusion

Key Findings:
- High sales do not always result in high profits.
- Product profitability varies significantly.
- Transport costs affect overall margins.
- Customer and regional performance differ considerably.
- Pricing strategy influences profitability.

Recommendations:
- Focus on high-margin products.
- Re-evaluate customer categories.
- Set FY 2026 sales targets based on FY 2025 performance.
- Improve regional business strategies.
- Promote high-value critical products across all regions.

---

## Power BI Features Used

- KPI Cards
- Treemap
- Scatter Plot
- Donut Chart
- Table Visualization
- Slicers
- DAX Measures
- Conditional Formatting
- Interactive Dashboard Design

---

## DAX Measures

### Net Profit Margin %

```DAX
Net Profit Margin % =
DIVIDE(
    SUM('Table'[Diff - Selling & Act total price]),
    SUM('Table'[Total Selling Value]),
    0
) * 100
