# FinSight Financial Analytics Dashboard

## Why Revenue Growth Is Not Translating into Profit (2024 vs 2025)

## Executive Summary 
FinSight Distribution & Consumer Products Ltd. is a mid-sized Nigerian FMCG distributor. Between 2024 and 2025 its revenue grew strongly, yet the business made a loss before tax in both years, and bank balances and operating cash flows did not reflect the growth. Leadership needed to know why revenue growth is not turning into profit and where in the cost base the problem sits.

<p 
  align="center">
  <img src="https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/Dashboard%20snapshot.png" alt="">
</p>

**Sources:** [Dashboard Report](https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/Finsighttt.pbix) | [Data Source & Project brief](https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/FinSight_Financial_Analytics_Project.xlsx)

**Key findings:**

- Revenue grew by 52.6%, from ₦1.41 billion in 2024 to ₦2.15 billion in 2025, but the net loss before tax roughly doubled, from ₦691.10 million to ₦1.38 billion (shown as −99.0% year over year on the dashboard).
- Costs grew faster than sales. Cost of sales rose by 61.9% and operating expenses by 78%, so gross margin fell from 16.73% to 11.67%.
- The biggest cost drivers were the purchase cost of goods (about ₦2 billion) and importation and customs clearance (about ₦565 million) in cost of sales, and gross staff salaries (about ₦750 million), diesel and fuel (about ₦678 million) and outbound freight and delivery (about ₦287 million) in expenses.
- All branches made a loss. Lagos Mainland (Ikeja) earns the most revenue (about ₦819 million) but carries the highest cost of sales. Abuja Central is the most efficient branch, with a gross margin of 27.7% and positive change of the net profit before tax year-on-year change (24%).
- Facilities and Administration account for 52% of spend across the top four departments, followed by Logistics and Fleet at 17%.
  
In short, FinSight is selling more but keeping less of each naira sold. This is a margin and cost-control problem, not a sales problem.

## Overview

FinSight Distribution & Consumer Products Ltd. is a mid-sized Nigerian FMCG distribution company with wholesale and retail operations across Lagos, Abuja, Port Harcourt, Ibadan, Kano, Benin City and Enugu. Despite experiencing significant revenue growth between 2024 and 2025, the company faced increasing cost pressures, declining gross margins and continued losses before tax. This raised an important business question: **Why is revenue growth not translating into improved profitability?**

In this project, I worked in the role of a Power BI Analyst to investigate the company's financial performance, identify the major cost drivers and evaluate profitability across branches and departments. To investigate these challenges, I developed an interactive Power BI reporting solution comprising a Profit & Loss Statement, an Executive Financial Dashboard and a Departmental Breakdown report. The solution enables users to examine financial performance across reporting periods, identify significant expense categories, compare branch-level performance and investigate departmental expenditure.

## Project Scope

The project focuses on three main areas:

**1. Profit & Loss Statement**

This section provides a structured view of the company's financial performance across reporting periods and branches. It includes:

- Revenue and cost of sales.
- Gross margin.
- Operating expenses.
- Other income and expenses.
- Net profit before tax.
- Branch-level financial performance with year-based filtering.

**2. Executive Financial Dashboard**

This section provides a high-level overview of financial performance and investigates the relationship between revenue growth and profitability. It includes:

- Key financial indicators, including revenue, cost of sales, gross profit, gross margin, operating expenses, and net profit before tax.
- Year-on-year comparisons of major financial indicators.
- Gross margin trends across reporting periods.
- Cost of sales breakdown by expense category.
- Operating expense analysis to identify major contributors to rising costs.
- Date and branch slicers for interactive exploration.

**3. Departmental Breakdown**

This section examines expenditure distribution and financial performance across departments and branches. It includes:

- Expense and revenue distribution by department.
- Identification of major departmental cost contributors.
- Comparison of revenue and cost of sales across branches.
- Branch-level cost efficiency and gross margin analysis.
- Identification of unassigned departmental expenditure requiring further investigation.

Interactive filters allow users to explore financial performance across different years, months, and branches.

## Business Objective

The primary objective of this project was to develop an interactive Power BI financial reporting solution to investigate why increasing revenue was not translating into improved profitability.

Specifically, the project aimed to:

- Build a clean and reliable financial data model using a star schema.
- Develop a standardised and interactive Profit & Loss statement.
- Monitor key financial indicators and compare performance between 2024 and 2025.
- Identify the major cost drivers contributing to the increase in cost of sales and operating expenses.
- Evaluate branch-level financial performance and cost efficiency.
- Examine departmental expenditure distribution and identify areas requiring improved cost accountability.
- Translate financial findings into practical recommendations to support executive decision-making.

## Document Purpose

It is intended to help readers understand the financial analysis presented in the Power BI report, the business questions addressed and how the interactive dashboard can support financial performance monitoring and management decisions.

## Use Cases

The dashboard is intended to serve as a financial performance monitoring and decision-support tool. Potential stakeholders and applications include:

-**Business Owners and Executive Management:** Monitor revenue, cost of sales, operating expenses, gross margins and profit before tax to evaluate overall financial performance and identify areas requiring management attention.

-**Finance and Accounting Teams:** Review the Profit & Loss statement, track financial movements across reporting periods and investigate significant changes in revenue, expenditure and profitability.

-**Branch Managers:** Compare branch-level revenue, cost of sales and gross margins to identify differences in financial performance and areas where cost efficiency may need improvement.

-**Department Heads:** Examine departmental expenditure, identify major cost contributors and support more effective budget monitoring and expenditure control.

-**Procurement and Operations Teams:** Investigate the increasing cost of goods sold, importation, customs clearance, diesel and distribution-related expenses to identify opportunities for cost optimisation.

## Skills Demonstrated

- Financial data analysis and interpretation.
- Data cleaning and transformation using Power Query.
- Data modelling and relationship management.
- DAX measures and calculated metrics.
- Time intelligence and year-on-year analysis.
- Interactive dashboard development.
- Data visualisation and storytelling.
- Business insight communication and recommendation development.

## Data Source

The project used an Excel workbook containing eight worksheets, providing financial transaction records and supporting dimensional information.

The analysis utilised the following tables:

- **FactFinancialTransactions:** The central fact table containing approximately 4,500 financial transactions, including transaction dates, naira amounts and references to the relevant dimensions.

- **DimAccount:** Contains account information used to classify transactions into financial statement categories and Profit & Loss lines.

- **DimBranch:** Contains branch-level information, including branch names and geographical locations.

- **DimDepartment:** Contains departmental information used to analyse the distribution of financial expenditure and income.

- **DimCostCentre:** Contains cost-centre information used to examine functional cost allocation and expenditure patterns.

A dedicated calendar table, DimDate, was also created in Power BI to support time-based analysis.

**Data Source:** [Click here to download the dataset](https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/FinSight_Financial_Analytics_Project.xlsx)

## Data Modelling and Analysis

**1. Data Cleaning and Transformation**

The following transformation steps were performed in Power Query:

- Promoted the first row to headers in DimDepartment and DimCostCentre to ensure that the fields were correctly named.
- Applied Trim and Clean transformations to text fields to remove unnecessary spaces and non-printable characters that could affect data consistency and relationships.
- Replaced missing department and cost-centre names in the fact table with "Unassigned" to ensure that transactions were retained during analysis.
- Created corresponding Unassigned records in DimDepartment and DimCostCentre to maintain valid relationships within the model.

**2. Data Modelling**

The dataset used a star schema, with FactFinancialTransactions as the central fact table connected to the relevant dimension tables.

<p align="center">
  <img src="https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/DataModel.png " alt="">
</p>

**3. Calendar Table Creation**

A dynamic calendar table, DimDate, was created in DAX to span the earliest and latest transaction dates. It was marked as the official date table in Power BI and connected to the transaction date in the fact table. This supports consistent date filtering, monthly and quarterly analysis, and time-intelligence calculations.

The table includes:

- Date.
- Year.
- Month number.
- Month name.
- Quarter.

**4. DAX Measures and Time Intelligence**

Dedicated measure tables were created to organise financial calculations and time-based comparisons.

The P&L Statement and Key Performance Indicators (KPIs) measure table contains calculations for:

- Revenue.
- Cost of sales.
- Gross margin.
- Operating expenses.
- Other income and expenses.
- Net profit before tax.

The Year-on-Year_Change measure table contains calculations for comparing:

- Revenue growth.
- Cost of sales growth.
- Gross profit growth.
- Gross margin changes.
- Operating expense growth.
- Net profit before tax changes.

**5. Assumptions and Limitations**

Transactions without department or cost-centre assignments were classified as Unassigned rather than excluded from the analysis. A significant volume of unassigned transactions may affect the reliability of departmental and cost-centre conclusions.

Departments have different responsibilities, with some primarily recording income and others incurring expenditure. Therefore, the departmental expense breakdown focuses on debit-related departments to provide a more meaningful view of cost distribution.

## Data Analysis and Visualization

The Power BI report combines KPI cards, financial statement matrices, bar charts, column charts, line charts, donut charts, scatter plots and year-on-year comparison measures to communicate financial performance.

**1. Overall Financial Performance**

Revenue increased by 52.6%, from approximately ₦1.41 billion in 2024 to ₦2.15 billion in 2025. However, this growth did not translate into improved profitability.

Cost of sales increased by 61.9%, while operating expenses grew by 78%, both exceeding the rate of revenue growth. Consequently, the company's gross margin declined from 16.73% to 11.67%, representing a reduction of approximately 5.1 percentage points. The analysis highlights a growing gap between revenue generation and cost management, indicating that the company retained a smaller proportion of revenue after accounting for direct costs.

**2. Gross Margin Performance and Cost of Sales**

