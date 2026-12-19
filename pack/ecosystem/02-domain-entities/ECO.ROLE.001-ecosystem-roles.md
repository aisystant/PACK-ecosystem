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

# ECO.ROLE.001: 9 ecosystem actor subroles

> **Purpose:** Describe the 9 positions from which an actor (a person or an agent) works on the ecosystem.
> **Principle:** A Role sets the context for a Session (DP.D.033). An actor switches between subroles. Each subrole defines a focus, questions, Methods, and Artifacts.

---

## S2R Matrix (Systems × Roles)

|  | **Entrepreneur** (Why?) | **Engineer** (How is it designed?) | **Manager** (How does it work?) |
|---|---|---|---|
| **Supersystem** | F1: Promotion | F2: Product | F3: PR/GR |
| **System of Interest** | F4: Vision | F5: Architecture | F6: Operations |
| **Creation System** | F7: Business | F8: Platform | F9: Team |

**Three dimensions:**
- **Role** (columns): the position I act from — Entrepreneur (why?), Engineer (how is it designed?), or Manager (how does it work?)
- **System** (rows): what I look at — the Supersystem (market and society), the System of Interest (ecosystem), or the Creation System (our team or company)
- **Intersection** = a subrole with a distinct focus

---

## F1: Promotion (Entrepreneur × Supersystem)

**Focus:** How the ecosystem gets noticed by potential participants and Stakeholders.

**Key questions:**
- Who is our audience, and where can we reach them?
- Which acquisition channels work?
- What are our customer acquisition cost (CAC) and customer lifetime value (LTV)?
- How do we position ourselves against competitors?

**Typical Artifacts:**
- Go-to-Market (GTM) Strategy
- Content plan and acquisition funnel
- Positioning and messaging

**Typical DP Roles for this work:** R4 Author, R21 Publisher

**Pack Methods:** ECO.M.003 (JTBD), ECO.M.004 (Go-to-Market Strategy), ECO.M.017 (Ecosystem-Led Growth)

---

## F2: Product (Engineer × Supersystem)

**Focus:** How people outside the ecosystem see it as a product: what users get and what Problem it solves for them.

**Key questions:**
- Does the product have Product-Market Fit?
- Which metrics confirm its value? (retention, NPS, activation)
- What pricing model do we use? (freemium, subscription, usage-based)
- How does the product differ from competing products?

**Typical Artifacts:**
- Product brief and Feature prioritization
- Pricing model and pricing tiers
- Roadmap (public, for users)

**Typical DP Roles for this work:** R5 Architect (where this work overlaps with F5)

**Pack Methods:** ECO.M.002 (Canvas Selection), ECO.M.010 (PMF Measurement), ECO.M.011 (Pricing Strategy), ECO.SOTA.002 (Freemium), ECO.SOTA.005 (EdTech Product Metrics)

---

## F3: PR/GR (Manager × Supersystem)

**Focus:** Managing relationships with external Stakeholders: partners, regulators, the media, and investors after a deal closes.

**Key questions:**
- Who are our key Stakeholders, and what do they expect?
- Which regulatory Requirements affect the ecosystem?
- How do we maintain our reputation and earn trust?
- How do we structure our partnerships?

**Typical Artifacts:**
- Stakeholder map
- Partnership agreements
- Compliance checklists and reports for regulators
- Press releases and case studies

**Typical DP Roles for this work:** M1 Ecosystem Developer

**Pack Methods:** ECO.M.014 (Stakeholder Communication), ECO.D.006 (PR ≠ Marketing ≠ GR), ECO.SOTA.006 (EdTech Regulatory Landscape)

---

## F4: Vision (Entrepreneur × System of Interest)

**Focus:** Why the ecosystem exists, where it is headed, and what value it brings to society.

**Key questions:**
- What is the ecosystem's mission?
- What are our TAM, SAM, and SOM?
- What is our strategic advantage (moat)?
- What do we expect the ecosystem to look like in 3–5 years?

**Typical Artifacts:**
- Vision document
- Product strategy
- Lean Canvas / Business Model Canvas
- TAM/SAM/SOM Assessment

**Typical DP Roles for this work:** R1 Strategist, R17 Strategist (interactive)

**Pack Methods:** ECO.M.002 (Canvas Selection), ECO.M.003 (JTBD+VPC), ECO.M.005 (TAM/SAM/SOM), ECO.M.006 (Product Strategy), ECO.M.018 (Platform Design Toolkit), ECO.D.004 (Vision ≠ Strategy ≠ Roadmap)

---

## F5: Architecture (Engineer × System of Interest)

**Focus:** How we structure the ecosystem: which Subsystems it contains, how they connect, and how we make transitions seamless.

**Key questions:**
- Which Subsystems make up the ecosystem?
- How do we make transitions seamless?
- What counts as the Platform, the product, or the ecosystem? (Distinction)
- Which Integration patterns do we use?

