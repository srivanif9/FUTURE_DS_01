# FUTURE_DS_01
The objective of this project is to analyze business sales data to identify revenue trends, top-selling products, high-performing countries, and customer purchasing behavior. The analysis provides meaningful business insights and recommendations to support data-driven decision-making.

*Objective*

Analyze business sales performance.
Identify revenue trends over time.
Discover the top-selling products.
Find the highest revenue-generating countries.
Analyze customer purchasing patterns.

Dataset: Online Retail Dataset

The dataset contains transactional records of an online retail store with the following information:
Invoice Number
Product Description
Quantity
Invoice Date
Unit Price
Customer ID
Country

**Tools & Technologies**
Python
Jupyter Notebook
Pandas
NumPy
Matplotlib
Seaborn


**Data Cleaning**
The following preprocessing steps were performed:
Removed duplicate records.
Removed cancelled transactions.
Removed missing Customer IDs and Product Descriptions.
Removed rows with negative Quantity and Unit Price.
Converted Invoice Date into datetime format.
Created a new Revenue column using:
Revenue = Quantity × Unit Price

**Analysis Performed**
The following analyses were carried out:
Revenue Trend Analysis
Monthly Sales Analysis
Top 10 Products by Revenue
Top 10 Countries by Revenue
Top Customers Analysis
KPI Calculation
Total Revenue
Total Orders
Total Customers
Average Order Value
Business Insights Generation

**Key Insights**

A small number of products contribute significantly to the overall revenue.
Revenue shows monthly fluctuations, indicating seasonal demand.
The United Kingdom contributes the highest sales among all countries.
A small group of loyal customers generates a large portion of total revenue.
Sales are concentrated in a few high-performing regions.

**Business Recommendations**
Focus marketing efforts on top-selling products.
Expand business in high-performing countries.
Improve customer retention through loyalty programs.
Promote products during peak sales periods.
Use sales insights to optimize inventory management.
