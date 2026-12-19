---
created: 2026-03-24
id: ECO.M.008
last_updated: 2026-07-23
related:
- ECO.M.007
- ECO.M.009
s2r_families:
- F8
source: TheCodev Build vs Buy Framework, Engenia Tech 2026, Pragmatic Institute, AppInventiv
  2026, Sedulo Group F1 Framework, DevPro Journal ISV 2026
status: active
title: Build vs Buy vs Partner Decision Framework
type: method
---

# ECO.M.008: Build vs Buy vs Partner Decision Framework

> **Purpose:** Decide whether to build a new capability in-house, buy an existing solution, or work with a partner.

---

## 1. Definition

Build vs Buy vs Partner is a strategic framework for evaluating three ways to add a capability to an ecosystem. It extends the traditional Build vs Buy decision with a third option: Partner. This option is especially relevant in the SaaS and API economy.

**2026 principle:** “Do fewer things in-house but do them exceptionally well. Be the best in the world at 3-5 core capabilities and buy or partner for everything else.”

---

## Forces

_Optional. The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Speed of acquiring a capability ↔ long-term cost of ownership | Buying or partnering is faster (§2, Time-to-market), but subscription fees and vendor lock-in can raise long-term costs. Building costs more upfront but can cost less to own over time (§2). |
| Control and differentiation ↔ doing fewer things exceptionally well | The desire for full control (§3, Decision Matrix) competes with the 2026 principle of focusing on 3–5 core capabilities (§1). Building outside the core leads to FM.BBP.001. |
| Visible license price ↔ hidden integration costs | Buying can look inexpensive based on the subscription price alone. The Hidden Iceberg Framework (§6) highlights integration, migration, training, and compliance costs that are easy to miss when choosing a solution. |

---

## 2. Three options

| | Build | Buy | Partner |
|---|---|---|---|
| **What** | In-house development | Acquire an existing solution (SaaS, license, or M&A) | Integrate through an API or a partnership |
| **Control** | Full | Depends on the vendor | Shared |
| **Time-to-market** | Slow (weeks to months) | Fast (days to weeks) | Moderate (depends on API quality) |
| **Cost (short-term)** | High (development team time) | Medium (subscription) | Low (integration effort) |
| **Cost (long-term)** | Low (ownership) | Rising (vendor lock-in) | Medium (dependence on the partner) |
| **When** | The capability is a core differentiator | The capability is proven and speed matters | Access to a market or technology matters |

---

## 3. Decision Matrix (5 criteria)

Score each option on a scale of 1–5:

| Criterion | Build | Buy | Partner |
|-----------|-------|-----|---------|
| **Control** (ownership, customization) | ? | ? | ? |
| **Cost** (three-year total cost of ownership) | ? | ? | ? |
| **Speed** (time-to-value) | ? | ? | ? |
| **Scalability** (ability to scale) | ? | ? | ? |
| **Risk** (lower risk earns a higher score) | ? | ? | ? |

**Rule:** Choose the option that delivers **sustainable value**, not simply the fastest one.

### Weighting by stage

| Stage | Priority criteria |
|-------|-------------------|
| Pre-seed / Seed | Speed, Cost |
| Series A | Scalability, Control |
| Growth | Control, Risk |

---

## 4. Selection rules

### Build when:

- The capability is a **core differentiator**: it sets you apart from competitors.
- No suitable solution exists on the market.
- You need full control over data and UX.
- The team has the required Competency.

### Buy when:

- The capability is a **commodity** (authentication, payments, or email).
- Time-to-market is critical.
- The market offers proven solutions.
- Building costs more than buying over three years.

### Partner when:

- You need access to a market or technology you cannot reach on your own.
- Both partners benefit from improving the capability together.
- An API or other integration is sufficient, and you do not need full ownership.
- The strategic relationship matters more than the immediate solution.

---

## 5. Application to IWE

| Capability | Decision | Rationale |
|------------|----------|-----------|
| **Methodology** | Build | Core differentiator with no equivalent |
| **LMS (Aisystant)** | Build | Core differentiator with specific UX requirements |
| **Identity (Ory)** | Buy (open-source) | Commodity with a proven solution |
| **AI/LLM** | Partner (Anthropic, OpenAI) | API integration is sufficient; no need to own a model |
| **Payments** | Buy (Stripe/Tinkoff) | Commodity subject to regulatory Requirements |
| **Community** | Build + Partner | Discourse (Buy) + in-house moderation (Build) |
| **Analytics** | Buy (Grafana) + Build (Digital Twin) | Digital Twin is a differentiator; Grafana is a commodity |
| **CI/CD** | Buy (Railway, GitHub Actions) | Commodity; buying keeps the team focused on the product |

---

## 6. Hidden Iceberg Framework (DevPro 2026)

> “The visible 10% is the license cost. The hidden 90% is integration, training, migration, and support.”

When you evaluate Buy, account for:
- **Integration cost:** Time to connect the solution to the existing stack
- **Migration cost:** Cost of switching vendors
- **Training cost:** Cost of training the team
- **Compliance cost:** Cost of meeting Requirements such as GDPR and data residency
- **Opportunity cost:** What the team could do instead of integrating the solution

---

## 7. Periodic review

A Build, Buy, or Partner decision is not final. Revisit it when:
- The company moves to a new stage (Seed → Series A).
- A new solution enters the market.
- Core capabilities change.
- Vendor risk changes (product discontinuation, pricing change, or acquisition).

**Antipattern:** “We already built it, so we keep maintaining it” (sunk cost). If a commodity solution is now better than yours, migrate.

---

## Bias-Annotation

_Optional. Where the practitioner's attention tends to drift. This section does not duplicate `## 8. Failure modes`: that section describes what goes wrong; this one describes what draws attention away from the decision._

| Bias | Direction of distortion |
|------|--------------------------|
| Visible prices outweigh hidden costs | Attention goes to the license or subscription price (§2). The team underestimates Hidden Iceberg costs (§6): integration, migration, training, and compliance. It counts what appears on the invoice and overlooks what consumes the budget later. |
| Control gets too much weight when considering Build | “We do not want to depend on a vendor” sounds persuasive. It tilts the Decision Matrix (§3) toward Build even when the weighted scores for Cost, Speed, Scalability, and Risk favor Buy or Partner. |
| Revisiting a decision costs more politically than technically | Moving away from Build or Partner means telling Stakeholders that the team committed budget and staff time to a solution it now plans to replace. The team ignores review triggers (§7) not because the decision seems permanent, but because raising the issue feels more costly than staying quiet. |

---

## 8. Failure modes

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.BBP.001 | Build everything (not-invented-here syndrome) | Work takes longer, costs more, and distracts from core capabilities |
| FM.BBP.002 | Buy a core differentiator | Loss of competitive advantage and vendor lock-in for a core capability |
| FM.BBP.003 | Ignore Hidden Iceberg costs | Costs reach 3–5 times the expected budget |
| FM.BBP.004 | Partner without an exit strategy | Dependence on the partner with no way to migrate |
| FM.BBP.005 | Never revisit decisions | Legacy tools slow the team down |

