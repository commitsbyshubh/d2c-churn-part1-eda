# Data Quality Report
## D2C Customer Churn Capstone — Part 1
**Snapshot date:** 2025-09-30  
**Prepared by:** EDA Audit Pass  

---

## Executive Summary

Seven raw files were audited. The data is largely clean and usable, but five categories of data-quality issues require attention before modeling: duplicate-like order records, missing values in two customer fields, a small number of gross-amount outliers, post-snapshot order rows that must never be used as model features, and 80 missing order ratings.

---

## 1. Missing Values

| File | Column | Missing Count | Missing % | Impact | Recommended Treatment |
|------|--------|--------------|-----------|--------|----------------------|
| `customers.csv` | `loyalty_tier` | 1,386 | 57.8% | **High** — more than half the customer base; not enrolled ≠ missing | Treat `NaN` as a distinct category: `"Not Enrolled"`. Do **not** impute with a tier. |
| `customers.csv` | `skin_type` | 401 | 16.7% | Medium — optional self-reported field | Impute with `"Unknown"` category or drop the column if it contributes little signal. |
| `orders.csv` | `rating` | 80 | 0.8% | Low — only affects rating-based aggregations | Exclude nulls when computing average rating per customer; do not impute with a value. |
| `rfm_modeling_snapshot.csv` | `loyalty_tier` | 1,386 | 57.8% | Same as `customers.csv` — same source | Same treatment: `"Not Enrolled"` category. |

---

## 2. Duplicate / Duplicate-Like Records

| File | Issue | Count | Impact | Recommended Treatment |
|------|-------|-------|--------|----------------------|
| `orders.csv` | `order_id` values ending in `_DUP` suffix | 12 rows | Low — intentional test records | Remove rows where `order_id.endswith('_DUP')` before any analysis or feature engineering. |
| `orders.csv` | Content-level duplicates (same `customer_id`, `order_date`, `category`, `gross_amount`) | ~12 rows | Low — likely the same DUP rows | Cross-check with _DUP removal; verify no additional true duplicates remain. |

**No duplicate `customer_id` values were found in `customers.csv`, `churn_labels.csv`, `web_events_snapshot.csv`, or `intervention_history.csv`. Each is a proper one-row-per-customer table.**

---

## 3. Post-Snapshot Order Rows — Critical Leakage Risk

| File | Issue | Count | Impact |
|------|-------|-------|--------|
| `orders.csv` | Rows with `order_date > 2025-09-30` | 1,872 rows | **Critical** — these represent the target window and must never be used as features |

**Action:** Filter to `order_date <= 2025-09-30` before computing any feature from orders. The post-snapshot rows exist solely to explain how `churn_next_60d` was constructed.

---

## 4. Outliers

| File | Column | Normal Range | Extreme Values | Count | Recommended Treatment |
|------|--------|-------------|----------------|-------|-----------------------|
| `orders.csv` | `gross_amount` | ₹149 – ₹5,000 (approx) | Up to ₹24,789 | 7 rows above 3×IQR fence (≈₹3,440) | Investigate: could be bulk / B2B orders. Cap at 99th percentile or log-transform before use in monetary feature. |
| `rfm_modeling_snapshot.csv` | `recency_days` | 0 – ~300 | Max 562 days | A few customers | Customer signed up but never ordered again in nearly 1.5 years. Valid data, but worth flagging as extreme dormant segment. |

---

## 5. Invalid / Unusual Values

| File | Column | Issue | Count | Notes |
|------|--------|-------|-------|-------|
| `orders.csv` | `discount_pct` | Values range 0.0 – 0.7; no negatives or values >1 | 0 | Acceptable. |
| `orders.csv` | `delivery_days` | Range 1–11; no zeroes or negatives | 0 | Acceptable. |
| `support_tickets.csv` | `sentiment_score` | Range –1.0 to +1.0 as documented | 0 | Acceptable. |
| `support_tickets.csv` | `resolution_hours` | Range 1.0 – 74.6 hours | 0 | Max ~3 days is reasonable for a D2C brand. |

---

## 6. Join / Key Issues

| Check | Result | Notes |
|-------|--------|-------|
| Customer IDs in all files present in `customers.csv` | ✅ No orphan IDs found | All child-table IDs are valid. |
| All 2,400 customers have a row in `churn_labels.csv` | ✅ Complete | One-to-one match. |
| All 2,400 customers have a row in `web_events_snapshot.csv` | ✅ Complete | One-to-one match. |
| All 2,400 customers have a row in `intervention_history.csv` | ✅ Complete | One-to-one match. |
| Customers with **no** support tickets | 1,153 customers (48%) | Expected — not every customer files a ticket. Use 0 for ticket counts. |

---

## 7. Date Consistency Issues

| Check | Result | Notes |
|-------|--------|-------|
| Orders placed before the customer's `signup_date` | 0 rows | No temporal inconsistency. |
| Support tickets dated after `2025-09-30` | 0 rows | All tickets are pre-snapshot. |
| Customers signed up after the snapshot date | 0 rows | Signup range: 2024-01-01 to 2025-09-15. |

---

## 8. Columns That May Cause Leakage If Used Incorrectly

| Column | File | Risk Description |
|--------|------|-----------------|
| `order_date > 2025-09-30` | `orders.csv` | Post-snapshot purchase data directly reveals the label |
| `churn_next_60d` | `rfm_modeling_snapshot.csv` | This **is** the target variable — never use as a feature |
| Any aggregate computed from post-snapshot orders | Derived | Even indirect use (e.g., "days to next order") leaks future information |

---

## 9. Treatment Recommendations Summary

1. **Remove `_DUP` orders** before analysis (12 rows).
2. **Filter to pre-snapshot orders** (`order_date <= 2025-09-30`) for all feature engineering.
3. **Fill `loyalty_tier` NaN** as `"Not Enrolled"` — it is a meaningful distinct state.
4. **Handle missing ratings** by excluding NaNs from averages, not zero-filling.
5. **Investigate and cap gross_amount outliers** (7 rows > ₹3,440) before monetary feature creation; use log transform or winsorize at 99th percentile.
6. **Fill `skin_type` NaN** as `"Unknown"` if the column is used; consider dropping if it shows low predictive signal in EDA.
7. **Use ticket counts of 0** for the 1,153 customers with no support tickets — absence of tickets is informative.
