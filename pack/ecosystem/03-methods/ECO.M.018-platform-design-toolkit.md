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
status: active
title: Platform Design Toolkit (Boundaryless)
type: method
---

# ECO.M.018: Platform Design Toolkit (Boundaryless)

> **Purpose:** A set of canvas tools for designing ecosystem strategy, from identifying participants to designing a flywheel and identifying control points. It applies to platforms and ecosystems, not to a single product.

---

## 1. Definition

The Platform Design Toolkit (PDT) is a methodology and set of canvases for designing platform and ecosystem strategies. Its developers are Simone Cicero and the Boundaryless team.

**Distinction:** PDT ≠ Lean Canvas / BMC. Lean Canvas and BMC help design a business model for *one product*. PDT helps design a *system of interactions* among several types of participants.

---

## Forces

_(Optional) Competing pressures that the method balances._

| Force | Tension |
|-------|---------|
| Number of participant types (coverage) ↔ manageable governance | PDT limits Entities to five types (§2.2 Platform Strategy Model Canvas), but the IWE ecosystem includes more actors (§5 Ecosystem Canvas). Broader coverage makes governance harder (FM.PDT.005). |
| Flywheel growth ↔ protection through control points | Flywheel Sketching (§2.3) helps design self-reinforcing growth. Without Wardley control point analysis (§2.4, §5 Control Points), competitors can easily copy the growth loop (FM.PDT.003). |
| One-time canvas exercise ↔ ongoing ecosystem evolution | A canvas captures a snapshot (§2.1–2.3), but component maturity changes (§5 Control Points table: LMS is “Custom/Product,” AI is “Product/Commodity”). A static Artifact becomes outdated (FM.PDT.004). |

## 2. PDT Components

### 2.1 Ecosystem Canvas

Map all ecosystem participants and the value they exchange.

| Element | Question | Example (IWE) |
|---------|----------|---------------|
| **Peer Consumers** | Who consumes value? | Students, practitioners |
| **Peer Producers** | Who creates value? | Mentors, content authors |
| **Partners** | Who strengthens the Platform? | LMS, AI providers |
| **Value Exchanges** | What do participants exchange? | Knowledge ↔ money, content ↔ reputation |
| **Channels** | What channels do participants use to exchange value? | Bot, LMS, Club |

### 2.2 Platform Strategy Model Canvas

Describe how the Platform creates and captures value.

| Block | Content |
|-------|---------|
| **Arena** | JTBD at the ecosystem level, not at the single-product level |
| **Entities** | Participant types (up to five) |
| **Value Propositions** | A separate value proposition for each participant type |
| **Interactions** | Key interactions among participants |
| **Channels & Context** | How and where interactions happen |
| **Governance** | Rules, trust, and quality control |
| **Key Metrics** | North Star metric and metrics for each side |

### 2.3 Flywheel Sketching Canvas

Visualize a self-reinforcing growth loop.

```
More students → More data for the Digital Twin →
  → Better personalization → Better outcomes →
    → More word-of-mouth referrals → More students → ...
```

**Rule:** The flywheel must include a cross-side network effect: one side creates value for another.

### 2.4 Wardley Maps (Integrated Layer)

Map the value chain from the user's Need to the Components. Show each Component's maturity (genesis → custom → product → commodity).

**Use in PDT:** Identify control points: Components that provide a strategic advantage when you own them.

---

## 3. PDT Process (5 Steps)

| Step | Action | Canvas |
|------|--------|--------|
| 1 | **Arena Definition** | Define the JTBD at the ecosystem level |
| 2 | **Ecosystem Mapping** | Ecosystem Canvas: map participants and exchanges |
| 3 | **Strategy Design** | Platform Strategy Model: define value propositions for each side and set governance rules |
| 4 | **Flywheel Design** | Flywheel Sketching: design a self-reinforcing loop |
| 5 | **Control Point Analysis** | Wardley Map: identify where we have a strategic advantage |

