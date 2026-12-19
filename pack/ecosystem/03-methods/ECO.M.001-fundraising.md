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

> **Purpose:** This document is the source of truth for Knowledge about raising capital for the ecosystem.
> **Status:** Initial Knowledge collection. The document grows with each Iteration.

---

## 1. Definition

Fundraising is a Method for raising external capital to scale the ecosystem. It includes preparing pitch materials, valuing the company, negotiating with investors, and structuring the deal.

**Distinction:** Fundraising ≠ Sales. Fundraising sells a stake in the company's future. Sales sell the product today.

---

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Clarity ↔ Accuracy | “Clarity 100% > Accuracy 100%” (§7): making a pitch clear in 60 seconds inevitably leaves out details that matter later in due diligence. |
| Fundraising speed ↔ deal terms (dilution) | Closing a round quickly (using a SAFE, in weeks) lowers transaction costs but usually yields less favorable terms than a slower priced round with full due diligence. |
| Optimistic narrative ↔ credible forecast | Investors respond to a confident account of traction (§9), but a bottom-up model (§8) requires founders to acknowledge risks and test sensitivity to assumptions. Too much confidence leads to FM.FR.011 (no sensitivity analysis). |

## 2. Key Terms (Ubiquitous Language)

| Term | Definition |
|------|------------|
| **Pitch deck** | An 8–12-slide presentation for investors |
| **Elevator pitch** | A spoken description that takes 30 seconds or less |
| **One-pager** | A one-page summary designed to gauge initial interest |
| **Pre-money valuation** | The company's valuation BEFORE the investment |
| **Post-money valuation** | Pre-money valuation plus the investment amount |
| **Dilution** | A reduction in the founders' ownership percentage when they raise capital |
| **Term sheet** | A document that sets out the deal terms before the parties finalize the legal documents |
| **SAFE** | Simple Agreement for Future Equity, a simplified fundraising instrument from YC |
| **Convertible note** | A loan that converts into equity |
| **Cap table** | A table that shows who owns what share of the company |
| **Runway** | The number of months the company can operate with its available cash |
| **Burn rate** | Monthly expenses |
| **ARR** | Annual Recurring Revenue |
| **MRR** | Monthly Recurring Revenue |
| **LTV** | Lifetime Value: total revenue from a single customer |
| **CAC** | Customer Acquisition Cost |
| **Traction** | Evidence of demand, such as revenue, users, and growth |
| **PMF** | Product-Market Fit: evidence that a product meets market demand |
| **Series A/B/C** | Funding rounds as the company grows |

---

## 3. Rounds and Stages

| Stage | Typical amount | Typical valuation | What investors look for |
|-------|----------------|-------------------|-------------------------|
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
1. What do you do? (1 sentence)
2. How big is the market?
3. What progress have you made?
4. What is unique about your approach?

---

## 5. Fundraising Distinctions

> Sections 5.1–5.4 belong to this Method. They are not separate Pack entities and do not have their own codes (SPF.SPEC.001). The Pack owner removed the former labels D.FR.001–004 on 5 November 2026 because they did not follow the code format and had no files of their own.

### 5.1 Traction ≠ Vanity Metrics
- **Traction:** revenue, retention, NPS, paying customers, B2B contracts
- **Vanity metrics:** downloads, registrations, page views, social media followers

### 5.2 Valuation ≠ Revenue Multiple
- At seed: valuation = potential × team × competitive moat, not simply N × ARR
- Frameworks: Berkus, Scorecard, Risk Factor Summation

### 5.3 Dilution Is a Trade-Off, Not a Loss
- Sell 20% for $10M at a $50M post-money valuation, and the founders own 80% of a company valued at $50M.
- Rule of thumb: 15–25% dilution per round is normal. More than 30% is a red flag.

### 5.4 PMF Signals (Seed Stage)
- Retention above 40% after 6 months
- Organic growth through word of mouth
- Customers who pay without discounts
- Repeat purchases from B2B customers
- NPS above 50

---

## Bias-Annotation

_(Optional) Where practitioners tend to misdirect their attention._

| Bias | Direction of distortion |
|------|--------------------------|
| Vanity metrics instead of traction | Practitioners gravitate toward numbers that are easy to show, such as downloads and registrations, rather than meaningful numbers that are harder to obtain, such as revenue and retention. See §5.1. |
| Top-down projections as a form of optimism | “$100B TAM × 1%” sounds convincing to founders precisely because it ignores funnel bottlenecks. A bottom-up model (cohort × conversion × ARPU) exposes the weaknesses that a top-down projection hides. |

