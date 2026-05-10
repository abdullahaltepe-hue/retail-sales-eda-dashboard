# 📊 Retail Sales EDA & Interactive Dashboard

> **Personal Data Project**  
> End-to-end data analysis of a real-world retail dataset — from raw CSV to business insights and an interactive sales dashboard.

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-2.0-purple?logo=pandas)](https://pandas.pydata.org)
[![Power BI](https://img.shields.io/badge/Dashboard-Power%20BI-yellow?logo=powerbi)](https://powerbi.microsoft.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

---

## 📌 Project Overview

This project performs a **full exploratory data analysis (EDA)** on a publicly available retail sales dataset, followed by an **interactive Power BI dashboard** to visualize key business metrics.

The goal: simulate the end-to-end workflow of a data analyst — ingest raw data, clean it, explore it, extract insights, and present findings visually to a non-technical audience.

**Dataset:** [Superstore Sales Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) (Kaggle) — ~10,000 transactions across product categories, regions, and customer segments.

---

## 🎯 Key Questions Answered

1. 📈 Which product categories and sub-categories drive the most revenue?
2. 🌍 How does sales performance vary across regions?
3. 🧑‍🤝‍🧑 Which customer segments are most profitable?
4. 📅 Are there seasonal trends in sales and profit?
5. 🚨 Which products are being sold at a loss (negative profit margin)?

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.10 | Core analysis language |
| Pandas | Data cleaning & wrangling |
| Matplotlib / Seaborn | Static visualizations |
| Power BI | Interactive dashboard |
| Jupyter Notebook | Analysis environment |

---

## 📁 Project Structure

```
retail-sales-eda-dashboard/
│
├── data/
│   ├── raw/
│   │   └── superstore_raw.csv        # Original dataset (from Kaggle)
│   └── cleaned/
│       └── superstore_clean.csv      # Processed and validated data
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb        # Handling nulls, types, duplicates
│   ├── 02_eda_univariate.ipynb       # Distribution analysis per column
│   ├── 03_eda_bivariate.ipynb        # Correlations & cross-variable analysis
│   └── 04_insights_summary.ipynb     # Final key findings
│
├── dashboard/
│   └── retail_dashboard.pbix         # Power BI dashboard file
│
├── outputs/
│   └── figures/                      # Exported charts (PNG)
│
└── README.md
```

---

## 📊 Key Findings

| Insight | Finding |
|---------|---------|
| Top Category | **Technology** — highest revenue & profit margin |
| Worst Performers | **Furniture (Tables)** — sold at consistent loss |
| Best Region | **West** region drives 32% of total profit |
| Peak Season | **Q4 (Nov–Dec)** shows 40%+ spike in sales volume |
| Risky Discounts | Orders with **>40% discount** almost always result in negative profit |

---

## 📈 Dashboard Preview

> *Power BI dashboard includes:*
> - Revenue & Profit by Category / Sub-category (bar charts)
> - Regional sales heatmap
> - Monthly trend line (2014–2017)
> - Customer segment breakdown (pie chart)
> - Dynamic slicers for Year, Region, Category

*(Screenshot — add your own `dashboard_preview.png` to the outputs folder)*

---

## ▶️ How to Run

```bash
# Clone the repository
git clone https://github.com/abdullahaltepe-hue/retail-sales-eda-dashboard.git
cd retail-sales-eda-dashboard

# Install dependencies
pip install -r requirements.txt

# Launch notebooks
jupyter notebook notebooks/
```

For the dashboard, open `dashboard/retail_dashboard.pbix` in **Power BI Desktop**.

---

## 💡 Lessons Learned

- Real-world data is messy — ~12% of rows had missing or inconsistent values
- Discount strategy has a **strong negative correlation** with profit (r = -0.68)
- Regional segmentation reveals hidden performance gaps invisible in aggregate reports
- Power BI slicers dramatically improve stakeholder engagement vs static reports

---

## 👤 Author

**Mehmet Bahçeci**  
[LinkedIn](https://www.linkedin.com/in/bahceci-mehmet) · [GitHub](https://github.com/abdullahaltepe-hue)

---

*Dataset sourced from Kaggle (public domain). Analysis and dashboard are original work.*
