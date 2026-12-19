---
created: 2026-03-21
id: ECO.M.001
related:
- DS-ecosystem-development/A3.1.Meaning/3.1.1. Investment-Attraction/
- ECO.D.001
- ECO.SOTA.001
s2r_families:
- F7
sota_status: enriched
status: active
title: Fundraising
type: method
updated: 2026-07-22
---

# ECO.M.001: Fundraising

> **Purpose:** Source of truth for knowledge about raising capital for the ecosystem.
> **Status:** Initial knowledge collection. This document grows with each iteration.

---

## 1. Definition

Fundraising is a method for raising external capital to scale the ecosystem. It covers preparing pitch materials, valuing the company, negotiating with investors, and structuring the deal.

**Distinction:** Fundraising ≠ Sales. Fundraising sells a stake in the future. Sales sell a product now.

---

## Forces

_Optional. The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Clarity ↔ Accuracy | “Clarity 100% > Accuracy 100%” (§7). A pitch that investors understand in 60 seconds necessarily leaves out details that matter later in due diligence. |
| Fundraising speed ↔ Quality of terms (dilution) | A SAFE can close in weeks and reduce transaction costs, but it usually offers less favorable terms than a slower priced round with full due diligence. |
| Optimistic narrative ↔ Credible forecast | Investors reward a confident account of traction (§9), but a bottom-up model (§8) requires you to acknowledge risks and test sensitivity. Overconfidence leads to FM.FR.011 (no sensitivity analysis). |

## 2. Key Terms (Ubiquitous Language)

| Term | Definition |
|------|------------|
| **Pitch deck** | An 8–12 slide presentation for investors |
| **Elevator pitch** | A spoken description that takes 30 seconds or less |
| **One-pager** | A one-page summary that helps investors decide whether to learn more |
| **Pre-money valuation** | The company's valuation before the investment |
| **Post-money valuation** | Pre-money valuation plus the amount invested |
| **Dilution** | The reduction in the founders' ownership percentage when the company raises capital |
| **Term sheet** | A document that sets out the terms before the parties draw up the final legal agreements |
| **SAFE** | Simple Agreement for Future Equity, a simplified financing instrument from YC |
| **Convertible note** | A loan that converts into equity |
| **Cap table** | A table that shows who owns what share of the company |
| **Runway** | The number of months the company's cash can cover |
| **Burn rate** | Monthly spending |
| **ARR** | Annual Recurring Revenue |
| **MRR** | Monthly Recurring Revenue |
| **LTV** | Lifetime Value: total revenue from one customer over the customer relationship |
| **CAC** | Customer Acquisition Cost: the cost of acquiring a customer |
| **Traction** | Evidence of demand, such as revenue, users, and growth |
| **PMF** | Product-Market Fit: evidence that the product meets market demand |
| **Series A/B/C** | Funding rounds as the company grows |

---

## 3. Funding Rounds and Stages

| Stage | Typical amount | Typical valuation | What it demonstrates |
|-------|----------------|-------------------|----------------------|
| **Pre-seed** | $100K–$1M | $2M–$10M | Idea + team + MVP |
| **Seed** | $1M–$10M | $5M–$50M | Traction + PMF signals |
| **Series A** | $10M–$30M | $30M–$100M | Proven PMF + repeatable growth |
| **Series B** | $30M–$100M | $100M+ | Scale + unit economics |

---

## 4. Pitch Deck Structure (SOTA)

**Sequoia framework (classic):**
1. Problem
2. Solution
3. Market (TAM/SAM/SOM)
4. Product
5. Traction
6. Team
7. Business model
8. Competition
9. Financials
10. Ask

**YC framework (minimal):**
1. What do you do? (One sentence)
2. How big is the market?
3. What progress have you made?
4. What makes your approach unique?

---

## 5. Fundraising Distinctions

> Sections 5.1–5.4 are part of this method, not separate pack entities, and have no codes of their own (SPF.SPEC.001). The maintainers removed the former labels D.FR.001–004 on 5 November 2026 because they did not follow the code format and had no files of their own.

