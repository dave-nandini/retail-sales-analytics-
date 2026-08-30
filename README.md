This project focuses on analyzing historical retail transaction data to uncover purchasing trends, seasonal sales patterns, and customer behavioral segments. By transforming raw sales logs into an interactive data analysis workflow within Google Colab, this project provides data-driven recommendations to optimize inventory management, improve targeted marketing strategies, and maximize profit margins

Key Insights & Business FindingsPeak Sales Periods: 
Identified key revenue drivers, including peak sales months (e.g., Q4 holiday spikes) and the highest-performing days of the week.
Top Product Performance: Segmented inventory into high-margin vs. high-volume items, revealing that [Insert Top Category, e.g., Electronics] generated the highest overall revenue.
Customer Purchasing Patterns: Uncovered average order value (AOV) trends and identified the most common basket combinations for cross-selling opportunities.

Data Stack & Libraries:-
Used Environment: Google Colab
Data Manipulation: Python, Pandas, NumPy
Data Visualization & Dashboarding: Matplotlib, Seaborn, Plotly 
Key Techniques: Exploratory Data Analysis (EDA), Time-Series Analysis

How to Run and Explore the Project
1. Open the Notebook: Click the "Open in Colab" badge at the top of the notebook file inside this repository to launch the code directly in your browser.
2. Load the Data: The notebook is configured to pull the retail sales dataset directly from GitHub, so you can execute the cells without uploading files manually.
3. Run All Cells: Go to Runtime ➡️ Run all to generate the interactive visualizations and dashboard metrics.

## 🗄️ PostgreSQL & SQL Analysis

PostgreSQL was used for database storage and SQL-based analysis.

### Database Work
- Created PostgreSQL database
- Created and populated retail sales table
- Performed data validation
- Handled date and numeric fields

### Basic SQL Analysis
- Total Sales
- Total Profit
- Total Orders
- Total Customers
- Total Quantity
- Sales by Category
- Profit by Category
- Sales by Region

### SQL Files
- [Database Setup](sql/database_setup.sql)
- [Basic SQL Analysis](sql/basic_analysis.sql)


# Retail Sales Analysis Dashboard 📊

An interactive Power BI dashboard designed to analyze retail sales, profitability, regional performance, and customer segments to drive data-backed business decisions.

## 🛠️ Tools & Technologies Used
* **Power BI Desktop:** For data modeling, DAX calculations, and visualization.
* **Power Query:** For data cleaning, transformation, and ETL processes.
* **DAX Formulas:** Developed custom measures for Average Order Value (AOV), Profit Margins, and Year-over-Year (YoY) growth.


## 📸 Dashboard Preview

### Page 1: Sales & Profit Overview
![Sales Dashboard](images/Retail_sales_analytics_dashboard-1.png)

![Sales Dashboard](images/Retail_sales_analytics_dashboard-2.png)

![Sales Dashboard](images/Retail_sales_analytics_dashboard-3.png)

![Sales Dashboard](images/Retail_sales_analytics_dashboard-4.png)

![Sales Dashboard](images/Retail_sales_analytics_dashboard-5.png)

### Page 2: Customer & Regional Analysis
![Customer Dashboard](images/Product_and_customer_analysis_1.png)

![Customer Dashboard](images/Product_and_customer_analysis_2.png)

![Customer Dashboard](images/Product_and_customer_analysis_3.png)

![Customer Dashboard](images/Product_and_customer_analysis_4.png)

![Customer Dashboard](images/Product_and_customer_analysis_5.png)

![Customer Dashboard](images/Product_and_customer_analysis_6.png)
