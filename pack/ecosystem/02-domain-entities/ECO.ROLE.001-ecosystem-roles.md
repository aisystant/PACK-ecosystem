---
created: 2026-03-24
id: ECO.ROLE.001
related:
- ECO.BC.001
- DP.ROLE.001
- DP.D.033
s2r_families:
- F0
status: active
title: 9 ecosystem actor subroles (S2R Matrix)
type: domain-entity
---

# ECO.ROLE.001: 9 ecosystem actor subroles (S2R Matrix)

> **Purpose:** Describe the nine positions from which an actor (a person or an agent) works on the ecosystem.
> **Principle:** A Role sets the context for a Session (DP.D.033). An actor switches between subroles. Each subrole defines a focus, questions, methods, and artifacts.

---

## S2R Matrix (Systems × Roles)

|  | **Entrepreneur** (Why?) | **Engineer** (How is it designed?) | **Manager** (How does it work?) |
|---|---|---|---|
| **Supersystem** | F1: Promotion | F2: Product | F3: PR/GR |
| **System of Interest** | F4: Vision | F5: Architecture | F6: Operations |
| **Creating System** | F7: Business | F8: Platform | F9: Team |

**Three axes:**
- **Role** (columns): the position I take — Entrepreneur (why?), Engineer (how is it designed?), or Manager (how does it work?)
- **System** (rows): what I look at — the Supersystem (the market and society), the System of Interest (the ecosystem), or the Creating System (our team or company)
- **Intersection** = a subrole with a distinct focus

---

## F1: Promotion (Entrepreneur × Supersystem)

**Focus:** How potential participants and Stakeholders discover the ecosystem.

**Key questions:**
- Who is our audience, and where do we find them?
- Which acquisition channels work?
- What are our customer acquisition cost (CAC) and customer lifetime value (LTV)?
- How do we position ourselves against competitors?

**Typical artifacts:**
- Go-to-Market Strategy (GTM)
- Content plan, acquisition funnel
- Positioning and messaging

**Typical DP roles for this work:** R4 Author, R21 Publisher

**Pack methods:** ECO.M.003 (Jobs-to-be-Done + Value Proposition Canvas Integration), ECO.M.004 (Go-to-Market Strategy (GTM)), ECO.M.017 (Ecosystem-Led Growth (ELG))

---

## F2: Product (Engineer × Supersystem)

**Focus:** How users see the ecosystem as a product: what they get and which Problem it solves.

**Key questions:**
- Have we achieved Product-Market Fit?
- Which metrics confirm that users get value? (Retention, NPS, activation)
- What pricing model do we use? (Freemium, subscription, usage-based)
- How does our product differ from competing products?

**Typical artifacts:**
- Product brief, feature prioritization
- Pricing model, pricing tiers
- Public Roadmap for users

**Typical DP roles for this work:** R5 Architect (where F2 overlaps with F5)

**Pack methods:** ECO.M.002 (Canvas Selection Method), ECO.M.010 (Product-Market Fit Measurement), ECO.M.011 (Pricing Strategy (Freemium, Tiered, Usage-Based)), ECO.SOTA.002 (Freemium Models in EdTech (2025-2026)), ECO.SOTA.005 (EdTech Product Metrics & Benchmarks (2025-2026))

---

## F3: PR/GR (Manager × Supersystem)

**Focus:** Manage relationships with external Stakeholders: partners, regulators, the media, and investors after a deal closes.

**Key questions:**
- Who are the key Stakeholders, and what do they expect?
- Which regulatory Requirements affect the ecosystem?
- How do we maintain our reputation and earn trust?
- How do we structure our partnerships?

**Typical artifacts:**
- Stakeholder map
- Partnership agreements
- Compliance checklists, reports for regulators
- Press releases, case studies

**Typical DP roles for this work:** M1 Ecosystem Developer

**Pack methods:** ECO.M.014 (Stakeholder Communication (investors, partners, regulators)), ECO.D.006 (PR ≠ Marketing ≠ GR), ECO.SOTA.006 (EdTech Regulatory Landscape (2025-2026))

---

## F4: Vision (Entrepreneur × System of Interest)

**Focus:** Why the ecosystem exists, where it is going, and what value it provides to society.

**Key questions:**
- What is the ecosystem's mission?
- What are the TAM, SAM, and SOM?
- What gives us a lasting strategic advantage (a moat)?
- What will the ecosystem look like in 3–5 years?

**Typical artifacts:**
- Vision document
- Product Strategy
- Lean Canvas / Business Model Canvas
- TAM / SAM / SOM estimates

**Typical DP roles for this work:** R1 Strategist, R17 Strategist (interactive)

**Pack methods:** ECO.M.002 (Canvas Selection Method), ECO.M.003 (Jobs-to-be-Done + Value Proposition Canvas Integration), ECO.M.005 (Market Sizing: TAM / SAM / SOM), ECO.M.006 (Product Strategy), ECO.M.018 (Platform Design Toolkit (Boundaryless)), ECO.D.004 (Vision ≠ Strategy ≠ Roadmap)

---

## F5: Architecture (Engineer × System of Interest)

**Focus:** How the ecosystem fits together: which Subsystems it contains, how they connect, and what makes Transitions seamless.

