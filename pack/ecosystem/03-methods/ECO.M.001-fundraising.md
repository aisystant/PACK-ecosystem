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
> **Status:** Initial knowledge collection. It grows with each iteration.

---

## 1. Definition

Fundraising is a method for raising external capital to scale the ecosystem. It covers preparing pitch materials, valuing the company, negotiating with investors, and structuring the deal.

**Distinction:** Fundraising ≠ Sales. Fundraising sells a stake in the future. Sales sells a product today.

---

## Forces

_(Optional)_ The competing pressures the method balances.

| Force | Tension |
|-------|---------|
| Clarity ↔ Accuracy | “Clarity 100% > Accuracy 100%” (§7). Simplifying a pitch so investors can understand it in 60 seconds inevitably leaves out details that matter during due diligence. |
| Fundraising speed ↔ Quality of terms (dilution) | Closing quickly with a SAFE can take weeks and lowers transaction costs. It usually yields less favorable terms than a slower priced round with full due diligence. |
| Optimistic narrative ↔ Credible forecast | Investors respond to a confident traction narrative (§9), but a bottom-up model (§8) requires you to show risks and how changes in assumptions affect the forecast. Too much confidence leads to FM.FR.011 (no sensitivity analysis). |

## 2. Key Terms (Ubiquitous Language)

| Term | Definition |
|------|------------|
| **Pitch deck** | An 8–12-slide presentation for investors |
| **Elevator pitch** | A spoken description of 30 seconds or less |
| **One-pager** | A one-page summary for gauging initial interest |
| **Pre-money valuation** | The company valuation BEFORE the investor puts in money |
| **Post-money valuation** | Pre-money valuation plus the amount invested |
| **Dilution** | The reduction in the founders' ownership percentage when the company raises capital |
| **Term sheet** | A document that sets out deal terms before the parties sign definitive agreements |
| **SAFE** | Simple Agreement for Future Equity — a simplified instrument from YC |
| **Convertible note** | A loan that converts into equity |
| **Cap table** | A table that shows who owns what share of the company |
| **Runway** | How many months the available cash lasts |
| **Burn rate** | Monthly spending |
| **ARR** | Annual Recurring Revenue |
| **MRR** | Monthly Recurring Revenue |
| **LTV** | Lifetime Value — total revenue from one customer |
| **CAC** | Customer Acquisition Cost — the cost to acquire a customer |
| **Traction** | Evidence of demand, such as revenue, users, and growth |
| **PMF** | Product-Market Fit — evidence that the product meets market demand |
| **Series A/B/C** | Funding rounds as the company grows |

---

## 3. Rounds and Stages

| Stage | Typical amount | Typical valuation | What it demonstrates |
|-------|----------------|-------------------|----------------------|
| **Pre-seed** | $100K–$1M | $2–10M | Idea + team + MVP |
| **Seed** | $1M–$10M | $5–50M | Traction + PMF signals |
| **Series A** | $10M–$30M | $30–100M | Proven PMF + repeatable growth |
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

**YC framework (minimalist):**
1. What do you do? (1 sentence)
2. How big is the market?
3. What progress have you made?
4. What makes your approach unique?

---

## 5. Fundraising Distinctions

> Sections 5.1–5.4 belong to this method. They are not pack entities and have no codes of their own (SPF.SPEC.001). On 5 November 2026, the pack owner removed the former labels D.FR.001–004 because they did not follow the code format and had no files of their own.

### 5.1 Traction ≠ Vanity metrics
- **Traction:** revenue, retention, NPS, paying customers, B2B contracts
- **Vanity metrics:** downloads, registrations, page views, social media followers

### 5.2 Valuation ≠ Revenue multiple
- At seed stage: valuation = potential × team × competitive moat, not just N × ARR
- Frameworks: Berkus, Scorecard, Risk Factor Summation

### 5.3 Dilution is a trade, not a loss
- 20% for $10M at a $50M post-money valuation: the founders own 80% of a company worth $50M
- Rule of thumb: 15–25% dilution per round is normal. More than 30% is a red flag

### 5.4 PMF signals (seed stage)
- Retention above 40% after 6 months
- Organic growth (word of mouth)
- Customers who pay without discounts
- B2B customers who buy again
- NPS above 50

---

## Bias-Annotation

_(Optional)_ Where the practitioner's attention tends to drift.