## 6. Failure Modes

| Mistake | Consequence | How to avoid it |
|---------|-------------|-----------------|
| Inflated pre-money valuation | A later down round costs the company credibility. | Use benchmarks for the stage and industry. |
| No clear ask (amount and use of funds) | Investors do not know what they are funding. | Show a table: use of funds → amount → outcome. |
| Traction gap (too little data) | “Come back when you have grown.” | Show the growth trajectory, not just a snapshot. |
| Weak team (no business lead) | “Who will sell the product?” | Show a plan to hire a lead or bring in an advisor. |
| No competition slide | Investors see the founders as naive. | Build an honest matrix comparing the product with alternatives. |
| Unsupported forecasts | Investors dismiss the forecasts as speculation. | Build a bottom-up forecast: segment × conversion × ARPU. |

---

## 7. YC First Minute Rule — Seed Pitch Construction

**Problem:** 90% of founders build their pitch around a template (Problem → Solution → Market → Team), but investors make up their minds in the first minute.

**Method:**

1. **Lead with the Strongest Point** — Use the first slide to show what is most impressive about the company:
   - If you have traction, show a growth chart with a time frame.
   - If the team's track record stands out, show its credentials.
   - If you have a non-obvious insight, start with it.

2. **60-Second Clarity Test:**
   - An investor needs to understand what you do in 60 seconds.
   - Use two sentences and one concrete example to make the point unmistakable.
   - Jargon is a red flag: it signals insecurity.

3. **Traction Needs a Time Frame:**
   - “Grew to 10K users” tells the investor little.
   - “Grew from 0 to 10K users in 8 weeks” shows momentum.
   - Momentum = traction / time.

4. **Design Principles:**
   - Legibility: Make the slide readable from 5 meters away.
   - Simplicity: Make one point per slide.
   - Obviousness: Make each chart understandable without explanation.
   - **Clarity 100% > Accuracy 100%:** 80% accurate and 100% clear is better than the reverse.

**Failure modes:**
- FM.FR.005: Template-following — The template buries the strongest point.
- FM.FR.006: Showing off with complexity — Jargon makes investors tune out.
- FM.FR.007: Traction without a time frame — “10K users” lacks context.

---

## 8. Bottom-Up SaaS Financial Projections

**Problem:** Top-down projections ($100B TAM × 1%) do not work with seed investors in 2026. They want to see unit economics.

**Formula:**
```
Revenue (month M) = Σ(Cohorts) × Conversion Rate × ARPU × Retention Curve
```

**Components:**

1. **Cohort:** A group of users you acquire in the same month. At seed, model 12–24 cohorts.
2. **Conversion Rates:** Signup → Activation (40–60%) → Trial (20–40%) → Paid (10–25% for EdTech in 2026).
3. **ARPU:** $10–$50/month (B2C), $100–$500/month (B2B SMB). Model 10–20% annual expansion from upsells.
4. **Retention Curve:** M1: 100%, M3: 60–70%, M12: 40–50%, M24: 30–40%.

**2026 Benchmarks (Seed Stage, <$1M ARR):**
- LTV: $500–$2,000 (B2C EdTech)
- CAC payback: <12 months (excellent), <18 months (acceptable)
- Burn multiple: <1.5x (excellent), <2x (good), >3x (red flag)
- MoM growth: 15–25% (seed), 10–20% (Series A)

**Failure modes:**
- FM.FR.008: Top-down only — “$100B market × 1%” leads to immediate rejection.
- FM.FR.009: Single-line forecast — “We expect 10x annual growth” without a cohort breakdown.
- FM.FR.010: Vanity metrics — “10M users” without revenue per user.
- FM.FR.011: No sensitivity analysis — The forecast shows only the best-case scenario.

---

## 9. Investor Psychology (2026)

**Top investor priorities on the first pass:**
- **Traction > Deck:** Investors look for ARR, users, and engagement, not slides.
- **Bottom-up model:** Show realistic projections (segment × conversion × ARPU).
- **Team credibility:** Show domain expertise or success in a related field.
- **Problem-solution fit:** Address a clear pain point, not a nice-to-have.

**Common reasons for rejection:**
- No traction ($0 ARR at seed is a red flag in 2026)
- Top-down financials
- Vague differentiation (“AI-powered learning platform”)
- Founders selling their own shares early without proven traction. Investors see this as a red flag because it shifts attention away from funding the company.

