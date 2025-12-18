# Online Retail Sales Performance Analysis

## Project Overview
This project analyzes transactional sales data from a UK-based online retail company to understand sales performance, customer value, and revenue trends across countries and months. The analysis focuses on uncovering business insights that can support strategic decision-making in areas such as marketing, customer retention, and inventory planning.

## Dataset
- **Name:** Online Retail Dataset
- **Source:** UCI Machine Learning Repository
- **Time Period Analyzed:** 2011
- **Records:** 541,909 transactions
- **Key Fields:** InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country

Dataset link:  
https://archive.ics.uci.edu/dataset/352/online+retail

## Tools Used
- Microsoft Excel (data cleaning, analysis, and visualization)
- PowerPoint (presentation and reporting)

## Data Cleaning & Preparation
The following steps were carried out in Excel:
- Filtered the dataset to include only records from 2011 for consistency.
- Removed rows with missing descriptions, missing customer IDs, and invalid values (zero or negative quantities and prices).
- Removed duplicate and invalid transaction records.
- Created helper columns such as:
  - **Total Sales** (Quantity × Unit Price)
  - **Month** (extracted from InvoiceDate)

These steps ensured the dataset was clean and suitable for analysis.

## Business Questions
The analysis focused on answering the following questions:
1. Which country generated the highest total sales in 2011?
2. Which month recorded the highest sales volume?
3. Who are the most valuable customers based on total spending and location?

## Key Metrics
- **Total Revenue:** £8.34 million  
- **Total Transactions:** 371,728  
- **Unique Customers:** 4,221  
- **Average Order Value:** £22.43  
- **Most Frequent Month:** November  
- **Top Country by Sales:** United Kingdom  

## Key Insights
- The United Kingdom generated approximately **82% (£6.81M)** of total revenue, confirming it as the company’s strongest market.
- November recorded the highest sales (£1.2M), reflecting strong seasonal demand likely driven by holiday shopping.
- Sales momentum increased steadily from mid-year, peaking in Q4.
- A small group of high-value customers contributed a significant portion of total revenue, highlighting the importance of customer retention strategies.
- International markets such as the Netherlands and EIRE contributed marginally, indicating opportunities for geographic expansion.

## Business Recommendations
- **Targeted Marketing:** Focus campaigns on top-performing countries to maximize ROI.
- **Customer Loyalty Programs:** Develop personalized offers for high-spending customers to encourage repeat purchases.
- **Inventory Planning:** Optimize stock levels ahead of Q4, especially for November, to meet peak demand.

## Limitations
- The dataset contains incomplete data for December 2010 and December 2011.
- Approximately 24% of transactions lack customer IDs, limiting customer-level analysis.
- Some records represent product returns, which may slightly affect total sales calculations.

## Future Work
- Integrate marketing and returns data to better understand sales drivers.
- Build interactive dashboards using Power BI or Tableau.
- Apply predictive models to forecast future sales trends.
- Expand the analysis to include additional time periods.

## Links
- Full report available via portfolio site
- Dataset source: https://archive.ics.uci.edu/dataset/352/online+retail