**Key questions:**
- Which Subsystems make up the ecosystem?
- How do we make Transitions seamless?
- How do we distinguish the Platform, the product, and the ecosystem?
- Which Integration patterns do we use?

**Typical artifacts:**
- Ecosystem Architecture map
- Description of Transitions and connections between Components
- Ecosystem-level Architecture Decision Records (ADRs)
- Seamlessness map

**Typical DP roles for this work:** R5 Architect

**Pack methods:** ECO.M.007 (Ecosystem Design (API-first, Platform Thinking)), ECO.D.005 (Platform ≠ Product ≠ Ecosystem), ECO.SOTA.003 (Platform Business Models (2025-2026))

**Ontology link:** This subrole uses the concepts from ECO.BC.001 directly: Component, Transition, and Seamlessness.

---

## F6: Operations (Manager × System of Interest)

**Focus:** How the ecosystem runs day to day: health metrics, feedback, and Optimization.

**Key questions:**
- Which metrics track ecosystem health? (Engagement, retention, NPS, churn)
- How do participants give feedback?
- Where do bottlenecks and losses occur?
- How do we quantify Seamlessness?

**Typical artifacts:**
- Dashboard of ecosystem metrics
- Monthly or quarterly ecosystem health report
- Map of friction points
- Process for handling feedback

**Typical DP roles for this work:** R10 Statistician, R11 Troubleshooter

**Pack methods:** ECO.M.012 (Ecosystem Health Metrics), ECO.M.013 (Feedback Loops), ECO.FM.002 (Ecosystem Operational Failure Modes)

---

## F7: Business (Entrepreneur × Creating System)

**Focus:** How we fund and scale the ecosystem: business model, Fundraising, and unit economics.

**Key questions:**
- What is our business model? How do we make money?
- What are our unit economics? (CAC, LTV, payback period)
- How do we raise capital? (Bootstrapping, SAFE, equity round)
- What does our financial model show for the next 3–5 years?

**Typical artifacts:**
- Bottom-up financial model
- Pitch deck, one-pager, elevator pitch
- Term sheet, SAFE agreement
- Unit economics dashboard

**Typical DP roles for this work:** R1 Strategist, R17 Strategist (interactive)

**Pack methods:** ECO.M.001 (Fundraising), ECO.M.002 (Canvas Selection Method), ECO.M.019 (Revenue-Based Financing (RBF) and Alternatives to VC)
**Pack Distinctions:** ECO.D.001 (SAFE vs Note vs Priced), ECO.D.002 (Lean vs BMC)
**Pack SOTA:** ECO.SOTA.001 (EdTech Seed Funding Environment (2024-2026)), ECO.SOTA.002 (Freemium Models in EdTech (2025-2026))

---

## F8: Platform (Engineer × Creating System)

**Focus:** What we use to build the ecosystem: tools, Infrastructure, and build vs buy decisions.

**Key questions:**
- What do we build ourselves, what do we buy, and what do we get from partners?
- What is the technical Architecture of the Creating System?
- How do we support the team's Developer Experience?
- Which automation tools do we use?

**Typical artifacts:**
- Technology radar / ADRs for tool choices
- Build vs buy decisions
- Technology stack map
- Infrastructure diagram

**Typical DP roles for this work:** R5 Architect, R6 Coder

**Pack methods:** ECO.M.008 (Build vs Buy vs Partner Decision Framework), ECO.M.009 (Developer Experience (DX) and Integration Patterns), ECO.SOTA.004 (Composable Architecture & Low-Code/No-Code Ecosystem Tools (2025-2026))

**Link to PACK-digital-platform:** F8 describes tool choices at the ecosystem level. DP covers implementation details.

---

## F9: Team (Manager × Creating System)

**Focus:** Who builds the ecosystem: team composition, Competencies, hiring, and culture.

**Key questions:**
- What is the smallest team we need at this stage?
- Which Competencies are critical?
- How do we attract talent? (Founder-Market Fit, co-founders, advisors)
- How does the team work and make decisions?

**Typical artifacts:**
- Org chart / team composition plan
- Hiring plan by stage
- Founder-Market Fit self-assessment
- Culture document / operating principles

**Typical DP roles for this work:** M1 Ecosystem Developer

**Pack methods:** ECO.M.015 (Team Composition for Seed-Stage Startup), ECO.M.016 (Founder-Market Fit Assessment), ECO.SOTA.007 (Remote-First Team Building (2025-2026))

---

## How to use the subroles

### Context switching

An actor takes on a subrole when they start work on a topic in that family. For example:
- “I am preparing an investor pitch” → F7 (Business) + F4 (Vision)
- “I am analyzing why users leave” → F6 (Operations) + F2 (Product)
- “I am designing an Integration for a new Component” → F5 (Architecture) + F8 (Platform)

### Multi-tagging

A task often spans two or three families. The s2r_families field in the frontmatter supports multiple tags.

### Link to DP roles (cross-pack)

ECO subroles describe **the perspective** an actor takes on the ecosystem. DP roles describe **who performs** the work on the IWE Platform. A person in R1 (Strategist) can work from F4 (Vision) or F7 (Business), depending on the task.

**These are independent dimensions, not a hierarchy:**
- ECO subrole = **what** I investigate or create (the ecosystem Domain)
- DP role = **how** I do it (Platform tools and processes)

