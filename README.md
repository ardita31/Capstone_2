
# Capstone 2: Business Analysis with Python

## Project Overview

This project analyzes sales data for **EmporiUm**, a fictional student bookstore chain that sells books, tech gear, art supplies and other products in its stores and online. Sales are organized by region, and each region contains several sales territories.

A marketing manager has asked for a comparison of sales in two assigned territories. I'm doing the analysis in Python in a Jupyter Notebook that walks through each step, from loading and cleaning the data to the final results and recommendations.

## Sales Territories Analyzed

- **Territory 1:** Maryland, NorthEast Region, Manager: Shrutti Reddy
- **Territory 2:** Massachusetts, Northeast Region, Manager: Bo Heap 

## Questions This Analysis Will Answer

1. Who are the territory managers for the assigned territories, and what are the store IDs and cities in each?
2. What is the monthly total in-store revenue for each territory over the full period of the data?
3. How do the stores in each territory rank on sales performance, and which stores perform best?
4. Who are the top customers in each territory? (Customer IDs are matched to rewards IDs in the sales data.)
5. How many transactions are there per month for each product category, and what is the monthly revenue by category? What does that say about popular products and growth opportunities?
6. Where should marketing focus its attention next quarter?

## Repository Contents

| File / Folder | Description |
|---|---|
| `Mrapshtija_sales_analysis.ipynb` | Main Jupyter Notebook with the full analysis |
| `README.md` | Project description (this file) |
| `Mrapshtija_Capstone2_Presentation.pptx` | Class Presentation |
| `plt_charts` | All charts I created saved as .png files |

## Tools & Libraries

- Python
- Jupyter Notebook
- pandas: loading, cleaning, merging and aggregating the data
- Matplotlib: charts
- Git & GitHub: version control, with daily commits

## Project Status

Finished 
## Key Findings

1. **Maryland is bigger; Massachusetts is growing faster**. Maryland earned $11.45M and Massachusetts $5.73M over 2022-2025, but since 2022 Massachusetts grew +147% and Maryland +41%. 
2. **Maryland depends on one store**. North Harford earns 76% of Maryland's revenue, but it was the slowest-growing store in 2025 (+7.9%)
3. **Massachusetts growth reaches every store**. All 18 stores grew at least 33% in 2025, and Worcester is the top store ($602K).
4. **Technology and accessories bring in about 70% of revenue** in both territories, from only about 20% of transactions.
5. **Textbooks are the only declinging category**. Maryland is down 19% in 2025 and the decline comes from North Harford. 
6. **The rewards program is small**: about 10% of transactions, with members spending about the same as non members. 

## Video Demo
https://yearuptemp-my.sharepoint.com/:v:/g/personal/amrapshtija_my_yearupunited_org/IQAvMp6n5V7yS4E2W4ZBbLuCAQkVsl9V_82Bb4bVrMdu5F0?e=61Z9VZ&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D


## Author

Ardita Mrapshtija · Year Up United Data Analyst Training Academy, Week 8 Capstone
