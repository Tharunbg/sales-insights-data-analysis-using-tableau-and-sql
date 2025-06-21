<h1 align="center">Sales Insights - Data Analysis using Tableau and SQL</h1>

This project provides a comprehensive analysis of sales for an India-based hardware company. It utilizes SQL for data extraction and transformation, and Tableau for advanced data visualization and business intelligence.

### About Project

- Performed sales insights analysis for an India-based hardware company to identify key performance trends.
- Developed ETL mappings using SQL to extract data from unstructured sources, transforming it into a staging area for data cleaning and designing a star schema data model.
- Developed a Tableau dashboard to perform quantitative analysis, producing visualizations to draw insights based on parameters affecting company performance and providing data-driven business solutions.

## Technologies Used

* Advance Excel
* MySQL | SQL Server
* Tableau | Power BI
* Statistics

## Certifications and References

- Data Visualization with Tableau - by Simplilearn
- Databases and SQL for Data Science with Python - by IBM
- Statistics for Data Science with Python - by IBM
- Data Visualization with Advanced Excel - by PWC

## Project - India based Hardware company Sales Insights - Data Analysis performed on Tableau and SQL
  
### Tableau Dashboard Link

[Tableau Dashboard: Revenue Analysis](https://public.tableau.com/views/SalesInsights-DataAnalysisProject/Dashboard-RevenueAnalysis?:language=en-US&:display_count=n&:origin=viz_share_link)

### Problem Statements
The Sales Director requires a clear view of company performance across various Indian states to optimize discount strategies and revenue growth.

- Q1. Revenue breakdown by cities.
- Q2. Revenue breakdown by years and months.
- Q3. Top 5 customers by revenue and sales quantity.
- Q4. Top 5 Products by revenue.
- Q5. Net Profit and Profit Margin by Market.

### Approach - Project Planning and Aims Grid
  
#### 1. Purpose: What? Why? What do we want to achieve?
To unlock sales insights that were previously hidden from the sales team to support decision-making and automate data gathering processes.

#### 2. Stakeholders: Who will be involved?
- Sales Director
- I.T. Team
- Customer Service Team
- Data and Analytics Team

#### 3. End Result: What do we want to achieve?
An automated dashboard providing quick and current sales insights to support data-driven decision-making.

#### 4. Success Criteria: What will be our success criteria?
- Dashboards uncovering sales order insights with the latest available data.
- Sales team enabled to make better decisions, aiming for a 10% cost saving.
- Sales analysts reducing manual data gathering by 20% to focus on value-added activities.

### Data Analysis - Approach

The project follows a structured data flow from the source database through MySQL for ETL processes, finally reaching Tableau for visualization and insight generation.

### Setup Process
  
Step 1: Download the database files: [db_dump.sql](https://github.com/Tharunbg/Sales-Insights-Data-Analysis-using-Tableau-and-SQL/blob/main/Databases/db_dump.sql) or [db_dump.xlsx](https://github.com/Tharunbg/Sales-Insights-Data-Analysis-using-Tableau-and-SQL/blob/main/Databases/db_dump.xlsx)

Step 2: Import the data into MySQL and perform ETL (Extract, Transform, Load) as required.

Step 3: Use Tableau Public or Tableau Desktop to perform the data analysis.
  
Step 4: Connect Tableau to the MySQL database or Excel file.
  
Step 5: Save the analysis file in .twb or .twbx format.

## Data Analysis Using SQL
  
1. Show all customer records
    `SELECT * FROM customers;`

2. Show total number of customers
    `SELECT count(*) FROM customers;`

3. Show transactions for Chennai market (market code for Chennai is Mark001)
    `SELECT * FROM transactions where market_code='Mark001';`

4. Show distinct product codes that were sold in Chennai
    `SELECT distinct product_code FROM transactions where market_code='Mark001';`

5. Show transactions where currency is US dollars
    `SELECT * from transactions where currency="USD"`

6. Show transactions in 2020 joined by date table
    `SELECT transactions.*, date.* FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020;`

7. Show total revenue in year 2020
    `SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and transactions.currency="INR\r" or transactions.currency="USD\r";`
	
8. Show total revenue in year 2020, January Month
    `SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and date.month_name="January" and (transactions.currency="INR\r" or transactions.currency="USD\r");`

9. Show total revenue in year 2020 in Chennai
    `SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and transactions.market_code="Mark001";`

## Data Analysis Using Tableau 
  
### Tableau Public Dashboards: [Revenue and Profit Analysis](https://public.tableau.com/views/SalesInsights-DataAnalysisProject/Dashboard-RevenueAnalysis?:language=en-US&:display_count=n&:origin=viz_share_link)

#### Star Schema Design
The project utilizes a Star Schema to organize data into Fact and Dimension tables, ensuring optimized query performance within Tableau.

#### Tableau Dashboard - Revenue Analysis
The Revenue Analysis dashboard provides a high-level overview of total revenue, sales quantity, and market-specific performance.

#### Tableau Dashboard - Profit Analysis
The Profit Analysis dashboard focuses on margin percentages and net profit contributions across different regions and customer segments.

## Project References

1. Tableau Project Dashboard: Sales Insights - Data Analysis using Tableau
2. MySQL Installation and Configuration
3. OLTP and OLAP Architectural Differences
4. Star Schema: Fact Table and Dimension Table Documentation

## Technical Resources

- Spotify Data Analysis using Python
- Statistics for Data Science using Python
- Python Lessons and Libraries for Data Science

## Contact and Support

For any queries or technical discussions regarding this project, feel free to reach out:

### Tharun Kumar Bettadalli Girish
- Email: tharungirish10@gmail.com
- GitHub: https://github.com/Tharunbg
- LinkedIn: https://www.linkedin.com/in/tharungirish10/

## About the Developer
Tharun Kumar Bettadalli Girish is a Data Scientist with over 4 years of professional experience. He specializes in Python, SQL, PySpark, and Spark, with a focus on building robust data pipelines and delivering actionable business intelligence. This project serves as a demonstration of his expertise in combining SQL-based data engineering with Tableau-based analytics.