### 5.1 Traction ≠ Vanity metrics
- **Traction:** Revenue, retention, NPS, paying customers, B2B contracts
- **Vanity:** Downloads, registrations, page views, social media followers

### 5.2 Valuation ≠ Revenue multiple
- At seed, valuation reflects potential × team × competitive moat, not just N × ARR.
- Frameworks: Berkus, Scorecard, and Risk Factor Summation.

### 5.3 Dilution is an exchange, not a loss
- Sell 20% for $10M at a $50M post-money valuation, and the founders own 80% of a company worth $50M.
- Rule of thumb: 15–25% dilution per round is normal. More than 30% is a red flag.

### 5.4 PMF signals (seed stage)
- Retention above 40% after 6 months
- Organic growth (word of mouth)
- Customers who pay without discounts
- Repeat purchases from B2B customers
- NPS above 50

---

## Bias-Annotation

_Optional. Where the practitioner's attention tends to drift._

| Bias | Direction of distortion |
|------|--------------------------|
| Vanity metrics in place of traction | Practitioners gravitate toward numbers that are easy to show, such as downloads and registrations, rather than meaningful numbers that take more work to obtain, such as revenue and retention. See §5.1. |
| Optimism through top-down projections | “$100B TAM × 1%” looks convincing to founders precisely because it ignores bottlenecks in the funnel. A bottom-up model (cohort × conversion × ARPU) exposes weaknesses that a top-down projection hides. |

## 6. Failure Modes

| Mistake | Consequence | How to avoid it |
|---------|-------------|-----------------|
| Inflated pre-money valuation | A later down round erodes trust. | Use benchmarks for your stage and sector. |
| No clear ask (amount and use of funds) | Investors do not know what they are funding. | Show a table: use → amount → outcome. |
| Traction gap (too little data) | “Come back when you are bigger.” | Show a trajectory, not a snapshot. |
| Weak team (no business lead) | “Who will sell?” | Show a plan to hire or bring in an advisor. |
| No slide on competitors | “These founders are naive.” | Show an honest matrix comparing your product with the alternatives. |
| Unsupported projections | “This is wishful thinking.” | Build a bottom-up model: segment × conversion × ARPU. |

---

## 7. YC First Minute Rule — Seed Pitch Construction

> Source: Michael Seibel, YC Managing Director.

**Problem:** 90% of founders follow a pitch template (Problem → Solution → Market → Team), but investors make up their minds in the first minute.

**Method:**

1. **Lead with Impressive** — put the company's strongest point on the first slide:
   - If you have traction, show a growth chart with a time frame.
   - If your team's track record stands out, show its credentials.
   - If you have a non-obvious insight, start with it.

2. **60-Second Clarity Test:**
   - Investors need to understand what you do within 60 seconds.
   - Use two sentences and one concrete example. Make the pitch impossible to misunderstand.
   - Jargon is a red flag: it signals insecurity.

3. **Traction Must Have a Time Frame:**
   - “Grew to 10K users” tells investors little.
   - “Grew from 0 to 10K users in 8 weeks” shows impressive growth.
   - Momentum = traction / time

4. **Design Principles:**
   - Legibility: Make each slide readable from 5 meters away.
   - Simplicity: Use one idea per slide.
   - Obviousness: Make charts readable without explanation.
   - **Clarity 100% > Accuracy 100%:** Prefer 80% accurate and 100% clear to the reverse.

**Failure modes:**
- FM.FR.005: Template-following — the template buries the strongest point.
- FM.FR.006: Complexity flex — jargon makes investors tune out.
- FM.FR.007: Traction without a time frame — “10K users” gives no context.

---

## 8. Bottom-Up SaaS Financial Projections

> Sources: Finro Financial, GoLimelight SaaS Forecasting Guide (2026).

**Problem:** Top-down projections ($100B TAM × 1%) do not persuade seed investors in 2026. They want to see unit economics.

**Formula:**
```
Revenue (month M) = Σ(Cohorts) × Conversion Rate × ARPU × Retention Curve
```

**Components:**

