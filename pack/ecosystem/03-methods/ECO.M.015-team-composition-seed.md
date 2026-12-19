---
created: 2026-03-24
id: ECO.M.015
last_updated: 2026-07-23
related:
- ECO.M.016
- ECO.SOTA.007
s2r_families:
- F9
status: active
title: Team Composition for Seed-Stage Startup
type: method
---

# ECO.M.015: Team Composition for Seed-Stage Startup

> **Purpose:** A Method for determining the best team composition at the seed stage: whom to hire, in what order, and what to look for.

---

## 1. Principle

At the seed stage, each new hire represents about 20% of the company. Hiring determines speed, culture, and direction. A bad hire at this stage can threaten the company's survival.

**2025–2026 principle:** Runway is limited, so every hire matters. Think 12–18 months ahead and hire people who can grow into future roles.

---

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Headcount growth ↔ culture and coordination costs | §2, “Build the core team,” calls for filling five roles quickly, but hiring too fast leads to FM.TC.001. |
| Using AI to stay lean ↔ hiring to fill gaps | In §4, “SOTA 2026,” one engineer with AI tools can produce the output of two or three. This lets the team stay small longer, but the pressure to hire someone for every gap remains strong (see FM.TC.006). |
| Senior enough to take ownership ↔ too senior for seed-stage work | §3 looks for “Growth potential”: enough experience to take ownership, but still willing to do hands-on work. The line between this profile and the “Corporate VP or C-level executive” antipattern in §3, “What to avoid,” is thin. |

## 2. The First Five Hires

> The order depends on the capabilities the founders already have.

### Priority 1: Fill the biggest gap

| If the founder is... | First hire |
|------|-------------|
| Technical (can code full-time) | A nontechnical hire in marketing or sales |
| Nontechnical | **Engineer #1** (the most critical hire) |
| Solo | **Co-founder** or senior generalist |

### Priorities 2–5: Build the core team

| # | Role | Profile | Why |
|---|------|---------|-------|
| 2 | **Engineer #2** | Full-stack, focused on shipping | Parallel development and code review |
| 3 | **Growth / Marketing** | T-shaped, with content and analytics skills | Inbound pipeline, SEO, and community |
| 4 | **Product / Design** | UX researcher and designer | User interviews, prototypes, and the design system |
| 5 | **Ops / CS** | Process-oriented generalist | Customer success, operations, and coordination across roles |

### Sales vs. Marketing: Decision Rule

- **ACV >$50K** (enterprise sales cycle with multiple demos) → **Salesperson** first
- **ACV <$10K** (self-service sign-up by credit card) → **Marketing** first

---

## 3. Seed-Stage Hiring Profile

### What to look for

| Quality | Why it matters |
|----------|----------------|
| **Execution-oriented** | The team needs people who deliver results right away, not people who only discuss ideas. |
| **Comfortable with ambiguity** | There are no processes or Roadmap. People need to figure out what to do. |
| **T-shaped** | People need depth in one area and enough breadth to cover others. |
| **Mission-aligned** | Building a startup is hard and takes time. Motivation helps people stay. |
| **Growth potential** | Look for team lead or director potential: enough experience to take ownership and a willingness to do hands-on work. |

### What to avoid

| Antipattern | Why it is risky |
|-------------|---------------|
| Corporate VP or C-level executive | They are used to resources and processes the startup does not have. |
| “Idea person” who does not execute | Ideas are plentiful. People who can execute are scarce. |
| Narrow specialist | Seed-stage startups need generalists. |
| Culture fit without the necessary Skills | Good people who lack the necessary Skills slow the team down. |

---

## 4. Hiring Models

| Model | When to use it | Cost | Risk |
|--------|-------|-----------|------|
| **Full-time** | Core roles (engineering, product) | High (salary + equity) | Low (strong commitment) |
| **Fractional** | Specialized roles (recruiting, CFO, legal) | Medium (hourly) | Medium |
| **Contract** | Short bursts of work (design Sprint, content) | Medium | Medium (no ongoing ownership) |
| **AI-augmented** | Repetitive tasks (code generation, content, analytics) | Low | Low (AI supports staff rather than replacing them) |

### SOTA 2026: AI as a “team member”

With AI tools such as Claude Code, Cursor, or Copilot, one engineer can produce the output of two or three. This means:
- The team can stay lean longer, with 2–3 engineers instead of 5–7.
- The team can make its first non-engineering hires sooner.
- A fractional specialist with AI support can deliver more than a mediocre full-time hire.

---

## 5. Seed-Stage Organizational Structure

```
Founder(s)
├── Engineering (2-3)
├── Growth/Marketing (1)
├── Product/Design (1, often a founder)
└── Ops/CS (1, often a founder)
```

**No dedicated managers, HR, QA, or DevOps staff:** Engineers handle QA and DevOps with CI/CD and AI tools.
**Decisions:** The founder handles anything they have not delegated and leads decision-making.

---

## 6. Applying the Method to IWE

| Role | Current coverage | Need |
|------|---------|------------|
| Founder/Strategist | Tseren | ✅ |
| Engineering | AI-augmented (Claude Code) | ⚠️ Engineer #1 when scaling |
| Community/Ops | Club and bot | ⚠️ Community manager as the community grows |
| Content/Growth | Founder-led | ⚠️ Content/growth hire at go-to-market |
| Product/UX | Founder-led | Later (Series A) |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. This section does not duplicate `## 7. Failure modes`: that section describes what goes wrong, while this one describes what gets the attention._

| Bias | Direction of distortion |
|------|--------------------------|
| Treating hiring as progress in itself | Attention shifts to “Who should we hire next?” (§2) and away from “Do we need another person if AI can cover the gap?” (§4). The team fills the role before testing the alternative. |
| Overvaluing pedigree and undervaluing comfort with ambiguity | A candidate's résumé or big-company background is easier to assess at a glance than their ability to work with ambiguity (§3). Attention shifts to the visible status signal. |
| Overvaluing speed and undervaluing equity structure | Attention shifts from “What does the new hire receive?” (§7, FM.TC.004) to “How quickly can we fill the role?” |

---

## 7. Failure modes

| ID | Error | Consequence |
|----|--------|-------------|
| FM.TC.001 | Hire too many people too fast | Higher burn rate, higher coordination costs, and a weaker culture |
| FM.TC.002 | Hire someone too senior (a VP from a large company) | The role does not meet their expectations, so they leave quickly |
| FM.TC.003 | Hire only friends | Skill gaps, groupthink, and avoidance of difficult conversations |
| FM.TC.004 | Offer no equity to early hires | Early hires have no stake in the outcome, which encourages a mercenary culture |
| FM.TC.005 | Hire before product-market fit | The team scales what does not work |
| FM.TC.006 | Ignore AI leverage | The team hires twice as many people as it needs with AI support |

---

> 2026-07-23 — The Method card moves to an expanded format (Forces + Bias-Annotation). Reference Template: `SPF/pack-template/03-methods/_method-card-template.md`.

