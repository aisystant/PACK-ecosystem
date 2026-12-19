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

A GTM strategy defines how a product reaches its target audience: who buys it, which channels reach them, what message they hear, and which model the product uses.

**Distinction:** GTM ≠ Marketing plan. GTM defines strategic choices: who, why, and how. A marketing plan lists tactical activities.

---

## Forces

_(Optional)_ The competing pressures this Method balances.

| Force | Tension |
|-------|---------|
| PLG (self-serve, low ARPU) ↔ Proof-Led Growth/Selling (outcomes data for B2B, high ACV) | §2 Three GTM models: PLG is a baseline requirement for B2C but is not enough for B2B deals above $10K ACV. The self-serve loop competes for resources with collecting outcomes data and developing case studies. |
| Low-cost organic acquisition (referrals at ~$150 CAC) ↔ fast but expensive paid search (~$800 CAC) | §3 Acquisition channels: word of mouth grows slowly but costs less. Paid search reaches people faster but costs more. |
| Differentiation through a new category ↔ clarity through an existing or adjacent category | §4 Positioning: “Do not create a new category unless the payoff is clear.” A new category can help a product stand out, but an existing one costs less to use and is easier for customers to understand. |

---

## 2. Three GTM models for EdTech (2025–2026)

| Model | How it works | When it works | Example |
|-------|--------------|---------------|---------|
| **Product-Led Growth (PLG)** | Free product → self-serve use → conversion to a paid plan | B2C, mass market, low ARPU | Duolingo, Notion |
| **Community-Led Growth (CLG)** | Community → trust → adoption → upsell | B2C and B2B, products for specialists | IWE, Replit, Figma |
| **Proof-Led Growth** | Outcomes data → case studies → enterprise deals | B2B, K-12 districts, universities | MagicSchool, Canvas |

**SoTA 2026:** PLG is a baseline requirement: offer a free trial. PLG alone is not enough for B2B deals above $10K ACV. Proof-led approaches are gaining traction: “Districts buy outcomes, not software.”

**Clarification: Proof-Led Selling (PLS)** extends Proof-Led Growth. In PLG, the product persuades users *as they use it*. In PLS, outcomes data persuades buyers *before they use the product*. Evidence includes case studies, efficacy reports, and ROI calculators. PLS applies to B2B deals above $10K ACV.

---

## 3. Acquisition channels: cost and effectiveness

| Channel | CAC (B2B SaaS) | CAC (EdTech B2C) | Notes |
|---------|----------------|-----------------|-------|
| **Referral / Word-of-mouth** | ~$150 | ~$30–50 | Most cost-effective. Requires an excellent product. |
| **Organic / SEO + Content** | $480–940 (long term: $290) | $50–150 | Benefits compound over time. |
| **Paid Search** | ~$800 | $100–300 | Fast but expensive. |
| **Community events** | $200–500 | $30–100 | High conversion but limited reach. |
| **Partnerships (B2B)** | $300–600 | — | Works through integrators and LMS platforms. |

**EdTech benchmarks:**
- LTV:CAC ratio: at least 3:1 for sustainable growth. Below 2:1 signals a Problem.
- CAC payback: 3.8 months for top EdTech companies, 12 months is acceptable, and more than 18 months is a red flag.
- Churn (B2B EdTech SaaS): up to 9.6%, above the SaaS average. Make retention a Priority.

---

## 4. Positioning

### April Dunford — Obviously Awesome (5 Steps)

1. **Competitive alternatives** — What do customers do today instead of using our product?
2. **Unique attributes** — What can we do that the alternatives cannot?
3. **Value** — What value do these attributes create?
4. **Target customers** — Who values these benefits most?
5. **Market category** — In which category do we compete?

**Rule:** Do not create a new category unless the payoff is clear. Positioning in an existing or adjacent category costs less and is easier for customers to understand.

### IWE positioning statement (example)

> IWE is an intelligent work Environment for a person or a team within the intelligence development ecosystem. It helps people organize collaborative work with AI and supports the development of both the people and the Environment itself.

The Community of Engineer-Managers is one organization within the ecosystem, alongside Aisystant Corp, the community, the IT Platform, and other participants. No single organization or technical System is the ecosystem as a whole. The [Domain boundaries](../01-domain-contract/01A-bounded-context.md) describe the three Systems at the individual level and the six levels of outcomes.

**Hypothesis about the ecosystem’s competitive advantage:** A shared methodology connects the development of people, their AI Environments, and the “Iron Man” Systems they form. The ecosystem uses this methodology to establish lasting ways of living and working at the individual, team, and community levels and to contribute to the culture of society. Identifying the main Constraint is one Method for this work. This statement records the agreed intent. Separate evidence must show whether the ecosystem achieves the advantage and produces the intended effects.

---

## 5. Procurement timing (B2B EdTech)

| Segment | Budget cycle | Key windows |
|---------|--------------|-------------|
| K-12 districts (US) | Fiscal year: Jul–Jun | Outbound outreach: Oct–Mar. Budgets: Mar–Apr. |
| Higher Ed (US) | Academic year: Sep–May | Decisions for the following year: Feb–May. |
| Corporate L&D | Calendar year | Q4 planning → Q1 procurement |

**Failure mode:** If you start outbound outreach to K-12 districts after March, you wait an entire fiscal year.

---

## 6. Failure modes (GTM)

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.GTM.001 | Feature-led messaging instead of outcome-led messaging | “AI-powered platform” is noise. “We reduce time to competency by 40%” is a signal. |
| FM.GTM.002 | Relying on one channel and going all in on paid acquisition | CAC rises, with no compounding benefit. |
| FM.GTM.003 | No defined ideal customer profile (ICP) | Unfocused messaging and low conversion. |
| FM.GTM.004 | PLG without a retention loop | Free users do not convert. |
| FM.GTM.005 | Community without a value loop | The community dies if members receive no ongoing value. |

---

## Bias-Annotation

_(Optional)_ Where the Practitioner's attention tends to drift. The failure modes describe what goes wrong. This section describes what draws attention away.

| Bias | Direction of distortion |
|------|------------------------|
| Feature-led messaging takes minutes to write. Outcome-led messaging requires data. | At the deadline, you can pull a feature-led claim such as “AI-powered platform” straight from the Roadmap. An outcome-led claim such as “We reduce time to competency by 40%” (§6, FM.GTM.001) requires customer case studies and figures that may not be ready. Deadline pressure draws attention to what is already available. |
| Practitioners overvalue paid channels and undervalue community and referrals. | When choosing channels (§3), Practitioners give paid search more weight because it produces visible results quickly and its metrics are easy to report. They give referrals and community less weight, even though §3 shows that those channels have lower CAC. |
| Current product metrics take precedence over the customer's calendar. | In procurement timing (§5), attention shifts to internal product metrics and away from the customer's fiscal calendar. As a result, outbound outreach starts too late. |

---

> 2026-07-23 — Migration to the expanded card format (Forces + Bias-Annotation). Reference Template: `SPF/pack-template/03-methods/_method-card-template.md`.

