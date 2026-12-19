---
created: 2026-03-24
id: ECO.M.008
last_updated: 2026-07-23
related:
- ECO.M.007
- ECO.M.009
s2r_families:
- F8
status: active
title: Build vs Buy vs Partner Decision Framework
type: method
---

# ECO.M.008: Build vs Buy vs Partner Decision Framework

> **Purpose:** Use this Method to decide whether to build a new capability in-house, buy an existing solution, or partner with another organization.

---

## 1. Definition

Build vs Buy vs Partner is a strategic model for evaluating three ways to add a capability to the ecosystem. It adds Partner to the traditional Build vs Buy choice. This third option is especially relevant in the SaaS and API economy.

**2026 principle:** “Do fewer things in-house but do them exceptionally well. Be the best in the world at 3-5 core capabilities and buy or partner for everything else.”

---

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Speed of acquiring a capability ↔ long-term cost of ownership | Buy and Partner are faster (§2, Time-to-market), but subscriptions and vendor lock-in can drive up long-term costs. Build costs more upfront but less to own over time (§2). |
| Control and differentiation ↔ the discipline of doing fewer things well | The desire to build everything in-house (Control, §3 Decision Matrix) competes with the 2026 principle of focusing on 3–5 core capabilities (§1). Building outside the core leads to FM.BBP.001. |
| Visible license price ↔ hidden integration cost | A low subscription price can make Buy look inexpensive. The Hidden Iceberg Framework (§6) exposes integration, migration, training, and compliance costs that are easy to miss when choosing. |

---

## 2. Three options

| | Build | Buy | Partner |
|---|---|---|---|
| **What** | Develop in-house | Acquire an existing solution (SaaS, license, M&A) | Integrate through an API or partnership |
| **Control** | Full | Depends on the vendor | Shared |
| **Time-to-market** | Slow (weeks to months) | Fast (days to weeks) | Moderate (depends on API quality) |
| **Cost (short term)** | High (development team time) | Moderate (subscription) | Low (integration effort) |
| **Cost (long term)** | Low (ownership) | Rising (vendor lock-in) | Moderate (dependence on the partner) |
| **When** | The capability is a core differentiator | The capability is proven and speed matters | You need access to a market or technology |

---

## 3. Decision Matrix (5 criteria)

Score each option on a scale of 1–5:

| Criterion | Build | Buy | Partner |
|-----------|-------|-----|---------|
| **Control** (ownership, customization) | ? | ? | ? |
| **Cost** (three-year TCO) | ? | ? | ? |
| **Speed** (time-to-value) | ? | ? | ? |
| **Scalability** (ability to scale) | ? | ? | ? |
| **Risk** (reverse scoring: lower risk earns a higher score) | ? | ? | ? |

**Rule:** Choose the option that delivers **sustainable value**, not just the fastest one.

### Weighting by stage

| Stage | Priority criteria |
|-------|-------------------|
| Pre-seed / Seed | Speed, Cost |
| Series A | Scalability, Control |
| Growth | Control, Risk |

---

## 4. Decision rules

### Build when:

- The capability is a **core differentiator** that sets you apart from competitors.
- No suitable solution exists on the market.
- You need full control over data and UX.
- The team has the required Competency.

### Buy when:

- The capability is a **commodity** (authentication, payments, email).
- Time-to-market is critical.
- The market offers proven solutions.
- Building costs more than buying over three years.

### Partner when:

- You need access to a market or technology you do not have.
- Working together strengthens the capability and benefits both sides.
- An API or other integration is enough; you do not need full ownership.
- The strategic relationship matters more than the immediate solution.

---

## 5. Application to IWE

| Capability | Decision | Rationale |
|-----------|----------|-----------|
| **Methodology** | Build | Core differentiator, no equivalent alternatives |
| **LMS (Aisystant)** | Build | Core differentiator, specialized UX |
| **Identity (Ory)** | Buy (open-source) | Commodity, proven solution |
| **AI/LLM** | Partner (Anthropic, OpenAI) | API integration is enough; no need to own a model |
| **Payments** | Buy (Stripe/Tinkoff) | Commodity, regulatory requirements |
| **Community** | Build + Partner | Discourse (Buy) + in-house moderation (Build) |
| **Analytics** | Buy (Grafana) + Build (Digital Twin) | Digital Twin is a differentiator; Grafana covers a commodity capability |
| **CI/CD** | Buy (Railway, GitHub Actions) | Commodity; buying lets the team focus on the product |

---

## 6. Hidden Iceberg Framework (DevPro 2026)

> “The license is the visible 10%. Integration, training, migration, and support are the hidden 90%.”

When evaluating Buy, account for:
- **Integration cost:** Time to connect the solution to the existing stack
- **Migration cost:** Cost of switching vendors
- **Training cost:** Training the team
- **Compliance cost:** Meeting requirements such as GDPR and data residency
- **Opportunity cost:** What the team could do instead of integrating the solution

---

## 7. Periodic review

A Build, Buy, or Partner decision is not final. Revisit it when:
- The organization moves to a new stage (seed → Series A).
- A new solution enters the market.
- Core capabilities change.
- A vendor risk emerges, such as a product sunset, pricing change, or acquisition.

**Antipattern:** “We already built it, so we keep supporting it” (sunk cost). If a commodity solution becomes better than yours, migrate.

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. This does not duplicate `## 8. Failure modes`: that section covers what goes wrong; this one covers where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Visible prices outweigh hidden costs | Attention shifts to the license or subscription price (§2 table) and discounts the Hidden Iceberg costs (§6: integration, migration, training, compliance). The team counts what appears on the invoice, not what consumes the budget later. |
| Control gets too much weight in favor of Build | “We do not want to depend on a vendor” sounds convincing and tips the Decision Matrix (§3) toward Build, even when the weighted Cost, Speed, Scalability, and Risk scores favor Buy or Partner. |
| Revisiting the decision carries a higher political cost than technical cost | Reversing a Build or Partner decision means acknowledging to Stakeholders that the team spent budget and staff time on a solution it now wants to replace (§3). The team ignores review triggers (§7) not because the decision seems permanent, but because raising the issue carries a higher social cost than staying silent. |

---

## 8. Failure modes

| ID | Error | Consequence |
|----|-------|-------------|
| FM.BBP.001 | Build everything (not-invented-here syndrome) | Slows delivery, raises costs, and distracts from core capabilities |
| FM.BBP.002 | Buy a core differentiator | Loses competitive advantage and locks a core capability into a vendor |
| FM.BBP.003 | Ignore the Hidden Iceberg | Costs reach 3–5 times the expected budget |
| FM.BBP.004 | Partner without an exit strategy | Creates a dependency with no migration path |
| FM.BBP.005 | Skip decision reviews | Legacy tools slow the team down |

---

> 2026-07-23 — Switch to the expanded card format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

