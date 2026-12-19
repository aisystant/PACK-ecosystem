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

> **Purpose:** Measure and validate product-market fit (PMF) to decide when to move from building to scaling.

---

## 1. Definition

Product-market fit occurs when a product solves a real problem for a specific segment so well that users do not want to give it up and recommend it to others.

**Distinction:** PMF ≠ product launch. PMF ≠ the first paying customers. PMF = measurable evidence that users *need* the product.

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Measurement frequency ↔ signal quality | Running the Sean Ellis Test quarterly (§3) reduces noise but delays detection when PMF declines between surveys. |
| One metric as proof ↔ convergence of signals | A single KPI is easier for stakeholders to follow, but the Multi-Signal Framework (§2) requires at least three signals at once. Relying on one strong metric leads to FM.PMF.002. |
| Speed of feedback ↔ usefulness of survey responses | Teams want to assess PMF quickly, but the protocol calls for surveying users after 7–14 days, not on day one (§3). Early responses tell you little (FM.PMF.003). |

---

## 2. Five PMF Signals (Multi-Signal Framework)

> No single metric confirms PMF. At least three signals must converge.

| # | Signal | Measurement Method | PMF Threshold |
|---|--------|--------------------|---------------|
| 1 | **Sean Ellis Test** | Survey: “How would you feel if you could no longer use [product]?” | ≥40% “Very disappointed” |
| 2 | **Cohort Retention** | D30 retention by cohort | ≥40% (high-frequency), ≥20% (low-frequency) |
| 3 | **NPS** | Net Promoter Score | >50 |
| 4 | **CAC Payback** | Total acquisition costs / gross margin | <12 months (B2B), <6 months (B2C) |
| 5 | **Organic Growth** | Percentage of new users from organic channels or referrals | >30% organic |

### Signal Priority

**The Sean Ellis Test is the primary signal.** If fewer than 25% of respondents answer “Very disappointed,” cap the PMF score at 50, even if the other metrics are strong. This means you have not identified the product's core value.

---

## 3. Sean Ellis Test: Protocol

1. **When to run it:** After 7–14 days of use, not on day one
2. **Minimum number of respondents:** 40
3. **Question:** “How would you feel if you could no longer use [product]?”
4. **Answer options:** Very disappointed / Somewhat disappointed / Not disappointed / N/A
5. **Calculation:** Divide the number of “Very disappointed” responses by the total excluding N/A, then express the result as a percentage.
6. **Frequency:** Quarterly

### Follow-up Questions (for Diagnosis)

- “What is the main value of [product] for you?” → Core value proposition
- “Who would you recommend [product] to?” → Target segment from the user's perspective
- “How would you improve [product]?” → Direction for product development

---

## 4. Cohort Retention Analysis

| Metric | Formula | EdTech Benchmark |
|--------|---------|------------------|
| D1 retention | Users active Day 1 / Signups | 40–60% |
| D7 retention | Users active Day 7 / Signups | 20–35% |
| D30 retention | Users active Day 30 / Signups | 10–25% |
| M3 retention | Users active Month 3 / Signups | 5–15% |

**Key point:** Look at the **shape of the curve**, not the averages. A PMF signal is a curve that levels off rather than falling toward zero.

### Retention by EdTech Product Type

| Type | D30 Benchmark | Reason |
|------|---------------|--------|
| Language learning (Duolingo) | 35–45% | Daily habit |
| Professional upskilling | 15–25% | Weekly use |
| Course platform (LMS) | 8–15% | Intermittent use tied to courses |
| Community/club | 20–30% | Depends on social engagement |

---

## 5. PMF Score Calculator

Weight the five signals as follows:

| Signal | Weight | Maximum |
|--------|--------|---------|
| Sean Ellis | 30% | 30 |
| Retention | 25% | 25 |
| NPS | 20% | 20 |
| CAC Payback | 15% | 15 |
| Organic Growth | 10% | 10 |
| **Total** | **100%** | **100** |

**Interpretation:**
- 0–30: No PMF. Pivot or make a major change.
- 31–50: Early signals. Identify the product's core value.
- 51–70: PMF in a narrow segment. Strengthen fit in that segment.
- 71–100: Strong PMF. Scale.

---

## 6. Applying the Method to IWE

| Signal | Current State | Target State |
|--------|---------------|--------------|
| Sean Ellis | No measurement yet | Run the survey through the bot or LMS after 14 days of use. |
| D30 Retention | LMS data is available | Add cohort analysis. |
| NPS | No measurement yet | Run an NPS survey through the bot every quarter. |
| CAC Payback | Community-led (CAC ≈ 0) | Track payback as IWE scales. |
| Organic Growth | High (word of mouth) | Set up formal referral tracking. |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. `## 7. Failure modes` covers what can go wrong. This section covers what the Practitioner tends to focus on instead._

| Bias | Direction of distortion |
|------|--------------------------|
| One convincing metric instead of converging signals | The Practitioner focuses on a single strong signal, such as a high NPS or Sean Ellis result, and overlooks the need for at least three converging signals (§2). This leads to FM.PMF.002. |
| Power users instead of a representative sample | In the Sean Ellis Test (§3), power users readily respond, drawing attention away from less engaged users who go unrepresented (FM.PMF.004). |
| Averages instead of the shape of the curve | The Practitioner gives too much weight to average retention (§4). A 20% D30 average can look fine even when the curve never levels off and does not support a PMF claim. |

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.PMF.001 | Scale before reaching PMF | Spend cash on growth without retaining users. |
| FM.PMF.002 | Treat one metric as proof of PMF | False confidence: NPS is high, but retention is only 5%. |
| FM.PMF.003 | Run the Sean Ellis Test after one day | Responses tell you little because users have not had time to get value from the product. |
| FM.PMF.004 | Survey only power users | Selection bias: the product fits its core users, but the results do not establish fit for the wider market. |
| FM.PMF.005 | Ignore segmentation | The product may fit one segment but not another. |

---

> Method card template: `SPF/pack-template/03-methods/_method-card-template.md`.

