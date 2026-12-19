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

> **Purpose:** This method measures the health of the entire system of interactions among participants, not just the health of the product (F2).

---

## 1. Definition

Ecosystem Health is the state in which participants create value for one another, new participants join, and existing participants stay and become more involved.

**Distinction:** Ecosystem Health ≠ Product Metrics. Product metrics (F2) measure the product from the user's perspective. Ecosystem health measures the *system of interactions*, including peer-to-peer value, partner engagement, and content generation.

**SOTA 2025:** Vanity metrics (likes, followers) give way to measures of depth: authentic interactions, sustained participation, and real-time sentiment.

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| System coverage ↔ measurability | The method aims to measure the whole system of interactions, including peer-to-peer activity and contributions. The broader the coverage, the harder it is to find measurable proxies. Attention shifts to what is easy to count: product metrics. |
| Composite score ↔ diagnostic detail | A single Health Score (0–100) is convenient for stakeholders, but averaging hides which of the four dimensions is weakening. Separate metrics show where the problem is but do not provide a single number. |
| Early warning ↔ false alarms | Sensitive warning thresholds detect decline early but also flag seasonal changes. Less sensitive thresholds detect problems too late. |

---

## 2. Four dimensions of ecosystem health

| Dimension | Question | Key metrics |
|-----------|--------|-----------------|
| **Engagement** | Do members participate actively? | DAU/MAU, session depth, interaction rate |
| **Growth** | Is the ecosystem growing? | New member rate, net growth, referral rate |
| **Retention** | Do members stay? | 30/60/90-day retention by cohort |
| **Contribution** | Do members create value for one another? | UGC ratio, peer-to-peer %, answer rate |

---

## 3. Metrics by dimension

### Engagement

| Metric | Formula | Healthy benchmark |
|---------|---------|-------------------|
| Active Member Rate | Active / Total members | >20% |
| Interaction Depth | Actions per active member per week | >3 |
| Content Interaction Rate | Members who interact with content / Active | >30% |
| Event Participation Rate | Attendees / Invited | >15% |

### Growth

| Metric | Formula | Healthy benchmark |
|---------|---------|-------------------|
| Net Member Growth | (New - Churned) / Total | >5% monthly |
| Organic Acquisition % | Organic new / Total new | >30% |
| Referral Rate | Members who invited / Active | >10% |
| Time to First Value | Signup → first meaningful action | <24h |

### Retention (cohort analysis)

| Metric | Formula | Healthy benchmark |
|---------|---------|-------------------|
| D30 Retention | Active at Day 30 / Cohort size | >25% (community) |
| D90 Retention | Active at Day 90 / Cohort size | >15% |
| Reactivation Rate | Inactive members who return / Total inactive | >5% monthly |
| Churn Reason | Top 3 reasons by exit survey | Track quarterly |

### Contribution (the most important dimension for the ecosystem)

| Metric | Formula | Healthy benchmark |
|---------|---------|-------------------|
| UGC Ratio | User-generated content / Total content | >30% |
| Peer-to-Peer % | Peer answers / Total answers | >50% |
| Creator to Consumer | Members who create / Members who consume | >1:9 (1% rule) → target >1:5 |
| Knowledge Sharing Index | Shared resources / Active members | >0.5 per month |

---

## 4. Ecosystem Health Score (composite)

| Dimension | Weight | Maximum |
|-----------|-----|----------|
| Engagement | 25% | 25 |
| Growth | 20% | 20 |
| Retention | 30% | 30 |
| Contribution | 25% | 25 |
| **Total** | **100%** | **100** |

**Interpretation:**
- 0–30: Crisis. The ecosystem cannot sustain itself.
- 31–50: Vulnerable. The ecosystem depends on the core team's efforts.
- 51–70: Healthy. The ecosystem generates organic activity.
- 71–100: Thriving. The ecosystem sustains itself and benefits from network effects.

---

## 5. Early Warning Signals (red flags)

| Signal | What it means | Threshold |
|--------|-------------|-------|
| Falling peer-to-peer % | The community is losing momentum, and moderators keep it going | <30% and falling |
| More inactive members | People sign up but do not participate | >60% inactive |
| Declining UGC | Only the team creates content | UGC <10% |
| Rising churn without more new members | The ecosystem shrinks | Net growth <0 for two months |
| Falling event attendance | Members lose interest in live interaction | <10% attendance |

---

## 6. Applying the method to IWE

| Dimension | What to measure | Data source |
|-----------|-------------|----------------|
| **Engagement** | Club activity, interactions with the bot | Discourse API, bot analytics |
| **Growth** | New members, acquisition source | LMS, referral tracking |
| **Retention** | Cohort analysis for courses and the club | Neon DB, Digital Twin |
| **Contribution** | Club posts by members, mentoring | Discourse API |

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|--------|-------------|
| FM.EH.001 | Measure only vanity metrics (followers, likes) | The ecosystem looks healthier than it is |
| FM.EH.002 | Do not track contribution | The community's decline goes unnoticed |
| FM.EH.003 | Ignore cohort analysis | Averages hide decline |
| FM.EH.004 | React to metrics rather than investigate causes | The response treats symptoms, not causes |
| FM.EH.005 | Use one dashboard for everyone | Different stakeholders need different metrics |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. `## 7. Failure modes` covers what goes wrong. This section covers what draws attention away from what matters._

| Bias | Direction of distortion |
|------|--------------------------|
| Favoring what is easy to count and show | Attention shifts toward metrics that are easy to count and show (followers, likes, DAU) and away from peer-to-peer value, which is harder to measure. The dashboard fills with what is measurable rather than what matters. This drives FM.EH.001. |
| Bias toward averages | Readers focus on aggregates (overall retention, average growth) that hide declines within cohorts. They see that the average looks fine, but miss which members are leaving. This drives FM.EH.003. |
| Bias toward the active minority | Attention goes to visible, active members who create content and post. A noisy ecosystem appears healthy while the silent majority goes unnoticed. |

---

> Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

