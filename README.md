# Part 1 — Data Audit, EDA & Business Understanding

**D2C Customer Churn Intelligence | Capstone Project**

---

## Overview

This repository contains the full data-quality audit, exploratory analysis, churn-risk hypotheses, and business memo for Part 1 of the D2C Customer Churn Capstone.

**Snapshot date:** 2025-09-30  
**Target variable:** `churn_next_60d` — whether a customer made no purchase in the 60 days following the snapshot  
**Dataset size:** 2,400 customers across 7 raw files

---

## Repository Structure

```
part1_eda/
├── eda_audit.ipynb          # Main analysis notebook (run this)
├── data_quality_report.md   # Written data-quality audit
├── business_memo.md         # Business-facing memo for leadership
├── requirements.txt         # Python dependencies
└── README.md                # This file
```

Charts saved by the notebook (auto-generated on run):
- `chart1_demographics.png`
- `chart2_order_behaviour.png`
- `chart3_support.png`
- `chart4_web_activity.png`
- `chart5_churn_distribution.png`
- `chart6_rfm_vs_churn.png`
- `chart7_campaigns.png`
- `chart8_loyalty_category.png`
- `chart9_correlations.png`
- `chart_h1_recency.png`
- `chart_h2_web_engagement.png`
- `chart_h3_return_rate.png`
- `chart_h4_loyalty.png`
- `chart_h5_acquisition.png`

---

## Setup & How to Run

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd part1_eda
```

### 2. Download the dataset

1. Download all CSV files from the [Google Drive folder](https://drive.google.com/drive/folders/1PmLapJI1VSDgvl_AxARNKwM1MCd3WFX0)
2. Create a folder named `data` inside `part1_eda/`
3. Place all downloaded CSV files inside `part1_eda/data/`

The notebook will load all files automatically from the `data/` subfolder.

Required files:
- `customers.csv`
- `orders.csv`
- `support_tickets.csv`
- `web_events_snapshot.csv`
- `churn_labels.csv`
- `rfm_modeling_snapshot.csv`
- `intervention_history.csv`

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the notebook
```bash
jupyter notebook eda_audit.ipynb
```
Or open it in JupyterLab / VS Code and run all cells (`Run All`).

---

## Key Findings

| Finding | Detail |
|---------|--------|
| Overall churn rate | **47.0%** of 2,400 customers churned in 60 days post-snapshot |
| Strongest churn predictor | Recency — customers last active >180d churn at >80% |
| Largest at-risk group | 1,386 customers (58%) with no loyalty-programme enrolment |
| Highest-churn channel | Google Search (50.4%) and Instagram (49.9%) |
| Return rate signal | Customers with >50% return rate churn at ~67% |
| Web disengagement | Churned customers' last visit was 26.6 days ago on average vs 9.8 days for retained |

### Five Churn-Risk Hypotheses
1. **High recency → higher churn:** Churn rate goes from ~20% (last 30d active) to >80% (>180d inactive)
2. **Low web engagement:** Churned customers have fewer sessions and visited later
3. **High return rate signals dissatisfaction:** Churn rises monotonically with return rate
4. **Low / no loyalty tier:** Platinum members churn at 37% vs 48% for unenrolled customers
5. **Paid-channel customers churn more:** Google Search & Instagram above average; Organic & Referral below

---

## Data Quality Issues Found

| Issue | Count | Severity |
|-------|-------|----------|
| `loyalty_tier` missing (not enrolled) | 1,386 (58%) | Treat as category |
| `skin_type` missing | 401 (17%) | Treat as "Unknown" |
| `rating` missing in orders | 80 (0.8%) | Exclude from averages |
| Order IDs with `_DUP` suffix | 12 | Remove before analysis |
| Post-snapshot orders in `orders.csv` | 1,872 | **Never use as features** |
| Gross amount outliers (>₹5,000) | 7 | Cap or log-transform |

See `data_quality_report.md` for full details and treatment recommendations.
