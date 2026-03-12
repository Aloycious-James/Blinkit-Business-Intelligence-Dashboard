# Blinkit Business Intelligence Dashboard

## Project Overview

This project presents a Business Intelligence analysis of Blinkit operational data using Power BI. The objective is to transform raw business data into actionable insights related to delivery performance, customer behavior, product demand, and revenue patterns. The project demonstrates how interactive dashboards can support data-driven decision making in marketplace platforms.

---

## Project Objective

The goal of this project is to analyze Blinkit's business operations by integrating multiple datasets and developing interactive dashboards that help stakeholders monitor operational performance, identify bottlenecks, and understand customer demand patterns.

---

## Dataset Description

The analysis uses multiple operational datasets representing different aspects of the Blinkit business ecosystem.

Tables used in this project include:

Customers  
Orders  
Order Items  
Products  
Delivery Performance  
Inventory  
Customer Feedback  
Marketing Performance

These datasets were modeled together to create a unified analytical framework for dashboard reporting.

---

## Data Preparation

Data preparation involved several steps to ensure the datasets were suitable for analysis.

• Data cleaning and validation  
• Handling missing values and inconsistent entries  
• Creating relationships between tables  
• Building calculated columns and measures using DAX  
• Preparing fields for visualization and aggregation

A structured data model was created to enable cross-table analysis.

---

## Data Model

The data model integrates multiple tables through relational connections. Key relationships include:

Orders linked to Customers through Customer ID  
Orders linked to Order Items through Order ID  
Order Items linked to Products through Product ID  
Orders linked to Delivery Performance through Order ID

This relational model enables analysis across operational, product, and customer dimensions.

---

## Dashboards Developed

### Executive Overview Dashboard

Provides high-level business metrics for management monitoring.

Key metrics included:

Total Orders  
Total Revenue  
Average Delivery Time  
Delayed Orders  

Visualizations include order trends, delivery status distribution, and payment method usage.

---

### Delivery Performance Dashboard

Focuses on logistics and operational efficiency.

Key analyses include:

Delivery time distribution  
Distance versus delivery time relationship  
Delivery partner performance comparison  
Delay reasons analysis  

This dashboard helps identify operational bottlenecks and performance variations.

---

### Customer and Product Intelligence Dashboard

Analyzes customer behavior and product demand patterns.

Key insights include:

Customer segment distribution  
Product category demand  
Customer satisfaction ratings  
Order distribution across regions

This dashboard supports marketing and product planning decisions.

---

## Key Insights

Most orders are delivered on time, indicating generally stable operational performance.

Delivery time tends to increase with distance, although certain short-distance orders still experience delays, suggesting operational inefficiencies.

Product demand is concentrated in specific categories, highlighting opportunities for inventory optimization.

Customer feedback ratings are mostly between three and four stars, indicating moderate customer satisfaction with potential room for improvement.

---

## Business Recommendations

Improve route optimization and logistics planning for delivery partners with consistently higher delivery times.

Increase inventory allocation for high-demand product categories.

Target frequent and premium customers through marketing campaigns and loyalty programs.

Investigate operational factors affecting delayed deliveries in high-volume regions.

---

## Tools and Technologies Used

Power BI  
DAX  
Excel / CSV datasets  
Data Modeling  
Data Visualization

---

## Skills Demonstrated

Data Cleaning and Preparation  
Business Intelligence Dashboard Development  
Data Modeling in Power BI  
DAX Calculations  
KPI Design and Monitoring  
Business Insight Generation

---

## Project Files

Blinkit BI Dashboard.pbix – Power BI dashboard file  
Blinkit BI Presentation.pptx – Project presentation  
README.md – Project documentation

---

## Author

Aloycious James  
Data Analytics Enthusiast