| Bias | Direction of distortion |
|------|-------------------------|
| Vanity metrics instead of traction | Attention drifts toward numbers that are easy to show, such as downloads and registrations, and away from numbers that are harder to obtain but more meaningful, such as revenue and retention. See §5.1. |
| Optimism from top-down projections | “$100B TAM × 1%” sounds convincing to founders because it lets them ignore bottlenecks in the funnel. A bottom-up model (cohort × conversion × ARPU) exposes the weaknesses a top-down projection hides. |

## 6. Failure modes

| Mistake | Consequence | How to avoid it |
|---------|-------------|-----------------|
| Inflated pre-money valuation | A later down round erodes trust | Use benchmarks for the stage and industry |
| No clear ask (amount + use of funds) | The investor does not know what they are funding | Show a table: area → amount → result |
| Traction gap (too little data) | “Come back when you have grown” | Show the trajectory, not just a snapshot |
| Weak team (no business lead) | “Who will sell the product?” | Show a plan to hire or bring in advisors |
| No slide on competition | “The founders are naive” | Show an honest comparison matrix: your product vs. the alternatives |
| Unsupported forecasts | “Wishful thinking” | Build a bottom-up forecast: segment × conversion × ARPU |

---

## 7. YC First Minute Rule — Seed Pitch Construction

> Source: YC Michael Seibel (Managing Director)

**Problem:** 90% of founders follow a pitch template (Problem → Solution → Market → Team), but investors make up their minds in the first minute.

**Method:**

1. **Lead with Impressive** — put the company's strongest point on the first slide:
   - If you have traction, show a growth chart with a time frame
   - If your team has a strong track record, show its credentials
   - If you have a non-obvious insight, lead with it

2. **60-Second Clarity Test:**
   - The investor must understand what you do within 60 seconds
   - Use two sentences and one concrete example to leave no room for misunderstanding
   - Jargon is a red flag: it signals insecurity

3. **Traction Must Have a Time Frame:**
   - “Grew to 10K users” tells the investor little
   - “Grew from 0 to 10K in 8 weeks” shows momentum
   - Momentum = traction / time

4. **Design Principles:**
   - Legibility: make the slides readable from 5 meters away
   - Simplicity: make one point per slide
   - Obviousness: make each chart understandable without explanation
   - **Clarity 100% > Accuracy 100%:** 80% accurate and 100% clear is better than the reverse

**Failure modes:**
- FM.FR.005: Template-following — following the template at the expense of leading with the strongest point
- FM.FR.006: Complexity flex — jargon makes investors tune out
- FM.FR.007: Traction without a time frame — “10K users” without context

---

## 8. Bottom-Up SaaS Financial Projections

> Source: Finro Financial, GoLimelight SaaS Forecasting Guide (2026)

**Problem:** Top-down projections ($100B TAM × 1%) do not work with seed investors in 2026. Investors want to see unit economics.

**Formula:**
```
Revenue (month M) = Σ(Cohorts) × Conversion Rate × ARPU × Retention Curve
```

**Components:**

1. **Cohort:** A group of users you acquire in the same month. At seed stage, model 12–24 cohorts
2. **Conversion Rates:** Signup → Activation (40–60%) → Trial (20–40%) → Paid (10–25% for EdTech in 2026)
3. **ARPU:** $10–50/month (B2C), $100–500/month (B2B SMB). Model expansion with 10–20% annual upsell
4. **Retention Curve:** M1: 100%, M3: 60–70%, M12: 40–50%, M24: 30–40%

**2026 Benchmarks (Seed Stage <$1M ARR):**
- LTV: $500–2,000 (EdTech B2C)
- CAC payback: <12 months (excellent), <18 months (acceptable)
- Burn multiple: <1.5x (excellent), <2x (good), >3x (red flag)
- MoM growth: 15–25% (seed), 10–20% (Series A)

**Failure modes:**
- FM.FR.008: Top-down only — “$100B market × 1%” leads to immediate rejection
- FM.FR.009: Single-line forecast — “We will grow 10x per year” without a cohort breakdown
- FM.FR.010: Vanity metrics — “10M users” without revenue per user
- FM.FR.011: No sensitivity analysis — only a best-case scenario

---

## 9. Investor Psychology (2026)

> Source: YC, a16z, Sequoia 2026

**Top investor priorities at first review:**
- **Traction > Deck:** ARR, users, and engagement matter more than slides
- **Bottom-up model:** realistic projections (segment × conversion × ARPU)
- **Team credibility:** domain expertise or a track record in a related field
- **Problem-solution fit:** a clear pain point, not a nice-to-have

**Typical reasons for rejection:**
- No traction ($0 ARR at seed is a red flag in 2026)
- Top-down financial projections
- Vague differentiation (“AI-powered learning platform”)
- A founder selling shares at an early stage without proven traction. Investors see this as a red flag because it takes attention away from what the funding will accomplish

