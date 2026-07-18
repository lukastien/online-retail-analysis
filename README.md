# Online Retail Revenue Analysis

An exploratory data analysis of transactional sales data from a UK-based online retailer. This project investigates **what drives revenue** — across products, customers, and time — and translates those findings into actionable business recommendations.

<p align="center">
  <img src="images/monthly_revenue_timeseries.png" alt="Monthly revenue over time" width="800"/>
</p>

---

## Overview

This project uses the [Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) from the UCI Machine Learning Repository. The dataset contains **541,909 invoice line items** recorded between **December 2010 and December 2011**, covering products sold, quantities, prices, customers, and countries.

The central business question:

> **What factors drive revenue for this online retailer, and what insights can help the company improve sales performance?**

The analysis is organised around five themes:

| Question | Focus |
|----------|-------|
| **Where does revenue come from?** | Top products by revenue and product concentration |
| **Who generates revenue?** | Customer spending and Pareto (80/20) analysis |
| **What products generate revenue?** | Summary of product-level findings |
| **When does revenue occur?** | Monthly trends and seasonality |
| **Business recommendations** | Data-driven actions for sales improvement |

All analysis lives in a single Jupyter notebook: [`notebooks/analysis.ipynb`](notebooks/analysis.ipynb).

---

## Key Findings

| Metric | Value |
|--------|-------|
| Total revenue (cleaned data) | £10.7M |
| Unique products | 3,900+ |
| Unique customers | 4,300+ |
| Top 20 products share of revenue | ~15% |
| Top 10% of customers share of revenue | ~61% |
| Peak revenue month | November 2011 |

**Headline insights:**

- Revenue is **concentrated** — a small set of bestseller products and high-value customers account for a disproportionate share of sales.
- The **Pareto principle** holds strongly: roughly 10% of customers generate over 60% of revenue.
- Sales are **highly seasonal**, with a clear Q4 peak driven by holiday and gift-buying demand.
- Top products are predominantly affordable **gift and home-decor items** sold at high volume.

---

## Business Recommendations

Each insight above points to a specific, testable action:

| Insight | Recommendation |
|---------|-----------------|
| Top 20 products drive ~15% of revenue | **Prioritize inventory and marketing spend on the bestseller SKUs.** Stockouts on these items carry outsized revenue risk — set higher safety-stock thresholds and feature them more prominently in email/on-site promotion. |
| Top 10% of customers drive ~61% of revenue | **Build a retention/VIP program for high-value accounts.** Losing even a handful of top spenders is costly at this level of concentration — consider early access to new products, loyalty discounts, or a dedicated account contact for this segment. |
| Revenue peaks sharply in Q4 (Nov 2011) | **Front-load inventory and marketing for Q4, and test demand-smoothing offers in the off-peak months.** A pre-holiday promotional push in Sept/Oct could capture demand before the peak, while Q1–Q2 discount campaigns could reduce the trough-to-peak gap. |
| Top products are low-cost gift/home-decor items | **Expand the catalog in this specific category rather than diversifying broadly.** Since the winning products cluster around a clear category and price point, new product sourcing should look for adjacent items in the same niche rather than spreading investment across unrelated categories. |
| High customer concentration + seasonal peak overlap | **Target top customers specifically ahead of Q4.** Since the same small customer segment already drives most revenue, an early-access or pre-holiday outreach campaign aimed specifically at this group is likely to have a higher return than a broad seasonal campaign. |

---

## Visual Highlights

### Top products by revenue

A small number of SKUs drive a meaningful share of total income. Stock availability and promotion of these items should be prioritised.

**→ Suggestion:** Set minimum stock-level alerts specifically for these top 20 SKUs, and test featuring them in the homepage/email banner rotation to see if visibility further lifts their (already high) share of revenue.

<p align="center">
  <img src="images/top_20_products_by_revenue.png" alt="Top 20 products by revenue" width="750"/>
</p>

### Customer revenue concentration (Pareto analysis)

Revenue is heavily skewed toward top spenders. Retention programmes targeting the highest-value customers offer the greatest return.

**→ Suggestion:** Segment this top decile out of the general customer list and pilot a small-scale retention offer (e.g., early access or a loyalty discount) before rolling out more broadly — the concentration here means even a modest lift in retention has an outsized revenue impact.

<p align="center">
  <img src="images/pareto_customer_revenue.png" alt="Pareto analysis of customer revenue" width="750"/>
</p>

### Top customers by spending

A handful of accounts spend far above the average, reinforcing the need for VIP-style retention strategies.

**→ Suggestion:** Reach out directly to the top 10–20 accounts identified here to understand what's driving their repeat spend — the qualitative "why" behind this chart could inform a scalable retention strategy for the broader top-decile segment.

<p align="center">
  <img src="images/top_20_customers_by_spending.png" alt="Top 20 customers by spending" width="750"/>
</p>

---

## Project Structure

```
online-retail-analysis/
├── data/
│   └── OnlineRetail.xlsx       # Source dataset
├── notebooks/
│   └── analysis.ipynb        # Full EDA and visualisations
├── images/                   # Exported charts (generated by the notebook)
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Getting Started

### 1. Clone and set up the environment

```bash
git clone <repository-url>
cd online-retail-analysis

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Run the analysis

```bash
jupyter notebook notebooks/analysis.ipynb
```

Run all cells to reproduce the analysis. Charts are saved automatically to the `images/` directory.

### Requirements

- Python 3.10+
- pandas, openpyxl, matplotlib, seaborn, numpy, jupyter

---

## Data Citation

If you use this dataset, please cite:

> Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

**BibTeX:**

```bibtex
@misc{chen2015online,
  author       = {Chen, Daqing},
  title        = {Online Retail},
  year         = {2015},
  publisher    = {UCI Machine Learning Repository},
  doi          = {10.24432/C5BW33},
  url          = {https://doi.org/10.24432/C5BW33}
}
```

---

## License

This project is for educational and analytical purposes. The dataset is provided by the UCI Machine Learning Repository; refer to their terms for data usage.
