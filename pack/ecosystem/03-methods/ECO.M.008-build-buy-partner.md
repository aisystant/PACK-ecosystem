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

> **Purpose:** Use this method to decide whether to build a new capability in-house, buy an existing solution, or work with a partner.

---

## 1. Definition

Build vs Buy vs Partner is a strategic framework for evaluating three ways to add a capability to the ecosystem. It adds a third option to the traditional Build vs Buy decision: Partner. This option is especially relevant in the SaaS and API economy.

**2026 principle:** “Do fewer things in-house but do them exceptionally well. Be the best in the world at 3-5 core capabilities and buy or partner for everything else.”

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Speed of acquiring a capability ↔ long-term cost of ownership | Buy and Partner are faster (see Time-to-market in §2). Buy costs rise over time because of subscriptions and vendor lock-in. Build costs more upfront but less over time because you own the solution (§2). |
| Control and differentiation ↔ the discipline of doing fewer things well | The desire to build everything in-house (see Control in the Decision Matrix in §3) conflicts with the 2026 principle of focusing on 3-5 core capabilities (§1). Building outside the core leads to FM.BBP.001. |
| Visible license price ↔ hidden integration cost | Buy looks cheap based on the subscription price, but the Hidden Iceberg Framework (§6) uncovers integration, migration, training, and compliance costs that are not obvious when you choose. |

---

## 2. Three paths

| | Build | Buy | Partner |
|---|---|---|---|
| **What** | In-house development | Acquisition of an existing solution (SaaS, license, M&A) | Integration through an API or partnership |
| **Control** | Full | Depends on the vendor | Shared |
| **Time-to-market** | Slow (weeks to months) | Fast (days to weeks) | Moderate (depends on API quality) |
| **Cost (short-term)** | High (development team time) | Moderate (subscription) | Low (integration effort) |
| **Cost (long-term)** | Low (ownership) | Rising (vendor lock-in) | Moderate (dependence on the partner) |
| **When** | Core differentiator | Proven capability when speed matters | Access to a market or technology |

---

## 3. Decision Matrix (5 criteria)

Score each option on a scale of 1 to 5:

| Criterion | Build | Buy | Partner |
|----------|-------|-----|---------|
| **Control** (ownership, customization) | ? | ? | ? |
| **Cost** (3-year TCO) | ? | ? | ? |
| **Speed** (time-to-value) | ? | ? | ? |
| **Scalability** (ability to scale) | ? | ? | ? |
| **Risk** (lower risk earns a higher score) | ? | ? | ? |

**Rule:** Choose the option that delivers **sustainable value**, not necessarily the fastest one.

### Weighting by stage

| Stage | Priority criteria |
|--------|----------------------|
| Pre-seed / Seed | Speed, Cost |
| Series A | Scalability, Control |
| Growth | Control, Risk |

---

## 4. Decision rules

### Build when:

- The capability is a **core differentiator**: it sets you apart from competitors.
- No suitable solution exists on the market.
- You need full control over data and UX.
- Your team has the necessary Competency.

### Buy when:

- The capability is a **commodity** (authentication, payments, email).
- Time-to-market is critical.
- The market offers proven solutions.
- Build costs more than Buy over three years.

### Partner when:

- You need access to a market or technology that you do not have.
- Working together strengthens the capability and benefits both parties.
- An API or other integration meets your needs without full ownership.
- The strategic relationship matters more than the tactical solution.

---

## 5. Application to IWE

| Capability | Decision | Rationale |
|-----------|---------|-------------|
| **Methodology** | Build | Core differentiator, no equivalent alternatives |
| **LMS (Aisystant)** | Build | Core differentiator, specific UX needs |
| **Identity (Ory)** | Buy (open source) | Commodity, proven solution |
| **AI/LLM** | Partner (Anthropic, OpenAI) | API integration, no need to own the model |
| **Payments** | Buy (Stripe/Tinkoff) | Commodity, regulatory requirements |
| **Community** | Build + Partner | Discourse (Buy) + in-house moderation (Build) |
| **Analytics** | Buy (Grafana) + Build (Digital Twin) | Digital Twin is a differentiator; Grafana is a commodity |
| **CI/CD** | Buy (Railway, GitHub Actions) | Commodity, lets the team focus on the product |

---

## 6. Hidden Iceberg Framework (DevPro 2026)

> “The visible 10% is the license cost. The hidden 90% is integration, training, migration, and support.”

When evaluating Buy, account for:
- **Integration cost:** Time to connect the solution to the existing stack
- **Migration cost:** Cost of switching vendors
- **Training cost:** Training the team
- **Compliance cost:** Meeting requirements such as GDPR and data residency rules
- **Opportunity cost:** What the team could do instead of working on the Integration

---

## 7. Periodic review

A Build, Buy, or Partner decision is not final. Revisit it when:
- The company moves to a new stage (seed → Series A).
- A new solution enters the market.
- Core capabilities change.
- A vendor risk arises (product retirement, pricing change, acquisition).

**Antipattern:** “We already built it, so we keep maintaining it” (sunk cost). If a commodity solution becomes better than yours, migrate.

---

## Bias-Annotation

_(Optional) Where a Practitioner's attention tends to drift. This does not duplicate `## 8. Failure modes`: that section covers what goes wrong; this one covers what draws attention away from it._

| Bias | Direction of distortion |
|------|--------------------------|
| The visible price outweighs hidden costs | People focus on the license or subscription price (table in §2) and underestimate Hidden Iceberg costs (§6: integration, migration, training, and compliance). They count what appears on the invoice, not what consumes the budget later. |
| Control gets too much weight when considering Build | “We do not want to depend on a vendor” sounds persuasive and tips the Decision Matrix (§3) toward Build, even when the weighted scores for Cost, Speed, Scalability, and Risk favor Buy or Partner. |
| Revisiting the decision is costlier politically than technically | Moving away from Build or Partner means acknowledging to Stakeholders that the team spent money and staff time on a solution it now plans to replace. People overlook the review triggers (§7) not because the decision seems permanent, but because raising the issue carries a greater social cost than staying silent. |

---

## 8. Failure modes

| ID | Mistake | Consequence |
|----|--------|-------------|
| FM.BBP.001 | Build everything (not-invented-here syndrome) | Slow, expensive, and distracting from core capabilities |
| FM.BBP.002 | Buy a core differentiator | Loss of competitive advantage and vendor lock-in for a core capability |
| FM.BBP.003 | Ignore Hidden Iceberg costs | Spending reaches 3 to 5 times the expected budget |
| FM.BBP.004 | Partner without an exit strategy | Dependence on the partner with no way to migrate |
| FM.BBP.005 | Skip periodic review | Legacy tools slow the team down |

---

> Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