**Rules for the investment narrative (as distinct from public writing or a vision statement):**
- Investors want one product, one price, one growth trend, and a clear plan for how the company uses the funds in the first 6 months.
- Include the vision, but give concrete figures: “$10/month today, 500 paying customers, $60K ARR,” not rough guesses.
- Discuss a founder secondary sale after the company shows the investment has paid off, not in the first deck.

### 9.1 Traction Threshold + Engagement Psychology (2025–2026)

> Sources: Top US Seed Investors 2025–2026 (derrickwhitehead.com), YC Guide to Seed Pitching, How VC Pitch Decks Really Work in 2026 (fundingblueprint.io)

**Traction Threshold.** The minimum threshold for an EdTech or SaaS seed round is at least one of the following:
- **$5,000 MRR**, OR
- **500 weekly active users**, OR
- **5 signed enterprise LOIs** (Letters of Intent)

Without at least one of these, the chance of raising a seed round is close to zero.

**Psychology of Engagement:**
- **2-Minute Rule** — Investors spend an average of 2 minutes and 24 seconds reviewing a deck. They scan it rather than reading it in order.
- **Talk Ratio** — “The more the investor talks, the more likely they are to invest.” Draw the investor into the conversation rather than doing all the talking.
- **Yes/No Forcing** — A direct yes-or-no question creates enough discomfort to prompt a decision. Avoid settling for “maybe” or “let me think about it.”

**New Standard (2025).** A pitch deck alone is incomplete. Top founders also provide:
1. **Brief memo** — A 1–2-page executive summary
2. **Data room** — Metrics, financials, and contracts (see §12)

**60-Second Rule.** Earn every additional minute of the investor's attention. Lead with the strongest point instead of following the template order. If traction is strongest, start there. If the team is strongest, start with the team.

---

## 10. Pitch Deck Structure (YC Template 2026)

12 slides (10–15 minutes):
1. **Problem:** Creators struggle with overwhelming complexity.
2. **Solution:** IWE ecosystem (methodology + Platform + Community)
3. **Why now:** AI agents act as an Exoskeleton: they augment thinking rather than replace it.
4. **Market:** EdTech reaches $44.5B by 2026. The niche is adult professional development.
5. **Business model:** Red Hat (open methodology, paid Infrastructure)
6. **Traction:** 13K users, $X ARR, Y% MoM growth
7. **Product:** Digital Twin + Agents + Guides
8. **Competition:** Matrix (see ECO.D.002)
9. **Go-to-market:** Community-led growth
10. **Financials:** Bottom-up ARR projection (3 years)
11. **Team:** Founders + advisors
12. **Ask:** $10M seed at $16M pre-money, 18-month runway

---

## 11. Term Sheet Essentials (Seed 2026)

- **Instrument:** SAFE is the most common. Use priced equity above $5M (see ECO.D.001).
- **Valuation:** $16M median pre-money across the market in 2026. See §11A for a breakdown by segment.
- **Discount:** 15–20% is typical for a SAFE.
- **Pro-rata:** Investors want the right to participate in Series A.
- **Board:** No board seats at seed. Observer rights are acceptable.
- **Vesting:** 4 years with a 1-year cliff is standard.
- **Liquidation preference:** 1x non-participating preferred.

### 11A. Pre-Money Valuations by Segment, Instrument Selection, and Cap Table (2026)

> Sources: SAFEs vs Convertible Notes vs Priced Rounds (seedlegals.com), Seed Round Valuation 2025 Complete Guide (flowjam.com)

**Pre-Money Valuations by Segment:**

| Segment | Range | Cluster | Median | Notes |
|---------|-------|---------|--------|-------|
| **EdTech/SaaS (non-AI)** | $8M–$20M | $12M–$16M | ~$14M | Baseline valuation |
| **AI Education** | $15M–$30M | — | — | AI premium, with stricter traction requirements. AI hype cooled by 2026, and investors want real metrics. |

> The $16M figure in §11 is the overall market median. The non-AI EdTech median is $14M. AI education companies command a premium.

**SAFE vs Convertible Note vs Priced Round:**

| Parameter | SAFE | Convertible Note | Priced Round |
|-----------|------|------------------|--------------|
| Complexity | Lowest | Medium | Highest |
| Time to close | Days to weeks | Weeks | Months |
| Legal costs | $500–$2K | $2K–$5K | $5K–$50K |
| Debt? | No | Yes (interest, maturity) | No (equity) |
| Best for | Pre-seed, <$3M | Seed <$3M | Seed >$5M, Series A+ |