**Rules for the investment narrative (as opposed to public commentary or a vision statement):**
- Investors want one product, one price, one growth trajectory, and a clear plan for how the company uses the funding in the first 6 months
- Include the vision if useful, but give specific figures: “$10/month today, 500 paying customers, $60K ARR.” Do not rely on vague estimates
- Discuss a founder secondary sale after the investment shows results, not in the first deck

### 9.1 Traction Threshold + Engagement Psychology (2025–2026)

> Sources: Top US Seed Investors 2025–2026 (derrickwhitehead.com), YC Guide to Seed Pitching, How VC Pitch Decks Really Work in 2026 (fundingblueprint.io)

**Traction Threshold.** Meet at least one of these three thresholds for an EdTech/SaaS seed round:
- **$5,000 MRR**, OR
- **500 active weekly users**, OR
- **5 signed enterprise LOIs** (Letters of Intent)

If you meet none of these thresholds, the chance of raising a seed round is close to zero.

**Psychology of Engagement:**
- **2-Minute Rule** — investors spend an average of 2 minutes and 24 seconds on a deck. They scan it rather than reading it in order
- **Talk Ratio** — “The more the investor talks, the more likely they are to invest”. Get the investor talking rather than speaking for them
- **Yes/No Forcing** — a direct yes-or-no question creates discomfort and prompts a decision. Avoid leaving the conversation at “maybe” or “let me think about it”

**New Standard (2025).** A pitch deck alone is incomplete. Top founders also provide:
1. **Brief memo** — a 1–2-page executive summary
2. **Data room** — metrics, financials, and contracts (see §12)

**60-Second Rule.** Earn each additional minute of the investor's attention. Start with your strongest point rather than following the traditional order. If traction is your strongest point, start there. If it is the team, start with the team.

---

## 10. Pitch Deck Structure (YC template 2026)

12 slides (10–15 minutes):
1. **Problem:** Creators struggle to manage complexity
2. **Solution:** IWE ecosystem (methodology + Platform + Community)
3. **Why now:** AI agents act as an Exoskeleton: they strengthen thinking rather than replace it
4. **Market:** EdTech reaches $44.5B by 2026; the niche is adult professional development
5. **Business model:** Red Hat (open methodology, paid infrastructure)
6. **Traction:** 13K users, $X ARR, Y% MoM growth
7. **Product:** Digital Twin + Agents + Guides
8. **Competition:** Matrix (see ECO.D.002)
9. **Go-to-market:** Community-led growth
10. **Financials:** Bottom-up ARR projection (3 years)
11. **Team:** Founders + advisors
12. **Ask:** $10M seed at $16M pre-money, 18-month runway

---

## 11. Term Sheet Essentials (Seed 2026)

- **Instrument:** SAFE is the most common. Above $5M, use priced equity (see ECO.D.001)
- **Valuation:** $16M median pre-money (overall median for 2026; see §11A for the breakdown)
- **Discount:** 15–20% is typical for a SAFE
- **Pro rata:** investors want the right to participate in Series A
- **Board:** no board seats at seed stage; observer rights are acceptable
- **Vesting:** 4 years with a 1-year cliff (standard)
- **Liquidation preference:** 1x, non-participating preferred

### 11A. Pre-Money Valuations Breakdown + Instrument Selection + Cap Table (2026)

> Sources: SAFEs vs Convertible Notes vs Priced Rounds (seedlegals.com), Seed Round Valuation 2025 Complete Guide (flowjam.com)

**Pre-Money Valuations by Subtype:**

| Subtype | Range | Cluster | Median | Comment |
|---------|-------|---------|--------|---------|
| **EdTech/SaaS (non-AI)** | $8M–$20M | $12M–$16M | ~$14M | Baseline valuation |
| **AI-Education** | $15M–$30M | — | — | AI premium, with stricter traction requirements. AI hype faded by 2026, so investors want real metrics. |

> In §11, $16M is the overall market median. The non-AI EdTech median is $14M. AI education commands a premium.

**SAFE vs Convertible Note vs Priced Round:**

| Parameter | SAFE | Convertible Note | Priced Round |
|-----------|------|------------------|--------------|
| Complexity | Lowest | Medium | Highest |
| Time to close | Days–weeks | Weeks | Months |
| Legal costs | $500–2K | $2K–5K | $5K–50K |
| Debt? | No | Yes (interest, maturity) | No (equity) |
| Best for | Pre-seed, <$3M | Seed <$3M | Seed >$5M, Series A+ |

