---
created: 2026-03-24
id: ECO.M.013
last_updated: 2026-07-23
related:
- ECO.M.012
- ECO.M.010
s2r_families:
- F6
source: Teresa Torres Continuous Discovery, ProductTalk 2026 Roadmap, Stack Overflow
  Continuous Discovery, IxDF Continuous Discovery, Pendo Product Discovery 2025
status: active
title: Feedback Loops (User → Product → Ecosystem)
type: method
---

# ECO.M.013: Feedback Loops (User → Product → Ecosystem)

> **Purpose:** This Method uses feedback loops to continuously improve the ecosystem based on data from participants.

---

## 1. Definition

A feedback loop is a closed cycle: collect data → analyze it → make a decision → make a change → observe the result → collect data again. In the ecosystem, feedback loops operate at three levels: user → product, product → ecosystem, and ecosystem → strategy.

**Distinction:** Feedback ≠ Data collection. Data collection only gathers data. In a feedback loop, the data leads to a change, and the team measures the effect of that change.

---

## Forces

_Optional: The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Speed of response ↔ thoroughness of decisions | The three levels (§2) operate on different time scales, from days or weeks at L1 to months or quarters at L3. A signal that calls for a quick response at one level can push another level into a premature decision. |
| Speed of quantitative feedback ↔ depth of qualitative feedback | In §3, “Collection Channels,” bot feedback (👍/👎) answers “what” in seconds, while a user interview takes a week and answers “why.” Favoring the faster channel leaves “why” unanswered (see FM.FL.003 and FM.FL.004). |
| Weekly discovery rhythm ↔ sample representativeness | Teresa Torres calls for at least one interview per week (§3), but a small weekly sample may reflect the loudest voice rather than the typical user (§7, “Loudest voice wins”). |

## 2. Three Levels of Feedback Loops

| Level | Loop | Time Scale | Who Acts |
|-------|------|------------|----------|
| **L1: User → Product** | Users give feedback → the product team changes the product | Days to weeks | Product team |
| **L2: Product → Ecosystem** | Product metrics → ecosystem changes (new Components or partners) | Weeks to months | Ecosystem team |
| **L3: Ecosystem → Strategy** | Ecosystem health → strategic decisions (pivot, expand, or prune) | Months to quarters | Leadership |

---

## 3. L1: User → Product (Continuous Discovery)

### Teresa Torres's Method (SOTA 2025-2026)

> Discovery and Delivery run in parallel, not in sequence.

**Weekly rhythm:**
1. **Interviews** — Conduct at least one user interview per week, not one per quarter.
2. **Opportunity mapping** — Visualize user Needs with an Opportunity Solution Tree.
3. **Assumption testing** — Test risky Assumptions before development.
4. **Prototype testing** — Validate solutions quickly.

### Collection Channels (IWE)

| Channel | Feedback Type | Time Scale |
|---------|---------------|------------|
| Bot inline feedback (👍/👎) | Quantitative, immediate | Seconds |
| Discourse posts/topics | Qualitative, organic | Hours |
| NPS survey (quarterly) | Quantitative, structured | Quarterly |
| User interview | Qualitative, in-depth | One week |
| Support tickets | Qualitative, problem-driven | Days |
| Analytics (behavior) | Quantitative, passive | Continuous |

### Closing the loop

> Users become more loyal when they see that their feedback leads to changes.

- **Announce changes:** “You asked → we delivered” (changelog, club).
- **Tag requesters:** Notify the users whose feedback led to the change.
- **Measure impact:** Compare the metric before and after the change.

---

## 4. L2: Product → Ecosystem

| Signal | Ecosystem Response |
|--------|--------------------|
| High churn at stage X | Add a Component at that stage, such as a Mentor or an AI coach. |
| Users request a Feature outside the product scope | Explore a partnership or a marketplace opportunity. |
| High retention in the Community, low retention in the product | Strengthen the connection between the product and the Community. |
| API usage grows | Invest in Developer Experience (DX) and Integration Patterns (ECO.M.009). |

---

## 5. L3: Ecosystem → Strategy

| Signal | Strategic Decision |
|--------|--------------------|
| Ecosystem Health Score <30 | Urgently reassess the value proposition. |
| Contribution grows | Invest in Creator tools. |
| Net growth stays negative for at least two months | Review positioning and the value proposition. |
| Partner demand grows | Formalize the partner program. |
| One Component dominates | Diversify to reduce the risk of relying on one Component. |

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

- Use an LLM to categorize feedback by topic.
- Analyze sentiment in Community posts.
- Automatically summarize weekly feedback themes.
- Use recurring patterns to suggest areas of opportunity.

---

## 7. Antipatterns

| Antipattern | Problem | Solution |
|-------------|---------|----------|
| **Feedback graveyard** | The team collects feedback but does not analyze it. | Review feedback every week. |
| **Loudest voice wins** | The team builds for a vocal minority. | Weight feedback by segment size and how often the issue comes up. |
| **Survey fatigue** | The team surveys users too often. | Run no more than one structured survey per quarter. |
| **One-way communication** | The team collects feedback but does not show users what changes as a result. | Tell users: “You asked → we delivered.” |
| **Confirmation bias** | The team looks for feedback that supports its decision. | Actively seek disconfirming evidence. |

---

## 8. Failure modes

| ID | Error | Consequence |
|----|-------|-------------|
| FM.FL.001 | No regular collection schedule | Feedback is sporadic rather than systematic. |
| FM.FL.002 | Discovery follows Delivery | The team builds first and asks users later, when it is too late to make changes. |
| FM.FL.003 | Quantitative feedback only | The team knows what happens but not why. |
| FM.FL.004 | Qualitative feedback only | The team knows why it happens for five people but not how widespread it is. |
| FM.FL.005 | The feedback loop stays open | Users see no results, so they stop giving feedback. |

---

## Bias-Annotation

_Optional: Where the Practitioner's attention tends to drift. “Failure modes” describes what goes wrong; this section describes where attention goes._

| Bias | Direction of Distortion |
|------|-------------------------|
| Countable signals take priority over informative ones | Attention shifts to quantitative signals that are easy to aggregate (bot 👍/👎 and NPS, §3) and away from qualitative evidence that takes more effort (interviews). The dashboard fills up with what is quick to count, not what explains the results. |
| Loud or recent voices displace systematic review | The latest prominent Discourse post or the most vocal complainant draws attention away from the scheduled weekly Review (§7, “Feedback graveyard” and “Loudest voice wins”). |
| Collection gets too much credit; closing the loop gets too little | The Practitioner treats “we collected feedback” as enough (§3, “Collection Channels”) and delays or skips telling users “You asked → we delivered” (§3, “Closing the loop”). |