1. **Cohort:** A group of users you acquire in the same month. At seed, model 12–24 cohorts.
2. **Conversion Rates:** Signup → Activation (40–60%) → Trial (20–40%) → Paid (10–25% in EdTech in 2026).
3. **ARPU:** $10–$50/month (B2C), $100–$500/month (B2B SMB). Model expansion with annual upsells of 10–20%.
4. **Retention Curve:** M1: 100%, M3: 60–70%, M12: 40–50%, M24: 30–40%.

**2026 Benchmarks (Seed Stage, <$1M ARR):**
- LTV: $500–$2,000 (EdTech B2C)
- CAC payback: <12 months (excellent), <18 months (acceptable)
- Burn multiple: <1.5x (excellent), <2x (good), >3x (red flag)
- MoM growth: 15–25% (seed), 10–20% (Series A)

**Failure modes:**
- FM.FR.008: Top-down only — “$100B market × 1%” leads to immediate rejection.
- FM.FR.009: Single-line forecast — “We will grow 10x per year” without a cohort breakdown.
- FM.FR.010: Vanity metrics — “10M users” without revenue per user.
- FM.FR.011: No sensitivity analysis — the forecast shows only the best case.

---

## 9. Investor Psychology (2026)

> Sources: YC, Sequoia (2026).

**Investor priorities on first review:**
- **Traction > Deck:** Investors look at ARR, users, and engagement, not slides.
- **Bottom-up model:** Show realistic projections (segment × conversion × ARPU).
- **Team credibility:** Show domain expertise or success in a related field.
- **Problem-solution fit:** Solve a clear pain point, not a nice-to-have.

**Common reasons for rejection:**
- No traction ($0 ARR at seed is a red flag in 2026)
- Top-down financials
- Vague differentiation (“AI-powered learning platform”)
- A founder selling shares early without proven traction (it distracts from the funding ask and raises a red flag)

**Rules for the investment narrative (as distinct from an opinion piece or vision statement):**
- Investors want one product, one price, one growth trend, and a clear account of how you will use the funds in the first 6 months.
- Include the vision, but make the numbers concrete: “$10/month today, 500 paying customers, $60K ARR,” not vague estimates.
- Discuss a founder secondary sale after the investment has demonstrated success, not in the first deck.

### 9.1 Traction Threshold + Engagement Psychology (2025–2026)

> Sources: Top US Seed Investors 2025–2026 (derrickwhitehead.com), YC Guide to Seed Pitching, How VC Pitch Decks Really Work in 2026 (fundingblueprint.io).

**Traction Threshold.** An EdTech or SaaS seed round requires at least one of these three signals:
- **$5,000 MRR**, or
- **500 weekly active users**, or
- **5 signed enterprise LOIs** (Letters of Intent)

Without at least one of these signals, the chance of raising a seed round is close to zero.

**Psychology of Engagement:**
- **2-Minute Rule** — Investors spend an average of 2 minutes and 24 seconds reviewing a deck. They scan it rather than reading it in order.
- **Talk Ratio** — “The more the investor talks, the more likely they are to invest.” Give the investor room to speak rather than speaking for them.
- **Yes/No Forcing** — A direct yes-or-no question creates discomfort and prompts the investor to decide. Avoid settling for “maybe” or “let me think about it.”

**New Standard (2025).** A pitch deck alone is not enough. Top founders also provide:
1. **Brief memo** — A 1–2 page executive summary
2. **Data room** — Metrics, financials, and contracts (see §12)

**60-Second Rule.** Earn each additional minute of an investor's attention. Start with your strongest point, not the first item in the standard template. If traction is your strongest point, start with traction. If it is the team, start with the team.

---

## 10. Pitch Deck Structure (YC Template 2026)

12 slides (10–15 minutes):
1. **Problem:** Creators are overwhelmed by complexity.
2. **Solution:** IWE ecosystem (methodology + platform + community)
3. **Why now:** AI agents act as an Exoskeleton: they strengthen thinking rather than replacing it.
4. **Market:** EdTech reaches $44.5B by 2026; the niche is adult professional development.
5. **Business model:** Red Hat (open methodology, paid infrastructure)
6. **Traction:** 13K users, $X ARR, Y% MoM growth
7. **Product:** Digital Twin + Agents + Guides
8. **Competition:** Matrix (see ECO.D.002)
9. **Go-to-market:** Community-led growth
10. **Financials:** Bottom-up ARR projection (3 years)
11. **Team:** Founders + advisors
12. **Ask:** $10M seed at $16M pre-money, with 18 months of runway

