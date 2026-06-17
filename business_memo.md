# Business Memo

**To:** Product, Marketing & Customer-Support Leadership  
**From:** Data Analytics Team  
**Subject:** Key Findings Before the Retention Campaign Launch — Customer Churn Intelligence  
**Date:** October 2025  

---

## 1. Situation

An exploratory audit of our customer data (2,400 customers, snapshot date 30 September 2025) reveals that **47% of our base churned in the 60-day window following the snapshot** — meaning nearly 1 in 2 customers made no purchase between 1 October and 29 November 2025. This is a high and commercially significant churn rate for a D2C personal-care brand.

Before we deploy a blanket retention campaign, the analysis uncovers five patterns that should shape our targeting, messaging, and budget allocation.

---

## 2. Critical Findings

### 2.1 Recency Is the Dominant Churn Signal
Customers who last ordered **more than 90 days ago** are churning at rates above 70%. Those last active within 30 days churn at roughly 20%. The gap is enormous. If we run a single retention action, it should be laser-focused on the cohort that has gone silent for 60–90 days — **before** they cross the 90-day threshold, not after.

### 2.2 Most Customers Are Not in the Loyalty Programme
**58% of customers (1,386)** have no loyalty tier. Platinum customers churn at 37%; non-enrolled customers churn at 48%. Enrolment in the programme appears protective. The team should investigate whether we can fast-track non-enrolled customers into at least Silver tier before the campaign, rather than simply discounting.

### 2.3 Paid-Channel Customers Are Our Highest-Risk Cohort
Customers acquired via **Google Search (50.4% churn)** and **Instagram (49.9% churn)** churn above the overall average. Referral (42.2%) and Organic (39.8%) customers are significantly more retained. This has two implications: (a) our paid-channel economics may look better than they are if acquisition cost is not adjusted for churn probability, and (b) retention messaging for these cohorts may need to be different — focusing on brand value rather than another promotional push.

### 2.4 High Return Rates Signal Product-Fit Issues, Not Just Convenience
Customers who returned more than 50% of their orders churn at ~67%. Returns appear to reflect genuine dissatisfaction (wrong product, product reactions) rather than opportunistic behaviour. The support team should flag customers with multiple return events for a product-recommendation intervention **before** the standard "come back" email.

### 2.5 Web Disengagement Precedes Purchase Lapse
Churned customers had an average last site visit **26.6 days before the snapshot**, compared to **9.8 days** for retained customers. Their 30-day session counts (4.0 vs 6.7) and product views also lag. This means **passive web-disengagement is a leading indicator** of churn, visible weeks before a purchase lapses. Triggering retention nudges at the cart-abandonment or low-session stage (rather than waiting for order-lapse) could intercept at-risk customers earlier.

---

## 3. Data Risks the Team Should Know About

- **Post-snapshot orders exist in the raw file.** Any automated feature or segment built from order history must filter to orders placed on or before 30 September 2025. Using future purchase data to define a "loyal" segment would create misleading results.
- **Twelve duplicate order records** (identifiable by `_DUP` in the order ID) are present and must be removed before any revenue or frequency metrics are reported.
- **Seven orders have gross amounts above ₹24,000**, which are outliers likely from bulk or gifting scenarios. These should be capped before computing monetary segments, or they will artificially inflate spend figures for a handful of customers.

---

## 4. What the Team Should Investigate Before Launching

| Question | Why It Matters |
|----------|---------------|
| What is the break-even churn reduction rate per campaign type (welcome offer, bundle discount, free shipping)? | Campaigns cost ₹12–40/customer. We should only reach out when expected LTV recovery exceeds that cost. |
| Do customers who received a campaign actually churn less? | The data shows ~47% churn among all customers regardless of campaign type — including `none`. We need to test whether campaigns are effective before scaling them. |
| Can we enrol at-risk non-loyalty customers before campaigns launch? | A loyalty tier upgrade costs less than a discount and may produce longer-term retention. |
| Are product-reaction and return-related issues concentrated in specific SKUs or categories? | If a small set of products drives most returns and negative sentiment, fixing those products (or deprioritising them in recommendations) is cheaper than discounting the affected customers. |
| How should we treat the 1,153 customers who have never filed a support ticket? | Silent customers with declining recency may be unaware of support channels — or may be quietly disengaged. We should not assume their absence from the ticket queue means satisfaction. |

---

## 5. Recommended Next Steps

1. **Segment before spending.** Define 5–6 customer groups using RFM + loyalty + web-activity signals before assigning any campaign budget. Not all churning customers deserve a discount.
2. **Prioritise the 60–90-day recency window.** These customers are at high risk but have not yet fully lapsed — they are the most actionable group.
3. **Run a controlled experiment.** Hold out 10–15% of each segment as a control group so we can measure whether the retention campaign actually reduces churn, rather than attributing natural repurchases to campaign success.
4. **Fix the data infrastructure.** Resolve the duplicate order records and confirm that all downstream reporting filters out post-snapshot rows to prevent future leakage in automated reports.

---

*This memo is based on analysis of the 30 September 2025 data snapshot. All churn rates quoted are from the 60-day label window (1 October – 29 November 2025).*
