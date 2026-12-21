# E-Commerce Sales & Business Performance Analysis | Power BI

## 📌 Project Overview

This project focuses on analysing **2025 e-commerce sales and business performance** using Microsoft Power BI.

The objective was to transform raw business data into meaningful insights by analysing sales trends, product performance, customer purchasing behaviour, returns, and order cancellations.

An interactive Power BI dashboard was developed to help stakeholders monitor key performance indicators (KPIs), identify business trends, and make data-driven decisions.

## 🎯 Business Objectives

- Analyse overall sales and revenue performance.
- Identify high-performing product categories and products.
- Understand customer purchasing behaviour and segmentation.
- Evaluate order cancellations and product returns.
- Track monthly revenue trends.
- Generate actionable business recommendations.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations, measures and calculated columns |
| Data Modelling | Establishing relationships between business tables |

## 📂 Dataset Overview

The project dataset contains the following tables:

| Table | Description |
|---|---|
| Orders | Transaction details, order dates, quantities, prices and order status |
| Customers | Customer information and customer attributes |
| Products | Product details, categories, brands and costs |
| Returns | Returned order information |
| Project Brief | Project requirements and business objectives |

**Analysis Period:** January – December 2025

## 🧹 Data Cleaning & Transformation

Data preparation was performed using Power Query.

Key activities included:

- Removed exact duplicate transaction records.
- Handled missing customer names by replacing them with "Unknown".
- Retained missing delivery dates for undelivered orders.
- Preserved missing shipping cost values rather than making unsupported assumptions.
- Standardized text values using Trim and Clean transformations.
- Corrected data types for dates, identifiers, quantities and numerical columns.
- Validated relationships between transaction and master data tables.

## 🗂️ Data Modelling

Created relationships between the following tables:

- Customers → Orders
- Products → Orders
- Orders → Returns
- Date Table → Orders

A dedicated Date Table was created and marked as a Date Table to support time-based analysis.

## 📊 Key KPIs & DAX Analysis

The dashboard includes the following key performance indicators:

| KPI | Description |
|---|---|
| Total Orders | Distinct count of orders |
| Total Quantity Sold | Total quantity ordered |
| Gross Revenue | Revenue before discounts |
| Net Revenue | Gross revenue after discounts |
| Total Profit | Product-level profit after discounts, before shipping and returns |
| Average Order Value (AOV) | Net Revenue divided by Total Orders |
| Return Rate | Returned orders as a percentage of total orders |
| Cancellation Rate | Cancelled orders as a percentage of total orders |
| Profit Margin | Total Profit as a percentage of Net Revenue |
| Customer Repeat Rate | Active customers with 2 or more orders as a percentage of active customers |

Additional DAX calculations included:
- Previous Month Revenue
- Month-over-Month (MoM) Revenue Growth
- Customer Segmentation using calculated columns

## 📈 Dashboard Features

The interactive dashboard includes:

**1. Sales Performance**
- Monthly revenue trend analysis.
- Total Orders, Net Revenue and Total Profit.
- Average Order Value.

**2. Product Performance**
- Revenue comparison across product categories.
- Top 10 revenue-generating products.

**3. Customer Insights**
- Customer segmentation into One-Time, Repeat and Loyal Customers.
- Customer distribution and repeat purchasing behaviour.

**4. Operational Performance**
- Return Rate and Cancellation Rate.
- Interactive order-status analysis through slicers.

**5. Interactive Filters**
- Region
- City
- Order Status

These slicers allow users to explore business performance across different selections.

## 💡 Key Business Insights

- Analysed **3,200 unique orders** across the 2025 dataset.
- Evaluated a customer base of **1,000 customers**.
- October–November emerged as the strongest revenue period.
- Home & Kitchen was the leading revenue-generating product category.
- Coffee Maker Model 20 was the highest-revenue product in the Top 10 analysis.
- The overall dashboard showed a **5.81% return rate** and a **6% cancellation rate**.

## 🎯 Business Recommendations

Based on the analysis, the following recommendations were identified:

1. **Revenue Optimization:** Investigate the factors driving October–November growth and plan targeted campaigns during weaker revenue periods.

2. **Inventory Management:** Prioritize inventory planning for high-performing product categories and products.

3. **Customer Retention:** Develop targeted engagement strategies to encourage repeat purchases and strengthen customer loyalty.

4. **Return Reduction:** Investigate return reasons and identify opportunities to improve product quality and customer satisfaction.

5. **Order Fulfilment:** Analyse cancellation patterns and operational bottlenecks to improve order fulfilment performance.

## 📚 Key Learnings

Through this project, I strengthened my practical understanding of:

- Data cleaning and transformation using Power Query.
- Building relational data models in Power BI.
- Writing DAX measures and calculated columns.
- Developing KPIs and time-intelligence calculations.
- Designing interactive dashboards using charts and slicers.
- Translating data findings into meaningful business recommendations.

## 🚀 Conclusion

This project demonstrates an end-to-end business intelligence workflow, from raw data preparation and modelling to KPI development, interactive visualization, and business insight generation.

The experience reinforced an important principle:

**Data Analytics is not just about presenting numbers; it is about understanding business problems and turning data into actionable insights.**

---

**Project Type:** End-to-End Data Analytics / Business Intelligence

**Domain:** E-Commerce

**Tools:** Power BI | Power Query | DAX

**Analysis Year:** 2025

**Created as part of my journey towards becoming a Data Analyst.**
