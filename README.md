# End-to-End Data Science Project on Business Performance
### Superstore Sales & Profitability Analysis

**Domain:** Data Science — Major Project
**Dataset:** Superstore Dataset (Kaggle)
**Source:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

## Problem Statement

Organizations lack a unified view of business performance across multiple dimensions —
product, region, customer segment, and time. Decision-makers need a single, data-driven
picture that ties sales and profitability together so that growth opportunities and
loss-making areas can both be identified clearly.

This project analyzes the Superstore dataset end-to-end: cleaning the raw data,
computing core business KPIs, and exploring trends across time, category, region,
customer segment, discounting, and shipping — closing with concrete business
recommendations.

## Project Structure

```
.
├── Superstore_Business_Analysis.ipynb   # Main analysis notebook
├── Sample_-_Superstore.csv              # Raw dataset (ISO-8859-1 encoded)
├── requirements.txt                     # Python dependencies
└── README.md                            # Project documentation
```

## Notebook Contents

1. Import Libraries
2. Load Data
3. Data Understanding
4. Data Cleaning & Preprocessing
5. KPI Dashboard
6. Time-Series Trend Analysis
7. Category & Sub-Category Analysis
8. Regional Analysis
9. Customer Segment Analysis
10. Discount Impact Analysis
11. Operational Analysis (Shipping)
12. Business Insights & Recommendations

## Key Insights

- **Steady growth:** Total sales grew from ~$484K (2014) to ~$733K (2017), with profit
  growing from ~$49.5K to ~$93.4K over the same period.
- **Discounting hurts profitability:** Discount correlates negatively with Profit
  (r ≈ -0.22). Orders with 0% discount average +$67 profit, while orders with 40–60%
  discount average -$135 profit.
- **Category/region interactions matter:** Furniture is profitable overall but is
  loss-making in the Central region — a signal that broad category-level decisions can
  hide region-specific problems.
- **Certain states are consistent loss-makers** (e.g. Texas, Ohio, Pennsylvania,
  Illinois) despite meaningful sales volume, pointing to a discounting or product-mix
  issue specific to those markets.

## Setup & Usage

1. Clone this repository / download the project files.
2. Create a virtual environment (recommended):
   ```
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
4. Launch Jupyter and open the notebook:
   ```
   jupyter notebook Superstore_Business_Analysis.ipynb
   ```
5. Ensure `Sample_-_Superstore.csv` is in the same directory as the notebook, then run
   all cells.

## Dataset

- **Rows:** ~9,994 order-line records
- **Columns:** Order info, Customer, Location, Product, and Sales/Profit metrics
- **Encoding:** ISO-8859-1 (Latin-1) — must be specified explicitly when reading with
  pandas, since the default UTF-8 encoding will raise a `UnicodeDecodeError`.

## Tools & Libraries

- **pandas / numpy** — data manipulation and analysis
- **matplotlib / seaborn** — data visualization
- **Jupyter Notebook** — interactive analysis environment

## License

This project is for educational and portfolio purposes. The dataset is sourced from
Kaggle and is subject to its original licensing terms.
