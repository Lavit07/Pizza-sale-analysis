## Pizza Sales SQL Analysis — End-to-End Business Insights Using SQL

This project focuses on performing a complete **data exploration + business performance analysis** of a pizza delivery company using SQL.
The goal is to understand operational performance, customer ordering behavior, pricing patterns, and product-level sales insights.

The project demonstrates strong foundations in SQL querying, joins, aggregations, filtering, data cleaning, and business reasoning.

### Project Overview

The dataset represents a pizza outlet’s daily operations—covering menu items, pricing, order transactions, and detailed items ordered.
By analyzing ordering behavior and product patterns, the business can improve:

1. **Menu strategy**
2. **Inventory planning**
3. **Operational efficiency**
4. **Pricing optimization**
5. **Promotion targeting**
6. **Revenue performance tracking**

### Dataset Structure
![alt text](<ER DIAGRAM.png>)

This project is not just SQL querying—it answers real business questions that help optimize operations and sales.

🧱 Phase 1: Foundation & Data Inspection
🔍 1. Understanding Product Variety

Question: What pizza categories are offered?
Business Value: Supports menu grouping, marketing segmentation, and inventory categorization.

🍕 2. Checking Product Metadata

Identifying missing ingredients or inconsistent naming helps improve menu data hygiene.

💰 3. Identifying Pricing Gaps

Finding pizzas without a price alerts the business to errors that can cause revenue loss.

🔎 Phase 2: Filtering & Exploration
📅 1. Order Trends on Specific Dates

Analyzing order counts on certain dates helps understand:

seasonality

demand spikes

special events

📉 2. High-Value Product Sorting

Sorting pizzas by descending price identifies premium products and revenue drivers.

🍕 3. Size-Based Insights

Finding L/XL pizzas helps understand demand for larger portions—important for pricing and inventory.

💵 4. Mid-Range Pricing Analysis

Identifying pizzas within a range (e.g., $15–$17) helps in competitor analysis and menu engineering.

🐔 5. Keyword-Based Menu Search

Finding all "Chicken" pizzas gives insight into category breadth and customer preference.

🌙 6. Evening Demand Analysis

Orders after 8 PM show night-time demand—useful for staffing and discount automation.

📈 Phase 3: Sales Performance Analytics
🍕 1. Total Pizzas Sold

Understanding total demand supports:

forecasting

inventory planning

operational efficiency

💲 2. Average Pizza Price

This assists in pricing strategy and revenue optimization.

📦 3. Order Value Calculation

Sum of (price × quantity) per order reveals:

customer spending patterns

average order value (AOV)

revenue per transaction

📊 4. Category-Wise Sales

Helps the business understand which menu categories:

sell the most

require more promotion

need better supply chain planning

🏆 5. High-Performing Categories

Filtering categories selling 5,000+ pizzas identifies top drivers of revenue.

❌ 6. Pizzas Never Ordered

These represent dead stock and menu inefficiencies—important for cost reduction.

⚖️ 7. Price Differences Between Sizes

Price variance analysis supports:

strategic upselling

margin optimization

customer value engineering.

### Steps to Run-

1. Download the ER diagram for the dataset to better understand the relations between the tables.
2. Download pizza sales analytics.sql file in your local machinery.
3. Run the file on your MySQL workbench and see the analysis using SQL.

### 🛠️ Skills Demonstrated

SQL querying (SELECT, WHERE, ORDER BY, GROUP BY, HAVING)

Data cleaning using COALESCE

Multi-table joins for business insights

Aggregations for KPI calculation

Exploratory analysis using filters & conditions

Self-joins for comparative analysis

Business-driven reasoning and interpretation
