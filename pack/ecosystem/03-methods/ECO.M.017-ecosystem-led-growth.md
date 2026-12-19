---
created: 2026-03-24
id: ECO.M.017
last_updated: 2026-07-23
related:
- ECO.M.004
- ECO.M.007
- ECO.D.005
s2r_families:
- F1
- F5
status: active
title: Ecosystem-Led Growth (ELG)
type: method
---

# ECO.M.017: Ecosystem-Led Growth (ELG)

> **Purpose:** In this growth method, partner organizations, rather than individual users, serve as the main channel for acquisition, conversion, and retention.

---

## 1. Definition

ELG is a strategy that makes a partner ecosystem the primary growth engine through technology integrations, resellers, and co-marketing. Use data and relationships from the partner network to accelerate each stage of the funnel.

**Author:** A co-founder of Crossbeam. Book: *Ecosystem-Led Growth: A Blueprint for Sales and Marketing Success Using the Power of Partnerships* (Wiley, 2024, ISBN 9781394226832).

**Manifesto:** [ELG Alliance](https://elgalliance.com/)

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Integration depth ↔ speed of partnership launch | §5 Flywheel: Deeper integration (co-build) improves retention and raises switching costs, but takes time to build. Starting with co-sell and skipping co-build leads to FM.ELG.004. |
| Number of partners ↔ depth of each partnership | §3 Ecosystem Playbooks: Each partner needs operational attention. Chasing more partner logos leaves fewer resources to deepen each partnership (FM.ELG.003, "thin spread"). |
| ELG timing (§6: IWE focuses on PLG + CLG for now; ELG is premature) ↔ pressure to build a pipeline through partnerships | Growing interest in partner channels (see the metrics in §4) can tempt a team to launch ELG before its product offers partners something of value (FM.ELG.001). |

## 2. ELG vs PLG vs CLG vs SLG

| | PLG | CLG | ELG | SLG |
|---|---|---|---|---|
| **Growth engine** | Product (self-serve) | User community | Partner organizations | Sales team |
| **Acquisition** | Free trial / freemium | Word-of-mouth, peer content | Partner referrals, co-marketing | Outbound, demos |
| **Conversion** | In-product upgrade | Trust from community | Warm intros, shared data | Sales cycle |
| **Retention** | Product value | Social accountability | Integration depth (switching cost) | CSM relationship |
| **Metrics** | Activation rate, PQL | Community engagement, NPS | Partner-sourced pipeline, overlap % | SQL, ACV |
| **When it works** | B2C, low ACV | Expert products, B2C/B2B | Multi-product ecosystems, B2B | Enterprise, high ACV |

**Key distinction:** CLG grows through a community of *people*. ELG grows through partnerships between *organizations*. They use different mechanisms, track different metrics, and require different investments.

---

## 3. Three Pillars of ELG

### 3.1 Ecosystem Data

Partners share data on overlapping accounts, shared opportunities, and customer signals.

**Tools:** Crossbeam and Reveal let partners securely share data on which customer accounts they have in common.

### 3.2 Ecosystem Playbooks

Put the partnership into practice through co-sell (joint sales), co-market (joint marketing), and co-build (building integrations together).

| Playbook | Mechanism | Example |
|----------|---------|---------|
| **Co-sell** | A partner recommends you to its customers | An LMS vendor recommends AI coaching |
| **Co-market** | Joint content, webinars, and case studies | Webinar: "LMS + AI: How to Improve Retention" |
| **Co-build** | Joint integration, API, or plugin | A Digital Twin widget inside an LMS |

### 3.3 Ecosystem Ops

A team or function manages the partner pipeline, tracks deals, attributes revenue, and activates partners.

---

## 4. ELG Metrics

| Metric | Formula | Benchmark |
|---------|---------|-----------|
| Partner-sourced pipeline | Deals from partner referrals / Total pipeline | >30% (mature ELG) |
| Partner-influenced revenue | Revenue from deals involving a partner / Total revenue | >50% (Salesforce: 70%) |
| Account overlap | Shared accounts / Total accounts | Depends on ecosystem |
| Integration adoption | Users with 5+ integrations / Total users | 7–10× retention (Salesforce data) |
| Partner activation rate | Active partners / Total partners | >40% |

**SOTA 2026:** IDC forecast that partner models would account for 60% of global revenue by 2026.

---

## 5. ELG Flywheel

```
Integration → Adoption → Data overlap → Co-sell opportunity →
  → Revenue → Deeper integration → More adoption → ...
```

**Switching cost:** Deeper partner integrations improve retention. Shopify: 32% of new merchants come through partner apps (2025). Salesforce: 7–10× retention with 5+ installed apps.

---

## 6. Applying ELG to IWE

| Aspect | Current state | ELG potential |
|--------|---------|---------------|
| **Integration partners** | No formal partners | LMS providers, AI tool vendors, HR/L&D platforms |
| **Co-sell** | None | Mentor Coaches and graduates recommend the ecosystem to their customers |
| **Co-market** | Founder's personal brand | Joint webinars with LMS and AI partners |
| **Co-build** | Bot + LMS (internal integration) | The Agent SDK lets third-party agents join the ecosystem |
| **Data overlap** | None | Shared learning outcomes with B2B clients |

### When to Introduce ELG for IWE

- **Now (seed):** Focus on PLG + CLG. ELG is premature.
- **After PMF:** Set up the first 2–3 formal partnerships for co-marketing.
- **Series A:** Set up an ELG operations function and use the Agent SDK to support the ecosystem.

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. This section describes where attention goes. `## 7. Failure modes` describes what goes wrong._

| Bias | Direction of distortion |
|------|--------------------------|
| Overvaluing the number of partnerships and undervaluing the depth of data sharing | Attention shifts to an easy count, "How many partners have signed?", and away from §3.1 Ecosystem Data: whether partners actually share data on accounts they have in common. |
| Overvaluing co-sell and undervaluing co-build | §3.2: A partner recommendation is visible and rewarding right away. Engineering an integration takes resources and produces little visible progress at first, so attention shifts to co-sell. |
| Overvaluing new partnerships and undervaluing activation of existing partners | Attention shifts to signing a new agreement rather than activating partners that have already signed but remain inactive. See §4, "Partner activation rate" (benchmark: >40%). |

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|--------|-------------|
| FM.ELG.001 | Start ELG before PLG/CLG | The product has yet to prove its value, so there is nothing to offer partners |
| FM.ELG.002 | Form partnerships without data sharing | Without visibility, the team cannot attribute results or measure ROI |
| FM.ELG.003 | Take on too many partners at once | The team spreads itself too thin to deepen any partnership |
| FM.ELG.004 | Co-sell without co-build | Referrals without integration convert poorly |
| FM.ELG.005 | Ignore partner activation | If 80% of partners are inactive, the partner count is a vanity metric |

---

> Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