**Antipattern:** An interest-bearing convertible note creates debt overhang at conversion.

**Cap Table Best Practices (After a $10M Seed Round):**
- Founders: 60–70%
- Seed investors: 25–35%
- Employee option pool: 10–15% (set aside BEFORE the deal)

**Golden rule:**
- Founders retain **>50%** after seed.
- Founders retain **>30%** after Series A.

---

## 12. Due Diligence — What to Prepare (Seed 2025–2026)

> Sources: 4Degrees, Kruze Consulting, Papermark, StartUpNV, Zyner.io

**Principle:** Investors review 6 areas. At seed, the review is lighter, but a data room is still required.

### 6 Areas of Review

| Area | What investors review | Seed-stage minimum |
|------|-----------------------|--------------------|
| **1. Finance** | P&L, cash flow, burn rate, runway, unit economics | Bottom-up financial model + current P&L + cap table |
| **2. Product and Market** | PMF signals, retention, TAM/SAM, competitive positioning | Metrics (retention, NPS, MoM growth) + competitive matrix |
| **3. Team** | Founder-market fit, domain expertise, organizational structure | Founder bios + advisory board + hiring plan |
| **4. Legal** | Incorporation, IP ownership, contracts, litigation | Certificate of incorporation + IP assignments + SAFEs and notes |
| **5. Technology** | Architecture, scalability, security, technical debt | Architecture diagram + security baseline |
| **6. Operations** | Processes, key risks, insurance | PROCESSES.md + a basic risk register |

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

**Tools:** Notion, Google Drive, and Papermark (document view analytics). A well-organized Google Drive folder is enough at seed.

### Failure Modes (Due Diligence)

| Mistake | Consequence |
|---------|-------------|
| FM.FR.012: No data room before the first meeting | When the investor asks for it, a 2–3-week delay costs the company momentum. |
| FM.FR.013: Errors in the cap table | Errors raise a red flag, trigger deeper legal review, and can lead to rejection. |
| FM.FR.014: The company does not own its IP | This blocks the deal. Investors do not close without IP assignments. |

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
          → Term sheet (30-50% of due diligence cases)
            → Close (80-90% of term sheets)
