---
created: 2026-03-24
id: ECO.M.013
last_updated: 2026-07-23
related:
- ECO.M.012
- ECO.M.010
s2r_families:
- F6
status: active
title: Feedback Loops (User → Product → Ecosystem)
type: method
---

# ECO.M.013: Feedback Loops (User → Product → Ecosystem)

> **Purpose:** A Method for building feedback loops that continuously improve the ecosystem using real data from participants.

---

## 1. Definition

A feedback loop is a closed cycle: collect data → analyze → decide → make a Change → observe the result → collect data again. Feedback loops operate at three levels in the ecosystem: user → product, product → ecosystem, and ecosystem → strategy.

**Distinction:** Feedback ≠ data collection. Data collection gathers information. A feedback loop closes the cycle: the data leads to Changes, and the team measures the results.

---

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Speed of response ↔ thoroughness of decisions | The three levels (§2) operate on different time scales, from days or weeks at L1 to months or quarters at L3. A signal that calls for a quick response at one level can push another level to decide too soon. |
| Quantitative speed ↔ qualitative depth | In §3, “Collection channels,” bot ratings (👍/👎) answer “what” in seconds, while a user interview answers “why” on a weekly cadence. Favoring the faster channel leaves “why” unanswered (see FM.FL.003/004). |
| Weekly discovery cadence ↔ representative sampling | Teresa Torres calls for at least one interview per week (§3), but a small weekly sample can give the loudest users more influence than typical users (§7, “Loudest voice wins”). |

## 2. Three levels of feedback loops

| Level | Loop | Time scale | Who acts |
|-------|------|------------|----------|
| **L1: User → Product** | Users give feedback → the team changes the product | Days to weeks | Product team |
| **L2: Product → Ecosystem** | Product metrics → Changes to the ecosystem (new Components or partners) | Weeks to months | Ecosystem team |
| **L3: Ecosystem → Strategy** | Ecosystem health → strategic decisions (pivot, expand, prune) | Months to quarters | Leadership |

---

## 3. L1: User → Product (Continuous Discovery)

### Teresa Torres's Method (SOTA 2025-2026)

> Discovery and Delivery run in parallel, not in sequence.

**Weekly cadence:**
1. **Interviews** — conduct at least one user interview per week, not once a quarter.
2. **Opportunity mapping** — visualize user Needs with an Opportunity Solution Tree.
3. **Assumption testing** — test risky Assumptions before development.
4. **Prototype testing** — validate solutions quickly.

### Collection channels (IWE)

| Channel | Feedback type | Time scale |
|---------|---------------|------------|
| Bot inline feedback (👍/👎) | Quantitative, immediate | Seconds |
| Discourse posts/topics | Qualitative, organic | Hours |
| NPS survey (quarterly) | Quantitative, structured | Quarter |
| User interview | Qualitative, in-depth | Week |
| Support tickets | Qualitative, problem-driven | Days |
| Analytics (behavior) | Quantitative, passive | Continuous |

### Closing the loop

> Users become more loyal when they see that their feedback leads to Changes.

- **Announce Changes:** “You asked → we delivered” (changelog, club)
- **Tag requesters:** Notify the users whose feedback led to the Change.
- **Measure impact:** Compare the metric before and after the Change.

---

## 4. L2: Product → Ecosystem

| Signal | Ecosystem response |
|--------|--------------------|
| High churn at stage X | Add a Component at that stage, such as a Mentor or an AI coach. |
| Users request a Feature outside the product scope | Explore a partnership or marketplace Opportunity. |
| Retention is high in the community but low in the product | Strengthen the connection between the product and the community. |
| API usage grows | Invest in DX (ECO.M.009). |

---

## 5. L3: Ecosystem → Strategy

| Signal | Strategic decision |
|--------|--------------------|
| Ecosystem Health Score <30 | Urgently reassess the value the ecosystem delivers. |
| Contribution grows | Invest in Creator tools. |
| Net growth is negative for two or more months | Review positioning and the value proposition. |
| Partner demand grows | Formalize the partner program. |
| One Component dominates | Diversify to reduce fragility. |

---

## 6. Feedback Infrastructure

### Minimal Viable Feedback System

| Component | Tool | Cost |
|-----------|------|------|
| Quantitative (NPS, CSAT) | Bot survey + Neon DB | Free |
| Qualitative (organic) | Discourse topics tagged [feedback] | Free |
| Behavioral | Analytics (Grafana + custom events) | Free |
| In-depth (interviews) | Calendly + Zoom | ~$15/month |
| Aggregation | Weekly Review (manual → AI-assisted) | Time |

### AI-Assisted Feedback Processing (SOTA 2026)

- Auto-categorize feedback topics (LLM classification)
- Run sentiment analysis on community posts
- Auto-summarize weekly feedback themes
- Suggest areas of Opportunity based on patterns

---

## 7. Antipatterns

| Antipattern | Problem | Solution |
|-------------|---------|----------|
| **Feedback graveyard** | The team collects feedback but does not analyze it. | Hold a weekly Review. |
| **Loudest voice wins** | The team builds for a vocal minority. | Weight feedback by segment size and frequency. |
| **Survey fatigue** | The team surveys users too often. | Run no more than one structured survey per quarter. |
| **One-way communication** | The team collects feedback but does not show users what changes. | “You asked → we delivered” |
| **Confirmation bias** | The team seeks feedback that supports its decision. | Actively seek disconfirming evidence. |

---

## 8. Failure modes

| ID | Error | Consequence |
|----|-------|-------------|
| FM.FL.001 | No regular collection cadence | The team collects feedback sporadically rather than systematically. |
| FM.FL.002 | Discovery follows Delivery | The team builds first and asks questions when it is too late to make Changes. |
| FM.FL.003 | Quantitative feedback only | The team knows what happens but not why. |
| FM.FL.004 | Qualitative feedback only | The team hears why from five people but does not know how widespread the issue is. |
| FM.FL.005 | The team does not close the feedback loop | Users see no result and stop giving feedback. |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. Unlike “Failure modes,” which describes what goes wrong, this section describes where attention goes._

| Bias | Direction of distortion |
|------|--------------------------|
| Easy-to-count signals take precedence over meaningful ones | Attention shifts toward quantitative signals that are easy to aggregate (bot ratings 👍/👎, NPS, §3) and away from qualitative signals that take more effort to gather (interviews). The dashboard shows what is quick to measure, not what explains the results. |
| Loud or recent voices displace a systematic cadence | Attention shifts to the latest prominent Discourse post or the most vocal user and away from the scheduled weekly Review (§7, “Feedback graveyard” and “Loudest voice wins”). |
| Collection gets too much credit; closing the loop gets too little | The Practitioner treats “we collected feedback” as enough (§3, “Collection channels”) and delays or skips “You asked → we delivered” (§3, “Closing the loop”). |

---

> 2026-07-23 — Migration to the expanded Method card format (Forces + Bias-Annotation). Reference Template: `SPF/pack-template/03-methods/_method-card-template.md`.

