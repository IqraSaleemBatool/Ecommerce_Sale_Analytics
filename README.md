# E-Commerce Sales & Revenue Analysis

## CodingAtom Data Science & Analytics Internship

This project analyzes online retail transaction data to understand revenue trends, product performance, and major markets.

## Business Questions

1. How does revenue change over time?
2. Which products generate the highest revenue?
3. Which countries generate the most revenue?

## Dataset

The project uses the UCI Online Retail Dataset.

Source:
https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains transactions from a UK-based online retailer between December 2010 and December 2011.

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Data Cleaning

The following steps were performed:

- Removed duplicate records
- Removed cancelled invoices
- Removed negative quantities
- Removed zero/negative prices
- Removed missing product descriptions
- Kept missing CustomerID values because they were not required for the analysis
- Created a Revenue column using Quantity × UnitPrice

## Key Findings

- November 2011 had the highest monthly revenue.
- REGENCY CAKESTAND 3 TIER was the top revenue-generating product.
- The United Kingdom generated approximately 84.6% of total recorded revenue.

## Recommendations

- Investigate the reasons behind strong November sales.
- Maintain stock of high-performing products.
- Explore opportunities in international markets.

## Limitations

- December 2011 contains only partial-month data.
- Revenue does not represent profit because cost information is unavailable.
- Some CustomerID values are missing.
- The analysis identifies patterns but does not prove causation.

## How to Run

1. Download or clone this repository.
2. Open `Ecommerce_Sale_Analytics.ipynb` in Google Colab or Jupyter Notebook.
3. Download the Online Retail dataset from the UCI link above.
4. Upload `Online Retail.xlsx` when prompted.
5. Run the notebook cells from top to bottom.

## Project Output

The notebook contains:

- Data cleaning
- Exploratory analysis
- Three business questions
- Three supporting visualizations
- Key findings
- Recommendations
- Limitations
