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
<!-- ADD DASHBOARD SCREENSHOTS BELOW -->

![Customer & Revenue Overview](assets/dashboard_overview.png)
![Product Retention](assets/products_retention.png)
![Customer Value vs Churn by Region](assets/region_churn.png)
![Seller Concentration Risk](assets/seller_risk.png)

---

## Deliverables

### Jupyter Notebook
**Revenue_Analytics_Portfolio_Structured_EN.ipynb**  
Full analytical pipeline:
- data validation
- Pareto analysis
- seller concentration risk
- product retention metrics
- regional and platform KPIs

### Power BI Dashboard
- `E-commerce_Analysis.pbix`
- `E-commerce_Analysis.pdf`

Executive-ready visuals:
- Customer & revenue overview
- Product repeat rate analysis
- Customer value vs churn by region
- Seller revenue concentration risk

### Generated Outputs
- Seller risk metrics
- Product retention metrics
- Regional customer KPIs
- Platform-level KPIs (CSV exports)

---

## Tech Stack
- Python (pandas, numpy, sqlite3)
- SQL (SQLite)
- Power BI
- Jupyter Notebook

---

## How to Run
1. Place the SQLite database in:
   ```
   data/olist.sqlite
   ```
2. Open and run:
   ```
   Revenue_Analytics_Portfolio_Structured_EN.ipynb
   ```
3. Generated CSV outputs will appear in:
   ```
   outputs/
   ```

---

## Business Value
This analysis helps decision-makers:
- prioritize **retention over acquisition**
- identify **high-risk sellers and products**
- target **high-value regions with churn mitigation strategies**
- improve long-term revenue stability through structural insights rather than surface-level KPIs
