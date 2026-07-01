# E-Commerce-Sales-Analytics-Report


## Project Overview

This Power BI project analyzes e-commerce sales data to understand sales performance, profit trends, customer segments, regional performance, and product-level insights.

The goal of this project is to build an interactive business intelligence report that helps stakeholders answer key business questions such as:

- How are sales trending over time?
- Which region gives the highest sales?
- Which states generate the most sales?
- Which category drives the most revenue?
- Which customer segment contributes most to sales?
- How do profit and discount impact business performance?

## Dataset

Dataset used: Superstore Dataset from Kaggle

Link: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The dataset contains information about:

- Orders
- Customers
- Products
- Sales
- Profit
- Discount
- Quantity
- Region
- State
- Category and Sub-Category

## Tools Used

- Power BI Desktop
- Power Query
- DAX
- Data Modeling
- Power BI Service

## Key Features

- Cleaned and transformed raw CSV data using Power Query
- Created a dedicated Date Table for time-based analysis
- Built relationships between Date Table and Sales data
- Created DAX measures for sales, profit, orders, customers, and growth analysis
- Designed interactive report pages with slicers and filters
- Used business-question-based chart titles for better storytelling

## Report Pages

1. Executive Overview
2. Sales Analysis
3. Profit Analysis
4. Product Analysis
5. Customer Analysis

## Important DAX Measures

```DAX
Total Sales = SUM('Superstore csv'[Sales])

Total Profit = SUM('Superstore csv'[Profit])

Total Orders = DISTINCTCOUNT('Superstore csv'[Order ID])

Total Customers = DISTINCTCOUNT('Superstore csv'[Customer ID])

Profit Margin % = DIVIDE([Total Profit], [Total Sales])

Average Order Value = DIVIDE([Total Sales], [Total Orders])

Sales YoY Growth % =
DIVIDE(
    [Sales YoY Change],
    [Previous Year Sales]
)
