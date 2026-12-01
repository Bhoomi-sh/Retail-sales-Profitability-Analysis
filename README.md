Retail Sales & Profitability Analysis
Project overview
An end-to-end retail business intelligence portfolio project using SQL, Power Query, Power BI and DAX. The
report explores sales performance, profitability, customer behaviour, product performance and operations.
Business objectives
- Monitor revenue, gross profit, orders and gross margin.
- Identify sales trends and high- and low-performing products.
- Explore customer purchasing behaviour and operational performance.
- Translate analytical findings into business recommendations.
Dataset
Table — Purpose
Customers — Customer attributes
Orders — Order headers, dates and status
Order_Items — Order-level product lines, quantities and discounts
Products — Product attributes, prices and costs
Workflow
1. Import and validate source CSV files.
2. Clean data and check data types, keys and relationships.
3. Use SQL joins and aggregations to analyse retail performance.
4. Build a relational model in Power BI and create DAX measures.
5. Design five interactive report pages and validate results.
6. Document business findings and review AI-assisted recommendations.
KPI methodology
Revenue is calculated from quantity, unit price and discounts; gross profit is revenue less product cost; gross
margin is gross profit divided by revenue. Order counts should use distinct order IDs. Confirm the report's status
filters, date scope and actual measure definitions before comparing results.
Retail Sales & Profitability Analysis | Project README 2
Dashboard previews
1. Executive overview
Image reference: 04_Dashboard_Screenshots/01_Executive_Overview.png
2. Sales performance
Image reference: 04_Dashboard_Screenshots/02_Sales_Performance.png
3. Customer insights
Image reference: 04_Dashboard_Screenshots/03_Customer_Insights.png
4. Product analysis
Image reference: 04_Dashboard_Screenshots/04_Product_Analysis.png
5. Operational performance
Image reference: 04_Dashboard_Screenshots/05_Operational_Performance.png
Data model
Image reference: 05_Documentation/Data_Model.png
Project files
- [Dataset](01_Dataset/)
- [SQL queries](02_SQL_Analysis/)
- [Power BI report](03_PowerBI_Dashboard/)
- [Business insights](05_Documentation/Business_Insights.pdf)
- [AI-assisted analysis](05_Documentation/AI_Assisted_Analysis.pdf)
Key findings and recommendations
Pending validation against the final dashboard. The accompanying documentation provides a framework for
recording evidence-based findings; no unverified numerical results are presented.
AI-assisted analysis
AI is used to support interpretation and recommendation drafting, not to replace SQL or DAX calculations.
Proposed findings must be checked against the report before publication.
How to explore the project
Open the exported PDF or dashboard previews for a quick overview. To explore interactive visuals, download the
PBIX file and open it in Power BI Desktop. Refreshing may require updating local source paths and connection
settings. SQL scripts may require adaptation to your database environment.
Tools and skills
SQL | Power BI | Power Query | DAX | Data modelling | Data visualisation | Business analysis
Author
Bhoomi Sharma — Data Analytics & Business Intelligence Portfolio
