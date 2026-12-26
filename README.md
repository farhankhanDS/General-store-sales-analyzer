# General Store Sales Analyzer

A Python analysis of retail store sales, January 2022 to January 2025.

**Author:** Farhan Ahmad Khan

## Project order
| Folder | Contents |
|---|---|
| [01_data](01_data) | Input CSV |
| [02_notebook](02_notebook) | Python code with explanations and outputs |
| [03_outputs](03_outputs) | Result tables and charts |
| [04_flowchart](04_flowchart) | Project flowchart |
| [05_dashboard](05_dashboard) | Interactive dashboard (download and open in a browser) |
| [06_report](06_report) | Final PDF report |

## Project flow
![Project flowchart](04_flowchart/project_flowchart.png)

## Dashboard overview
![Dashboard overview](05_dashboard/dashboard_overview.png)

## Key results
| Metric | Result |
|---|---|
| Total revenue | 1,552,071.0 |
| Highest category | Butchers (208,118.0) |
| Lowest category | Milk Products (180,112.0) |
| Best-selling product | Item_2_BEV (676 units) |
| Slowest-selling product | Item_21_PAT (23 units) |

![Revenue by category](03_outputs/category_revenue.png)
![Daily revenue](03_outputs/daily_revenue.png)

## Data cleaning
- Recovered 609 missing unit prices (Total Spent / Quantity)
- Removed 604 rows with no quantity or total
- Rows without an item name count toward revenue, not product rankings

## How to run
```
pip install -r requirements.txt
jupyter notebook 02_notebook/store_sales_analysis.ipynb
```
Then choose **Restart and Run All**.

## Limitations
The currency of the dataset is not confirmed, and product names are anonymised codes.
