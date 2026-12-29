---
created: 2026-03-24
id: ECO.M.015
last_updated: 2026-07-23
related:
- ECO.M.016
- ECO.SOTA.007
s2r_families:
- F9
source: Andrew Chen Seed Team, Dover First 5 Hires 2026, Dover Seed Hiring 2025, DBB
  MVP Team Guide, Octopus Ventures Pre-Seed Teams, Dover Hiring Trends 2026
status: active
title: Team Composition for Seed-Stage Startup
type: method
---

# ECO.M.015: Team Composition for Seed-Stage Startup

> **Purpose:** This method helps seed-stage startups decide whom to hire, in what order, and what to look for in each hire.

---

## 1. Principle

At the seed stage, each new team member can represent roughly 20% of the company. Hiring shapes the company's pace, culture, and direction. A bad hire at this stage can threaten the company's survival.

**2025–2026 principle:** Runway is limited, so every hire matters. Think 12–18 months ahead and hire people who can grow into future roles.

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Rapid headcount growth ↔ culture and coordination costs | Section 2 calls for filling five core roles quickly, but hiring too fast leads to FM.TC.001. |
| Using AI to stay lean ↔ filling gaps by hiring | The 2026 state-of-the-art assessment in Section 4 estimates that AI helps one engineer do the work of two or three. This lets the team stay small for longer, but the pressure to hire for every gap remains strong (see FM.TC.006). |
| Enough experience to take ownership ↔ too senior for seed-stage realities | Section 3 calls for growth potential: enough experience to take ownership and a willingness to do hands-on work. The line between that profile and the corporate VP or C-level antipattern is thin (see “What to avoid” in Section 3). |

## 2. The First Five Hires

> The order depends on the skills the founders already bring.

### Priority 1: Fill the Biggest Gap

| Founder profile | First hire |
|------|-------------|
| Technical (can code full-time) | First nontechnical hire (marketing or sales) |
| Nontechnical | **Engineer #1** (the most critical hire) |
| Solo | **Co-founder** or senior generalist |

### Priorities 2–5: Build the Core Team

| # | Role | Profile | Why |
|---|------|---------|-------|
| 2 | **Engineer #2** | Full-stack engineer focused on shipping | Parallel development and code review |
| 3 | **Growth / Marketing** | T-shaped, with content and analytics skills | Inbound pipeline, SEO, and community |
| 4 | **Product / Design** | UX researcher and designer | User interviews, prototyping, and the design system |
| 5 | **Ops / CS** | Process-oriented generalist | Customer success, operations, and coordination across functions |

### Sales vs. Marketing: Decision Rule

- **ACV above $50K** (enterprise sales cycle with multiple demos) → **Salesperson** first
- **ACV below $10K** (self-service sign-up with a credit card) → **Marketing** first

---

## 3. Seed-Stage Hiring Profile

### What to Look For

| Quality | Why It Matters |
|----------|----------------|
| **Execution-oriented** | The team needs people who deliver results right away, not people who only discuss ideas. |
| **Comfortable with ambiguity** | Without established processes or a roadmap, people need to figure out what to do as they go. |
| **T-shaped** | People need depth in one area and enough breadth to help in others. |
| **Mission-aligned** | Startup work is demanding and takes time. Commitment to the mission helps retain people. |
| **Growth potential** | Look for team lead or director-level candidates who can take ownership and still do hands-on work. |

### What to Avoid

| Antipattern | Why It Is Risky |
|-------------|---------------|
| Corporate VP or C-level executive | They are used to resources and processes the startup does not have. |
| Idea person who does not execute | Ideas are plentiful. People who can execute are not. |
| Narrow specialist | Seed-stage teams need generalists. |
| Culture fit without the necessary skills | Good people without the right skills slow the team down. |

---

## 4. Hiring Models

| Model | When to Use It | Cost | Risk |
|--------|-------|-----------|------|
| **Full-time** | Core roles (engineering, product) | High (salary + equity) | Low (strong commitment) |
| **Fractional** | Specialized roles (recruiting, CFO, legal) | Medium (hourly) | Medium |
| **Contract** | Short bursts of work (design sprint, content) | Medium | Medium (no ongoing ownership) |
| **AI-augmented** | Repetitive tasks (code generation, content, analytics) | Low | Low (AI supports people rather than replacing them) |

### State of the Art in 2026: AI as a “Team Member”

With AI tools such as Claude Code, Cursor, and Copilot, one engineer can deliver the output of two or three. This means:

- The team can stay lean for longer, with two or three engineers instead of five to seven.
- The team can make its first nonengineering hires earlier.
- A fractional hire supported by AI can outperform a mediocre full-time hire.

---

## 5. Seed-Stage Organizational Structure

```
Founder(s)
├── Engineering (2-3)
├── Growth/Marketing (1)
├── Product/Design (1, often a founder)
└── Ops/CS (1, often a founder)
```

**No dedicated roles:** Management, HR, QA, or DevOps. Engineers handle QA and DevOps with CI/CD and AI.  
**Decisions:** The founder handles everything they do not delegate and leads decision-making.

---

## 6. Application to IWE

| Role | Current Setup | Need |
|------|---------|------------|
| Founder/Strategist | Pilot | ✅ |
| Engineering | AI-augmented (Claude Code) | ⚠️ Engineer #1 when scaling |
| Community/Ops | Club and bot | ⚠️ Community manager as the community grows |
| Content/Growth | Founder-led | ⚠️ Content or growth hire during the go-to-market rollout |
| Product/UX | Founder-led | Later (Series A) |

---

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. `## 7. Failure modes` covers what goes wrong. This section covers where attention shifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Treating hiring as progress in itself | Attention shifts to “Who should we hire next?” (Section 2) and away from “Do we need to hire if AI can cover the gap?” (Section 4). The team fills the role before testing the alternative. |
| Overvaluing pedigree and undervaluing comfort with ambiguity | A résumé or a big-name employer is easier to assess at a glance than how well a candidate handles ambiguity (Section 3). Attention shifts to the visible status signal. |
| Overvaluing speed and undervaluing equity structure | Attention shifts from “What does the new hire get?” (Section 7, FM.TC.004) to “How quickly can we fill the role?” |

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|--------|-------------|
| FM.TC.001 | Hire too many people too fast | Burn rate and coordination costs rise, and the culture weakens. |
| FM.TC.002 | Hire someone too senior (such as a VP from a large company) | Expectations do not match reality, and the hire leaves soon. |
| FM.TC.003 | Hire only friends | Skill gaps and groupthink persist, and the team avoids difficult conversations. |
| FM.TC.004 | Offer no equity to early hires | Early hires have no stake in the company's success, which encourages a mercenary culture. |
| FM.TC.005 | Hire before product-market fit | The team scales something that does not work. |
| FM.TC.006 | Ignore what AI can do | The team hires twice as many people when half as many with AI would suffice. |

---

> On 23 July 2026, this card moved to the expanded format with Forces and Bias-Annotation. Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

