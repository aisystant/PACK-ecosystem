---
created: 2026-03-24
id: ECO.M.018
last_updated: 2026-07-23
related:
- ECO.M.007
- ECO.M.002
- ECO.D.005
- ECO.M.006
s2r_families:
- F4
- F5
source: Simone Cicero / Boundaryless PDT Framework, Boundaryless Ecosystem Canvas,
  Boundaryless Flywheel Sketching, McKinsey Ecosystem Strategy, Wardley Maps
status: active
title: Platform Design Toolkit (Boundaryless)
type: method
---

# ECO.M.018: Platform Design Toolkit (Boundaryless)

> **Purpose:** A set of canvas tools for designing an ecosystem strategy, from identifying participants to designing a flywheel and identifying control points. The toolkit is for platforms and ecosystems, not standalone products.

---

## 1. Definition

Platform Design Toolkit (PDT) is a methodology and a set of canvases for designing platform and ecosystem strategies. Simone Cicero and the Boundaryless team developed it.

**Distinction:** PDT ≠ Lean Canvas / BMC. Lean Canvas and BMC help design the business model for *one product*. PDT helps design a *system of interactions* among several types of participants.

**Source:** [boundaryless.io/pdt-framework](https://www.boundaryless.io/pdt-framework/)

---

## Forces

_(Optional) What competing pressures does the method balance?_

| Force | Tension |
|-------|---------|
| Number of participant types (coverage) ↔ manageable governance | PDT limits Entities to five types (§2.2 Platform Strategy Model Canvas), but the IWE ecosystem includes more actors (§5 Ecosystem Canvas). Expanding coverage makes governance harder (FM.PDT.005). |
| Flywheel growth ↔ protection through control points | Flywheel Sketching (§2.3) helps design self-reinforcing growth. Without Wardley control point analysis (§2.4, §5 Control Points), competitors can easily copy the growth model (FM.PDT.003). |
| One-time canvas exercise ↔ ongoing ecosystem evolution | A canvas captures a snapshot when the team creates it (§2.1–2.3), but components mature over time (§5 Control Points table: LMS is “Custom/Product” and AI is “Product/Commodity”). A static artifact becomes outdated (FM.PDT.004). |

## 2. PDT Components

### 2.1 Ecosystem Canvas

Map all ecosystem participants and the value they exchange.

| Element | Question | Example (IWE) |
|---------|----------|---------------|
| **Peer Consumers** | Who consumes value? | Students, practitioners |
| **Peer Producers** | Who creates value? | Mentors, content authors |
| **Partners** | Who strengthens the platform? | LMS, AI providers |
| **Value Exchanges** | What do participants exchange? | Knowledge ↔ money, content ↔ reputation |
| **Channels** | Which channels support the exchange? | Bot, LMS, Club |

### 2.2 Platform Strategy Model Canvas

Describe how the platform creates and captures value at the strategic level.

| Block | Content |
|-------|---------|
| **Arena** | JTBD at the ecosystem level, not for a single product |
| **Entities** | Participant types (up to five) |
| **Value Propositions** | A separate value proposition for each participant type |
| **Interactions** | Key interactions among participants |
| **Channels & Context** | How and where interactions take place |
| **Governance** | Rules, trust, and quality control |
| **Key Metrics** | A North Star metric and metrics for each side |

### 2.3 Flywheel Sketching Canvas

Visualize a self-reinforcing growth loop.

```
More students → More data for the Digital Twin →
  → Better personalization → Better outcomes →
    → More word-of-mouth referrals → More students → ...
```

**Rule:** The flywheel must include a cross-side network effect: participants on one side create value for participants on another.

### 2.4 Wardley Maps (Integrated Layer)

Map the value chain from a user need to the components that serve it. Show each component's maturity (genesis → custom → product → commodity).

**Use in PDT:** Identify control points: components that provide a strategic advantage if you own them.

---

## 3. PDT Process (5 Steps)

| Step | Action | Canvas |
|------|--------|--------|
| 1 | **Arena Definition** | Define the JTBD at the ecosystem level |
| 2 | **Ecosystem Mapping** | Ecosystem Canvas: map participants and value exchanges |
| 3 | **Strategy Design** | Platform Strategy Model: define value propositions for each side and governance |
| 4 | **Flywheel Design** | Flywheel Sketching: design a self-reinforcing loop |
| 5 | **Control Point Analysis** | Wardley Map: identify where you have a strategic advantage |

---

## 4. PDT vs. Other Canvas Tools

| | Lean Canvas | BMC | PDT |
|---|---|---|---|
| **Scope** | One product | One business | An ecosystem (N participants) |
| **Sides** | One (customer) | One (customer + partners) | Three to five participant types |
| **Network effects** | No | No | Built in (cross-side and same-side) |
| **Flywheel** | No | No | Yes |
| **Control points** | No | No | Yes (Wardley Maps) |
| **When to use** | A single product before product-market fit | Business model design | Platform or ecosystem strategy |

---

## 5. Application to IWE

### Ecosystem Canvas (IWE)

| Role | Who | Value received | Value created |
|------|-----|----------------|---------------|
| **Consumer** | Students, practitioners | Knowledge, skills, certification, community | Data, feedback, payments |
| **Producer** | Mentors, authors | Income, reputation, teaching practice | Content, mentoring, expertise |
| **Partner (tech)** | AI providers, LMS | Distribution, data | Infrastructure, AI capabilities |
| **Partner (content)** | Universities, experts | A distribution platform | Courses, methodologies |
| **Platform** | IWE team | — | Orchestration, a seamless experience, governance |

### Control Points (Wardley)

| Component | Maturity | Control? |
|-----------|----------|----------|
| Systems thinking methodology | Genesis/Custom | ✅ **Core differentiator** |
| Digital Twin | Custom | ✅ **Proprietary data moat** |
| LMS (Aisystant) | Custom/Product | ⚠️ Partial |
| AI/LLM | Product/Commodity | ❌ Buy/Partner |
| Community (Discourse) | Commodity | ❌ Buy |
| Identity (Ory) | Commodity | ❌ Buy |

---

## Bias-Annotation

_(Optional) Where does the practitioner's attention tend to drift? Section 7 describes what goes wrong. This section describes what draws attention away._

| Bias | Direction of distortion |
|------|--------------------------|
| Filling out canvases instead of returning to the Arena | Practitioners focus on the details of the Ecosystem, Strategy, and Flywheel canvases (§2.1–2.3). They lose sight of Arena Definition (§3, step 1): the ecosystem-level JTBD question the canvases should help answer. |
| Overvaluing visible control points and undervaluing the genesis component | During Control Point Analysis (§2.4, §5), practitioners overestimate how defensible familiar Custom/Product components are, such as the LMS in the table above. They undervalue the systems thinking methodology. It is harder to demonstrate, but it is a genuine control point. |
| Valuing the number of participants over the connections between them | Practitioners focus on completing the list of participant types (§2.2, Entities, up to five) instead of finding cross-side network effects (§2.3, Flywheel). Expanding the list distracts from what makes PDT valuable (§4 table). |

## 6. How PDT Relates to McKinsey Ecosystem Strategy

McKinsey complements PDT at the strategic level:
- **Horizontal mapping:** Map all ecosystem participants in a single value chain.
- **Vertical mapping:** Map how deeply the platform integrates with each participant.
- **Control points:** Ask not just “What is unique to us?” but “Which positions in the value chain can we control?”
- **Governance:** Use Onboarding → Certification → Tiered compliance for partners.

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.PDT.001 | Use Lean Canvas for an ecosystem | The canvas misses multi-sided dynamics and network effects. |
| FM.PDT.002 | Use an Ecosystem Canvas without a flywheel | The map stays static and does not show how growth reinforces itself. |
| FM.PDT.003 | Design a flywheel without control points | Competitors can copy the growth model. |
| FM.PDT.004 | Treat the canvas as a one-time exercise | The canvas becomes outdated as the ecosystem changes. |
| FM.PDT.005 | Include too many participant types (>5) | The ecosystem becomes too complex to manage. |

---

> 23 July 2026 — The card moved to an expanded format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

