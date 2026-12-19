---
created: 2026-03-24
id: ECO.M.006
last_updated: 2026-07-23
related:
- ECO.D.004
- ECO.M.005
- ECO.M.003
s2r_families:
- F4
source: ProductSchool, ProductPlan, Ant Murphy, Product Compass
status: active
title: Product Strategy
type: method
---

# ECO.M.006: Product Strategy

> **Purpose:** This method helps you define a Product Strategy that connects the vision to the Roadmap.

---

## 1. Definition

A Product Strategy is a document that defines:
1. **Who** we sell to (ICP — Ideal Customer Profile)
2. **What problem** we solve (JTBD → ECO.M.003)
3. **What sets us apart** (moat / differentiation)
4. **How we make money** (business model)
5. **How we grow** (Growth Model: PLG, CLG, Sales-Led)

**Distinction:** Product Strategy ≠ Vision ≠ Roadmap (ECO.D.004).

---

## Forces

_(Optional) The trade-offs this method addresses._

| Force | Tension |
|-------|---------|
| Moat Strength (§2.2: network effects are the strongest) ↔ time to build | The strongest moats, such as network effects and data moats, take longer to build. More accessible moats, such as brand or Community, take less time to build but offer less protection. |
| Growth Model fit by segment (§2.3: PLG/CLG/Sales-Led/Hybrid) ↔ operational simplicity | A Hybrid model covers multiple segments, but tracking blended CAC and segment-specific metrics adds complexity. A single model is easier to run but risks FM.PS.005 (one model for all segments). |
| Vision stability (§4: once every 1–3 years) ↔ Strategy responsiveness to new data (1–2 times a year) | A stable canvas (§3) helps align the team. Update it more often if the market or product-market fit changes faster than the review cycle. Otherwise, Assumptions go stale (FM.PS.004). |

---

## 2. Strategy Components

### 2.1 ICP (Ideal Customer Profile)

| Attribute | Description |
|-----------|-------------|
| **Demographics** | Age, Role, and level of Experience |
| **Context** | What customers do and which tools they use |
| **Pain point** | What customers struggle with (functional, emotional, or social JTBD) |
| **Willingness to pay** | How much customers are willing to pay for a solution |
| **Channels** | Where to reach customers (communities, LinkedIn, conferences) |

### 2.2 Competitive Moat (Defensible Advantage)

| Moat Type | Example | Strength |
|-----------|---------|----------|
| **Network effects** | More users → better AI → more users | Strongest |
| **Data moat** | Unique learning data, Digital Twin | Strong |
| **Switching cost** | Users invest time in the System | Medium |
| **Brand / Community** | Community trust, thought leadership | Medium |
| **Methodology** | Open methodology, like Red Hat's open-source approach | Unique to IWE |

### 2.3 Growth Model

| Model | When to Use It | Metrics |
|-------|----------------|---------|
| **PLG** | B2C, low ARPU (<$50/month) | Activation rate, free-to-paid conversion |
| **CLG** | Expert products, strong Community | Community engagement, referral rate |
| **Sales-Led** | B2B, high ACV (>$10K) | Pipeline velocity, win rate |
| **Hybrid** | Multiple segments (B2C + B2B) | Blended CAC, segment-specific metrics |

---

## 3. Product Strategy Canvas (Template)

```
┌─────────────────────────────────────────────┐
│ VISION: [1–2 sentences]                     │
├─────────────────────┬───────────────────────┤
│ ICP: Who?           │ PROBLEM: What hurts?  │
├─────────────────────┼───────────────────────┤
│ SOLUTION: What do   │ MOAT: Why us?         │
│ we do?              │                       │
├─────────────────────┼───────────────────────┤
│ BUSINESS MODEL:     │ GROWTH MODEL:         │
│ How do we earn?     │ How do we grow?       │
├─────────────────────┴───────────────────────┤
│ KEY METRICS: [3–5 metrics]                  │
│ RISKS: [top 3 risks]                        │
└─────────────────────────────────────────────┘
```

---

## 4. Update Cadence

| Artifact | Frequency | Trigger |
|----------|-----------|---------|
| Vision | Rarely (once every 1–3 years) | Fundamental market shift |
| Strategy | 1–2 times a year | New evidence on product-market fit (PMF), a pivot, or a new segment |
| Roadmap | Quarterly | Market feedback, team capacity |

---

## 5. Failure Modes

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.PS.001 | Strategy = a list of Features | The team churns out Features without a clear direction |
| FM.PS.002 | No ICP (we sell to everyone) | Unfocused messaging, high CAC |
| FM.PS.003 | Moat = "our team" | The advantage does not scale or protect the product from competitors |
| FM.PS.004 | The team does not update the Strategy | The team spends a year working from outdated Assumptions |
| FM.PS.005 | One Growth Model for every segment | Sales-Led does not close B2C deals, and PLG does not close B2B deals |

---

## Bias-Annotation

_(Optional) Where a Practitioner's attention tends to drift. Failure modes describe what goes wrong. This section describes where attention drifts._

| Bias | Direction of Distortion |
|------|-------------------------|
| ICP and Solution are easier to describe than Moat | When filling in the Product Strategy Canvas (§3), Practitioners focus on ICP and Solution because they are easy to describe. They pay less attention to Moat ("Why us?"), the hardest section to assess honestly. The moat can quietly turn into "our team" (FM.PS.003). |
| The team overvalues a familiar Growth Model | When choosing a Growth Model (§2.3), the team gives too much weight to a channel it already knows. For example, a founder with a sales background may favor Sales-Led. The team gives too little weight to indicators of segment fit, such as ARPU and ACV. |

---

> Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