```

**Key benchmark:** 5–10% conversion from the target list to close. To close one investor, plan for 10–20 first meetings and 100+ contacts in the pipeline.

### Pipeline Stages (CRM)

| Stage | Action | Typical timing |
|-------|--------|----------------|
| **1. Research** | Build a long list of 100–200 investors. Filter by stage, sector, check size, and geography. | 1–2 weeks |
| **2. Warm intro** | Ask for introductions through mutual contacts, portfolio companies, or LinkedIn. | Top priority: converts at 3–5x the rate of cold outreach |
| **3. Cold outreach** | Write a personalized three-sentence email: what you do, your traction, and your ask. | Response rate: 5–10% |
| **4. First meeting** | Allow 30 minutes. Aim for a second meeting, not a signed deal. | — |
| **5. Follow-up** | Send materials (deck, one-pager, metrics) within 24 hours. | — |
| **6. Deep dive** | Allow 60 minutes for a product demo, financial model review, and in-depth discussion of the team. | — |
| **7. Due diligence** | Give investors access to the data room, answer questions, and arrange reference calls. | 2–6 weeks |
| **8. Term sheet** | Negotiate the terms. | 1–2 weeks |
| **9. Close** | Finalize the legal documents. | 2–4 weeks |

### CRM for a Seed-Stage Startup

| Tool | Best for | Price |
|------|----------|-------|
| Google Sheets / Notion | Pre-seed, <50 contacts | Free |
| OpenVC CRM | Seed, fundraising-focused | Free |
| Visible.vc | Seed and later, investor updates and pipeline | $50+/month |
| HubSpot Startup | Scaling companies that need a full CRM | Free for startups |

### Failure Modes (Outreach)

| Mistake | Consequence |
|---------|-------------|
| FM.FR.015: Mass email without personalization | A reputation for spam and 0% conversion. |
| FM.FR.016: No strategy for warm introductions | Cold-only outreach converts at one-third to one-fifth the rate. |
| FM.FR.017: Fewer than 50 contacts in the pipeline | Too few contacts to close a round at typical conversion rates. |
| FM.FR.018: No follow-up within 24 hours | Investor interest decays exponentially. |

---

## 14. Case Studies: EdTech Seed Rounds 2024–2026

> Sources: Reach Capital, DreamXWeb, TechCrunch, Crunchbase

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

**MagicSchool AI** (K-12 AI tools)
- Raised $45M in 2025 and started as a Replit prototype
- Fastest-growing EdTech company in K-12
- Lesson: Build an MVP quickly and win teacher adoption. Funding follows traction.

**Jotit** (handwriting + digital learning)
- Raised a $10M seed round led by Owl Ventures in 2025
- Niche product combining handwriting recognition and learning
- Lesson: A niche focus and a strong lead investor help close a seed round.

**Duolingo** (public company benchmark)
- $1B+ ARR in 2025, 50M DAU, and 11.5M paid subscribers
- Released 148 new AI-powered courses in April 2025
- Lesson: Gamification, AI, and a large free tier can support profitability at 2% conversion.

### Patterns in Successful EdTech Seed Rounds, 2024–2026

1. **AI-native > AI-enhanced:** Products built around AI, rather than products that add AI as a Feature, receive twice the valuation.
2. **Measurable outcomes:** Show retention, learning gains, and time to competency rather than vanity metrics.
3. **Teacher and learner adoption first:** Build traction through word of mouth rather than paid marketing.
4. **Start with a niche, then expand:** Focus on a narrow market first. Expand after reaching PMF.

---

## 15. EdTech-Specific Requirements (2026)

> Sources: Qubit Capital, Educate-Me, WeAreFounders, Data-Mania

### 15.1. Pedagogical Market Fit (PMF-edu) Is Required

In 2026, EdTech venture capital firms use external learning scientists to assess product effectiveness. Startups that do not validate learning efficacy face **valuation discounts of 30–50%**.

**What investors require:**
- Pre- and post-tests with a control group
- Measurable learning outcomes rather than engagement metrics
- Pilot results: number of participants, percentage skill gain, and retention rate
- Teacher or instructor testimonials with qualitative and quantitative evidence

**Distinction:** PMF-edu ≠ PMF. See ECO.D.007.

### 15.2. Fundraising Timing — Seasonality

EdTech investors make most deals in **Q3, Q4, and early Q1** (July through December, plus January).

**Tactic:** Start outreach **at least 8 months before you run out of cash** to reach investors during peak dealmaking periods.

### 15.3. 2026 Trends: AI + Workforce Upskilling

Investors prioritize:
- **AI integration** that improves learning outcomes rather than simply wrapping ChatGPT
- **Job-aligned workforce upskilling**, including corporate training and reskilling
- **Active learning** through deliberate practice rather than content consumption

### 15.4. Seed and Series A Remain Strong as Mega-Rounds Cool

Global EdTech venture funding stabilized at $12.6B in 2026. Seed and Series A remain strong for companies with solid fundamentals. Mega-rounds ($50M+) slowed.

---

## 16. EdTech Unit Economics — Benchmarks (2026)

> Sources: WeAreFounders, Data-Mania, Averi.AI, Proven SaaS

| Metric | EdTech 2026 | SaaS average | Notes |
|--------|-------------|--------------|-------|
| **Monthly churn** | 9.6% | 3–5% | Highest among SaaS verticals: 38x the enterprise rate of 0.25% |
| **NRR** | >106% | >110% | NRR above 106% corresponds to 2.5x faster growth. |
| **Expansion revenue** | 40% of new ARR | 30% | Key to growth when churn is high |
| **CAC** | $1,143 average | $800–$1,200 | Education segment: $42 with a 3.8-month payback (best in class) |
| **LTV:CAC** | >3:1 | >3:1 | Healthy |
| **CAC payback** | 6.8 months median | 12 months | A 3.8-month payback in the education segment supports faster profitability. |
| **Visitor-to-trial conversion** | 10.3% | 7–10% | EdTech-specific benchmark |
| **Seed-to-Series A conversion** | 12% (2023) | — | Down from 41% in 2020. Evidence matters more than potential. |

**Failure modes:**
- FM.FR.019: Ignoring 9.6% churn in the financial model leads to unrealistic forecasts.
- FM.FR.020: Without an expansion revenue strategy, churn eats into growth.

---

## 17. TODO (Future Additions)

- [ ] Method: term sheet negotiation tactics
- [ ] Method: monthly and quarterly investor update Template
- [x] ~~SOTA: latest EdTech funding data for Q1 2026~~ → §15 + §16

---

> Method Card Template: `SPF/pack-template/03-methods/_method-card-template.md`.

