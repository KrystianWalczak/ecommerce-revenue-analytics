# E-commerce Revenue & Customer Analytics

## Project Overview
This project analyzes **revenue concentration, customer behavior, seller risk, and product retention**
on an e-commerce platform.

The goal is to identify **revenue drivers**, **retention risks**, and **structural weaknesses**
that directly impact long-term platform stability.

The analysis combines:
- **Python / SQL analytics** (data extraction, transformations, metrics)
- **Power BI dashboard** for executive-level insights and visual storytelling

---

## Business Questions Addressed
- How concentrated is platform revenue across customers and sellers?
- Which sellers present high revenue concentration risk?
- Which products drive repeat purchases — and which fail to retain customers?
- Are high-value regions also affected by high churn?
- How significant are logistics costs (freight) relative to customer value?

---

## Key Insights

### 1. Revenue Concentration Is Moderate but Non-trivial
- ~49% of customers generate 80% of total platform revenue, indicating moderate concentration.
- The platform is not critically dependent on a very small customer base,
  but remains exposed to churn among high-value customers.

### 2. Extremely High Single-Purchase Customer Rate
- 97.15% of customers purchase only once, highlighting a major retention challenge.
- Despite a reasonable average revenue per customer (R$205),
  repeat purchasing is structurally weak.

### 3. Product Retention Is Highly Skewed
- Only a small subset of products shows meaningful repeat purchase rates (up to ~20%).
- Many products exhibit zero customer retention, even when freight costs are high
  relative to customer value.
- This indicates inefficiencies in assortment strategy and customer–product fit.

### 4. Seller Revenue Concentration Risk
- Several sellers exceed the 30% risk threshold, meaning a small group of customers
  generates most of their revenue.
- This exposes both sellers and the platform to volatility if key customers churn.
- A benchmark group of sellers demonstrates significantly healthier revenue distribution.

### 5. Regional Retention Imbalances
- Some regions combine high average revenue per customer with very high single-purchase rates.
- These regions represent the highest ROI opportunity for retention initiatives,
  rather than acquisition.

---

## Power BI Dashboard

> The dashboard provides an executive-level overview of revenue concentration,
> customer retention, seller risk, and regional performance.

### Dashboard Preview

![Customer & Revenue Overview](assets/dashboard_overview.png)
![Product Retention](assets/products_retention.png)
![Customer Value vs Churn by Region](assets/region_churn.png)
![Seller Concentration Risk](assets/seller_risk.png)

---

## Deliverables

### Jupyter Notebook
**notebooks/revenue_analytics.ipynb**

### Power BI Dashboard
- `dashboard/ecommerce_analysis.pbix`
- `dashboard/ecommerce_analysis.pdf`

---

## Dataset

This project uses the **Olist E-commerce Dataset (SQLite version)**.

The SQLite database is publicly available on Kaggle and is **not included**
in this repository.

Dataset source:
https://www.kaggle.com/datasets/terencicp/e-commerce-dataset-by-olist-as-an-sqlite-database

To run the analysis locally:
1. Download the SQLite database from Kaggle
2. Create a local folder:
   ```
   data/
   ```
3. Place the database file as:
   ```
   data/olist.sqlite
   ```

---

## Tech Stack
- Python (pandas, numpy, sqlite3)
- SQL (SQLite)
- Power BI
- Jupyter Notebook

---

## How to Run
1. Ensure the SQLite database is available at:
   ```
   data/olist.sqlite
   ```
2. Open and run:
   ```
   notebooks/02_revenue_analytics.ipynb
   ```

---

## Business Value
This analysis helps decision-makers:
- prioritize **retention over acquisition**
- identify **high-risk sellers and products**
- target **high-value regions with churn mitigation strategies**
- improve long-term revenue stability through structural insights rather than surface-level KPIs
