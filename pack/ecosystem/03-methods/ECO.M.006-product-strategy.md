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
status: active
title: Product Strategy
type: method
---

# ECO.M.006: Product Strategy

> **Purpose:** This Method defines how to formulate a product strategy that connects the Vision to the Roadmap.

---

## 1. Definition

A Product Strategy is a document that defines:
1. **Who** we sell to (ICP — Ideal Customer Profile)
2. **What Problem** we solve (JTBD → ECO.M.003)
3. **What sets us apart** (moat / differentiation)
4. **How we make money** (business model)
5. **How we grow** (growth model: PLG, CLG, Sales-Led)

**Distinction:** Product Strategy ≠ Vision ≠ Roadmap (ECO.D.004).

---

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Moat strength (§2.2: network effects rank highest) ↔ speed of building it | The strongest moats (network effects and data moats) take longer to build. More accessible moats (Brand / Community, rated moderate) take less time but offer less protection. |
| Growth Model fit by segment (§2.3: PLG/CLG/Sales-Led/Hybrid) ↔ operational simplicity | A Hybrid model serves multiple segments, but tracking blended CAC and segment-specific metrics adds complexity. A single model is easier to operate but risks FM.PS.005 (one model for all segments). |
| Vision stability (§4: every 1–3 years) ↔ Strategy responsiveness to new data (1–2 times a year) | A stable canvas (§3) helps align the team. If the market or PMF changes faster than the review cycle, update the Strategy more often to avoid FM.PS.004 (outdated Assumptions). |

---

## 2. Strategy Components

### 2.1 ICP (Ideal Customer Profile)

| Attribute | Description |
|-----------|-------------|
| **Demographics** | Age, Role, Experience level |
| **Context** | What customers do and which tools they use |
| **Pain point** | What customers struggle with (functional, emotional, or social JTBD) |
| **Willingness to pay** | How much customers are willing to pay for a solution |
| **Channels** | Where to find customers (communities, LinkedIn, conferences) |

### 2.2 Competitive Moat

| Moat Type | Example | Strength |
|-----------|---------|----------|
| **Network effects** | More users → better AI → more users | Strongest |
| **Data moat** | Unique learning data, Digital Twin | Strong |
| **Switching cost** | Users invest time in the System | Moderate |
| **Brand / Community** | Community trust, thought leadership | Moderate |
| **Methodology** | Open methodology, much like open source for Red Hat | Unique to IWE |

### 2.3 Growth Model

| Model | When to Use It | Metrics |
|-------|----------------|---------|
| **PLG** | B2C, low ARPU (<$50/month) | Activation rate, free-to-paid conversion |
| **CLG** | Expert products, strong community | Community engagement, referral rate |
| **Sales-Led** | B2B, high ACV (>$10K) | Pipeline velocity, win rate |
| **Hybrid** | Multiple segments (B2C + B2B) | Blended CAC, segment-specific metrics |

---

## 3. Product Strategy Canvas (Template)

```
┌─────────────────────────────────────────────┐
│ VISION: [1–2 sentences]                     │
├─────────────────────┬───────────────────────┤
│ ICP: Who buys?      │ PROBLEM: What hurts?  │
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
| Vision | Rarely (every 1–3 years) | Fundamental market shift |
| Strategy | 1–2 times a year | New PMF data, a pivot, or a new segment |
| Roadmap | Quarterly | Market feedback, team capacity |

---

## 5. Failure modes

| ID | Error | Consequence |
|----|-------|-------------|
| FM.PS.001 | Strategy = Feature list | The team churns out Features without direction |
| FM.PS.002 | No ICP (we sell to everyone) | Unfocused messaging, high CAC |
| FM.PS.003 | Moat = "our team" | It does not scale or protect the business |
| FM.PS.004 | No Strategy updates | The team works from outdated Assumptions for a year |
| FM.PS.005 | One Growth Model for all segments | Sales-Led does not close B2C deals, and PLG does not close B2B deals |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. Failure modes describe what goes wrong. This section describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| ICP and Solution are easier to describe than Moat | When filling in the Product Strategy Canvas (§3), Practitioners spend more attention on ICP and Solution because they are easier to describe. They pay less attention to Moat ("Why us?"), the hardest section to assess honestly, and can end up writing "our team" without noticing the shift (FM.PS.003). |
| Familiar Growth Models get too much weight | When choosing a Growth Model (§2.3), teams give too much weight to channels they already know. For example, a founder with a sales background may favor Sales-Led. The team then gives too little weight to how well the model fits the segment based on ARPU and ACV. |

---

> 2026-07-23 — This card moves to the expanded format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