Gross margin declined from 16.73% in 2024 to 11.67% in 2025, suggesting that a larger proportion of revenue was consumed by the cost of generating sales. The monthly gross margin trend revealed considerable fluctuations across the two years, with sharp declines in March, August and October. March 2025 recorded a particularly low gross margin of -25.06%, while October 2024 recorded -31.83%.

<p align="center">
  <img src="https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/Gross%20Margin%20Trend.png" alt="">
</p>

Further analysis of cost of sales identified the purchase cost of goods sold as the largest contributor, amounting to approximately ₦2 billion, followed by importation and customs clearance at approximately ₦565 million. In contrast, direct repackaging and consumables, as well as inventory shrinkage and damaged goods, contributed relatively little to total cost of sales.

<p align="center">
  <img src="https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/Cost%20of%20Sales%20Breakdown.png" alt="">
</p>

**3. Operating Expense Drivers**

Operating expenses increased by 78%, significantly exceeding revenue growth of 52.6%.

Across the combined operating and other expense categories, the largest contributors were:

- Gross staff salaries and wages: approximately ₦750 million.
- Diesel and fuel expenses: approximately ₦678 million.
- Secondary outbound freight and delivery: approximately ₦287 million.

Staff salaries and diesel expenses together accounted for more than half of operating expenses, highlighting significant payroll and energy cost pressures.

<p align="center">
  <img src="https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/Total%20Expense%20Breakdown.png" alt="">
</p>

**4. Branch Performance and Cost Efficiency**

The branch analysis revealed that all branches recorded losses. Lagos Mainland (Ikeja) generated the highest revenue at approximately ₦819 million but also carried the highest cost of sales at ₦738 million. On the other hand, Kano Commercial, Ibadan Bodija, and Benin Sapele Road retained little or none of their revenue after accounting for cost of sales.

Abuja Central was the most cost-efficient branch: revenue grew 54.1% while costs grew more slowly, narrowing its net loss before tax by 24.0%.

<p align="center">
  <img src="https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/Revenue%20vs%20CostofSales%20by%20Department.png" alt="">
</p>

**5. Departmental Expense Distribution**

The departmental expense analysis identified Facilities and Administration as the largest cost-incurring department, accounting for approximately 52% of expenditure across the top four departments. Logistics and Fleet followed with 17%, while Finance and Accounting and Sales and Commercial accounted for smaller proportions. Unassigned departmental expenses amounted to approximately ₦41.58 million, indicating a need for improved transaction allocation and financial accountability.

<p align="center">
  <img src="https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/Expensebreakdown%20by%20Department.png" alt="">
</p>

**6. Answering the Central Business Question**

Revenue growth did not translate into improved profitability because the company's cost base increased faster than sales. Cost of sales grew by 61.9%, reducing gross margin, while operating expenses increased by 78% against revenue growth of 52.6%. The major contributors to this pressure included the purchase and importation of goods, staff salaries and wages, and diesel and fuel expenses.

Therefore, the findings point to a margin compression and cost-control challenge rather than an inability to generate revenue.

**Click here to interact with the dashboard:** [Click here to interact with the dashboard](https://github.com/Arryke/FinSight-Financial-Analytics-Dashboard/blob/main/Finsighttt.pbix)


## Recommendations

Based on the findings, the following recommendations are proposed:

1. **Restore Gross Margin:** Review procurement strategies, negotiate more favourable purchase prices, and renegotiate importation and customs clearance costs to reduce the cost of goods sold and improve gross margin.

2. **Strengthen Operating Expense Control:** Ensure that expense growth remains below revenue growth. Review selling prices and cost-to-serve to improve the profitability of business operations.

3. **Reduce Diesel and Energy Costs:** Evaluate the installation of solar or inverter systems across branches to reduce dependence on diesel and fuel for electricity generation and lower recurring energy expenditure.

4. **Review Payroll Efficiency:** Compare staffing costs with the revenue and profit generated by individual branches to identify areas where staffing levels may be disproportionate to business performance.

5. **Improve Financial Accountability:** Investigate unassigned departmental expenditure and income to ensure transactions are properly allocated, and financial reporting remains reliable.

6. **Improve Branch Profitability:** Establish clear profitability targets across branches and introduce performance-based commissions and bonuses to encourage profitable sales rather than revenue growth alone.

## Conclusion

The FinSight Financial Analytics Dashboard provides an interactive view of the company's financial performance between 2024 and 2025, highlighting the disconnect between revenue growth and profitability.

The analysis revealed that although revenue increased by 52.6%, rising cost of sales and operating expenses placed significant pressure on gross margins and overall financial performance. Procurement and importation costs, staff salaries and wages, and diesel and fuel expenses emerged as major areas requiring further investigation.

By strengthening procurement practices, improving expense control, addressing departmental accountability gaps and reviewing branch-level cost efficiency, FinSight can work towards converting revenue growth into sustainable profitability.

**Thank You for Reading!**

**Contact me:** [balogunaryke@gmail.com](mailto\:balogunaryke@gmail.com)