---

## 11. Term Sheet Essentials (Seed 2026)

- **Instrument:** SAFE is the most common. Above $5M, use priced equity (see ECO.D.001).
- **Valuation:** $16M median pre-money valuation across the market in 2026. See §11A for the breakdown by subtype.
- **Discount:** 15–20% is typical for a SAFE.
- **Pro-rata:** Investors want the right to participate in Series A.
- **Board:** No board seats at seed. Observer rights are acceptable.
- **Vesting:** 4 years with a 1-year cliff is standard.
- **Liquidation preference:** 1x, with non-participating preferred shares.

### 11A. Pre-Money Valuation Breakdown, Instrument Selection, and Cap Table (2026)

> Sources: SAFEs vs Convertible Notes vs Priced Rounds (seedlegals.com), Seed Round Valuation 2025 Complete Guide (flowjam.com).

**Pre-money valuations by subtype:**

| Subtype | Range | Cluster | Median | Comment |
|---------|-------|---------|--------|---------|
| **EdTech/SaaS (non-AI)** | $8M–$20M | $12M–$16M | ~$14M | Baseline valuation |
| **AI-Education** | $15M–$30M | — | — | AI premium, with stricter traction requirements. AI hype cooled by 2026, so investors want real metrics. |

> The $16M figure in §11 is the overall market median. The non-AI EdTech median is $14M. AI-Education commands a premium.

**SAFE vs Convertible Note vs Priced Round:**

| Parameter | SAFE | Convertible Note | Priced Round |
|-----------|------|------------------|--------------|
| Complexity | Lowest | Medium | Highest |
| Time to close | Days–weeks | Weeks | Months |
| Legal costs | $500–2K | $2K–5K | $5K–50K |
| Debt? | No | Yes (interest, maturity) | No (equity) |
| Best for | Pre-seed, <$3M | Seed <$3M | Seed >$5M, Series A+ |

**Antipattern:** An interest-bearing convertible note creates a debt overhang at conversion.

**Cap Table Best Practices (After a $10M Seed Round):**
- Founders: 60–70%
- Seed investors: 25–35%
- Employee option pool: 10–15% (set it aside before the deal)

**Golden rule:**
- Founders retain **>50%** after seed.
- Founders retain **>30%** after Series A.

---

## 12. Due Diligence — What to Prepare (Seed 2025–2026)

> Sources: 4Degrees, Kruze Consulting, Papermark, StartUpNV, Zyner.io.

**Principle:** Investors review six areas. The review is lighter at seed, but a data room is still essential.

### Six Areas of Review

| Area | What investors review | Seed minimum |
|------|-----------------------|--------------|
| **1. Financials** | P&L, cash flow, burn rate, runway, unit economics | Bottom-up financial model + current P&L + cap table |
| **2. Product and market** | PMF signals, retention, TAM/SAM, competitive positioning | Metrics (retention, NPS, MoM growth) + competitive matrix |
| **3. Team** | Founder-market fit, domain expertise, organizational structure | Founder bios + advisory board + hiring plan |
| **4. Legal** | Incorporation, IP ownership, contracts, litigation | Certificate of incorporation + IP assignment + SAFEs or notes |
| **5. Technology** | Architecture, scalability, security, technical debt | Architecture diagram + security baseline |
| **6. Operations** | Processes, key risks, insurance | PROCESSES.md + basic risk register |

### Data Room — Folder Structure

```
00_Intro/          — pitch deck, one-pager, executive summary
01_Corporate/      — incorporation docs, cap table, bylaws
02_Financials/     — P&L, cash flow, financial model, use of funds
03_Legal/          — SAFE/notes, IP assignments, key contracts
04_Product/        — architecture, roadmap, metrics dashboard
05_Team/           — bios, org chart, hiring plan, vesting schedules
06_Customers/      — testimonials, case studies, NPS data
07_Compliance/     — privacy policy, ToS, licenses
```

