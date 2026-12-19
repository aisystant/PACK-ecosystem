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
source: PM Toolkit PMF Guide, Mag Startup PMF 2026, Qubit Capital PMF Framework, WeArePresta
  PMF 2026, Pisano Sean Ellis Test
status: active
title: Product-Market Fit Measurement
type: method
---

# ECO.M.010: Product-Market Fit Measurement

> **Purpose:** Measure and validate product-market fit (PMF) to determine when to move from building to scaling.

---

## 1. Definition

Product-market fit is the point at which a product solves a real problem for a specific segment so well that users do not want to give it up and recommend it to others.

**Distinction:** PMF ≠ product launch. PMF ≠ first paying customers. PMF = measurable evidence that users *need* the product.

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Measurement frequency ↔ signal quality | Running the Sean Ellis Test quarterly (§3) reduces noise but delays detection if the product loses PMF between tests. |
| One metric as proof ↔ convergence of signals | One KPI is easier for stakeholders to follow, but the Multi-Signal Framework (§2) requires at least three signals to agree. Relying on one strong metric leads to FM.PMF.002. |
| Speed of feedback ↔ usefulness of survey results | Teams want to know quickly whether they have PMF, but the protocol calls for surveying users after 7–14 days, not on day one (§3). An early survey does not yield useful results (FM.PMF.003). |

---

## 2. Five PMF Signals (Multi-Signal Framework)

> No single metric confirms PMF. At least three signals must point to PMF.

| # | Signal | Measurement Method | PMF Threshold |
|---|--------|--------------------|---------------|
| 1 | **Sean Ellis Test** | Survey: “How would you feel if you could no longer use [product]?” | ≥40% “Very disappointed” |
| 2 | **Cohort Retention** | D30 retention by cohort | ≥40% (high-frequency use), ≥20% (low-frequency use) |
| 3 | **NPS** | Net Promoter Score | >50 |
| 4 | **CAC Payback** | Total customer acquisition cost / gross margin | <12 months (B2B), <6 months (B2C) |
| 5 | **Organic Growth** | Percentage of new users from organic and referral channels | >30% organic |

### Signal Priority

**The Sean Ellis Test is the primary signal.** If fewer than 25% answer “Very disappointed,” cap the PMF score at 50, even if the other metrics are strong. This means the team has not identified the product’s core value.

---

## 3. Sean Ellis Test Protocol

1. **When to survey:** After 7–14 days of use, not on day one
2. **Minimum number of respondents:** 40
3. **Question:** “How would you feel if you could no longer use [product]?”
4. **Options:** Very disappointed / Somewhat disappointed / Not disappointed / N/A
5. **Calculation:** Divide the number of “Very disappointed” responses by the total number of responses excluding N/A, then express the result as a percentage.
6. **Frequency:** Quarterly

### Follow-up Questions (for Diagnosis)

- “What is the main value of [product] to you?” → Core value proposition
- “Who would you recommend [product] to?” → Target segment from the user’s perspective
- “How would you improve [product]?” → Direction for product development

---

## 4. Cohort Retention Analysis

| Metric | Formula | EdTech Benchmark |
|--------|---------|-----------------|
| D1 retention | Users active on day 1 / signups | 40–60% |
| D7 retention | Users active on day 7 / signups | 20–35% |
| D30 retention | Users active on day 30 / signups | 10–25% |
| M3 retention | Users active in month 3 / signups | 5–15% |

**Key point:** Look at the **shape of the curve**, not the averages. A retention curve that levels off above zero signals PMF.

### Retention by EdTech Product Type

| Type | D30 Benchmark | Reason |
|------|---------------|--------|
| Language learning (Duolingo) | 35–45% | Daily habit |
| Professional upskilling | 15–25% | Weekly use |
| Course platform (LMS) | 8–15% | Periodic use tied to a course |
| Community/club | 20–30% | Depends on social engagement |

---

## 5. PMF Score Calculator

The formula weights the five signals:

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
- 31–50: Early signals. Identify the product’s core value.
- 51–70: PMF in a narrow segment. Strengthen the fit in that segment.
- 71–100: Strong PMF. Scale.

---

## 6. Applying the Method to IWE

| Signal | Current State | Target |
|--------|---------------|--------|
| Sean Ellis | Not yet measured | Run the survey through the bot or LMS after 14 days of use |
| D30 Retention | LMS data is available | Add cohort analysis |
| NPS | Not yet measured | Run a quarterly NPS survey through the bot |
| CAC Payback | Community-led acquisition (CAC ≈ 0) | Track CAC payback when scaling |
| Organic Growth | High (word of mouth) | Set up formal referral tracking |

---

## Bias-Annotation

_(Optional) Where practitioners’ attention tends to drift. This section describes what they tend to focus on; `## 7. Failure modes` describes what can go wrong._

| Bias | Direction of distortion |
|------|--------------------------|
| One convincing metric instead of converging signals | Practitioners focus on a single strong signal, such as a high NPS or Sean Ellis score, and overlook the need for at least three signals to agree (§2). This leads to FM.PMF.002. |
| Power users instead of a representative sample | In the Sean Ellis Test (§3), practitioners focus on power users who readily respond, while less engaged users go unrepresented (FM.PMF.004). |
| Averages instead of the shape of the curve | Practitioners give too much weight to average retention (§4). An average D30 retention of 20% can look healthy, but if the curve does not level off, the product does not have PMF. |

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.PMF.001 | Scale before reaching PMF | Spend money on growth without retaining users |
| FM.PMF.002 | Treat one metric as proof of PMF | False confidence: for example, high NPS with only 5% retention |
| FM.PMF.003 | Run the Sean Ellis Test after one day | The results are not useful because users have not had time to get value from the product |
| FM.PMF.004 | Survey only power users | Selection bias: the product fits its core audience, but not the broader market |
| FM.PMF.005 | Ignore segmentation | The product may have PMF in one segment but not in another |

---

