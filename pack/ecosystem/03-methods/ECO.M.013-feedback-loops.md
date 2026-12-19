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

> **Purpose:** Build feedback loops that continuously improve the ecosystem using real data from participants.

---

## 1. Definition

A feedback loop is a closed cycle: collect data → analyze it → make a decision → make a change → observe the result → collect data again. Feedback loops operate at three levels in the ecosystem: user → product, product → ecosystem, and ecosystem → strategy.

**Distinction:** Feedback ≠ Data collection. Data collection gathers information. A feedback loop uses that information to make changes and then measures the results.

---

## Forces

_(Optional) Competing pressures that the method balances._

| Force | Tension |
|-------|---------|
| Speed of response ↔ thoroughness of decisions | The three levels (§2) operate on different timescales, from days or weeks at L1 to months or quarters at L3. A signal that calls for a quick response at one level can push another level to decide too soon. |
| Speed of quantitative feedback ↔ depth of qualitative feedback | In §3, "Collection channels," bot reactions (👍/👎) answer "what" in seconds, while a user interview answers "why" on a weekly timescale. Relying on the faster channel leaves "why" unanswered (see FM.FL.003/004). |
| Weekly discovery cadence ↔ representative sampling | The method calls for at least one interview per week (§3). With a small weekly sample, the loudest voice can drown out the typical user (§7, "Loudest voice wins"). |

## 2. Three levels of feedback loops

| Level | Loop | Timescale | Who acts |
|---------|------|----------|---------------|
| **L1: User → Product** | Users give feedback → the product changes | Days to weeks | Product team |
| **L2: Product → Ecosystem** | Product metrics → ecosystem changes (new components or partners) | Weeks to months | Ecosystem team |
| **L3: Ecosystem → Strategy** | Ecosystem health → strategic decisions (pivot, expand, prune) | Months to quarters | Leadership |

---

## 3. L1: User → Product (Continuous Discovery)

### Continuous Discovery method (SOTA 2025–2026)

> Discovery and Delivery run in parallel, not in sequence.

**Weekly cadence:**
1. **Interviews** — conduct at least one user interview each week, not just once a quarter.
2. **Opportunity mapping** — map user needs in an Opportunity Solution Tree.
3. **Assumption testing** — test risky assumptions before development.
4. **Prototype testing** — validate solutions quickly.

### Collection channels (IWE)

| Channel | Feedback type | Timescale |
|-------|-------------|----------|
| Bot inline feedback (👍/👎) | Quantitative, immediate | Seconds |
| Discourse posts/topics | Qualitative, organic | Hours |
| NPS survey (quarterly) | Quantitative, structured | Quarterly |
| User interview | Qualitative, in-depth | One week |
| Support tickets | Qualitative, problem-driven | Days |
| Analytics (behavior) | Quantitative, passive | Continuous |

### Closing the loop

> Users build loyalty when they see their feedback lead to changes.

- **Announce changes:** "You asked → we delivered" (in the changelog and the club).
- **Tag requesters:** Notify the users whose feedback led to the change.
- **Measure impact:** Compare the metric before and after the change.

---

## 4. L2: Product → Ecosystem

| Signal | Ecosystem response |
|--------|-------------------|
| High churn at stage X | Add a component, such as a Mentor or AI coach, at that stage. |
| Users request a feature outside the product scope | Consider a partnership or a marketplace opportunity. |
| Retention is high in the community but low in the product | Strengthen the link between the product and the community. |
| API usage rises | Invest in Developer Experience (DX) and Integration Patterns (ECO.M.009). |

---

## 5. L3: Ecosystem → Strategy

| Signal | Strategic decision |
|--------|----------------------|
| Ecosystem Health Score <30 | Reassess the value proposition as a priority. |
| Contributions increase | Invest in tools for Creators. |
| Net growth stays negative for 2 or more months | Review positioning and the value proposition. |
| Partner demand increases | Formalize the partner program. |
| One component dominates | Diversify to reduce fragility. |

---

## 6. Feedback Infrastructure

### Minimal Viable Feedback System

| Component | Tool | Cost |
|-----------|-----------|-----------|
| Quantitative (NPS, CSAT) | Bot survey + Neon DB | Free |
| Qualitative (organic) | Discourse topics tagged [feedback] | Free |
| Behavioral | Analytics (Grafana + custom events) | Free |
| In-depth (interviews) | Calendly + Zoom | ~$15/month |
| Aggregation | Weekly review (manual → AI-assisted) | Time |

### AI-Assisted Feedback Processing (SOTA 2026)

- Auto-categorize feedback topics (LLM classification)
- Analyze sentiment in community posts
- Auto-summarize weekly feedback themes
- Suggest opportunity areas based on patterns

---

## 7. Anti-patterns

| Anti-pattern | Problem | Solution |
|-------------|---------|---------|
| **Feedback graveyard** | The team collects feedback but does not analyze it. | Review feedback every week. |
| **Loudest voice wins** | The team builds for a vocal minority. | Weight feedback by segment size and how often the issue comes up. |
| **Survey fatigue** | The team surveys users too often. | Run no more than one structured survey per quarter. |
| **One-way communication** | The team collects feedback but does not show what changes. | "You asked → we delivered." |
| **Confirmation bias** | The team seeks feedback that confirms its decision. | Actively seek evidence that challenges the decision. |

---

## 8. Failure modes

| ID | Error | Consequence |
|----|--------|-------------|
| FM.FL.001 | No regular collection cadence | Feedback comes in sporadically rather than systematically. |
| FM.FL.002 | Discovery follows Delivery | The team builds first and asks later, when it is too late to change course. |
| FM.FL.003 | Quantitative feedback only | The team knows what happens but not why. |
| FM.FL.004 | Qualitative feedback only | The team hears why from five people but does not know how widespread the issue is. |
| FM.FL.005 | The feedback loop stays open | Users do not see results, so they stop giving feedback. |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. Failure modes describe what goes wrong; this section describes where attention goes._

| Bias | Direction of distortion |
|------|--------------------------|
| What is easy to count gets more attention than what matters | Attention shifts toward quantitative signals that are easy to aggregate (bot reactions 👍/👎, NPS, §3) and away from qualitative signals that take more effort to collect (interviews). The dashboard fills up with numbers that show what happens but not why. |
| Loud or recent voices crowd out the regular review | Attention shifts to the latest prominent Discourse post or the most vocal user, at the expense of the scheduled weekly review (§7, "Feedback graveyard," "Loudest voice wins"). |
| Collecting feedback gets more attention than closing the loop | The Practitioner treats "we collected feedback" (§3, "Collection channels") as enough and delays or skips "You asked → we delivered" (§3, "Closing the loop"). |