**Antipattern:** An interest-bearing convertible note creates a debt overhang at conversion.

**Cap Table Best Practices (after a $10M seed round):**
- Founders: 60–70%
- Seed investors: 25–35%
- Employee option pool: 10–15% (set it aside BEFORE the deal)

**Golden rule:**
- Founders retain **>50%** after seed
- Founders retain **>30%** after Series A

---

## 12. Due Diligence — What to Prepare (Seed 2025–2026)

> Sources: 4Degrees, Kruze Consulting, Papermark, StartUpNV, Zyner.io

**Principle:** Investors review six areas. At seed stage, the review is lighter, but you still need a data room.

### 6 Areas of Review

| Area | What investors review | Seed-stage minimum |
|------|-----------------------|--------------------|
| **1. Finance** | P&L, cash flow, burn rate, runway, unit economics | Bottom-up financial model + current P&L + cap table |
| **2. Product and market** | PMF signals, retention, TAM/SAM, competitive positioning | Metrics (retention, NPS, MoM growth) + competitive matrix |
| **3. Team** | Founder-market fit, domain expertise, organizational structure | Founder bios + advisory board + hiring plan |
| **4. Legal** | Incorporation, IP ownership, contracts, litigation | Certificate of incorporation + IP assignment + SAFE/notes |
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

**Tools:** Notion, Google Drive, Papermark (view analytics). At seed stage, a well-organized Google Drive is enough.

### Failure modes (due diligence)

| Mistake | Consequence |
|---------|-------------|
| FM.FR.012: No data room before the first meeting | The investor asks for it, and a 2–3-week delay costs you momentum |
| FM.FR.013: Errors in the cap table | A red flag prompts a deeper legal review and can lead to rejection |
| FM.FR.014: The company does not own the IP | The deal stops. The investor does not close without an IP assignment |

---

## 13. Investor Outreach — Pipeline and CRM

> Sources: Visible.vc, TechStars, Prospeo, Future Ventures, HubSpot/LinkedIn Benchmark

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

**Key benchmark:** 5–10% conversion from the target list to close. To close with one investor, you need 10–20 first meetings and at least 100 contacts in the pipeline.

### Pipeline Stages (CRM)

| Stage | Action | Typical timing |
|-------|--------|----------------|
| **1. Research** | Build a longlist of 100–200 investors. Filter by stage, sector, check size, and geography | 1–2 weeks |
| **2. Warm intro** | Get introductions through mutual contacts, portfolio companies, or LinkedIn | Top priority: conversion is 3–5x higher than for cold outreach |
| **3. Cold outreach** | Send a personalized three-sentence email: what you do, your traction, and your ask | Reply rate: 5–10% |
| **4. First meeting** | Take 30 minutes. Aim for a second meeting, not a close | — |
| **5. Follow-up** | Send the deck, one-pager, and metrics within 24 hours | — |
| **6. Deep dive** | Take 60 minutes for a product demo, a financial model review, and an in-depth discussion of the team | — |
| **7. Due diligence** | Open the data room, answer questions, and arrange reference calls | 2–6 weeks |
| **8. Term sheet** | Negotiate the terms | 1–2 weeks |
| **9. Close** | Finalize the legal documents | 2–4 weeks |

### CRM for a Seed Startup

| Tool | Best for | Price |
|------|----------|-------|
| Google Sheets / Notion | Pre-seed, <50 contacts | Free |
| OpenVC CRM | Seed, focused on fundraising | Free |
| Visible.vc | Seed and later, investor updates + pipeline | $50+/month |
| HubSpot Startup | Scaling companies that need a full CRM | Free for startups |

### Failure modes (outreach)

| Mistake | Consequence |
|---------|-------------|
| FM.FR.015: Mass outreach without personalization | A reputation for spam and 0% conversion |
| FM.FR.016: No strategy for warm introductions | Cold outreach alone yields 3–5x lower conversion |
| FM.FR.017: Fewer than 50 contacts in the pipeline | Too few contacts to close a round at typical conversion rates |
| FM.FR.018: No follow-up within 24 hours | Investor interest decays exponentially |

---

## 14. Case Studies: EdTech Seed Rounds, 2024–2026

> Sources: Reach Capital, DreamXWeb, TechCrunch, Crunchbase

### Benchmark: Average EdTech Seed Round

| Metric | 2024 | 2025–2026 |
|--------|------|-----------|
| Average seed round (non-AI) | ~$4M | ~$4–5M |
| Average seed round (AI-native) | ~$7.8M | ~$8–10M |
| Post-money valuation | $16–20M | $20–30M (AI-native) |