---

## 4. PDT vs. Other Canvas Tools

| | Lean Canvas | BMC | PDT |
|---|---|---|---|
| **Scope** | One product | One business | Ecosystem (N participants) |
| **Sides** | One (customer) | One (customer + partners) | 3–5 participant types |
| **Network effects** | No | No | Built in (cross-side and same-side) |
| **Flywheel** | No | No | Yes |
| **Control points** | No | No | Yes (Wardley Maps) |
| **When to use** | Before product-market fit, for a single product | To design a business model | To design a Platform or ecosystem strategy |

---

## 5. Applying PDT to IWE

### Ecosystem Canvas (IWE)

| Role | Who | Value received | Value created |
|------|-----|----------------|---------------|
| **Consumer** | Students, practitioners | Knowledge, Skills, certification, community | Data, feedback, payment |
| **Producer** | Mentors, authors | Income, reputation, teaching practice | Content, mentoring, expertise |
| **Partner (tech)** | AI providers, LMS | Distribution, data | Infrastructure, AI capabilities |
| **Partner (content)** | Universities, experts | A Platform for distribution | Courses, methodologies |
| **Platform** | IWE team | — | Orchestration, a seamless experience, governance |

### Control Points (Wardley)

| Component | Maturity | Control? |
|-----------|----------|----------|
| Systems Thinking methodology | Genesis/Custom | ✅ **Core differentiator** |
| Digital Twin | Custom | ✅ **Proprietary data moat** |
| LMS (Aisystant) | Custom/Product | ⚠️ Partial |
| AI/LLM | Product/Commodity | ❌ Buy/Partner |
| Community (Discourse) | Commodity | ❌ Buy |
| Identity (Ory) | Commodity | ❌ Buy |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. Section 7, “Failure modes,” describes what goes wrong. This section describes where attention drifts._

| Bias | Direction of distortion |
|------|-------------------------|
| Filling in canvases instead of returning to the Arena | Practitioners focus on refining the Ecosystem, Strategy, and Flywheel canvases (§2.1–2.3) and lose sight of Arena Definition: the ecosystem-level JTBD question the canvases serve (§3, step 1). |
| Overrating visible control points and underrating the genesis-stage Component | During Control Point Analysis (§2.4, §5), Practitioners overrate familiar “Custom/Product” Components, such as the LMS in the table above, as defensible. They underrate the genesis-stage Component, the Systems Thinking methodology. It is harder to demonstrate, but it is the real control point. |
| Prioritizing the number of participants over the links between them | Practitioners focus on making the list of participant types complete (§2.2, “Entities,” up to five) instead of identifying cross-side network effects (§2.3, Flywheel). A longer list distracts from what makes PDT valuable (§4 table). |

## 6. Relationship to McKinsey Ecosystem Strategy

McKinsey complements PDT at the strategic level:
- **Horizontal mapping:** Map all ecosystem participants along one value chain.
- **Vertical mapping:** Map the depth of Integration with each participant.
- **Control points:** Ask not just “What is unique about us?” but “Which positions in the value chain can we control?”
- **Governance:** Onboarding → Certification → Tiered compliance for partners.

---

## 7. Failure modes

| ID | Error | Consequence |
|----|-------|-------------|
| FM.PDT.001 | Use Lean Canvas for an ecosystem | The canvas misses multi-sided dynamics and network effects. |
| FM.PDT.002 | Use an Ecosystem Canvas without a flywheel | The map stays static and does not show how growth reinforces itself. |
| FM.PDT.003 | Design a flywheel without control points | Competitors can copy the growth loop. |
| FM.PDT.004 | Treat the canvas as a one-time exercise | The canvas becomes outdated as the ecosystem changes. |
| FM.PDT.005 | Include too many participant types (>5) | The ecosystem becomes too complex to govern. |

---

> 2026-07-23 — Migration to the expanded card format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

