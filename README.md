# Task 1: Exploratory Data Analysis on Superstore Retail Sales

## Objective

Perform end-to-end data cleaning and exploratory data analysis for the Superstore retail dataset. The analysis evaluates missing values, sales and profit distribution, customer purchase volume, monthly seasonality, category and region performance, and discount sensitivity.

## Dataset

- Source: Superstore Sales / Sample Superstore dataset
- Records: 9,994
- Dataset file: `superstore_sales.csv`

## Analysis Performed

- Data loading and schema validation
- Snake-case column standardization
- Date parsing and Year-Month feature creation
- Missing-value profiling
- Critical-null handling and duplicate removal
- Numeric data quality summary
- Customer purchase-volume analysis
- Category-wise sales and profit aggregation
- Region x segment performance analysis
- Sub-category profitability analysis
- Monthly sales and profit seasonality
- Discount versus profit sensitivity
- Discount-band profitability analysis
- Five executive business findings

## Executive Findings

1. Technology leads category revenue and profitability, making it a priority segment for growth investment.
2. Monthly sales show clear seasonal peaks, useful for inventory planning and campaign scheduling.
3. Higher discount levels are associated with weaker profits; 20%+ discount bands become loss-making in several cases.
4. Customer purchase volume is concentrated among a relatively small set of repeat customers.
5. Region-segment profit margins vary substantially, showing the need for localized pricing and sales strategy.

## Key Metrics

- Rows analyzed: 9,994
- Discount-profit correlation: approximately -0.219
- Peak sales month: November 2017
- Peak monthly sales: approximately 118,447.82

## Tools

- Python 3.11
- Pandas
- NumPy
- Plotly
- Jupyter Notebook

## Project Structure

```text
Task_1_Superstore_EDA/
├── README.md
├── superstore_sales.csv
└── Superstore_EDA.ipynb
```

## How to Run

```bash
python -m pip install pandas numpy plotly nbformat
jupyter notebook
```

Open `Superstore_EDA.ipynb`, set `DATA_PATH` if required, and run all cells from top to bottom.

## Submission Artifacts

- Jupyter Notebook with complete source code
- Clean analytical dataset workflow
- Business summary and executive findings
- Interactive charts and aggregation tables

## LinkedIn Project Walkthrough

Share a LinkedIn project post with:

- A screenshot of the executive charts or notebook findings
- A short summary of the business insights
- Technologies used: Python, Pandas, NumPy, Plotly, Jupyter Notebook
- The public repository link
- The tag: `@Datheon`

Example post text:

```text
Completed Task 1 of the Datheon Data Analytics & Power BI Internship.

Built an end-to-end Superstore sales EDA covering data cleaning, missing-value profiling, customer purchase volume, monthly seasonality, category profitability, region-segment performance, and discount sensitivity.

Key finding: higher discount levels are associated with weaker profitability, while Technology leads category profitability.

Repository: https://github.com/mohammedadnan99660/Datheon_Task1_Superstore_EDA

#DataAnalytics #Python #Pandas #PowerBI #EDA @Datheon
```
