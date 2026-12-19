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
source: Bob Moore 'Ecosystem-Led Growth' (Wiley 2024), Crossbeam ELG, ELG Alliance
  manifesto, GoToMarket Alliance, IDC Partner Economy 2026
status: active
title: Ecosystem-Led Growth (ELG)
type: method
---

# ECO.M.017: Ecosystem-Led Growth (ELG)

> **Purpose:** A growth Method in which partner organizations, rather than individual users, serve as the main channel for acquisition, conversion, and retention.

---

## 1. Definition

ELG is a strategy that makes the partner ecosystem the primary growth engine. It uses technology integrations, resellers, and co-marketing. Teams use data and relationships from the partner network to accelerate each stage of the funnel.

**Author:** Bob Moore (co-founder of Crossbeam). Book: *Ecosystem-Led Growth: A Blueprint for Sales and Marketing Success Using the Power of Partnerships* (Wiley, 2024, ISBN 9781394226832).

**Manifesto:** [ELG Alliance](https://elgalliance.com/)

---

## Forces

_(Optional) The competing pressures the Method balances._

| Force | Tension |
|-------|---------|
| Integration depth ↔ partnership launch speed | §5 Flywheel: Deeper Integration (co-build) improves retention and raises switching costs, but it takes longer to build. Starting with co-sell and skipping co-build leads to FM.ELG.004. |
| Number of partners ↔ depth of each partnership | §3 Ecosystem Playbooks require ongoing work with each partner. Chasing more partner logos leaves fewer resources to develop each relationship (FM.ELG.003, “spreading too thin”). |
| ELG timing (§6: IWE uses PLG + CLG for now; ELG is premature) ↔ pressure to start partnerships to build the pipeline | Growing interest in partner channels (see §4 for metrics) creates pressure to launch ELG before IWE has something valuable to offer partners (FM.ELG.001). |

## 2. ELG vs PLG vs CLG vs SLG

| | PLG | CLG | ELG | SLG |
|---|---|---|---|---|
| **Growth engine** | Product (self-serve) | User Community | Partner organizations | Sales team |
| **Acquisition** | Free trial / freemium | Word-of-mouth, peer content | Partner referrals, co-marketing | Outbound, demos |
| **Conversion** | In-product upgrade | Trust from community | Warm intros, shared data | Sales cycle |
| **Retention** | Product value | Social accountability | Integration depth (switching cost) | CSM relationship |
| **Metrics** | Activation rate, PQL | Community engagement, NPS | Partner-sourced pipeline, overlap % | SQL, ACV |
| **When it works** | B2C, low ACV | Expert products, B2C/B2B | Multi-product ecosystems, B2B | Enterprise, high ACV |

**Key Distinction:** CLG drives growth through a Community of *people*. ELG drives growth through partnerships between *organizations*. They use different mechanisms, track different metrics, and require different investments.

---

## 3. Three pillars of ELG

### 3.1 Ecosystem Data

Partners share data about overlapping accounts, shared opportunities, and customer signals.

**Tools:** Crossbeam and Reveal provide secure ways for partners to share data about customer account overlap.

### 3.2 Ecosystem Playbooks

Partners put the relationship into practice through co-sell (selling together), co-market (marketing together), and co-build (building integrations together).

| Playbook | Mechanism | Example |
|----------|---------|---------|
| **Co-sell** | A partner recommends your product to its customers | An LMS vendor recommends AI coaching |
| **Co-market** | Joint content, webinars, and case studies | Webinar: “LMS + AI: How to improve retention” |
| **Co-build** | Joint Integration, API, or plugin | A Digital Twin widget inside an LMS |

### 3.3 Ecosystem Ops

A team or function manages the partner pipeline, including tracking, attribution, and activation.

---

## 4. ELG metrics

| Metric | Formula | Benchmark |
|---------|---------|-----------|
| Partner-sourced pipeline | Deals from partner referrals / Total pipeline | >30% (mature ELG) |
| Partner-influenced revenue | Revenue from deals with partner involvement / Total revenue | >50% (Salesforce: 70%) |
| Account overlap | Shared accounts / Total accounts | Depends on ecosystem |
| Integration adoption | Users with 5+ integrations / Total users | 7–10× retention (Salesforce data) |
| Partner activation rate | Active partners / Total partners | >40% |

**SOTA 2026:** IDC projects that partner models will account for 60% of global revenue by 2026.

---

## 5. ELG Flywheel

```
Integration → Adoption → Data overlap → Co-sell opportunity →
  → Revenue → Deeper integration → More adoption → ...
```

**Switching cost:** Deeper partner Integration raises switching costs and improves retention. Shopify: 32% of new merchants came through partner apps in 2025. Salesforce: 7–10× retention with 5+ installed apps.

---

## 6. Application to IWE

| Aspect | Current state | ELG potential |
|--------|---------|---------------|
| **Integration partners** | No formal partnerships | LMS providers, AI tool vendors, HR/L&D platforms |
| **Co-sell** | None | Mentor Coaches and graduates recommend the ecosystem to their clients |
| **Co-market** | Founder's personal brand | Joint webinars with LMS and AI partners |
| **Co-build** | Bot + LMS (internal Integration) | Agent SDK lets third parties build agents for the ecosystem |
| **Data overlap** | None | Shared learning outcomes with B2B clients |

### When to introduce ELG for IWE

- **Now (seed):** Focus on PLG + CLG. ELG is premature.
- **After PMF:** Establish the first 2–3 formal partnerships for co-marketing.
- **Series A:** Set up an ELG operations function and use the Agent SDK to support the ecosystem.

---

## Bias-Annotation

_(Optional) This section shows where practitioners tend to focus their attention. `## 7. Failure modes` describes what can go wrong._

| Bias | Direction of distortion |
|------|--------------------------|
| Practitioners overvalue the number of partnerships and undervalue the depth of data sharing | Practitioners count how many partners sign instead of checking whether they actually share data about overlapping accounts (§3.1 Ecosystem Data). |
| Practitioners overvalue co-sell and undervalue co-build | A partner referral is visible and rewarding right away. Engineering an Integration takes resources, and the benefits are not visible at first. That draws attention toward referrals (§3.2). |
| Practitioners overvalue starting new partnerships and undervalue activating existing ones | Practitioners focus on signing the next agreement instead of activating partners who have already signed and tracking the partner activation rate (§4, benchmark: >40%). |

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|--------|-------------|
| FM.ELG.001 | Start ELG before PLG/CLG | The product does not yet provide value that partners can offer. |
| FM.ELG.002 | Form partnerships without data sharing | Without visibility into partner activity, the team cannot attribute results or measure ROI. |
| FM.ELG.003 | Take on too many partners at once | The team spreads itself too thin to develop any partnership in depth. |
| FM.ELG.004 | Co-sell without co-build | Referrals without Integration yield low conversion. |
| FM.ELG.005 | Ignore partner activation | 80% of partners stay inactive, so the partner count becomes a vanity metric. |