**Tools:** Notion, Google Drive, and Papermark (view analytics). At seed, a well-organized Google Drive is enough.

### Failure Modes (Due Diligence)

| Mistake | Consequence |
|---------|-------------|
| FM.FR.012: No data room before the first meeting | An investor asks for it, and a 2–3 week delay costs you momentum. |
| FM.FR.013: Errors in the cap table | The errors raise a red flag, trigger a deeper legal review, and lead to rejection. |
| FM.FR.014: The company does not own the IP | Deal-breaker. Investors do not close without an IP assignment. |

---

## 13. Investor Outreach — Pipeline and CRM

> Sources: Visible.vc, TechStars, Prospeo, Future Ventures, HubSpot/LinkedIn Benchmark.

### Investor Funnel

```
Target list (100-200)
  → Outreach / Intro (warm preferred)
    → First meeting (10-15%)
      → Follow-up / Materials shared (50-60% of meetings)
        → Due diligence (20-30% of follow-ups)
          → Term sheet (30-50% of DD)
            → Close (80-90% of term sheets)
```

**Key benchmark:** 5–10% conversion from target list to close. To close with one investor, you need 10–20 first meetings and 100+ contacts in the pipeline.

### Pipeline Stages (CRM)

| Stage | Action | Typical time |
|-------|--------|--------------|
| **1. Research** | Build a long list of 100–200 investors. Filter by stage, sector, investment size, and geography. | 1–2 weeks |
| **2. Warm intro** | Ask for introductions through mutual contacts, portfolio companies, or LinkedIn. | Top priority: conversion is 3–5x higher than with cold outreach. |
| **3. Cold outreach** | Write a personalized, three-sentence email: what you do, your traction, and your ask. | Reply rate: 5–10% |
| **4. First meeting** | Allow 30 minutes. Aim for a second meeting, not a close. | — |
| **5. Follow-up** | Send the deck, one-pager, and metrics within 24 hours. | — |
| **6. Deep dive** | Allow 60 minutes for a product demo, the financial model, and a closer look at the team. | — |
| **7. Due diligence** | Open the data room, answer questions, and arrange reference calls. | 2–6 weeks |
| **8. Term sheet** | Negotiate terms. | 1–2 weeks |
| **9. Close** | Finalize the legal documents. | 2–4 weeks |

### CRM for Seed-Stage Startups

| Tool | Best for | Price |
|------|----------|-------|
| Google Sheets / Notion | Pre-seed, <50 contacts | Free |
| OpenVC CRM | Seed, focused on fundraising | Free |
| Visible.vc | Seed and later, investor updates + pipeline | $50+/month |
| HubSpot Startup | Scale, full-featured CRM | Free (for startups) |

### Failure Modes (Outreach)

| Mistake | Consequence |
|---------|-------------|
| FM.FR.015: Mass emails without personalization | You develop a reputation for spam and see 0% conversion. |
| FM.FR.016: No warm introduction strategy | Cold outreach alone converts at one-third to one-fifth the rate. |
| FM.FR.017: Fewer than 50 contacts in the pipeline | At typical conversion rates, the pipeline is too small to close the round. |
| FM.FR.018: No follow-up within 24 hours | Investor interest decays exponentially. |

---

## 14. Case Studies: EdTech Seed Rounds, 2024–2026

> Sources: Reach Capital, DreamXWeb, TechCrunch, Crunchbase.

### Benchmark: Average EdTech Seed Round

| Metric | 2024 | 2025–2026 |
|--------|------|-----------|
| Average seed round (non-AI) | ~$4M | ~$4M–$5M |
| Average seed round (AI-native) | ~$7.8M | ~$8M–$10M |
| Post-money valuation | $16M–$20M | $20M–$30M (AI-native) |

### Case Studies

**Speak** (AI language learning)
- OpenAI-backed, with a $1B valuation in December 2024
- 10M+ registered users and 1B+ sentences spoken to the AI
- 95% accuracy in error detection
- Lesson: Voice-first AI and measurable outcomes support a premium valuation.

**MagicSchool AI** (K–12 AI tools)
- Started as a Replit prototype and raised $45M in 2025
- Fastest-growing EdTech company in K–12
- Lesson: A fast MVP helps teachers adopt the product. Funding follows traction.

