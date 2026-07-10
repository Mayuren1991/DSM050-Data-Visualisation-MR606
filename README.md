# DSM050 Data Visualisation — Midterm Submission

**University of London — MSc Data Science**

| Field | Detail |
|---|---|
| Module | DSM050: Data Visualisation |
| Assessment | Midterm Coursework (30% of module mark) |
| Title | Exploratory Visual Analytics of UK Online Retail: Temporal Demand, Customer Segmentation, and Repeat Purchase Behaviour |
| Student | Mayuren Reddy |
| Student ID | 240158846 |
| Submission Date | 13 July 2026 |

## Repository Contents

| File / Folder | Description |
|---|---|
| `DSM050-CW-JUN2026-MREDDY-MR606.ipynb` | Main analysis notebook (Python) |
| `DSM050-CW1-JUN2026-MREDDY-MR606-REPORT.pdf` | Submitted report (PDF) |
| `Online Retail.xlsx` | UCI Online Retail dataset (Chen et al., 2012) |
| `figures/` | All output figures referenced in the report |

## Overview

This submission analyses the UCI Online Retail dataset comprising 541,909 transactions recorded between December 2010 and December 2011 from a UK-based non-store retailer. Three research questions are investigated:

- **RQ1** — What seasonal and intra-week purchasing rhythms characterise transactions across 2010–2011?
- **RQ2** — Can customers be meaningfully segmented using RFM metrics, and what revenue characteristics define each segment?
- **RQ3** — What proportion of customers make repeat purchases, and how does purchase frequency relate to lifetime value?

## Running the Notebook

1. Install dependencies: `pip install pandas matplotlib seaborn openpyxl`
2. Place `Online Retail.xlsx` in the same directory as the notebook
3. Run all cells sequentially top-to-bottom

The notebook was developed with Python 3.11. All figures are saved to the `figures/` directory on execution.

## Dataset

Chen, D., Sain, S. L. and Guo, K. (2012). 'Data mining for the online retail industry', *Journal of Database Marketing and Customer Strategy Management*, 19(3), pp. 197–208.

Available via the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail).
