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

> **Purpose:** This method helps you define a Product Strategy that connects the Vision to the Roadmap.

---

## 1. Definition

A Product Strategy is a document that defines:
1. **Who** you sell to (ICP — Ideal Customer Profile)
2. **What problem** you solve (JTBD → ECO.M.003)
3. **What sets you apart** (moat / differentiation)
4. **How you make money** (business model)
5. **How you grow** (growth model: PLG, CLG, Sales-Led)

**Distinction:** Product Strategy ≠ Vision ≠ Roadmap (ECO.D.004).

---

## Forces

_(Optional)_ The trade-offs this method helps you manage.

| Force | Tension |
|-------|---------|
| Moat strength (§2.2 rates network effects as "Strongest") ↔ speed of building it | The strongest moats, such as network effects and data moats, take longer to build. More accessible moats, such as brand or community (rated "Moderate"), take less time to build but offer less protection. |
| Growth Model fit by segment (§2.3: PLG/CLG/Sales-Led/Hybrid) ↔ operational simplicity | A Hybrid model covers multiple segments but adds complexity: it requires blended CAC and segment-specific metrics. A single model is simpler to run but risks FM.PS.005 (one model for all segments). |
| Vision stability (§4: once every 1–3 years) ↔ Strategy responsiveness to new data (1–2 times a year) | A stable canvas (§3) helps keep the team aligned. If the market or PMF changes faster than the review cycle, update the Strategy more often to avoid FM.PS.004 (outdated assumptions). |

---

## 2. Strategy Components

### 2.1 ICP (Ideal Customer Profile)

| Attribute | Description |
|-----------|-------------|
| **Demographics** | Age, role, experience level |
| **Context** | What customers do and which tools they use |
| **Pain point** | What problem customers face (JTBD: functional, emotional, social) |
| **Willingness to pay** | How much customers are willing to pay for a solution |
| **Channels** | Where to reach customers (communities, LinkedIn, conferences) |

### 2.2 Competitive Moat (Defensible Advantage)

| Moat Type | Example | Strength |
|-----------|---------|----------|
| **Network effects** | More users → better AI → more users | Strongest |
| **Data moat** | Unique learning data, Digital Twin | Strong |
| **Switching cost** | Users invest time in the system | Moderate |
| **Brand / Community** | Community trust, thought leadership | Moderate |
| **Methodology** | Open methodology for IWE, like open source for Red Hat | Unique to IWE |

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
┌─────────────────────────────────────────────────┐
│ VISION: [1–2 sentences]                         │
├────────────────────────┬────────────────────────┤
│ ICP: Who buys?         │ PROBLEM: What hurts?   │
├────────────────────────┼────────────────────────┤
│ SOLUTION: What do we   │ MOAT: Why us?          │
│ do?                    │                        │
├────────────────────────┼────────────────────────┤
│ BUSINESS MODEL:        │ GROWTH MODEL:          │
│ How do we make money?  │ How do we grow?        │
├────────────────────────┴────────────────────────┤
│ KEY METRICS: [3–5 metrics]                      │
│ RISKS: [top 3 risks]                            │
└─────────────────────────────────────────────────┘
```

---

## 4. Update Cadence

| Artifact | Frequency | Trigger |
|----------|-----------|---------|
| Vision | Rarely (once every 1–3 years) | Fundamental market shift |
| Strategy | 1–2 times a year | New PMF data, a pivot, or a new segment |
| Roadmap | Quarterly | Market feedback, team capacity |

---

## 5. Failure modes

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.PS.001 | Strategy is a list of Features | The team ships Features without a clear direction. |
| FM.PS.002 | No ICP (you sell to everyone) | Unfocused messaging and high CAC. |
| FM.PS.003 | Moat is "our team" | The advantage neither scales nor protects the business. |
| FM.PS.004 | No one updates the Strategy | The team spends a year working from outdated assumptions. |
| FM.PS.005 | One Growth Model for all segments | Sales does not convert B2C customers, and PLG does not convert B2B customers. |

---

## Bias-Annotation

_(Optional)_ Where the Practitioner's attention tends to drift. Failure modes describe what goes wrong; this section describes where attention goes instead.

| Bias | Direction of distortion |
|------|-------------------------|
| ICP and Solution are easier to describe than Moat | When filling in the Product Strategy Canvas (§3), the Practitioner focuses on ICP and Solution because they are easier to describe. Moat ("Why us?") is the hardest section to assess honestly, so it can quietly devolve into "our team" (FM.PS.003). |
| The team overvalues a familiar Growth Model | When choosing a Growth Model (§2.3), the team favors the channel it already knows. For example, a founder with a sales background may lean toward Sales-Led. The team gives too little weight to how well the model fits the segment, as indicated by ARPU and ACV. |

---

> Format template: `SPF/pack-template/03-methods/_method-card-template.md`.

