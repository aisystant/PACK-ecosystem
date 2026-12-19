---
created: 2026-03-24
id: ECO.M.004
last_updated: 2026-07-23
related:
- ECO.M.001
- ECO.M.003
- ECO.SOTA.002
s2r_families:
- F1
status: active
title: Go-to-Market Strategy (GTM)
type: method
updated: 2026-10-05
valid_from: 2026-10-05
---

# ECO.M.004: Go-to-Market Strategy (GTM)

> **Purpose:** A Method for bringing an ecosystem or product to market, from positioning to acquiring the first paying users.

---

## 1. Definition

A GTM strategy is a plan for reaching a product's target audience. It defines who you sell to, which channels you use, what message you deliver, and which model you follow.

**Distinction:** GTM ≠ marketing plan. GTM defines the strategic choices: who, why, and how. A marketing plan lists the tactics.

---

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| PLG (self-serve, low ARPU) ↔ Proof-Led Growth and Selling (outcomes data for B2B, high ACV) | §2 Three GTM models: PLG is a baseline requirement for B2C, but it is not enough for B2B deals above $10K ACV. The self-serve loop competes for resources with collecting outcomes data and developing case studies. |
| Low-cost organic referrals (~$150 CAC) ↔ fast but expensive paid search (~$800 CAC) | §3 Acquisition channels: word of mouth grows more slowly but costs less. Paid search reaches customers faster but costs more. |
| Differentiation through a new category ↔ clarity through an existing or adjacent category | §4 Positioning: do not create a new category without a clear payoff. A new category can set the product apart, but an existing category costs less and is easier for customers to understand. |

---

## 2. Three GTM models for EdTech (2025–2026)

| Model | How it works | When it works | Example |
|-------|--------------|---------------|---------|
| **Product-Led Growth (PLG)** | Free product → self-serve adoption → conversion to paid | B2C, mass market, low ARPU | Duolingo, Notion |
| **Community-Led Growth (CLG)** | Community → trust → adoption → upsell | B2C and B2B, products built around expertise | IWE, Replit, Figma |
| **Proof-Led Growth** | Outcomes data → case studies → enterprise deals | B2B, K–12 districts, universities | MagicSchool, Canvas |

**SOTA 2026:** PLG is a baseline requirement, and a free trial is a must. But PLG alone is not enough for B2B deals above $10K ACV. Proof-led growth is gaining ground: “districts buy outcomes, not software.”

**Clarification: Proof-Led Selling (PLS)** extends Proof-Led Growth. In PLG, the product convinces users *as they use it*. In PLS, outcomes data convinces buyers *before they use the product*. Examples include case studies, efficacy reports, and ROI calculators. PLS applies to B2B deals above $10K ACV.

---

## 3. Acquisition channels: cost and effectiveness

| Channel | CAC (B2B SaaS) | CAC (EdTech B2C) | Characteristics |
|---------|----------------|-----------------|-----------------|
| **Referral / Word of mouth** | ~$150 | ~$30–50 | The most effective channel. It requires a product that customers want to recommend. |
| **Organic / SEO + Content** | $480–940 (long term: $290) | $50–150 | Results compound over time. |
| **Paid Search** | ~$800 | $100–300 | Fast but expensive. |
| **Community events** | $200–500 | $30–100 | High conversion, limited scale. |
| **Partnerships (B2B)** | $300–600 | — | Reach customers through integrators and LMS platforms. |

**EdTech benchmarks:**
- LTV:CAC ratio: at least 3:1 for sustainable growth. Below 2:1 signals a Problem.
- CAC payback: 3.8 months for top EdTech performers, 12 months is acceptable, and more than 18 months is a warning sign.
- Churn (B2B SaaS EdTech): up to 9.6%, above the SaaS average. Make retention a Priority.

---

## 4. Positioning

### Obviously Awesome (5 Steps)

1. **Competitive alternatives** — What do customers do now instead of using our product?
2. **Unique attributes** — What can our product do that the alternatives cannot?
3. **Value** — What value do these attributes create?
4. **Target customers** — Who benefits most from that value?
5. **Market category** — In which category do we compete?

**Rule:** Do not create a new category without a clear payoff. Positioning in an existing or adjacent category costs less and is easier for customers to understand.

### IWE positioning formula (example)

> IWE is the intellectual work environment of a person or team within the Intelligence Development Ecosystem. It helps people organize their work with AI and supports the development of both the people and the Environment itself.

The Community of Engineer-Managers is one organization in the ecosystem, alongside Aisystant Corp, the Community, the IT Platform, and other participants. No single organization or technical System represents the entire ecosystem. The [domain boundaries](../01-domain-contract/01A-bounded-context.md) describe three Systems at the individual level and six levels of outcomes.

**Hypothesis about the ecosystem's competitive advantage:** The ecosystem uses a shared methodology to connect the development of people, their AI Environments, and the Iron Human Systems they form together. It turns that methodology into lasting ways of living and working for individuals, teams, and communities, contributing to the wider culture. Identifying the main Constraint is one Method for this work. This hypothesis records the agreed intent. Any actual advantage or effects require separate evidence.

---

## 5. Procurement timing (B2B EdTech)

| Segment | Budget cycle | Key windows |
|---------|--------------|-------------|
| K–12 districts (US) | Fiscal year: July–June | Outbound: October–March. Budgets: March–April. |
| Higher Ed (US) | Academic year: September–May | Decisions for the following year: February–May. |
| Corporate L&D | Calendar year | Q4 planning → Q1 procurement |

**Failure mode:** If you start outbound outreach to K–12 districts after March, you wait a full fiscal year.

---

## 6. Failure modes (GTM)

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.GTM.001 | Feature-led messaging instead of outcome-led messaging | “AI-powered platform” is noise. “We cut time to competency by 40%” is a signal. |
| FM.GTM.002 | Relying on a single channel and putting everything into paid acquisition | CAC rises, and growth does not compound. |
| FM.GTM.003 | No defined ideal customer profile (ICP) | Unfocused messaging and low conversion. |
| FM.GTM.004 | PLG without a retention loop | Free users do not convert to paid plans. |
| FM.GTM.005 | Community without a value loop | The Community dies if members do not get value regularly. |

---

## Bias-Annotation

_(Optional) Where a Practitioner's attention tends to drift. Failure modes describe what goes wrong. This section describes where attention goes instead._

| Bias | Direction of distortion |
|------|--------------------------|
| Feature-led messaging is quick to write, while outcome-led messaging requires data | At the deadline, you can pull a phrase such as “AI-powered platform” straight from the Roadmap. A claim such as “we cut time to competency by 40%” (§6, FM.GTM.001) requires customer case studies and figures that may not be ready. Under deadline pressure, you reach for what is already available. |
| Overvaluing paid search and undervaluing Community and referral channels | When choosing channels (§3), quick, visible results and easy-to-report metrics draw attention to paid search. Referrals and Community events get less attention, even though §3 shows that they have lower CAC. |
| Focusing on current product metrics instead of the customer's calendar | In procurement planning (§5), internal product metrics draw attention away from the customer's fiscal year. As a result, outbound outreach starts too late. |

---

> Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

