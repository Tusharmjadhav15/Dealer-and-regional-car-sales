# Dealer-and-regional-car-sales (Power BI)

An interactive dashboard that tracks dealer and regional car sales across 23,906 transactions (January 2022 to December 2023).

![Main page](Dashboard_main.png)

## Business requirement
A car dealership needs to monitor sales, average price and cars sold, both year-to-date and month-to-date, and compare them with the previous year. The full brief is in [Problem_Statement.docx](Problem_Statement.docx).

## Key results (2022 vs 2023)
| Metric | 2022 | 2023 | Change |
|---|---|---|---|
| Total sales | $300.34M | $371.19M | +23.59% |
| Cars sold | 10,645 | 13,261 | +24.57% |
| Average price | $28,214 | $27,991 | -0.79% |


## Insights
- Growth came from selling more cars, while the average price stayed almost flat.
- SUVs are the largest body style at 26.9% of 2023 sales.
- Pale White cars bring in 47.0% of 2023 sales.
- Austin is the top dealer region (17.5% of sales).
- Chevrolet leads all companies (7.3% of sales).

## Features
- KPI cards for YTD, MTD and year-over-year change
- Weekly sales trend with the peak week highlighted
- Sales by body style and color, and cars sold by dealer region on a map
- Company-wise summary grid and a transaction-level details page
- Filters for dealer, body style, engine and transmission

![Details page](Dashboard_detail.png)

## How to open
1. Install Power BI Desktop.
2. Open `dashboard/Car_Sales_Dashboard.pbix`.
3. To refresh the data, point the data source to `data/Car_Sales.xlsx` under **Transform data > Data source settings**.

## Tools
Power BI, DAX, Excel
