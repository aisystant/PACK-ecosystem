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

> **Purpose:** A growth Method that uses partner organizations, rather than individual users, as the main channel for acquisition, conversion, and retention.

---

## 1. Definition

ELG is a strategy that makes the partner ecosystem the primary growth engine through technology integrations, resellers, and co-marketing. It uses data and relationships from the partner network to accelerate every stage of the funnel.

**Author:** Bob Moore (co-founder of Crossbeam). Book: *Ecosystem-Led Growth: A Blueprint for Sales and Marketing Success Using the Power of Partnerships* (Wiley, 2024, ISBN 9781394226832).

**Manifest:** [ELG Alliance](https://elgalliance.com/)

---

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Integration depth ↔ partnership launch speed | §5 Flywheel: Deeper integrations (co-build) increase retention and switching costs, but they take time to build. Starting with co-sell without co-build leads to FM.ELG.004. |
| Number of partners ↔ depth of each partnership | §3 Ecosystem Playbooks: Each partner needs ongoing operational attention. Chasing more partner logos leaves fewer resources for deeper partnerships (FM.ELG.003, "thin spread"). |
| ELG timing (§6: IWE uses PLG + CLG now; ELG is premature) ↔ pressure to launch partnerships to build pipeline | Growing interest in partner channels (§4 metrics) creates pressure to launch ELG before IWE has enough value of its own to offer partners (FM.ELG.001). |

## 2. ELG vs PLG vs CLG vs SLG

| | PLG | CLG | ELG | SLG |
|---|---|---|---|---|
| **Growth engine** | Product (self-serve) | User community | Partner organizations | Sales team |
| **Acquisition** | Free trial / freemium | Word-of-mouth, peer content | Partner referrals, co-marketing | Outbound, demos |
| **Conversion** | In-product upgrade | Trust from community | Warm intros, shared data | Sales cycle |
| **Retention** | Product value | Social accountability | Integration depth (switching cost) | CSM relationship |
| **Metrics** | Activation rate, PQL | Community engagement, NPS | Partner-sourced pipeline, overlap % | SQL, ACV |
| **When it works** | B2C, low ACV | Expert products, B2C/B2B | Multi-product ecosystems, B2B | Enterprise, high ACV |

**Key Distinction:** CLG grows through a community of *people*. ELG grows through partnerships between *organizations*. They use different mechanisms, track different metrics, and require different investments.

---

## 3. Three Pillars of ELG

### 3.1 Ecosystem Data

Partners share data on overlapping accounts, shared opportunities, and customer signals.

**Tools:** Crossbeam and Reveal are platforms for securely sharing data about customer-account overlap.

### 3.2 Ecosystem Playbooks

Partners put their agreements into practice through co-sell (joint selling), co-market (joint marketing), and co-build (joint Integration).

| Playbook | Mechanism | Example |
|----------|---------|---------|
| **Co-sell** | A partner recommends you to its customers | An LMS vendor recommends AI coaching |
| **Co-market** | Joint content, webinars, and case studies | Webinar: "LMS + AI: How to Improve Retention" |
| **Co-build** | Joint Integration, API, or plugin | A Digital Twin widget inside an LMS |

### 3.3 Ecosystem Ops

A team or function manages the partner pipeline, including tracking, attribution, and activation.

---

## 4. ELG Metrics

| Metric | Formula | Benchmark |
|---------|---------|-----------|
| Partner-sourced pipeline | Deals from partner referrals / Total pipeline | >30% (mature ELG) |
| Partner-influenced revenue | Revenue from deals involving a partner / Total revenue | >50% (Salesforce: 70%) |
| Account overlap | Shared accounts / Total accounts | Depends on ecosystem |
| Integration adoption | Users with 5+ integrations / Total users | 7–10× retention (Salesforce data) |
| Partner activation rate | Active partners / Total partners | >40% |

**SOTA 2026:** IDC projects that partner models account for 60% of global revenue by 2026.

---

## 5. ELG Flywheel

```
Integration → Adoption → Data overlap → Co-sell opportunity →
  → Revenue → Deeper integration → More adoption → ...
```

**Switching cost:** Deeper partner integrations increase retention. Shopify reports that 32% of new merchants come through partner apps (2025). Salesforce reports 7–10× retention with five or more installed apps.

---

## 6. Applying ELG to IWE

| Aspect | Current state | ELG potential |
|--------|---------|---------------|
| **Integration partners** | No formal partners | LMS providers, AI tool vendors, HR/L&D platforms |
| **Co-sell** | None | Mentor Coaches and graduates recommend the ecosystem to their clients |
| **Co-market** | Founder's personal brand | Joint webinars with LMS and AI partners |
| **Co-build** | Bot + LMS (internal Integration) | Agent SDK enables third-party agents to form an ecosystem |
| **Data overlap** | None | Shared learning outcomes with B2B customers |

### When to Start ELG for IWE

- **Now (seed stage):** Focus on PLG + CLG. ELG is premature.
- **After PMF:** Establish the first two or three formal partnerships for co-marketing.
- **Series A:** Set up an ELG operations function and use the Agent SDK to support the ecosystem.

---

## Bias-Annotation

_(Optional) Where practitioners' attention tends to drift. This section focuses on what draws attention away from the work. `## 7. Failure modes` describes what can go wrong._

| Bias | Direction of distortion |
|------|--------------------------|
| Practitioners overvalue the number of partnerships and undervalue the depth of data sharing | Attention shifts to an easy count of signed partners and away from the actual exchange of data about overlapping customer accounts (§3.1 Ecosystem Data). |
| Practitioners overvalue co-sell and undervalue co-build | §3.2: A partner recommendation is visible and rewarding right away. Engineering an Integration takes resources and shows little at first. Attention shifts toward the recommendation. |
| Practitioners overvalue launching new partnerships and undervalue activating existing ones | Attention shifts away from the inactive partners who already signed and the partner activation rate (§4, benchmark >40%). Signing the next agreement takes priority. |

---

## 7. Failure modes

| ID | Error | Consequence |
|----|--------|-------------|
| FM.ELG.001 | Start ELG before PLG/CLG | You have no value of your own to offer partners |
| FM.ELG.002 | Form partnerships without data sharing | No visibility → no attribution → no ROI |
| FM.ELG.003 | Take on too many partners at once | You spread resources too thin to build a deep partnership with anyone |
| FM.ELG.004 | Co-sell without co-build | Recommendations without Integration lead to low conversion |
| FM.ELG.005 | Ignore partner activation | With 80% of partners inactive, the partner count is a vanity metric |

---

> 2026-07-23 — This card moves to the expanded format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