**Typical Artifacts:**
- Ecosystem Architecture map
- Description of Transitions and connections between Components
- Ecosystem-level Architecture Decision Records (ADRs)
- Seamlessness Map

**Typical DP Roles for this work:** R5 Architect

**Pack Methods:** ECO.M.007 (Ecosystem Design), ECO.D.005 (Platform ≠ Product ≠ Ecosystem), ECO.SOTA.003 (Platform Business Models)

**Link to the Ontology:** Uses three concepts from ECO.BC.001 directly: Component, Transition, and Seamlessness.

---

## F6: Operations (Manager × System of Interest)

**Focus:** How the ecosystem runs day to day: health metrics, feedback, and Optimization.

**Key questions:**
- What metrics track ecosystem health? (engagement, retention, NPS, churn)
- How do we collect feedback from participants?
- Where do we encounter bottlenecks, and where do we lose participants?
- How do we quantify Seamlessness?

**Typical Artifacts:**
- Ecosystem metrics dashboard
- Health report (monthly or quarterly)
- Map of friction points
- Process for handling feedback

**Typical DP Roles for this work:** R10 Statistician, R11 Tuner

**Pack Methods:** ECO.M.012 (Ecosystem Health Metrics), ECO.M.013 (Feedback Loops), ECO.FM.002 (Operational Failure Modes)

---

## F7: Business (Entrepreneur × Creation System)

**Focus:** How we fund and scale the ecosystem: the business model, fundraising, and unit economics.

**Key questions:**
- What is our business model? How do we earn revenue?
- What are our unit economics? (CAC, LTV, payback period)
- How do we raise capital? (bootstrapping, SAFE, equity round)
- What does our financial model look like over the next 3–5 years?

**Typical Artifacts:**
- Bottom-up financial model
- Pitch deck, one-pager, and elevator pitch
- Term sheet and SAFE agreement
- Unit economics dashboard

**Typical DP Roles for this work:** R1 Strategist, R17 Strategist (interactive)

**Pack Methods:** ECO.M.001 (Fundraising), ECO.M.002 (Canvas Selection), ECO.M.019 (Revenue-Based Financing)
**Pack Distinctions:** ECO.D.001 (SAFE vs Note vs Priced), ECO.D.002 (Lean vs BMC)
**Pack SOTA:** ECO.SOTA.001 (EdTech Seed Funding), ECO.SOTA.002 (Freemium)

---

## F8: Platform (Engineer × Creation System)

**Focus:** How we build the ecosystem: tools, Infrastructure, and build-versus-buy decisions.

**Key questions:**
- What do we build ourselves, buy, or get from partners?
- What is the technical Architecture of the Creation System?
- How do we support the team's Developer Experience?
- Which automation tools do we use?

**Typical Artifacts:**
- Technology radar / ADRs for tool choices
- Build-versus-buy decisions
- Technology stack map
- Infrastructure diagram

**Typical DP Roles for this work:** R5 Architect, R6 Coder

**Pack Methods:** ECO.M.008 (Build vs Buy vs Partner), ECO.M.009 (Developer Experience), ECO.SOTA.004 (Composable Tools)

**Link to PACK-digital-platform:** F8 covers ecosystem-level tool decisions. DP covers implementation details.

---

## F9: Team (Manager × Creation System)

**Focus:** Who builds the ecosystem: team composition, Competencies, hiring, and culture.

**Key questions:**
- What is the smallest team we need at the current stage?
- Which Competencies are critical?
- How do we attract talent? (Founder-Market Fit, co-founders, advisors)
- How do we shape our culture and make decisions?

**Typical Artifacts:**
- Org chart / Team composition plan
- Hiring plan by stage
- Founder-Market Fit self-assessment
- Culture document / Operating principles

**Typical DP Roles for this work:** M1 Ecosystem Developer

**Pack Methods:** ECO.M.015 (Team Composition Seed), ECO.M.016 (Founder-Market Fit), ECO.SOTA.007 (Remote-First Teams)

---

## How to use the subroles

### Switching context

An actor takes on a subrole when they begin work on a topic in that family. For example:
- “I am preparing an investor pitch” → F7 (Business) + F4 (Vision)
- “I am analyzing why users leave” → F6 (Operations) + F2 (Product)
- “I am designing an Integration for a new Component” → F5 (Architecture) + F8 (Platform)

### Multi-tagging

A single task often spans 2–3 families. The s2r_families field in the frontmatter supports multiple tags.

### Link to DP Roles (cross-Pack)

ECO subroles describe **the perspective** an actor takes on the ecosystem. DP Roles describe **who performs** the work on the IWE Platform. A person in R1 (Strategist) can work from F4 (Vision) or F7 (Business), depending on the task.

**These are independent dimensions, not a hierarchy:**
- ECO subrole = **what** I investigate or create (the ecosystem Domain)
- DP Role = **how** I do it (the Platform's tools and processes)

