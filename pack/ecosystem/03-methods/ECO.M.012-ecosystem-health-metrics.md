---
created: 2026-03-24
id: ECO.M.012
last_updated: 2026-07-14
related:
- ECO.M.010
- ECO.M.013
- ECO.SOTA.005
s2r_families:
- F6
status: active
title: Ecosystem Health Metrics
type: method
---

# ECO.M.012: Ecosystem Health Metrics

> **Purpose:** Measure the health of the entire system of interactions among participants, not just the health of the product (F2).

---

## 1. Definition

Ecosystem Health is the state in which participants create value for one another, new members join, and existing members stay and deepen their involvement.

**Distinction:** Ecosystem Health ≠ Product Metrics. Product metrics (F2) measure the product from the user's perspective. Ecosystem health measures the *system of interactions*, including peer-to-peer value, partner engagement, and content generation.

**SOTA 2025:** Vanity metrics (likes, followers) give way to depth metrics: authentic interactions, sustained participation, and real-time sentiment.

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| System coverage ↔ measurability | The method aims to measure the full system of interactions, including peer-to-peer exchanges and contributions. The broader the scope, the harder it is to find measurable proxies. Attention shifts to what is easy to count: product metrics. |
| Composite score ↔ diagnostic value | A single Health Score (0–100) is convenient for Stakeholders, but averaging hides which of the four dimensions is slipping. Separate metrics reveal where the problem is but do not provide a single figure. |
| Early warning ↔ false alarms | Sensitive thresholds flag decline early but can mistake seasonal changes for problems. Less sensitive thresholds flag problems too late. |

---

## 2. Four dimensions of health

| Dimension | Question | Key metrics |
|-----------|----------|-------------|
| **Engagement** | Do members actively participate? | DAU/MAU, session depth, interaction rate |
| **Growth** | Is the ecosystem growing? | New member rate, net growth, referral rate |
| **Retention** | Do members stay? | 30/60/90-day retention by cohort |
| **Contribution** | Do members create value for one another? | UGC ratio, peer-to-peer %, answer rate |

---

## 3. Metrics by dimension

### Engagement

| Metric | Formula | Healthy benchmark |
|--------|---------|-------------------|
| Active Member Rate | Active / Total members | >20% |
| Interaction Depth | Actions per active member per week | >3 |
| Content Interaction Rate | Members who interact with content / Active | >30% |
| Event Participation Rate | Attendees / Invited | >15% |

### Growth

| Metric | Formula | Healthy benchmark |
|--------|---------|-------------------|
| Net Member Growth | (New - Churned) / Total | >5% monthly |
| Organic Acquisition % | Organic new / Total new | >30% |
| Referral Rate | Members who invited / Active | >10% |
| Time to First Value | Signup → first meaningful action | <24h |

### Retention (cohort analysis)

| Metric | Formula | Healthy benchmark |
|--------|---------|-------------------|
| D30 Retention | Active at Day 30 / Cohort size | >25% (community) |
| D90 Retention | Active at Day 90 / Cohort size | >15% |
| Reactivation Rate | Previously inactive members who return / Total inactive members | >5% monthly |
| Churn Reason | Top 3 reasons from the exit survey | Track quarterly |

### Contribution (the most important dimension for the ecosystem)

| Metric | Formula | Healthy benchmark |
|--------|---------|-------------------|
| UGC Ratio | User-generated content / Total content | >30% |
| Peer-to-Peer % | Peer answers / Total answers | >50% |
| Creator to Consumer | Members who create / Members who consume | >1:9 (1% rule) → target >1:5 |
| Knowledge Sharing Index | Shared resources / Active members | >0.5/month |

---

## 4. Ecosystem Health Score (composite)

| Dimension | Weight | Maximum |
|-----------|--------|---------|
| Engagement | 25% | 25 |
| Growth | 20% | 20 |
| Retention | 30% | 30 |
| Contribution | 25% | 25 |
| **Total** | **100%** | **100** |

**Interpretation:**
- 0–30: In crisis. The ecosystem cannot sustain itself.
- 31–50: Vulnerable. The ecosystem depends on the core team's efforts.
- 51–70: Healthy. Members participate organically.
- 71–100: Thriving. The ecosystem sustains itself and benefits from network effects.

---

## 5. Early Warning Signals (red flags)

| Signal | What it means | Threshold |
|--------|---------------|-----------|
| Falling peer-to-peer % | The community is fading. Moderators keep it going. | <30% and falling |
| Rising share of inactive members | Members sign up but do not participate. | >60% inactive |
| Declining UGC | Only the team creates content. | UGC <10% |
| Rising churn without an increase in new members | The ecosystem is shrinking. | Net growth <0 for two months |
| Falling event attendance | Members are losing interest in live interaction. | <10% attendance |

---

## 6. Applying the method to IWE

| Dimension | What to measure | Data source |
|-----------|-----------------|-------------|
| **Engagement** | Club activity and bot interactions | Discourse API, bot analytics |
| **Growth** | New members and acquisition sources | LMS, referral tracking |
| **Retention** | Retention by cohort for courses and the Club | Neon DB, Digital Twin |
| **Contribution** | Club posts by members and mentoring | Discourse API |

---

## 7. Failure modes

| ID | Error | Consequence |
|----|-------|-------------|
| FM.EH.001 | Measure only vanity metrics (followers, likes) | The ecosystem looks healthier than it is. |
| FM.EH.002 | Do not track contribution | Decline in the community goes unnoticed. |
| FM.EH.003 | Ignore cohort analysis | Averages hide deterioration. |
| FM.EH.004 | React to metrics rather than causes | The response treats symptoms rather than causes. |
| FM.EH.005 | Use one dashboard for everyone | Different Stakeholders need different metrics. |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. This section complements `## 7. Failure modes`: that section describes what can go wrong, while this one describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Favoring what is easy to count and show | Attention shifts to metrics that are easy to count and show (followers, likes, DAU) and away from peer-to-peer value, which is harder to measure. The dashboard fills with what is measurable rather than what matters. This is the root of FM.EH.001. |
| Bias toward averages | Readers focus on aggregates (overall retention, average growth) that hide deterioration within cohorts. They see that things look fine on average but miss who is leaving. This is the root of FM.EH.003. |
| Bias toward the active minority | Attention goes to visible, active members: those who create and post. A noisy ecosystem looks healthy, while the quiet majority goes unnoticed. |

---

> 2026-07-14 — Pilot migration to the expanded card format (Forces + Bias-Annotation). Reference template: `SPF/pack-template/03-methods/_method-card-template.md`.

