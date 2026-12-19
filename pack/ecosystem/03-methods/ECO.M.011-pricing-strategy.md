---
created: 2026-03-24
id: ECO.M.011
last_updated: 2026-07-23
related:
- ECO.M.010
- ECO.M.004
- ECO.SOTA.002
s2r_families:
- F2
status: active
title: Pricing Strategy (Freemium, Tiered, Usage-Based)
type: method
---

# ECO.M.011: Pricing Strategy (Freemium, Tiered, Usage-Based)

> **Purpose:** A method for choosing and designing a pricing model for an ecosystem product that combines EdTech and AI.

---

## 1. Definition

Pricing strategy defines who pays, what they pay for, how much they pay, and when. In an ecosystem, pricing affects not only revenue but also adoption, network effects, and ecosystem health.

**Distinction:** Pricing ≠ Monetization. Pricing is the specific model, such as freemium or $X/month. Monetization is the overall strategy for generating revenue, including pricing, upselling, cross-selling, data, and marketplace commissions.

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Generous free tier ↔ pressure to convert | A generous free tier speeds up adoption and strengthens the viral loop (§3), but reduces Free → Paid conversion (see metrics in §3). The goal is to avoid both FM.PR.001 and FM.PR.002. |
| One simple price ↔ segmentation by ICP | One price is easier to communicate, but the ideal customer profile (§5, step 1) and the differences between K-12, higher education, and individual customers (§6) call for different models. A single price leads to FM.PR.003. |
| Pricing flexibility (A/B testing and quarterly review, §5, step 6) ↔ stability for existing customers | Frequent reviews improve monetization, but changing prices without letting existing customers keep their terms leads to churn (FM.PR.004). |

---

## 2. Six Pricing Models (SaaS 2026)

| Model | How it works | When it works | EdTech fit |
|-------|--------------|---------------|------------|
| **Freemium** | Free tier plus paid features | B2C, mass adoption, viral loops | ⭐⭐⭐ (92% of teachers try products through the free tier) |
| **Tiered (3–4 tiers)** | Good/Better/Best packages | Different customer segments, a clear upgrade path | ⭐⭐⭐ (EdTech standard) |
| **Per-seat** | Price per seat × number of users | B2B, teams, organizations | ⭐⭐ (schools, universities) |
| **Usage-based** | Charge per API call or active user | Developers, integrators | ⭐⭐ (Agent SDK, API access) |
| **Outcome-based** | Charge for results such as job placement or skill gains | Enterprise, high-trust relationships | ⭐ (Outcomes are hard to measure in education. The model also creates cash flow gaps and a risk of adverse selection. In 2026, US school districts are testing outcome-based contracts.) |
| **Hybrid** | Combine subscription and usage-based pricing | Complex ecosystems | ⭐⭐⭐ (target model for IWE) |

---

## 3. Freemium in EdTech

### Three Ways to Separate Free and Paid Access

| Boundary | How it works | Example (IWE) |
|----------|--------------|---------------|
| **Feature-gated** | Offer core features for free and charge for premium features | Free courses → paid AI coaching |
| **Usage-gated** | Cap free usage | 5 Digital Twin questions per day for free → unlimited questions on a paid plan |
| **Time-gated** | Offer full access for N days | 14-day trial with full access |

### SOTA 2026: Freemium + AI Upsell

Offer AI features in mid-level and higher tiers to encourage upgrades:
- **Free:** Basic content, community access
- **Pro:** AI coaching, personalization, Digital Twin
- **Enterprise:** API access, analytics, custom integrations

### Freemium Metrics

| Metric | EdTech benchmark |
|--------|------------------|
| Free → Paid conversion | 2–5% (B2C), 10–15% (B2B) |
| Time to conversion | 30–90 days |
| Free user LTV (from referrals) | $5–15 |

---

## 4. Tiered Pricing: Structure

### The “3 Tiers + Enterprise” Rule

| Tier | Goal | Price anchor |
|------|------|--------------|
| **Free / Starter** | Acquisition, adoption | $0 |
| **Pro / Growth** | Main source of revenue | Mid-market price |
| **Team / Business** | Serve organizations | 2–3× the Pro price |
| **Enterprise** | Meet custom needs | On request |

### Value Metrics (What Customers Pay For)

| Value metric | Who pays | Example |
|--------------|----------|---------|
| Number of users | Organizations | Per-seat pricing |
| AI usage | Power users | Tokens or queries |
| Number of integrations | Developers | API calls |
| Content access | Individuals | Courses or modules |

---

## 5. How to Choose a Model

1. **Define the ICP** (Ideal Customer Profile) → Who is the primary payer?
2. **Choose a value metric** → What are customers willing to pay for?
3. **Benchmark competitors** → What do they charge for comparable products?
4. **Research willingness to pay** → Run a Van Westendorp or Gabor-Granger test.
5. **Design the tiers** → Create 3–4 packages with a clear upgrade path.
6. **Iterate** → Run A/B tests and review pricing quarterly.

---

## 6. Applying the Method to IWE

### Recommended Model: Hybrid (Freemium + Tiered + Usage-Based)

| Tier | Price | Included |
|------|-------|----------|
| **Free** | $0 | Introductory courses, read-only community access, limited Digital Twin usage |
| **Pro** | $X/month | All courses, AI coaching, full community access, unlimited Digital Twin usage |
| **Team** | $Y/seat/month | Pro plus team analytics and shared workspaces |
| **API** | Usage-based | Agent SDK access, Digital Twin API, webhooks |

### EdTech-Specific Factors

- **K-12:** Schools are sensitive to per-student pricing. Prefer a flat rate per school.
- **Higher Ed:** License by department, with per-seat pricing and volume discounts.
- **Individual:** A subscription with a 20–30% discount for annual billing is standard.
- **Transparency:** Educational institutions need predictable pricing to approve purchases.

---

## Bias-Annotation

_(Optional) Where practitioners' attention tends to drift. `## 7. Failure modes` describes what goes wrong. This section describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Benchmarking competitors instead of researching willingness to pay (WTP) | Practitioners focus on what competitors charge (§5, step 3) and skip the Van Westendorp or Gabor-Granger test (§5, step 4). Copying prices is easier than measuring willingness to pay, which leads to FM.PR.005. |
| Assuming a generous free tier can only help growth | Practitioners focus on how more free features drive adoption and underestimate the effect on Free → Paid conversion (§3). This leads to FM.PR.001. |
| Favoring one price over segmentation | Practitioners focus on the simplicity of one price for everyone and overlook the needs of each customer segment (K-12, higher education, and individuals; see §6). The result can alienate both B2B and B2C customers (FM.PR.003). |

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.PR.001 | Make the free tier too generous | Users have no reason to upgrade. Revenue is zero. |
| FM.PR.002 | Make the free tier too restrictive | No one tries the product, so adoption stalls. |
| FM.PR.003 | Charge one price for everyone | Lose B2B customers if the price is too low or B2C customers if it is too high. |
| FM.PR.004 | Change prices without letting existing customers keep their terms | Existing customers leave. |
| FM.PR.005 | Set prices without WTP research | Prices reflect guesswork, not market evidence. |
| FM.PR.006 | Hide limits | Customers lose trust and leave negative reviews. |

