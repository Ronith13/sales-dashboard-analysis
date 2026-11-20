# Sales Dashboard Analysis

Cleaned and analysed 9,994 retail sales records spanning 4 years, building a 6-chart 
interactive dashboard that surfaced 47% revenue growth and regional KPI performance trends.

Identified the Tables sub-category as a $17,725 loss driver through correlation analysis 
(r = −0.22 between discount and profit), translating the finding into an actionable 
pricing recommendation.

**Stack:** Python, Pandas, Matplotlib, Jupyter Notebook

# Sales Dashboard Analysis

A data analysis project exploring 4 years of retail sales data (2014–2017)
to uncover revenue trends, profitability gaps, and actionable business insights.

---

## Tools Used
- **Python** — core analysis language
- **Pandas** — data cleaning and KPI calculation
- **Matplotlib & Seaborn** — data visualization
- **Jupyter Notebook** — development environment

---

## Dataset
- Source: [Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- 9,994 rows | 18 columns | 4 years of US retail sales (2014–2017)

---

## Dashboard Preview
!![Sales Dashboard](https://raw.githubusercontent.com/Ronith13/sales-dashboard-analysis/main/dashboard/FINAL_DASHBOARD.png)

---

## Key Findings
1. **Technology** is the top-performing category — $836K revenue at a 17.4% profit margin
2. **Tables sub-category loses $17,725** despite high sales volume, caused by an
   average discount of 30% vs 15% across all other products
3. **West region** leads all regions in both revenue and profit
4. **Revenue grew 47%** from 2014 ($484K) to 2017 ($733K)
5. **Discounts above 20%** consistently push orders into negative profit —
   confirmed by a -0.22 correlation between discount and profit

---

## Business Recommendations

| Finding | Recommendation |
|---|---|
| Tables sub-category loses $17,725 | Cap discounts at 20% on Tables; review supplier cost structure |
| Discounts above 20% produce negative profit | Implement a discount approval threshold in the sales process |
| West region outperforms all others | Allocate higher marketing budget to replicate West's model in Central |
| Technology has 17.4% margin vs Furniture's 2.5% | Prioritise Technology upselling in underperforming regions |

---

## KPIs at a Glance
| Metric | Value |
|---|---|
| Total Revenue | $2,297,201 |
| Total Profit | $286,397 |
| Profit Margin | 12.5% |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Avg Order Value | $459 |

---

## Project Structure
# Sales Dashboard Analysis

A data analysis project exploring 4 years of retail sales data (2014–2017)
to uncover revenue trends, profitability gaps, and actionable business insights.

---

## Tools Used
- **Python** — core analysis language
- **Pandas** — data cleaning and KPI calculation
- **Matplotlib & Seaborn** — data visualization
- **Jupyter Notebook** — development environment

---

## Dataset
- Source: [Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- 9,994 rows | 18 columns | 4 years of US retail sales (2014–2017)

---

## Dashboard Preview
![Sales Dashboard](dashboards/FINAL_DASHBOARD.png)

---

## Key Findings
1. **Technology** is the top-performing category — $836K revenue at a 17.4% profit margin
2. **Tables sub-category loses $17,725** despite high sales volume, caused by an
   average discount of 30% vs 15% across all other products
3. **West region** leads all regions in both revenue and profit
4. **Revenue grew 47%** from 2014 ($484K) to 2017 ($733K)
5. **Discounts above 20%** consistently push orders into negative profit —
   confirmed by a -0.22 correlation between discount and profit

---

## KPIs at a Glance
| Metric | Value |
|---|---|
| Total Revenue | $2,297,201 |
| Total Profit | $286,397 |
| Profit Margin | 12.5% |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Avg Order Value | $459 |

---

## Project Structure
sales dashboard analysis/
dataraw/
           # original dataset
cleaned/
       # cleaned CSVs and KPI tables
notebooks/
01_data_cleaning.ipynb
02_eda.ipynb
03_kpis.ipynb
04_visuals.ipynb
dashboards/
FINAL_DASHBOARD.png
insights.txt
README.md
---

## How to Run
1. Clone this repo: `git clone https://github.com/Ronith13/sales-dashboard-analysis`
2. Install dependencies: `pip install pandas matplotlib seaborn plotly notebook`
3. Download the dataset from Kaggle and place it in `dataraw/`
4. Run the notebooks in order: 01 → 02 → 03 → 04
