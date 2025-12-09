# Business Performance Analysis Project

## Project Overview
This project is an end-to-end business performance analysis built in Python, focusing on sales, profitability, targets, and regional performance using three CSV datasets. It produces clear, insight-driven visualizations and summary tables to support decision-making across product categories, time, and geography.

## Objectives
- Analyze overall sales and profit performance across products and categories
- Evaluate monthly targets (with a focus on furniture) and understand target achievement trends
- Identify top-performing regions and states by orders, revenue, and profitability
- Present actionable insights and strategic recommendations based on the data

## Datasets
| File | Description | Key Fields |
|------|-------------|------------|
| `61EF509B.csv` | Order-level sales data | Category, Sub-Category, Amount, Profit, Date, State |
| `EEA2FDAD.csv` | Monthly targets | Furniture targets, Month of Order Date |
| `A4939769.csv` | Reference data | Category mappings, meta information |

## Key Analyses

### 📊 Category Performance
Electronics: High profit per order (₹34 avg)
Furniture: Lower margins but volume-driven
Clothing: Balanced revenue & profitability


### 🎯 Furniture Targets
- Monthly target trends with % change visualization
- Identifies acceleration/deceleration periods

### 🗺️ Regional Insights
**Top 5 States by Orders:**
| State | Orders | Sales (₹) | Avg Profit |
|-------|--------|-----------|------------|
| State A | 120 | 2.5L | ₹12.5 |
| State B | 98  | 1.8L | ₹18.2 |

## Tech Stack
Python 3.x - pandas - NumPy - Matplotlib - Jupyter


## 🚀 Quick Start

pip install pandas numpy matplotlib
jupyter notebook buisness_analysis.ipynb


## Key Outcomes
- **Electronics** leads in profit efficiency
- Furniture targets show seasonal patterns
- Top states identified for focused expansion
- Actionable regional performance insights