**Jotit** (handwriting + digital learning)
- Raised a $10M seed round led by Owl Ventures in 2025
- Niche product: handwriting recognition + learning
- Lesson: A clear niche and a strong lead investor help close a seed round.

**Duolingo** (public-company benchmark)
- $1B+ ARR (2025), 50M DAU, 11.5M paid subscribers
- 148 new AI-powered courses in April 2025
- Lesson: Gamification, AI, and a large free tier can support profitability at 2% conversion.

### Patterns in Successful EdTech Seed Rounds, 2024–2026

1. **AI-native > AI-enhanced:** Products built around AI, rather than products with AI as a feature, command twice the valuation.
2. **Measurable outcomes:** Track retention, learning gains, and time to competency, not vanity metrics.
3. **Teacher and learner adoption first:** Build traction through word of mouth, not paid marketing.
4. **Niche → expand:** Start with a narrow focus and expand after you reach PMF.

---

## 15. EdTech-Specific Requirements (2026)

> Sources: Qubit Capital, Educate-Me, WeAreFounders, Data-Mania.

### 15.1 Pedagogical Market Fit (PMF-edu) — Required

In 2026, EdTech venture investors use external learning scientists to assess product effectiveness. Startups without evidence of effectiveness face a **30–50% valuation discount**.

**What investors require:**
- Pre- and post-tests with a control group
- Measurable learning outcomes, not engagement metrics
- Pilot results: number of participants, percentage improvement in skills, and retention rate
- Teacher or instructor testimonials with qualitative and quantitative evidence

**Distinction:** PMF-edu ≠ PMF. See ECO.D.007.

### 15.2 Fundraising Timing — Seasonality

EdTech investors concentrate deal-making in **Q3–Q4 and the start of Q1** (July through December, plus January).

**Tactic:** Start outreach **at least 8 months before your cash runs out** so you can reach investors during peak deal-making periods.

### 15.3 2026 Trends: AI + Workforce Upskilling

Investors prioritize:
- **AI integration:** Use AI to improve learning outcomes, not just to wrap ChatGPT.
- **Job-Aligned Workforce Upskilling:** Corporate training and reskilling.
- **Active Learning:** Deliberate practice, not content consumption.

### 15.4 Seed and Series A Stay Strong While Mega-Rounds Cool

Global EdTech venture funding stabilizes at $12.6B in 2026. Seed and Series A funding remains strong for companies with sound fundamentals. Mega-rounds ($50M+) have cooled.

---

## 16. EdTech Unit Economics — Benchmarks (2026)

> Sources: WeAreFounders, Data-Mania, Averi.AI, Proven SaaS.

| Metric | EdTech 2026 | SaaS average | Comment |
|--------|-------------|--------------|---------|
| **Monthly churn** | 9.6% | 3–5% | Highest among SaaS sectors (38x the enterprise rate of 0.25%) |
| **NRR** | >106% | >110% | NRR above 106% corresponds to 2.5x faster growth. |
| **Expansion revenue** | 40% of new ARR | 30% | Key to growth when churn is high |
| **CAC** | $1,143 average | $800–$1,200 | Best-in-class education benchmark: $42 with a 3.8-month payback period |
| **LTV:CAC** | >3:1 | >3:1 | Healthy |
| **CAC payback** | 6.8 months median | 12 months | A 3.8-month payback period in EdTech supports faster profitability. |
| **Visitor-to-trial** | 10.3% | 7–10% | EdTech-specific |
| **Seed → Series A graduation** | 12% (2023) | — | Down from 41% in 2020. Investors favor proof over potential. |

**Failure modes:**
- FM.FR.019: Ignoring 9.6% monthly churn in the financial model produces unrealistic forecasts.
- FM.FR.020: Without an expansion revenue strategy, churn eats into growth.

---

## 17. TODO (Future Additions)

- [ ] Method: term sheet negotiation tactics
- [ ] Method: monthly or quarterly investor update template
- [x] ~~SOTA: latest EdTech funding data for Q1 2026~~ → §15 + §16