### Case Studies

**Speak** (AI language learning)
- OpenAI-backed, $1B valuation (December 2024)
- 10M+ registered users, 1B+ sentences spoken to AI
- 95% accuracy in error detection
- Lesson: voice-first AI + measurable outcomes = premium valuation

**MagicSchool AI** (K-12 AI tools)
- Raised $45M in 2025 after starting as a Replit prototype
- Fastest-growing K-12 EdTech company
- Lesson: a fast MVP drives teacher adoption, and funding follows traction

**Jotit** (handwriting + digital learning)
- $10M seed round led by Owl Ventures in 2025
- Niche product: handwriting recognition for learning
- Lesson: a narrow focus and a strong lead investor help close a seed round

**Duolingo** (benchmark, public company)
- $1B+ ARR (2025), 50M DAU, 11.5M paid subscribers
- Introduced 148 AI-powered courses in April 2025
- Lesson: gamification, AI, and a large free tier can yield a profitable business at 2% conversion

### Patterns in Successful EdTech Seed Rounds, 2024–2026

1. **AI-native > AI-enhanced:** Products built around AI, rather than adding it as a Feature, command twice the valuation
2. **Measurable outcomes:** Measure retention, learning gains, and time to competency rather than vanity metrics
3. **Teacher and learner adoption first:** Build traction through word of mouth rather than paid marketing
4. **Niche → expand:** Start with a narrow focus and expand after reaching PMF

---

## 15. EdTech-Specific Requirements (2026)

> Sources: Qubit Capital, Educate-Me, WeAreFounders, Data-Mania

### 15.1. Pedagogical Market Fit (PMF-edu) — Required

In 2026, EdTech venture capital firms use external learning scientists to audit product effectiveness. Startups that do not validate effectiveness face a **30–50% valuation discount**.

**What investors require:**
- Pre- and post-tests with a control group
- Measurable learning outcomes, not engagement metrics
- Pilot results: number of participants, percentage skill gain, and retention rate
- Teacher or instructor testimonials with qualitative and quantitative evidence

**Distinction:** PMF-edu ≠ PMF. See ECO.D.007.

### 15.2. Fundraising Timing — Seasonality

EdTech investors concentrate deal-making in **Q3–Q4 and early Q1** (July through December, plus January).

**Tactic:** Start outreach at least **8 months before you run out of cash** to reach investors during peak periods.

### 15.3. 2026 Trends: AI + Workforce Upskilling

Investors prioritize:
- **AI integration** that improves learning outcomes, not a ChatGPT wrapper
- **Job-aligned workforce upskilling** (corporate training and reskilling)
- **Active learning** through deliberate practice rather than content consumption

### 15.4. Seed and Series A Stay Strong as Mega-Rounds Cool

Global EdTech venture funding stabilizes at $12.6B in 2026. Seed and Series A funding remain strong for companies with sound fundamentals. Mega-rounds ($50M+) have cooled.

---

## 16. EdTech Unit Economics — Benchmarks (2026)

> Sources: WeAreFounders, Data-Mania, Averi.AI, Proven SaaS

| Metric | EdTech 2026 | SaaS average | Comment |
|--------|-------------|--------------|---------|
| **Monthly churn** | 9.6% | 3–5% | Highest among SaaS verticals (38x the enterprise rate of 0.25%) |
| **NRR** | >106% | >110% | NRR above 106% corresponds to 2.5x faster growth |
| **Expansion revenue** | 40% of new ARR | 30% | Key to growth when churn is high |
| **CAC** | $1,143 average | $800–1,200 | Education segment: $42 with a 3.8-month payback (best in class) |
| **LTV:CAC** | >3:1 | >3:1 | Healthy |
| **CAC payback** | 6.8 months median | 12 months | The education segment's 3.8-month payback supports faster profitability |
| **Visitor-to-trial** | 10.3% | 7–10% | EdTech-specific |
| **Seed → Series A progression** | 12% (2023) | — | Down from 41% in 2020. Prioritize proof over potential |

**Failure modes:**
- FM.FR.019: Ignoring 9.6% churn in the financial model leads to unrealistic projections
- FM.FR.020: Without an expansion revenue strategy, churn eats into growth

---

## 17. TODO

- [ ] Method: negotiation tactics for term sheets
- [ ] Method: investor update template (monthly or quarterly)
- [x] ~~SOTA: updated EdTech funding data for Q1 2026~~ → §15 and §16

---

> 22 July 2026 — this method card moved to the expanded format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

