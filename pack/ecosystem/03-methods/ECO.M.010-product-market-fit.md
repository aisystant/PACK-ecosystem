---
created: 2026-03-24
id: ECO.M.010
last_updated: 2026-07-23
related:
- ECO.M.006
- ECO.M.011
- ECO.SOTA.005
s2r_families:
- F2
status: active
title: Product-Market Fit Measurement
type: method
---

# ECO.M.010: Product-Market Fit Measurement

> **Purpose:** Measure and validate product-market fit (PMF), the key condition for moving from building to scaling.

---

## 1. Definition

Product-Market Fit is the state in which a product solves a real Problem for a specific segment so well that users do not want to give it up and recommend it to others.

**Distinction:** PMF ≠ product launch. PMF ≠ first paying customers. PMF = measurable evidence that users *need* the product.

---

## Forces

_(Optional)_ The competing pressures the Method balances.

| Force | Tension |
|-------|---------|
| Measurement frequency ↔ signal quality | Quarterly Sean Ellis Tests (§3) reduce noise but delay detection when PMF declines between tests. |
| One metric as proof ↔ convergence of signals | One KPI is easier for Stakeholders to interpret, but the Multi-Signal Framework (§2) requires at least three signals to converge. Relying on one strong metric leads to FM.PMF.002. |
| Speed of feedback ↔ survey usefulness | The desire to assess PMF sooner conflicts with the rule to survey after 7–14 days of use, not on day one (§3). An early survey does not yield useful results (FM.PMF.003). |

---

## 2. Five PMF Signals (Multi-Signal Framework)

> No single metric confirms PMF. At least three signals must converge.

| # | Signal | Measurement Method | PMF Threshold |
|---|--------|--------------------|---------------|
| 1 | **Sean Ellis Test** | Survey: “How would you feel if you could no longer use [product]?” | ≥40% “very disappointed” |
| 2 | **Cohort Retention** | D30 retention by cohort | ≥40% (high-frequency), ≥20% (low-frequency) |
| 3 | **NPS** | Net Promoter Score | >50 |
| 4 | **CAC Payback** | Total customer acquisition cost / gross margin | <12 months (B2B), <6 months (B2C) |
| 5 | **Organic Growth** | Percentage of new users from organic and referral channels | >30% organic |

### Signal Priority

**The Sean Ellis Test is the foundation.** If fewer than 25% answer “very disappointed,” cap the PMF score at 50, even if the other metrics are strong. This means the product has not found its core value.

---

## 3. Sean Ellis Test: Protocol

1. **When to survey:** After 7–14 days of use, not on day one
2. **Minimum number of respondents:** 40
3. **Question:** “How would you feel if you could no longer use [product]?”
4. **Options:** Very disappointed / Somewhat disappointed / Not disappointed / N/A
5. **Calculation:** Percentage who answer “very disappointed,” excluding N/A responses from the denominator
6. **Frequency:** Quarterly

### Follow-up Questions (for Diagnosis)

- “What is the main value of [product] for you?” → Core value proposition
- “Who would you recommend [product] to?” → Target segment from the user's perspective
- “How would you improve [product]?” → Direction for development

---

## 4. Cohort Retention Analysis

| Metric | Formula | EdTech Benchmark |
|--------|---------|------------------|
| D1 retention | Users active on day 1 / Signups | 40–60% |
| D7 retention | Users active on day 7 / Signups | 20–35% |
| D30 retention | Users active on day 30 / Signups | 10–25% |
| M3 retention | Users active in month 3 / Signups | 5–15% |

**Key point:** Look at the **shape of the curve**, not the averages. PMF means the curve levels off instead of falling toward zero.

### Retention by EdTech Type

| Type | D30 Benchmark | Reason |
|------|---------------|--------|
| Language learning (Duolingo) | 35–45% | Daily habit |
| Professional upskilling | 15–25% | Weekly use |
| Course platform (LMS) | 8–15% | Periodic use tied to a course |
| Community/club | 20–30% | Depends on social engagement |

---

## 5. PMF Score Calculator

Weighted formula based on five signals:

| Signal | Weight | Maximum |
|--------|--------|---------|
| Sean Ellis | 30% | 30 |
| Retention | 25% | 25 |
| NPS | 20% | 20 |
| CAC Payback | 15% | 15 |
| Organic Growth | 10% | 10 |
| **Total** | **100%** | **100** |

**Interpretation:**
- 0–30: No PMF. Pivot or make a major Change.
- 31–50: Early signals. Identify the core value.
- 51–70: PMF in a narrow segment. Strengthen the fit in that segment.
- 71–100: Strong PMF. Scale.

---

## 6. Application to IWE

| Signal | Current State | Target |
|--------|---------------|--------|
| Sean Ellis | No measurements yet | Run the survey in the bot or LMS after 14 days of use |
| D30 Retention | LMS data available | Add cohort analysis |
| NPS | No measurements yet | Run a quarterly NPS survey through the bot |
| CAC Payback | Community-led acquisition (CAC ≈ 0) | Track as IWE scales |
| Organic Growth | High (word of mouth) | Formalize referral tracking |

---

## Bias-Annotation

_(Optional)_ Where the Practitioner's attention tends to drift. This section does not duplicate `## 7. Failure modes`: that section explains what goes wrong; this one explains where attention drifts.

| Bias | Direction of distortion |
|------|-------------------------|
| One convincing metric instead of convergence | The Practitioner focuses on one strong signal, such as a high NPS or Sean Ellis result, and gives too little weight to the requirement that at least three signals converge (§2). This leads directly to FM.PMF.002. |
| Power users instead of a representative sample | In the Sean Ellis Test (§3), the Practitioner pays more attention to power users who readily respond, while less engaged users go unrepresented (FM.PMF.004). |
| Averages instead of the shape of the curve | The Practitioner gives too much weight to average retention (§4). An average D30 retention of 20% looks reasonable, but if the curve does not level off, there is no PMF. |

---

## 7. Failure modes

| ID | Error | Consequence |
|----|-------|-------------|
| FM.PMF.001 | Scale before achieving PMF | Burn cash on growth without retaining users |
| FM.PMF.002 | Treat one metric as proof of PMF | False confidence (high NPS but 5% retention) |
| FM.PMF.003 | Run the Sean Ellis Test after one day | The results are not useful because users have not had time to get value from the product |
| FM.PMF.004 | Survey only power users | Selection bias: the product fits its core users but not the broader market |
| FM.PMF.005 | Ignore segmentation | The product may fit one segment but not another |

---

> 2026-07-23 — Migration to the expanded card format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

