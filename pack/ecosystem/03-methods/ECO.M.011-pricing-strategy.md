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

> **Purpose:** A Method for choosing and designing a pricing model for an ecosystem product that combines EdTech and AI.

---

## 1. Definition

A pricing strategy determines who pays, what they pay for, how much they pay, and when. In an ecosystem, pricing affects not only revenue but also adoption, network effects, and ecosystem health.

**Distinction:** Pricing ≠ Monetization. Pricing is the specific model (for example, freemium or $X/month). Monetization is the broader strategy for generating revenue. It includes pricing, upselling, cross-selling, data, and marketplace commissions.

---

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Free-tier generosity ↔ pressure to convert users | A generous free tier speeds up adoption and strengthens the viral loop (§3), but it weakens free-to-paid conversion (see metrics in §3). Balance the risks in FM.PR.001 and FM.PR.002. |
| One simple price ↔ segmentation by ICP | One price is easier to communicate, but the ICP analysis (§5, Step 1) and the K-12, Higher Ed, and Individual segments (§6) call for different models. One price leads to FM.PR.003. |
| Pricing flexibility (A/B testing and quarterly Review, §5, Step 6) ↔ stability for existing customers | Frequent pricing changes improve monetization, but customers churn if they cannot keep their existing terms (FM.PR.004). |

---

## 2. Six Pricing Models (SaaS 2026)

| Model | How it works | When it works | EdTech fit |
|-------|--------------|---------------|------------|
| **Freemium** | Free tier + paid Features | B2C, mass adoption, viral loops | ⭐⭐⭐ (92% of teachers try products through a free tier) |
| **Tiered (3–4 tiers)** | Good/Better/Best packages | Different segments and a clear upgrade path | ⭐⭐⭐ (EdTech standard) |
| **Per-seat** | Price per seat × number of users | B2B, teams, organizations | ⭐⭐ (schools, universities) |
| **Usage-based** | Pay per API call or active user | Developers, integrators | ⭐⭐ (Agent SDK, API access) |
| **Outcome-based** | Pay for results (job placement, Skill gains) | Enterprise customers in high-trust relationships | ⭐ (outcomes are hard to measure in education; cash flow gaps and adverse selection are risks. In 2026, US school districts are testing outcome-based contracts.) |
| **Hybrid** | Combines models (subscription + usage) | Complex ecosystems | ⭐⭐⭐ (target model for IWE) |

---

## 3. How Freemium Works in EdTech

### Three Ways to Separate Free and Paid Access

| Boundary | How it works | Example (IWE) |
|----------|--------------|---------------|
| **Feature-gated** | Core Features are free. Premium Features cost extra. | Free courses → paid AI coaching |
| **Usage-gated** | The free tier limits usage. | 5 questions per day for the Digital Twin on the free tier → unlimited questions on the paid tier |
| **Time-gated** | Users get full access for N days. | 14-day trial with all Features |

### SOTA 2026: Freemium + AI Upsell

Put AI Features in the middle and upper tiers to encourage upgrades:
- **Free:** Basic content, community access
- **Pro:** AI coaching, personalization, Digital Twin
- **Enterprise:** API access, analytics, custom Integrations

### Freemium Metrics

| Metric | EdTech benchmark |
|--------|------------------|
| Free-to-paid conversion | 2–5% (B2C), 10–15% (B2B) |
| Time to conversion | 30–90 days |
| Free user lifetime value (LTV) from referrals | $5–15 |

---

## 4. Tiered Pricing Structure

### The “3 Tiers + Enterprise” Rule

| Tier | Goal | Price anchor |
|------|------|--------------|
| **Free / Starter** | Acquisition and adoption | $0 |
| **Pro / Growth** | Main source of revenue | Mid-market anchor |
| **Team / Business** | Serve organizations | 2–3× the Pro price |
| **Enterprise** | Meet custom needs | On request |

### Value Metrics (What Customers Pay For)

| Value metric | Who pays | Example |
|--------------|----------|---------|
| Number of users | Organizations | Per-seat pricing |
| AI usage volume | Power users | Tokens or queries |
| Number of Integrations | Developers | API calls |
| Content access | Individuals | Courses or Modules |

---

## 5. How to Choose a Model

1. **Define the ICP** (Ideal Customer Profile) → Who is the main payer?
2. **Define the value metric** → What are they willing to pay for?
3. **Benchmark competitors** → What do competitors charge for comparable products?
4. **Research willingness to pay** → Use the Van Westendorp or Gabor-Granger test.
5. **Design the tiers** → Create 3–4 packages with a clear upgrade path.
6. **Iterate** → Run A/B tests and hold a quarterly Review.

---

## 6. Applying the Model to IWE

### Recommended Model: Hybrid (Freemium + Tiered + Usage-Based)

| Tier | Price | Includes |
|------|-------|----------|
| **Free** | $0 | Introductory courses, read-only community access, limited Digital Twin usage |
| **Pro** | $X/month | All courses, AI coaching, full community access, unlimited Digital Twin usage |
| **Team** | $Y/seat/month | Pro + team analytics, shared workspaces |
| **API** | Usage-based | Agent SDK access, Digital Twin API, webhooks |

### EdTech-Specific Factors

- **K-12:** Schools are sensitive to per-student pricing. Prefer a flat rate per school.
- **Higher Ed:** License by department, with per-seat pricing and volume discounts.
- **Individual:** A subscription with a 20–30% annual discount is standard.
- **Transparency:** Educational institutions need predictable pricing to approve purchases.

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. This section differs from `## 7. Failure modes`: that section describes what goes wrong, while this one describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Competitor benchmarking replaces willingness-to-pay research | The Practitioner focuses on what competitors charge (§5, Step 3) and skips Van Westendorp or Gabor-Granger testing (§5, Step 4). Copying is easier than measuring, which leads to FM.PR.005. |
| A generous free tier seems like a safe way to grow | More free Features seem to help adoption with no downside. The Practitioner underestimates the effect on free-to-paid conversion (§3), leading to FM.PR.001. |
| One price replaces segmentation | The Practitioner focuses on the simplicity of one price for everyone and overlooks segmentation by ICP (K-12 / Higher Ed / Individual, §6). The result serves neither B2B nor B2C well (FM.PR.003). |

---

## 7. Failure modes

| ID | Error | Consequence |
|----|-------|-------------|
| FM.PR.001 | Free tier is too generous | Users have no reason to upgrade, so revenue is zero. |
| FM.PR.002 | Free tier is too restrictive | No one tries the product, so adoption stalls. |
| FM.PR.003 | One price for everyone | The price is too low for B2B or too high for B2C, so the product loses one of those markets. |
| FM.PR.004 | Change prices without letting existing customers keep their terms | Existing customers churn. |
| FM.PR.005 | Set prices without willingness-to-pay research | Guesswork, not market evidence, determines the price. |
| FM.PR.006 | Hide limits | Customers lose trust and leave negative reviews. |

---

> 2026-07-23 — Migration to the expanded Method card format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

